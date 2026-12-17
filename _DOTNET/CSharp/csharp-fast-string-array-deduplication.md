# Fastest Way to Remove Duplicates from a `string[]` Using `Dictionary` in C#

To remove duplicates from a `string[]` using a `Dictionary` in C# with maximum speed and minimal memory overhead, **pre-size the dictionary with the input array's length and use `TryAdd` alongside a pre-allocated result array**.

This runs in **$O(n)$ time complexity** and avoids costly internal hash table resizing and dynamic list reallocations.

---

## Fastest `Dictionary` Implementation

```csharp
using System;
using System.Collections.Generic;

public static class StringDeduplicator
{
    public static string[] RemoveDuplicatesFast(string[] input)
    {
        if (input is null || input.Length == 0)
            return Array.Empty<string>();

        // 1. Pre-allocate capacity to eliminate dynamic resizing overhead
        var seen = new Dictionary<string, bool>(input.Length);
        
        // 2. Pre-allocate a buffer array to avoid List<T> resizing
        var buffer = new string[input.Length];
        int uniqueCount = 0;

        foreach (var item in input)
        {
            // 3. TryAdd performs a single hash lookup and insert in one step
            if (seen.TryAdd(item, true))
            {
                buffer[uniqueCount++] = item;
            }
        }

        // 4. Trim the buffer to the exact count of unique items
        if (uniqueCount == input.Length)
            return buffer;

        var result = new string[uniqueCount];
        Array.Copy(buffer, result, uniqueCount);
        return result;
    }
}
```

---

## Why This Approach is Fastest

* **Zero Dictionary Resizing:** Passing `input.Length` into the `Dictionary` constructor allocates the internal prime-sized buckets upfront, avoiding $O(n)$ re-hashing spikes during insertion.
* **Single Hash Lookup (`TryAdd`):** Calling `ContainsKey()` followed by `Add()` computes the string's hash code twice. `TryAdd()` hashes the string once and inserts it if missing.
* **No `List<T>` Overhead:** Writing directly to a stack-tracked index in a pre-allocated `string[]` avoids the bounds-checking and capacity-doubling overhead of `List<T>.Add()`.
* **Order Preservation:** Iterating sequentially guarantees the original order of first appearance is maintained.

---

## Performance & Memory Notes

* **Handling `null` Elements:** Standard `Dictionary<string, bool>` throws an `ArgumentNullException` if the input array contains a `null` string. If your array might contain `null` values, track a separate `bool hasNull = false` flag before calling `seen.TryAdd()`.
* **Case-Insensitive Deduplication:** Pass `StringComparer.OrdinalIgnoreCase` into the `Dictionary` constructor (`new Dictionary<string, bool>(input.Length, StringComparer.OrdinalIgnoreCase)`). `Ordinal` comparisons are significantly faster than culture-sensitive ones.
* **Alternative (`HashSet<string>`):** Because the `bool` value in `Dictionary<string, bool>` is unused, `HashSet<string>` uses the exact same underlying hash-bucket algorithm in .NET while saving the memory overhead of storing value entries—and its `.Add()` method returns a `bool` just like `TryAdd()`.
