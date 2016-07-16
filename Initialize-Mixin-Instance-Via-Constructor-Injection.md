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

To address these issues, two steps are necessary:

##First step: Separate the mixin's interface from its implementation##

By doing this, we decouple the child's implementation from the mixin's implementation. We only need to define a new interface for the mixin and let the ```Person``` class reference this interface:

```csharp
// public interface of the mixin
public interface INamed
{
 // interface definition goes here
}

public class Person
{
  // Person has only a reference to the interface
  INamed _mixin;
}
```

But we still need to provide an implementation for the interface and connect this implementation with our ```Person``` class. There is a well known strategy for this, called [Dependency Injection](https://en.wikipedia.org/wiki/Dependency_injection).  

##Second step: Inject the instance via the constructor##

In this step, we provide an implementation for the interface by passing it as a parameter to our child class. The child class will then wire up its mixin reference with the provided instance. This step is called Constructor Injection and luckily, mixinSharp can handle it for you.  
If you select the option *Initialize mixin instance via constructor injection* and execute the refactoring step, mixinSharp will automatically add a constructor to the class with the required parameter:  
```csharp
/// BEFORE mixinSharp execution:
/// the class has no constructor
/// and the mixin reference is not initialized
public class Person
{
    INamed _mixin;
}

/// AFTER mixinSharp execution:
/// a constructor accepting the mixin instance as parameter
/// was added to the class.
/// Initialization code for the mixin reference was added to the constructor
public class Person
{
    INamed _mixin;

    public Person(INamed mixin = null)
    {
        _mixin = mixin;
    }
}
``` 
  

The following rules will be applied during the code generation:
- If the class does not have a constructor, a new constructor will be added to the class
- If the class does already have a default constructor, a new parameter will be added to the default constructor and the initialization code will be added at the end of the existing constructor body.
  ```csharp
  /// BEFORE: class has default constructor
  public class Person
  {
      INamed _mixin;
      public Person()    {    }
  }

  /// AFTER: parameter was added to default constructor
  public class Person
  {
      INamed _mixin;
      public Person(INamed mixin = null)
      {
          _mixin = mixin;
      }
  }
  ```
- If the class does already have a constructor with one or more parameters, the new parameter will be added at the end of the parameter list, also the initialization code will be added at the end of the constructor's implementation body.
  ```csharp
  /// BEFORE: class has constructor with one or more parameters
  public class Person
  {
      INamed _mixin;
      public Person(int i)
      {        
        // initialization code here
      }
  }

  /// AFTER: parameter was added at the end of the parameter list
  public class Person
  {
      INamed _mixin;
      public Person(int i, INamed mixin = null)
      {
        _mixin = mixin;
      }
  }
  ```

Whenever possible, the mixin parameter will be optional, in that way existing code should still be compilable after the changes (although the mixin instance will not be initialized).

