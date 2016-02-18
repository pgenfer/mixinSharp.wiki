#Some Basics
Complex software systems often have more than a few thousands or even millions lines of code, but with every additional line, the risk of introducing errors or duplicates will also increase.
Reducing the overall code base by restructuring and reusing parts of the code can significantly improve the quality of a software and reduce the error rate (also see the [DRY principle](https://en.wikipedia.org/wiki/Don%27t_repeat_yourself))   
 
A fundamental concept for code reuse is already integrated in most object oriented languages: *inheritance*  
The C# language uses a special form of inheritance, [single implementation inheritance](https://msdn.microsoft.com/en-us/library/84eaw35x.aspx), let's have a look at this technique in more detail:  
##Inheritance
When using implementation inheritance, you put the frequently used code in a base class and derived classes can reuse this code by inheriting the functionality from the base class. If necessary, the derived classes can override the base code or add additional functionality  
  


