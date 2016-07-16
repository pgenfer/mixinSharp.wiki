Every mixin has a set of properties and members that can be used by its callers, this set of members is called the *public interface* of the mixin:  
 
```csharp
/// a public interface for all objects
/// that can have a name
public interface INamed
{
    string Name { get; set; }
}

/// the mixin provides an implementation of this 
/// interface
public class NameMixin : INamed
{
    public string Name { get; set; }
}
```

Technically, after a mixin is included into a child class, the child class provides the same public interface as the mixin because all public members of the mixin are recreated and any calls to them will be forwarded to the mixin instance.  

```csharp
/// child class implicitly implements
/// the same interface as the mixin
public class Person
{
    NameMixin _name;
    /// call is forwared to mixin    
    public string Name
    {
        get { return _name.Name; }
        set { _name.Name = value; }
    }
}
```

Although the ```Person``` class implicitly shares the same behavior as the ```NameMixin``` class, we still cannot not used them interchangeably, because they don't implement the same interfaces.  
mixinSharp can make this relation explicit by automatically adding all of the mixin's interfaces to the interface list of the child class.  
  

If you select the option **Add mixin interfaces to child class** and execute the **Include mixin: ...** refactoring step, the resulting child class will have the following implementation:

```csharp
/// AFTER mixinSharp code generation:
/// The child class implements the same interfaces as its mixin
public class Person : INamed
{
    NameMixin _name;
    /// call is forwared to mixin    
    public string Name
    {
        get { return _name.Name; }
        set { _name.Name = value; }
    }
}
```


