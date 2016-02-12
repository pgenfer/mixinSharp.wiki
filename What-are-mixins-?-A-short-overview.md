Mixins are an object oriented language concept that encourages code reuse. But before we investigate this concept in more detail, let's take a look at the concrete problem that mixins are going to solve:

##The DRY principle##
DRY stands for ***D***on`t ***R***epeat ***Y***ourself and might be one of the most important principles in software development. The authors of this principle describe it with the following words:

>“Every piece of knowledge must have a single, unambiguous, authoritative representation within a system.”  
  
The advantages of applying this principle in software development are obvious:
- If your logic is placed on a single location, you only have to access this location whenever you want to make changes to your logic or need to fix a bug.
- Your overall code base is reduced, and less code also means less places where bugs can occur.
- The software architecture as a whole is clearer since the different responsibilities are clearly located on a specific position. 

##Code Reusing strategies##
There are different ways to achieve code reuse and these are often language dependent.   
 
In imperative languages, the easiest way of reusing a specific logic is to simply place it in a function and call this function whenever necessary.  
In object oriented languages, functionality and state information that are changed by these functions are enclosed in objects. Every time you create a new instance of this object, you can reuse its functionality.  
Aside of this, there are more advanced concepts for reusing object implementations, one fundamental concept that languages like C# use is called *Inheritance*:
### Inheritance ###
When using inheritance as a concept for code reuse, you place your frequently used code in a base class and other classes can now inherit from it and reuse the base implementation or override it with a custom implementation. This way is generally useful to describe "is a" relations between a base class and its subclass as you can see in the following UML diagram:    
Both, a cat and a dog *are* animals and therefore inherit the basic skills like eating that any animal has. Beside that, they also provide some special skills that are unique to them (like barking).    
Now let's look at a more complex example: Assume we have two types of cars, one with an electrical engine and the other one with a conventional combustion engine, although they provide the same interface, there implementation will be quite different:


