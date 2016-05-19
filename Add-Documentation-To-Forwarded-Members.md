If this option is enabled, the code documentation (all comments introduced with a ```///```) added to any member of the mixin will automatically be added to the member's implementation in the child class. 
Let's assume you have a mixin class which also have a code documentation:

```csharp
public class Mixin
{
        /// <summary>
        /// This is a method of the mixin.
        /// </summary>
        /// <param name="parameterOne">The first parameter</param>
        /// <param name="parameterTwo">The second parameter</param>
        /// <remarks>
        /// Some additional notes about the method
        /// </remarks>
        public void MethodA(int parameterOne, string parameterTwo)
        {
            // implementation omitted
        }

        /// <summary>
        /// also properties can have documentation.
        /// These documentations can also contain references
        /// </summary>
        public double PropertyA { get; set; }
   }
``` 
And a child class with the following implementation:

```csharp
public class ChildClass
{
   private Mixin _mixin;        
}
``` 
When executing the **Include mixin** refactoring step, the resulting child class will adopt all code documentation of the mixin:

```csharp
public class ChildClass
{
        private Mixin _mixin;

        /// <summary>
        /// also properties can have documentation.
        /// These documentations can also contain references
        /// </summary>
        public double PropertyA
        {
            get
            {
                return _mixin.PropertyA;
            }

            set
            {
                _mixin.PropertyA = value;
            }
        }

        /// <summary>
        /// This is a method of the mixin.
        /// </summary>
        /// <param name="parameterOne">The first parameter</param>
        /// <param name="parameterTwo">The second parameter</param>
        /// <remarks>
        /// Some additional notes about the method
        /// </remarks>
        public void MethodA(int parameterOne, string parameterTwo) => _mixin.MethodA(parameterOne, parameterTwo);
}
``` 

This feature will work on all methods and properties of the mixin class.