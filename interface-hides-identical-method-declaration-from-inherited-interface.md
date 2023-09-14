## Description

Java interfaces often declare methods that are the same as a method inherited from an implemented interface.
// Example:
//   public interface ICloseable : IAutoCloseable 
//   {
// 	void close ();
//   }
//
//   public interface IAutoCloseable 
//   {
// 	void close ();
//   }


**Example:**

```java
public interface Closeable : AutoCloseable {
  void close ();
}

public interface AutoCloseable {
  void close ();
}
```

In C#, this causes a warning:

```
CS0108 'Closeable.close()' hides inherited member 'AutoCloseable.close()'. Use the new keyword if hiding was intended.
```

## Solution

To fix this case, we remove the identical method declaration:

```csharp
public interface ICloseable : IAutoCloseable {
}

public interface IAutoCloseable {
  void Close ();
}
```