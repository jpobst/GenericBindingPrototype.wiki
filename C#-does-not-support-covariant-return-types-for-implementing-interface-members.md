## Description

While C# 9 added support for many covariant return types, it does not allow a method to implement an interface member with a covariant return type.

**Example:**

```java
public interface Clonable {
  Object clone ();
}

public class Animal implements Clonable {
  public Animal clone () { ... }
}
```

In C#, this causes an error:

```
CS0738 'Animal' does not implement interface member 'IClonable.Clone()'. 'Animal.Clone()' cannot implement 
'IClonable.Clone()' because it does not have the matching return type of 'Object'.
```

## Solution

To fix this case, we inject an explicit interface bridge method that chains to the covariant return type method.

```csharp
public interface IClonable {
  Object Clone ();
}

public class Animal : IClonable {
  // Bridge method to support covariant return type of interface method declaration
  Object IClonable.Clone () => (Object)this.Clone ();

  public Animal Clone () { ... }
}
```