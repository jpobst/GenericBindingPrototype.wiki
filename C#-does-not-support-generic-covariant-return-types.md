## Description

While C# 9 added support for many covariant return types, it does not allow a method to override a base method with a generic covariant return type.

**Example:**

```java
public class Animal {
  public ArrayList<Animal> getAll () { ... }
}

public class Dog extends Animal {
  @Override
  public ArrayList<Dog> getAll () { ... }
}
```

In C#, this causes an error:

```
CS0508 'Dog.GetAll()': return type must be 'List<Animal>' to match overridden member 'Animal.GetAll()'
```

## Solution

As this point, no solution has been implemented.

Possible solutions:

- Change `Dog.getAll` to return `ArrayList<Animal>` instead of `ArrayList<Dog>`
- Generate a bridge method that chains to a new method with the more specific return type.  Unfortunately the bridge method would be `public` and have the same name.  We could not call the "new method" with the same name since only the return type would differ, leading to confusion for consumers.