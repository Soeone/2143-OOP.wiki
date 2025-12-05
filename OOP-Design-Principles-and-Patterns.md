# Object-Oriented Design Principles
Object-Oriented Design Principles are guidelines used to create software that is flexible, maintainable, and easy to understand in order to keep structure classes and objects to be clean and efficient.


# SOLID Principles
The SOLID Principles are five design principles that help developers build scalable and maintainable object-oriented systems.

<img width="843" height="500" alt="SingleResponsibility2" src="https://github.com/user-attachments/assets/a36e6e3e-250b-4397-8ca7-4e3e0cc99806" />


# Single Responsibility Principle
The Single Responsibility Principle states that a class should only have one reason to change, meaning that it should focus on one responsibility or task.


# Open-Closed Principle
The Open-Closed Principle means that software content like classes or methods should be open for extension but closed for modification as it allows developers to add new functionality without altering existing code.


# Liskov Substitution Principle
The Liskov Substitution Principle states that objects of a subclass should be replaceable for objects of their superclass without altering the correctness of the program’s behavior.


# Interface Segregation Principle
The Interface Segregation Principle states that no class should be forced to implement interfaces it does not use as interfaces should be small and specific to client needs.


# Dependency Inversion Principle
The Dependency Inversion Principle states that high-level modules should not depend on low-level modules as both should depend on abstractions to reduce coupling and improve flexibility.


# Design Patterns (Creational, Structural, Behavioral)
Design Patterns are reusable solutions to common design problems in software development in which they categorized into Creational, Structural, and Behavioral patterns.


# Creational Patterns (e.g., Singleton, Factory Method, Prototype)
Creational Patterns focus on object creation mechanisms to create objects in a flexible and reusable way.

## Singleton
Ensures that a class has only one instance and provides a global access point to it.

## Factory Method
A Factory Method defines itself as method for creating objects but lets subclasses decide which objects to create.

## Prototype
Prototpyes are used to create new objects by copying an existing object. 


# Structural Patterns (e.g., Adapter, Composite)
Structural Patterns are used to help organize classes and objects into larger structures while keeping them flexible.

## Adapter
Adapters allows incompatible interfaces to work together by translating one interface into another.

## Composite
Composites allows individual objects and groups of objects to be treated in a list as part of a hierarchy.


# Behavioral Patterns (e.g., Strategy, State, Observer, Command, Chain of Responsibility)
Behavioral Patterns mainly focuses on how objects interact and communicate with each other.

## Strategy
Strategy patterns in OOP defines itself as family of algorithms and it allows them to be swapped at runtime.

## State
State patterns allow an object to change behavior depending on its internal state.

## Observer
Observer patterns establishes a one-to-many relationship where observers are notified of changes in a subject.

## Command
Command behaviors encapsulates a request as an object to allow undoable operations and flexible command processing.

## Chain of Responsibility
Chain of Responsibility behaviors passes a request through a chain of handlers until one of them processes it.


# Service-Oriented Architecture (SOA)
Service-Oriented Architecture is a type of design style where software is composed of services that communicate over a network that helps it promote modularity, scalability, and reuse.


# Metaprogramming and Reflection
Metaprogramming and Reflection involves writing programs that can examine, modify, or generate code at runtime which makes it have powerful tools for dynamic behavior and adaptability.


# Aspect-Oriented Programming (AOP)
Aspect-Oriented Programming is a programming paradigm that separates cross-cutting concerns into reusable components known as aspects like such as logging or security.

(Sources Used) 
1. https://learn.microsoft.com/en-us/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/microservice-application-layer-web-api-design
2. https://www.geeksforgeeks.org/system-design/solid-principle-in-programming-understand-with-real-life-examples/
3. https://learn.microsoft.com/en-us/archive/msdn-magazine/2011/march/msdn-magazine-the-working-programmer-multiparadigmatic-net-part-6-reflective-metaprogramming
4. https://refactoring.guru/design-patterns/behavioral-patterns?utm_source=chatgpt.com 
5. https://learn.microsoft.com/en-us/shows/visual-studio-toolbox/design-patterns-singleton
6. https://learn.microsoft.com/en-us/shows/visual-studio-toolbox/design-patterns-factories
