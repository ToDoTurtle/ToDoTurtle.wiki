<h1 align="center">Welcome to the ToDoTurtle wiki! 🐢 </h1>

This page contains the "standards" of the projects and must "coding rules" that have to be followed by the contributors since, if they are not followed, can make the maintainers go nuts on the pull requests.

***

## 1. Use the domain language
This means that, instead of naming the classes/interfaces/variables/whatever with "infrastructure" names (like for example: UserGetter, UserPost, etc), you have to name them with domain specific language, like for example: "UserCreator, UserSearcher, etc". A simple set of rules could be:

    1. If a class/interface/whatever is **creating** something, call it => *****Creator.
    2. If a class/interface/whatever is **searching** something, call it => *****Searcher.
    3. If a class/interface/whatever is **changing/updating** something, call it => *****Changer.
    3. If a class/interface/whatever is **deleting** something, call it => *****Remover.

The methods, therefore, should be: create(...) , search(...) , change(...) and remove(...)

## 2. You should think that every package is a different "library" that someone very kind created for us.
**This means that every package will work with his own primitives as the input of his use case.** That doesn't mean that we're masochists, and we know how the library works internally, and we know that we can't always use the primitive types (since wrapping and unwrapping this kind of objects is a pain).

Therefore, the solution for this is **that every use case where it makes sense to have different methods, one for primitives and another for domain objects, we'll have two methods**, one public (which is the one that receives the primitives) and one private (the one that receives the domain objects) that can be made internal if someone needed it.

We'll only test the public method (since, normally it will call the internal method), and because the "normal" use is that an external user uses our library. If you use the internal methods you know what are you doing and you know the consequences of every method you are calling.

## 3. We should always use the TDD doctrine. 
If we program first and then do the tests things usually go bad and we have to do a lot of discussions inside the pull requests about missed test cases. We know that this point isn't easy to do, and, for us, isn't easy to verify, but we encourage you to do it.

## 4. Embrace immutability. 

Try to make everything immutable, because usually mutability makes your code more fragile and easier to get bugs. That's why on point 1 we told you to use **change** and not **update**. 

**Changing something means that you are replacing it as a whole** (for example, if I replace my PC means that I am changing everything about the PC [case, motherboard, cpu, etc]), **updating means that you are changing only one part** (for example, replacing only the case of the PC).

## 5. Pull requests

**One pull request fixes one issue**. No more no less. That means that, if you are implementing a feature and you want to refactor a part of another module that isn't related with the issue/feature you are implementing, **do it, BUT ON ANOTHER BRANCH and create a DIFFERENT pull request!**


## 6. Testing and Mothers for test

As we explained on the second statement, we'll only test the primitive types methods.

We'll usually use mothers for encapsulating the creation of different objects, making our test suite more robust and easy to fix when we refactor some core domain objects. Some rules that have to be applied for the mothers objects are:

1. A mother can only access the attributes of his own Object childs. That means that, if I have:
```kotlin
data class Person(id: Identifier, name: Name) {
    // Value object constaints here
}

data class Identifier(id: String) { 
    // Value Object constraints here 
}


data class Name(name: String) { 
    // Value Object constraints here 
}
```
And I want to create a PersonMother object for testing purposes, I will delegate the id instantiation to the IdentifierMother object, and the Name instantiation to NameMother.
That means that, If I need a Person primitives, I will have to delegate the id and name primitives to his own respective mothers! An example:

```kotlin
object PersonMother {
    fun getPrimitivesFrom(person: Person): PersonPrimitives { // Maybe the person object already has a .toPrimitives() method, but let's suspect that it doesn't
          return PersonPrimitives(
                 id = IdentifierMother.getPrimitive(id),
                 name = NameMother.getPrimitive(name)
          )
    } 
}

object IdentifierMother {
    fun getPrimitive(id: Identifier) = id.id
}

object NameMother {
    fun getPrimitive(name: Name) = name.name
}
```

## 7. When to encapsulate primitives or not.
In use cases such as searching for something, usually there's only one parameter needed (the indentifier of the searched object), on those cases usage of an object encapsulating the primitives is not needed and thus a regular primitive type can be used, like this:

```kotlin
fun search(identifier: String) = repository.search(Identifier(identifier))
```

When the use case needs more than one parameter, usage of a primitive encapsulating object must be used:
 
```kotlin
fun create(primitives: DevicePrimitives) = create(Identifier(primitives.id), DeviceName(primitives.name))
```

