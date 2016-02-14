By default, mixinSharp will read all public, non static properties and methods from the mixin class and will include them in the child class. This means that a member with the same signature will be added to the childs class declaration, but the implementation of this member will simply delegate the call to the mixins reference.
```csharp
public class Child
{
   // the reference to the mixin class
   private Mixin _referenceToMixin;
   // the method will delegate the call to the mixin instance
   public void MethodOfMixin() => _referenceToMixin.MethodOfMixin();
}
```  
  
When a property or a method with the same signature is already available in the child class (or in one of its base classes), the mixins member with this signature will not be added to the child class any more. That means, no code in the child class will ever be overridden or removed by a mixin.
