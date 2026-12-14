The Singleton design pattern ensures a class has only one instance throughout an application's lifetime and provides a single global point of access to it. It is commonly used for shared resources like configuration managers, logging services, caching, and thread pools.

1. Modern Approach: Dependency Injection (Recommended)

In modern .NET applications (such as ASP.NET Core), avoid writing manual static singletons. Instead, write a normal class with a public constructor, implement an interface, and let the built-in Dependency Injection (DI) container manage its lifetime.
csharp
public interface IAppCache
{
    void Set(string key, object value);
    object? Get(string key);
}

public class AppCache : IAppCache
{
    private readonly ConcurrentDictionary<string, object> _store = new();
    public void Set(string key, object value) => _store[key] = value;
    public object? Get(string key) => _store.TryGetValue(key, out var val) ? val : null;
}

// In Program.cs:
builder.Services.AddSingleton<IAppCache, AppCache>();
Use code with caution.
• Benefits. Keeps classes decoupled, makes unit testing straightforward, and automatically handles IDisposable cleanup on shutdown.

2. Classic Approach: Lazy<T> (Best for Manual Singletons)

When you cannot use a DI container (such as in a simple library or legacy app), use .NET's Lazy<T> type. It guarantees thread-safe and lazy initialization without needing manual lock statements.
csharp
public sealed class Singleton
{
    // 1. Lazy<T> handles thread-safety and deferred creation automatically
    private static readonly Lazy<Singleton> _lazy = 
        new Lazy<Singleton>(() => new Singleton());

    // 2. Public global access point
    public static Singleton Instance => _lazy.Value;

    // 3. Private constructor prevents external instantiation
    private Singleton() { }
}
Use code with caution.
• Sealed class. Marking the class sealed prevents derived classes from creating additional instances.
• Thread-safe by default. LazyThreadSafetyMode.ExecutionAndPublication is the default mode, ensuring only one thread executes the constructor.

Comparison of Common Implementations


Implementation	Thread-Safe?	Lazy Loaded?	Best Use Case
DI Container (AddSingleton)	Yes	Yes	Modern .NET / ASP.NET Core apps
Lazy<T>	Yes	Yes	Standalone libraries or non-DI apps
Static Initialization (static readonly)	Yes	No (Eager)	Lightweight objects needed immediately at startup
Double-Checked Locking	Yes (with volatile)	Yes	Legacy codebases requiring custom lock control
Simple if (_instance == null)	No	Yes	Never use in production; breaks under concurrency


Key Pitfalls to Avoid

• Shared mutable state. A singleton's lifecycle is thread-safe, not its internal properties. Protect shared data inside the singleton using ConcurrentDictionary, Interlocked, or lock.
• Captive dependencies. Never inject a Scoped service (like Entity Framework's DbContext) into a Singleton. The scoped service will stay alive forever and cause concurrency or memory issues.
• Hidden dependencies. Calling Singleton.Instance directly inside business logic hides dependencies and makes unit mocking difficult.
