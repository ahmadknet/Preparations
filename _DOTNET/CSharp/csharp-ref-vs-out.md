# Difference Between `ref` and `out` Keywords in C#

Both **`ref`** and **`out`** pass arguments by reference in C#, meaning changes made inside the method affect the original variable, but they differ in **initialization requirements** and **data flow direction**.

## Key Differences

| Feature | `ref` Keyword | `out` Keyword |
| :--- | :--- | :--- |
| **Initialization before call** | **Required.** The variable must be assigned a value before passing it. | **Not required.** You can pass an uninitialized variable. |
| **Assignment inside method** | **Optional.** The method may read or modify the value, or leave it untouched. | **Mandatory.** The method must assign a value before returning normally. |
| **Data Flow** | **Two-way** (caller ↔ method). | **One-way** (method → caller). |
| **Primary Purpose** | Modifying an existing variable's value. | Returning multiple values from a method. |

## Code Example

```csharp
using System;

class Program
{
    // 'ref' expects an initialized value and can modify it
    static void AddTen(ref int number)
    {
        number += 10; 
    }

    // 'out' ignores any prior value and must assign a new one
    static void GetDimensions(out int width, out int height)
    {
        width = 1920;
        height = 1080;
    }

    static void Main()
    {
        int score = 50; // Must be initialized for 'ref'
        AddTen(ref score);
        Console.WriteLine(score); // Output: 60

        // Does not need initialization for 'out' (can also be declared inline)
        GetDimensions(out int w, out int h);
        Console.WriteLine($"{w}x{h}"); // Output: 1920x1080
    }
}
```

## When to Use Which

* **Use `ref`** when a method needs to read an existing value and potentially update it.
* **Use `out`** when a method needs to return more than one value (common in `TryParse` patterns like `int.TryParse(input, out int result)`), as it explicitly signals that the parameter is strictly an output.
* **Note on Overloading:** Because both compile down to the same underlying IL signature, you cannot overload a method solely by changing `ref` to `out` (e.g., `Foo(ref int x)` and `Foo(out int x)` cannot coexist in the same class).
