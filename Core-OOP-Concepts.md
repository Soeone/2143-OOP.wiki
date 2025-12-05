# Classes and Objects

## Class
A Class is a set of properites and behaviors in which it is also called variables and methods

## Object
An object is an instance of a class that contains it's own data. 

# Instance Variables
An Instance Varaible is a variable that belongs to a specific object that recives it's own copies of it's own veriables. 

# Member Variables
A Member Variable are variables that is defined inside a class that represents data and attributes of a class or object. 

# Class Variables
Class Variables are variables that is shared by all instances of the class as it belongs to the class itself. 

# Methods 
These are functions that are defined in the class itself as it describes the behavior of the object that is created from the class itself. 

# Static Methods and Static Variables 

## Static Methods 
Static Methods are methods that belong to a class rather then a specific object as it can't directly access instance variables. 

## Static Variables
Static Variables are shared by all instances of the class. 

# Constructors and Destructors

Constructor and Destructor Graph when it is called and destroyed:

<img width="300" height="168" alt="jBy1n9sB3GfAMlweKIGsu_431Tbk66Cstm_GrNg61wa8UoYCpckUDrJbzJ0jhYhscPa4ZHvaw8qAg7nihOkp8TdgrBGxCMM2ePh17mothS1292_dqjiZVw7k1sEjTh-OcVQG9d2-_NWUEZrLlvdtcw" src="https://github.com/user-attachments/assets/8918cd65-53ad-43dd-b344-d701eba22a3b" />

## Constructors
Constructors are special methods that are automatically called when the object is created as it cannot access the instance variables directly. 

## Destructors 
Destructores are special methods that are used when the object is destroyed. The main purpose is to release resources such as memory in order to prevent overflow. 

# Encapsulation
Encapsulation is a concept used for bundling data and methods together to 'encapsulate' it's data in order to restrict access to internal state. 
There are 3 access modifiers that are encfoced by called private, protected, and public.

<img width="595" height="374" alt="1701178466609" src="https://github.com/user-attachments/assets/90d16c12-eb7a-44db-a336-9d9549712bef" />


# Inheritance 
Inheritance is used to where a class acquires the properties and behaviors of another class. As usually named as child/parent classes, it promotes code reuse and hierarchical relationships in programming. 

# Polymorphism
Polymorphism is used when you use a function, method, or operator in order to make it behave differently from the object that invokes it.

# Overloading
A basic term that means giving multiple definitions for the same name with different parameters or types. 
  
# Method Overloading
When you use method overloading in programming, you define mutliple methods using different parameter lists but it uses the same name. This occurs at complie time when you run the program. 

# Operator Overloading
When operater overloading, you use operators to give custom meanings to user-defined objects.

<img width="626" height="620" alt="Operator-Overloading-Example-Source-Code-in-C++" src="https://github.com/user-attachments/assets/15740533-3314-44c6-a813-97eabf29ade2" />

# Multiple Inheritance
Multiple Inheritances are used in classes that can be used to inherit for more than one parent class. Not all languages support multiple inheritance usage. 

<img width="354" height="501" alt="SingleAndMultiple_small" src="https://github.com/user-attachments/assets/6292c9c8-2715-4114-8056-6e05ede4dcaa" />

# Abstract Classes and Abstract Methods

## Abstract Class 
Abstract Classes are classes that cannot be instantiated and is meant to be subclassed that can also be contained using abstract and non-abstract methods and they also have at least one pure virtual function.

## Abstract Method
Abstract Methods are methods that are declared without using any implementation anmd can by only accessed by subclasses. 

# Interfaces 
Interfaces uses a define set of methods that classes must use to implment as they also contain method signaturess that dont use implementations in order to encourage strict code structure and multiple inheritances of the behavior.

# Virtual Functions (V-Table and Dynamic Dispatch)

## Virtual Functions 
Virtual Function are used as a way to keep a base class that can also be used to override a subclass.

## V-Table (Virtual Table)
A virtual table is used in used by programming languages such as C++ in order to determine what should overide the methoed when it executed at runtime. 

## Dynamic Dispatch
A Dynamic Dispatch is a process of selecting corrected method implemtnation based on the objects actual type of runtime. 

(Sources Used) 
1. https://learn.microsoft.com/en-us/cpp/cpp/virtual-functions?view=msvc-170
2. https://tapkaa.com/2013/02/c-sample-code-to-display-operator-overloading (Image)
3. https://www.educative.io/answers/constructor-and-destructor-calling-order-using-inheritance-in-cpp (Image) 
4. https://www.linkedin.com/pulse/mastering-encapsulation-c-leveraging-access-robust-code-grigoras-qfmhe (Image)
5. https://cs.smu.ca/~porter/csc/common_341_342/notes/oop_3pillars.html
