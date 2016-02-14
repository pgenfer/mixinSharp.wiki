## Installation Instruction
mixinSharp is a Visual Studio 2015 Extension (VSIX), as such it can be downloaded from the [Visual Studio Gallery](https://visualstudiogallery.msdn.microsoft.com/b35e41d9-3520-4e40-84b0-fcf907ef1199).  
After downloading the VSIX file, doubleclicking it will start the installation process.    

To compile the extension from source, you will have to install the [.NET Compiler Platform SDK](https://visualstudiogallery.msdn.microsoft.com/2ddb7240-5249-4c8c-969e-5d05823bcb89) first (but Visual Studio will automatically ask you to do so during the build).  
You have to restart Visual Studio after the installation to make the extension available.


## Project setup ##
Create a normal Visual Studio project (a console application or a class library) and add to classes to the project.  
The first class should be our mixin, that is the class with the source code we want to reuse and include in other classes. We will choose one mixin class from our [examples](https://github.com/pgenfer/mixinSharp/wiki/Examples):  
```csharp  
public class NameMixin
{
	// the name property that should be reused
	public string Name {get;set;}
	// some additional logic that should also be included in any other class
	public override string ToString() => Name;
}
´´´  
The second class will be child class, that is the class that will reuse the functionality of your mixin. In a real world application, that could be any of your domain classes or even a mixin class itself that reuses functionality of another mixin.
```csharp
public class Person
{
	// a field that points to an instance of our mixin class
        private NameMixin _name = new NameMixin();
}
```  
Our child class should have a field pointing to our mixin class. How you are going to initialize your mixin reference is up to you, in the example we simple create the instance through its constructor, but in a real world scenario you would rather use some sort of dependency injection to create your mixin instance.