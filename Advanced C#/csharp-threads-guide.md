# Threads in C# (`System.Threading`)

In C#, a **`Thread`** (from the `System.Threading` namespace) is the basic unit of execution within a process, allowing your program to run multiple operations concurrently.

When a C# program starts, the Common Language Runtime (CLR) automatically creates a single **main thread** to execute your `Main` method sequentially. You can spin up additional worker threads to keep your application responsive or handle CPU-intensive tasks simultaneously.

---

## Creating and Starting a Thread

You instantiate the `Thread` class by passing a method (or lambda expression) to its constructor, then call `.Start()` to begin execution.

```csharp
using System;
using System.Threading;

class Program
{
    static void Main()
    {
        // 1. Create a new thread pointing to a method
        Thread workerThread = new Thread(DoWork);
        workerThread.Name = "Worker-1";

        // 2. Start the thread
        workerThread.Start();

        // Main thread continues running concurrently
        Console.WriteLine("Main thread is doing other work...");

        // 3. Wait for the worker thread to finish before exiting
        workerThread.Join();
        Console.WriteLine("All work completed.");
    }

    static void DoWork()
    {
        for (int i = 1; i <= 3; i++)
        {
            Console.WriteLine($"{Thread.CurrentThread.Name} working... ({i})");
            Thread.Sleep(500); // Pauses the thread for 500ms
        }
    }
}
```

**Passing parameters:** Use a lambda expression inside the constructor:

```csharp
Thread paramThread = new Thread(() => PrintData("Hello", 42));
paramThread.Start();
```

---

## Foreground vs. Background Threads

Every thread in C# operates as either a foreground or background thread:

| Feature | Foreground Thread | Background Thread |
| :--- | :--- | :--- |
| **Default Behavior** | Default for threads created via `new Thread()`. | Default for `ThreadPool` and `Task` threads. |
| **App Lifetime** | Keeps the application alive until it finishes executing. | Does not prevent the application from shutting down. |
| **Termination** | Runs to completion even if the `Main` thread ends. | Abruptly terminated once all foreground threads finish. |
| **How to Set** | `thread.IsBackground = false;` | `thread.IsBackground = true;` |

---

## Essential Thread Methods & Synchronization

* **`Thread.Sleep(ms)`:** Blocks the current thread for a specified time.
* **`thread.Join()`:** Blocks the calling thread until the target thread finishes its work.
* **`lock` keyword:** Prevents **race conditions** when multiple threads read and write to the same shared variable:

```csharp
private static readonly object _lock = new object();

lock (_lock) 
{
    // Only one thread can execute this block at a time
}
```

* **Stopping a Thread:** Never use `Thread.Abort()` (it is obsolete and throws a `PlatformNotSupportedException` in modern .NET). Instead, use a **`CancellationToken`** to cooperatively signal a thread to stop.

---

## `Thread` vs. `Task` (Modern .NET Best Practice)

Directly managing `Thread` objects is heavy because each thread consumes about 1 MB of stack memory and involves costly OS context switching. In modern C#, you should almost always prefer **`Task`** (`System.Threading.Tasks`) and **`async`/`await`**:

* **Use `Task` / `async-await`:** For 99% of scenarios. It reuses threads efficiently from the managed `ThreadPool`, handles exceptions cleanly, and returns results easily.
* **Use raw `Thread`:** Only when you need a dedicated, long-running thread with custom priority (`ThreadPriority`), a specific name for debugging, or Single-Threaded Apartment (STA) state (e.g., for certain Windows UI/COM components).
