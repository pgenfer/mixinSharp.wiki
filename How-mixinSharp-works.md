# General #
By default, mixinSharp will read all public, non static properties and methods from the mixin class and will include them in the child class. This means that a member with the same signature will be added to the childs class declaration, but the implementation of this member will simply delegate the call to the mixins reference.
```csharp
public class ChildClass
{
   // the reference to the mixin class
   private Mixin _referenceToMixin;
   // the method will delegate the call to the mixin instance
   public void MethodOfMixin() => _referenceToMixin.MethodOfMixin();
}
```  
  
When a property or a method with the same signature is already available in the child class (or in one of its base classes), the mixins member with this signature will not be added to the child class any more.  
That means, no code in the child class will ever be overridden or removed by a mixin.

# Special cases #
There are some special cases that can affect the generated code, but on closer consideration, these situations are quite logical.
## Qualified naming ##
When the mixin code is generated, mixinSharp always tries its best to create completely valid code, this also means that all types must be correctly resolvable. If this can only be achieved by using the full qualified type name, mixinSharp will do so. Let's take the following mixin implementation:
```csharp
public class ItemList
{
   // the type IEnumerable<T> must be defined with its fully qualified name
   public System.Collections.Generic.IEnumerable<Item> Items {get;set;}
}
```
A class including this mixin would contain the following code after the generation:
```csharp
public class Invoice
{
   private ItemList _items = new ItemList();
   // fully qualified name will also be generated
   public System.Collections.Generic.IEnumerable<Item> Items
   {
       get { return _items.Items; }
       set { _items.Items = value; }
   }
}
```
As you can see, the full qualified type name is used in the generated code to ensure that the type can be correctly resolved during compile time.  
  
Now let's assume that we've already defined a using declaration in our child class:
```csharp
using System.Collections.Generic;
public class ItemList
{
   // Because of the using statement, we don't need the fully qualified name anymore.
   public IEnumerable<Item> Items {get;set;}
}
```
mixinSharp recognizes that the types namespace is already included by the using statement and would therefore only generate the shorter typename:
```csharp
using System.Collections.Generic;
public class Invoice
{
   private ItemList _items = new ItemList();
   // no need to generate the fully qualified name
   public IEnumerable<Item> Items
   {
       get { return _items.Items; }
       set { _items.Items = value; }
   }
}
```
## Overriding Object methods in mixins ##
As already mentioned, whenever a method is defined in a mixin and also in its child class or one of its base classes, mixinSharp will not auto generate a forwarding method for the mixin method.  
  
But this rule has one exception:  
If the mixin overrides a method of ``` System.Object ``` and neither the child nor any of its base classes (except ``` System.Object ``` ) also override this method, mixinSharp will generate a forwarding method for it.  
  
Well, actually that sounds much more complicated than it really is and by looking at an example, it will be much clearer soon.  
  
Let's take our well-known ``` NameMixin ``` class:  
```csharp
public class NameMixin
{
    public string Name {get;set;}
    // method from System.Object is overridden in this mixin
    public override string ToString() => Name;
}
```  
As we see, it overrides the ``` ToString ``` method that is originally located in ``` System.Object ```.  
If we now include this mixin in a child class, the result will look like this:

```csharp
public class Person
{
  private NameMixin _name = new NameMixin();
  public string Name
  {
    get { return _name.Name; }
    set { _name.Name = value; }
  }
  // forward method will be generated
  public override string ToString() => _name.ToString();
}
```
Normally, the ``` ToString ``` method would not be generated because it is already implemented by a base class of ``` Person ``` (namely by ``` System.Object ``` ), but mixinSharp still generates the forwarding method.  
If you think about it, it makes totally sense because otherwise you would not be able to override any method of ``` System.Object ``` in your mixin.    

The same applies to any other method in ``` System.Object ``` , please refer to the [Examples](https://github.com/pgenfer/mixinSharp/wiki/Examples) section to see how this concept can be used for other mixins.