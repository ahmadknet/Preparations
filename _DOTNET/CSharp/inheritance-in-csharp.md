# Inheritance in C#

**Inheritance in C#** is an Object-Oriented Programming (OOP) feature that allows a new class to reuse, extend, and modify the fields, properties, and methods of an existing class. It models an **"is-a" relationship** (for example, a `Dog` *is an* `Animal`), helping reduce code duplication and organize large programs.

## Core Terminology and Syntax

In C#, inheritance is established using a **colon (`:`)** between the derived class and the base class.

* **Base Class (Parent/Superclass):** The existing class whose members are being inherited.
* **Derived Class (Child/Subclass):** The new class that inherits from the base class and can add its own unique members.

```csharp
// Base class
public class Animal
{
    public string Name { get; set; }

    public void Eat()
    {
        Console.WriteLine($"{Name} is eating.");
    }
}

// Derived class
public class Dog : Animal
{
    public void Bark()
    {
        Console.WriteLine($"{Name} is barking.");
    }
}

// Usage
Dog myDog = new Dog { Name = "Buddy" };
myDog.Eat();  // Inherited from Animal
myDog.Bark(); // Defined in Dog
```

## Types of Inheritance in C#

C# supports several inheritance patterns, though it does not allow a class to inherit directly from multiple base classes.

* **Single Inheritance:** One derived class inherits from a single base class (e.g., `Car : Vehicle`).
* **Multilevel Inheritance:** A class inherits from a derived class, creating a chain across multiple levels (e.g., `Puppy : Dog`, where `Dog : Animal`).
* **Hierarchical Inheritance:** Multiple derived classes inherit from the same single base class (e.g., both `Dog` and `Cat` inherit from `Animal`).
* **Multiple Inheritance (via Interfaces):** Because C# restricts classes to a single base class, a class achieves multiple inheritance by implementing multiple interfaces (e.g., `class Duck : Animal, ISwimmable, IFlyable`).

## Key Rules and Keywords

* **Constructors are not inherited:** A derived class must define its own constructors. When a derived object is created, the base class constructor always runs first. You can pass parameters up to a parent constructor using the `base` keyword.
* **Access modifiers control visibility:** `public` members are accessible everywhere, `protected` members are accessible only within the base class and its derived classes, and `private` members remain hidden from derived classes.
* **Method overriding:** A base class can mark a method as `virtual` (or `abstract`), allowing a derived class to provide its own specialized implementation using the `override` keyword.
* **Preventing inheritance:** Marking a class with the `sealed` keyword prevents any other class from inheriting from it.
