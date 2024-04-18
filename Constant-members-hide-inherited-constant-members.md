## Description

A const member in a C# class that hides an inherited const member results in a `CS0108` warning.

This is a common pattern in Java/Android BCL where interfaces will redeclare constants they are inheriting from interfaces.

**Example:**

```csharp
class Foo
{
  public const string Tag = "Baz";
}

class Bar : Foo
{
  public const string Tag = "Baz";
}

```

In C#, this causes a warning:

```
CS0108 'Bar.Tag()' hides inherited member 'Foo.Tag()'. Use the new keyword if hiding was intended.
```

## Solution

Add `new` when the hider or hidee is a `const` member.