# Polymorphism in C#

**Polymorphism in C#** is a core object-oriented programming (OOP) principle that allows a single interface, class, or method name to represent different underlying behaviors. Derived from the Greek words for "many forms," it lets you treat objects of different derived classes as objects of a common base type, making your code more flexible and reusable.

In C#, polymorphism is divided into two main categories: **Compile-Time** and **Runtime**.

---

## 1. Compile-Time Polymorphism (Static)

Compile-time polymorphism occurs when the C# compiler decides which exact method or operator to execute before the program even runs.

* **Method Overloading:** You can define multiple methods with the same name inside the same class, as long as they have different parameter types, counts, or orders.
* **Operator Overloading:** You can redefine how standard C# operators (like `+`, `-`, or `==`) behave when applied to custom classes or structs.

```csharp
public class Calculator
{
    // Method Overloading: Same method name, different parameter types/counts
    public int Add(int a, int b) => a + b;
    public double Add(double a, double b) => a + b;
    public int Add(int a, int b, int c) => a + b + c;
}
```

---

## 2. Runtime Polymorphism (Dynamic)

Runtime polymorphism occurs when the program decides which method implementation to call while the application is running, based on the actual object instance rather than the variable's reference type.

* **Method Overriding:** A base class marks a method as `virtual` (providing a default behavior) or `abstract` (providing no default behavior), and a derived class provides its own specific implementation using the `override` keyword.
* **Interface Polymorphism:** Different unrelated classes can implement the same `interface`, allowing you to invoke shared methods on them uniformly through an interface reference.

```csharp
public class Animal
{
    // 'virtual' allows derived classes to replace this behavior
    public virtual void MakeSound()
    {
        Console.WriteLine("The animal makes a sound.");
    }
}

public class Dog : Animal
{
    // 'override' provides a specific implementation for Dog
    public override void MakeSound()
    {
        Console.WriteLine("Bark!");
    }
}

public class Cat : Animal
{
    public override void MakeSound()
    {
        Console.WriteLine("Meow!");
    }
}

// Usage:
Animal myDog = new Dog();
Animal myCat = new Cat();

myDog.MakeSound(); // Outputs: Bark!
myCat.MakeSound(); // Outputs: Meow!
```

---

## Key Differences at a Glance

| Feature | Compile-Time Polymorphism | Runtime Polymorphism |
| :--- | :--- | :--- |
| **Also Known As** | Static polymorphism | Dynamic polymorphism |
| **Primary Techniques** | Method overloading, operator overloading | Method overriding, interfaces |
| **Resolution Timing** | Resolved by the compiler before execution | Resolved by the CLR during execution |
| **Inheritance Needed?** | No | Yes (or interface implementation) |
| **Key C# Keywords** | None required | `virtual`, `override`, `abstract`, `interface` |
