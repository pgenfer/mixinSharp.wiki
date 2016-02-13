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