 
## MUHAMMAD ASIF        ROLL NO:33



## # What is class in java?
## A class, in the context of Java, are templates that are used to create objects, and to define object data types and methods. Core properties include the data types and methods that may be used by the object.
## example
## •	Modifiers
## •	Class name
## •	Keywords
## •	Class body within curly braces{}
## Difference between local variable&class variable?
##     Local variables:
## •	Local variables are declared in methods, constructors, or blocks.
## •	Local variables are created when the method, constructor or block is entered and the variable will be destroyed once it exits the method, constructor or block.
## •	Access modifiers cannot be used for local variables.
## •	Local variables are visible only within the declared method, constructor or block.
## •	Local variables are implemented at stack level internally.
## •	There is no default value for local variables so local variables should be declared and an initial value should be assigned before the first use
##    Class/static variables:
## •	Class variables also known as static variables are declared with thestatic keyword in a class, but outside a method, constructor or a block.
## •	There would only be one copy of each class variable per class, regardless of how many objects are created from it.
## •	Static variables are rarely used other than being declared as constants. Constants are variables that are declared as public/private, final and static. Constant variables never change from their initial value.
## •	Static variables are stored in static memory. It is rare to use static variables other than declared final and used as either public or private constants.
## •	Static variables are created when the program starts and destroyed when the program stops.
##         Static variables can be accessed by calling with the class nameClassName.VariableName.
## What is constructor in java?
##   Constructor in java is a special type of method that is used to initialize the object.
##  Java constructor is invoked at the time of object creation. It constructs the values i.e. provides data for  the object that is why it is known as constructor.
##  Rules for creating java constructor
##  There are basically two rules defined for the constructor.
## 1.	Constructor name must be same as its class name
## 2.	Constructor must have no explicit return typ
## What is access modifier? 
## •	Visible to the package. the default. No modifiers are needed.
## •	Visible to the class only (private).
## •	Visible to the world (public).
## •	Visible to the package and all subclasses (protected).
##    Private Access Modifier - private:
##  Methods, Variables and Constructors that are declared private can only be           

##  Private access modifier is the most restrictive access level. Class and interfaces   cannot be private.
## Public Access Modifier - public:
## A class, method, constructor, interface etc declared public can be accessed from any other class. Therefore fields, methods, blocks declared inside a public class can be accessed from any class belonging to the Java Universe.
## However if the public class we are trying to access is in a different package, then the public class still need to be imported.


