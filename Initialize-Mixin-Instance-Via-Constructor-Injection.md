This option enables you to use dependency injection for your mixin instances.    
For a better understanding of this feature, let's start with some basics:

The mixin instance could be initialized right where it is declared as seen in the following example:

```csharp
// mixin implementation
public class NameMixin
{
    // implementation omitted
}

// child class that uses the mixin
public class Person
{
  // declare and initialize mixin
  NameMixin _mixin = new NameMixin();
}
```

While this might be sufficient in most cases, it has some drawbacks:
- The code creates a strong dependency between ```Person``` and the mixin`s implementation. 
- The mixin's implementation cannot be easily replaced during runtime (e.g. by a test stub)

