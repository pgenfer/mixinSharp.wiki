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
Very often, lists or collections are used to model the relations between different objects.  
Let's look at an exmaple implementation:
    ```csharp
   public class Company
   {
       public List<Employee> Employees{get;set;}
   }
   ```
   As you can see, a ```Company``` can have several employees and this circumstance is represented by a list.  
   While this approach is easy to implement, it has some serious drawbacks:
    * The complete list interface is publicly accessible, that means every caller can count, add, sort or even remove employees from the company, no matter if this would make sense at all.
    * No invariants can be checked 
    Your domain logic might need some validation checks to ensure that no invariants are violated, but if anybody can edit the employees list, there is no way to ensure that these invariants are kept.  

    Once again, a mixin could help here to encapsulate the necessary functionality:  

    ```csharp
    public class PersonnelMixin
    {
        private List<Employee> _employees = new List<Employee>();
        public void Hire(Employee newEmployee) { /* put hiring logic here */}
        public IEnumerable<Employee> Workers => _employees;
    }
    ```
The mixin contains all the logic that handles the employee management and can simply be included in any class that has a requirement for this functionality (like a company or an agency). Accessing the employees is now only available through the interface that is defined by the mixin, so all invariants can be checked by the mixins implementation.