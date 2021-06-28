# Overview
Batch queries come in the following form:
```scala
liftQuery(people).foreach(p => query[Person].insert(p)) 
// Foreach(lift(entities), Ident("p"), { Insert(CaseClass(...)) })
```
This form needs to go through some deconstruction and then reconstruction in order to be properly executable.

This is essentially a 3-part process:

1. The Inner query `{ Insert(CaseClass(...)) }` has already been expanded but the [InsertUpdateMacro.scala](). That means that whatever expansion of the `people` variable needs to be done has already happened. That means that the following expansion has already been done before the batch-action-macro has even happened:
    ```
    // Assuming: Person(name: String, age: Int)
    Insert(Ident(person /*quat: CC(name->V,age->V)*/))  ->
      Insert(
        entity: EntityQuery("Person")
        Assignment(Ident("_$V"), Property(Ident("_$V"),"name"), Property(Ident("p"), "name"))
        Assignment(Ident("_$V"), Property(Ident("_$V"),"age"), Property(Ident("p"), "age"))
      )
    ```
    > The variables `Property(Ident("p"), "name")` would normally be ast.CaseClass fields, maybe even constants
    > i.e. if you would do something like `query[Person].insert(Person("joe", "bloggs"))`
    > Here's a diagram of roughly how this works:<br>
    > [<img src="https://github.com/getquill/resources/blob/master/insert_update_meta_expansion.jpg" width="250"/>](https://github.com/getquill/resources/blob/master/insert_update_meta_expansion.jpg)

2. With this representation in mind, all we then need to do is to synthesize a `ast.ClaseClass` that we can then beta-reduce the `foreachIdent` variable `Ident(p)` into.
    The case class would look like this:
    ```scala
    val cc = ast.CaseClass("name" -> InjectableEagerLift(A), "age" -> InjectableEagerLift(B))
    // And then:
    BetaReduce(
      Insert(
        entity: EntityQuery("Person")
        Assignment(Ident("_$V"), Property(Ident("_$V"),"name"), Property(Ident("p"), "name"))
        Assignment(Ident("_$V"), Property(Ident("_$V"),"age"), Property(Ident("p"), "age"))
      ),
      Ident("p") -> cc
    )
    ```
    This then results in the following:
    ```scala
    Insert(
      entity: EntityQuery("Person")
      Assignment(Ident("_$V"), Property(Ident("_$V"),"name"), InjectableEagerLift(A))
      Assignment(Ident("_$V"), Property(Ident("_$V"),"age"), InjectableEagerLift(B))
    )
    ```

3. Once the Insert-Query is reconstructed into the following form, the only thing left is to take the actual `people` list and to splice in the necessary information which will take each person's properties and splice them into the `InjectableEagerLift` entities correspondingly. To help with this process, the `DeconstructElaboratedEntityLevels.scala` /*TODO Link*/ class essentially helps deconstruct a `Type[Person]` into:
    ```scala
    List((p: Person) => p.name, (p: Person) => p.age))
    ```
    These methods can then be injected into the eager lifts respectively.

## Diagram:
The following diagram describes this process more thoroughly. The top-right is Step 2. above, the bottom is Step 3 (Step 1 is not included here).

[<img src="https://github.com/getquill/resources/blob/master/static_batch_action_logic.JPG" width="1000"/>](https://github.com/getquill/resources/blob/master/static_batch_action_logic.JPG)
