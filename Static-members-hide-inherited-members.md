## Description

A static member in a C# class that hides an inherited member results in a `CS0108` warning.

**Example:**

```csharp
class Foo
{
  public static void Baz() { }
}

class Bar : Foo
{
  public static void Baz () { }
}

```

In C#, this causes a warning:

```
CS0108 'Bar.Baz()' hides inherited member 'Foo.Baz()'. Use the new keyword if hiding was intended.
```

## Solution

Add `new` when the hider or hidee is a `static` method.