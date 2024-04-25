While Java and C# looks very similar, they are many small differences that come up when trying to convert a Java API to a C# API.  These pages attempt to enumerate these differences and explore/document the choices we have made to resolve these differences.

> [!NOTE]
> This is in the context of `generator2`. It does not necessarily match the decisions chosen for `generator`. 
> 
> Our primary goal for `generator` was API/ABI stability (ie: binding new version(s) of a library would remain compatible with previous bindings).  While this is a laudable goal, the existence of rare or theoretical edge cases that could cause a break forced us to shift a lot of extra work onto all binding creators.  
> 
> For `generator2` we think we will prioritize generating a more complete working binding and the few users who care about backwards compatibility (mainly `Mono.Android`) will need to be vigilant about ensuring only compatible changes are made.

### Breaking Differences

These are differences that cause C# compiler errors if translated 1:1.

- [`abstract` classes in C# must implement all interface members](%60abstract%60-classes-in-C%23-must-implement-all-interface-members)
- [`public` C# classes cannot inherit from `protected` classes](%60public%60-C%23-classes-cannot-inherit-from-%60protected%60-classes)
- [C# does not support generic covariant return types](C%23-does-not-support-generic-covariant-return-types)
- [C# does not support covariant return types for implementing interface members](C%23-does-not-support-covariant-return-types-for-implementing-interface-members)
- C# does not allow a field and a method to share a name
- [C# does not allow generic constructors](C%23-does-not-allow-generic-constructors)
- Capitalizing method names can cause them to match the containing type


### Warning Differences

These are differences that cause C# compiler warnings that we would like to avoid.

- [`interface` hides identical method declaration from inherited `interface`](interface-hides-identical-method-declaration-from-inherited-interface)
- New `protected` member declared in `sealed` type
- [`Static` members hide inherited members](Static-members-hide-inherited-members)
- [`const` members hide inherited `const` members](Constant-members-hide-inherited-constant-members)

### .NET-ification Differences

There are many stylistic differences between Java code and C# code.  These translations are performed to make the converted API look more like a .NET API than Java.

- Capitalization changes
- Interface naming
- Properties
- Events
