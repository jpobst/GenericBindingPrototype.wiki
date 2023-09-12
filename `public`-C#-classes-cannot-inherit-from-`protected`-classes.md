## Description

Visibility in Java is less strict than C#.  For example, it is possible for a `public` class to inherit a `protected` class.

**Example:**

```java
protected class BaseClass { 
  public void foo () { ... }
}

public class MyClass extends BaseClass { ... }
```

In C#, this causes an error:

```
CS0060 Inconsistent accessibility: base class 'Foo.L' is less accessible than class 'Foo.S'
```

## Solution

> This needs discussion to determine the best approach

Currently `generator2` changes the visibility of the base class to `public`:

```csharp
public class BaseClass {
  public void Foo () { ... }
}

public class MyClass : BaseClass { ... }
```

Note: this will not work if the `protected` class is in a managed assembly. We could possibly do the opposite and make the `public` class `protected`.

`generator` chose to remove the inheritance and copy the `public` members to the derived class:

```csharp
protected class BaseClass {
  public void Foo () { ... }
}

public class MyClass : Object {
  public void Foo () { ... }
}
```

This approach can be very complicated when dealing with generics.

For example:

```csharp
protected class BaseClass<T> : IList<T> {
  public T Foo () { ... }
}

public class MyClass : BaseClass<string> { }
```

Copying `public T Foo () { ... }` as-is won't work, the generics will have to be resolved and changed.

Neither approach is particularly great.