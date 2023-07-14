## Description

In Java, an `abstract` class is not required to provide an implementation for all interface members that the class `implements`.

**Example:**

```java
public interface Clonable {
  Object clone ();
}

public abstract class Animal implements Clonable {
  // Nothing required
}
```

Because the class is `abstract`, it is left up the non-`abstract` derived classes to implement the `clone ()` method.

In C#, this causes an error:

```
CS0535 'Animal' does not implement interface member 'IClonable.Clone ()'
```

## Solution

To fix this case, when resolving the Java model, we detect this case and inject a synthetic Java `abstract` method into the `abstract` class.  This causes the following to be generated:

```csharp
public interface IClonable {
  Object Clone ();
}

public abstract class Animal : IClonable {
  public abstract Object Clone ();
}
```