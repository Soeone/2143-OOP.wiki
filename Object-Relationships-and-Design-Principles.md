# Object Relationships (Association, Aggregation, Composition)

## Association
Association means that a basic connection between two independent objects where both can exist separately and cannot own each other.

## Aggregation
Aggregation is a type of association where one object contains or references another object however the contained object can still exist independently.

## Composition
Composition is a form of aggregation where one object fully owns another object as the contained object cannot exist without the parent object.

<img width="281" height="179" alt="image" src="https://github.com/user-attachments/assets/d5bea46a-e4cc-48c8-b1f0-64716949302c" />

# Composition vs Aggregation
Composition vs Aggregation compares two relationships where composition represents having a strong ownership with a dependent lifepsan , while aggregation has a weak ownership with independent lifespan.


# Delegation
Delegation is when one object hands off a job for executing a task to another object as it is often used as an alternative to inheritance for flexable coding.


# Cohesion and Coupling

## Cohesion
Cohesion is a measure of how closely related and how focused the responsibilities of a class or module are as higher cohesion leads to better organization and efficiency. 

## Coupling
Coupling describes how strongly one class or module depends on another like how lower coupling is preferred because it improves flexibility and makes the system easier to modify.


# Encapsulation vs Information Hiding

## Encapsulation
Encapsulation is when you bundle data and methods together in order to protect and control access to an object's internal state.

## Information Hiding
Information Hiding focuses on restricting access to implementation details so that only necessary parts of an object's interface are exposed to users.

<img width="581" height="295" alt="encapsulation" src="https://github.com/user-attachments/assets/4f6d80ec-c9d2-4c26-b4d1-a75572b9739d" />


# Separation of Concerns (SoC)
Separation of Concerns is part of a design that divides a program into many different sections in order to seperate each area's job for functionality in order to be organized and maintained. 


# Dependency Injection
Dependency Injection is a thing where an object's dependencies are provided externally instead of it creating itself as it reduces coupling in order to be tested. 


# Message Passing
Message Passing is where objects send messages to each other to request behavior and exchange information through communication.


# Mixin Classes
Mixin Classes are classes made to provide extra reusable functionality to other classes without using the inheritance hierarchy as this also supports code reuse using composition. 


# Type Hinting and Type Safety in OOP

## Type Hinting
Type Hinting is the practice of adding type information in order to help prevent errors in the code that makes it crash.

## Type Safety
Type Safety makes sure that operations in a program are performed on data types that are not only compatable but checks that it reduces type-related errors in order to make the program more reliable. 

(Sources Used)
1. https://softwareengineering.stackexchange.com/questions/235313/uml-class-diagram-notations-differences-between-association-aggregation-and-co
2. https://learn.microsoft.com/en-us/cpp/cpp/classes-and-structs-cpp
3. https://learn.microsoft.com/en-us/dotnet/csharp/delegates-overview
4. https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/tutorials/oop
5. https://www.cpp.thiyagaraaj.com/home/blog-1/datahidingandencapsulation
