## Installation Instruction
mixinSharp is a Visual Studio 2015 Extension (VSIX), as such it can be downloaded from the [Visual Studio Gallery](https://visualstudiogallery.msdn.microsoft.com/05c8154b-eb71-45f1-986e-923acca556f1).  
After downloading the VSIX file, doubleclicking it will start the installation process.    

To compile the extension from source, you will have to install the [.NET Compiler Platform SDK](https://visualstudiogallery.msdn.microsoft.com/2ddb7240-5249-4c8c-969e-5d05823bcb89) first (but Visual Studio will automatically ask you to do so during the build).  
You have to restart Visual Studio after the installation to make the extension available.


## Project setup ##
Create a normal Visual Studio project (a console application or a class library) and add two classes to the project.  
The first class should be our mixin, that is the class with the source code we want to reuse and include in other classes. We will choose one mixin class from our [examples](https://github.com/pgenfer/mixinSharp/wiki/Examples):  
```csharp  
public class NameMixin
{
	// the name property that should be reused
	public string Name {get;set;}
	// some additional logic that should also be included in any other class
	public override string ToString() => Name;
}
```  
The second class will be our child class, it will reuse the functionality of your mixin. In a real world application, this could be any of your domain classes or even another mixin class itself.
```csharp
public class Person
{
     // a field that points to an instance of our mixin class
     private NameMixin _name = new NameMixin();
}
```  
Our child class should have a field pointing to our mixin class. How you are going to initialize your mixin reference is up to you, in the example we simple create the instance through its constructor, but in a real world scenario you would rather use some sort of dependency injection to create your mixin instance.

##Including the mixin##
Now comes the interesting part, we are going to include our mixin in the child class:  
Simply right click on the ```_name``` field in your ```Person``` class, a context menu should appear.  
![Quick action](https://github.com/pgenfer/mixinSharp/blob/master/images/quick_action.png)  

Choose the *Quick Actions* menu point to get a list of all available refactorings. One of the first entries should be:   
 
*Include mixin: _name*    

The preview window will show us the resulting code when applying our refactoring:  
![Include mixin](https://github.com/pgenfer/mixinSharp/blob/master/images/mixin_preview.png)  
  
The properties and methods will be added to our child class and they will be delegated to our mixin instance. Let's execute the refactoring step to see the final result in code:
```csharp
public class Person
{
        private NameMixin _name = new NameMixin();

        public string Name
        {
            get { return _name.Name; }
            set { _name.Name = value; }
        }

        public override string ToString() => _name.ToString();
}
```  
  
Voila! You just included your first mixin class in a child class. Happy coding!

## Implementing an interface with a mixin##
Since version 1.4 mixinSharp provides another feature:  
Whenever you have a child class with an interface, you can let mixinSharp provide implementations for the interface by using a mixin.  
Let's take the following example:
```csharp
public interface INamed
{
    string Name { get; set; }
}

public class Person : INamed
{
    // interface INamed should be implemented here
}
```
Opening the refactoring menu over the ```INamed``` interface provides you wit the following new option:    

![Implement interface with mixin](https://github.com/pgenfer/mixinSharp/blob/master/images/implement_interface.png)  

After choosing the *Implement with mixin* menu entry, mixinSharp will automatically create an instance field of this interface and will implement all interface methods by forwarding them to the instance:  
```csharp
public class Person : INamed
{
    private INamed _named;

    public string Name
    {
        get
        {
            return _named.Name;
        }

        set
        {
            _named.Name = value;
        }
    }
}
```
*Note*: Please keep in mind that currently the instance field is not initialized automatically by mixinSharp, so you have to provide the correct initialization code.  
But of course you could combine this feature with the [Initialize mixin via constructor injection] (https://github.com/pgenfer/mixinSharp/wiki/Initialize-Mixin-Instance-Via-Constructor-Injection) setting and let a DI container handle the initialization:  
```csharp
public class Person : INamed
{
    private INamed _named;

    public string Name
    {
        get
        {
            return _named.Name;
        }

        set
        {
            _named.Name = value;
        }
    }

    // mixin instance will be provided by the caller
    public Person(INamed named = null)
    {
        _named = named;
    }
}
```

