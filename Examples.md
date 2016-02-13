In most cases, mixins enclose a small and bounded functionality and unfold their full potential when included in other classes.  
Let's have a look at some common use cases that could benefit from mixins:

- **Naming**  
Most objects you model will need a  meaningful name and you often also want this name to be clearly visible in the debugger or when printing log messges.  
This naming behavior could be implemented in a mixin:  

    ```csharp
    public class NameMixin
    {
    	public string Name {get;set;}
    	public override string ToString() => Name;
    }
    ```  
    Overriding the ```ToString``` method in the mixin will show the Name of the object in the debugger and also when it is printed to the console.  
Every object that includes this mixin will have this functionality for free now.

- **Identifier**  
Another very common use case, especially when working with objects that are retrieved from a database, is the ability to store a unique identifier within your objects.  
It might then be necessary to override the ```GetHashCode``` and the ```Equals``` methods of these objects so that they also operate on the identifier instead of the object instance.  
A mixin that encapsulates this functionality could be look like this:
    ```csharp
    // interface implemented by the mixin
    public interface IIdentifier
    {
       int Id { get; set; }
    }
    // the mixin itself
    public class IdentifierMixin : IIdentifier
    {
      public int Id { get; set; }
      public override int GetHashCode() => Id.GetHashCode();
      public override bool Equals(object other) => (other as IIdentifier)?.Id == Id;
    }
    ```
Note the additional ```IIdentifier``` interface which is needed by the ```Equals``` method to access the ```Id``` property.  
The child class that includes the mixin should also derive from the same interface (the implementation is already provided by the mixin) so that the equality operation can also work on the child class. 

- **Collections**