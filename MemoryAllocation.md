# .NET Memory Allocation and Resource Disposal

This guide explains how values are stored in .NET memory, how garbage
collection works, and how `IDisposable` differs from finalizers.

## 1. Stack and Heap Storage

All data in a computer is stored as binary values, but the .NET runtime,
compiler, and garbage collector organize and manage heap and stack data
differently.

| Memory Area | Typical Contents | Lifetime | Cleanup |
|---|---|---|---|
| Stack | Method parameters, local value-type variables, return addresses | Method call | Automatic when the stack frame is released |
| Heap | Objects, arrays, and strings | Until no references remain and the GC collects them | Automatic garbage collection |

References stored on the stack or heap are pointers or managed references to
heap objects. The value type itself can be stored directly in a stack frame or
be boxed or embedded in an object on the heap.

> **Question 1:** How does stack cleanup differ from heap cleanup in .NET?

## 2. How an `int` Is Stored

When a method executes:

```csharp
int myNumber = 42;
```

the compiler and runtime reserve 4 bytes for the 32-bit value in a suitable
stack frame or containing structure.

The decimal value `42` is represented as 32 bits:

```text
00000000 00000000 00000000 00101010
```

The byte order depends on platform and representation, but the integer is
interpreted consistently by the runtime.

```csharp
Console.WriteLine(myNumber);
```

When that statement executes, the runtime loads the value from memory and
formats it for console output.

> **Question 2:** How many bytes does a standard 32-bit C# `int` require?

## 3. How Strings Are Stored

In C#, `System.String` stores text as a sequence of UTF-16 code units. A
character usually requires 2 bytes, although supplementary characters can
require a surrogate pair of two UTF-16 code units.

For example:

```csharp
string text = "Hello";
```

The ASCII-compatible characters use the following 16-bit code-unit values:

| Character | Hexadecimal UTF-16 Value |
|---|---:|
| `H` | `0x0048` |
| `e` | `0x0065` |
| `l` | `0x006C` |
| `l` | `0x006C` |
| `o` | `0x006F` |

The runtime can expose and manipulate the string at a high level. It does not
require application code to manually convert characters to binary.

Strings are immutable. Operations that appear to modify a string, such as
concatenation or replacement, usually create a new string object.

```csharp
string original = "Hello";
string updated = original + " world";
```

The .NET garbage collector eventually frees unreachable string objects.

> **Question 3:** Why are C# strings described as immutable?

## 4. Managed and Unmanaged Resources

| Resource Type | Examples | Usually Cleaned By |
|---|---|---|
| Managed | `Stream`, `HttpClient`, managed objects | `Dispose()` or garbage collection |
| Unmanaged | Native file handles, sockets, native memory, database handles | Platform-specific release API |

Managed resources do not automatically imply that every class containing them
should have a finalizer. Most managed resources implement `IDisposable`
themselves and should be disposed explicitly or with `using`.

## 5. `IDisposable`

Implement `IDisposable` when an object owns resources that should be released
deterministically.

```csharp
public sealed class ResourceHolder : IDisposable
{
    private bool _disposed;
    private readonly FileStream _stream;

    public ResourceHolder(string path)
    {
        _stream = new FileStream(path, FileMode.Create);
    }

    public void Write(string value)
    {
        ObjectDisposedException.ThrowIf(_disposed, this);

        using var writer = new StreamWriter(_stream, leaveOpen: true);
        writer.Write(value);
    }

    public void Dispose()
    {
        if (_disposed)
        {
            return;
        }

        _stream.Dispose();
        _disposed = true;
    }
}
```

Use the object with `using`:

```csharp
using var holder = new ResourceHolder("example.txt");
holder.Write("Hello, world!");
```

The `Dispose()` call occurs at the end of the scope, even when an exception is
thrown.

> **Question 4:** What does a `using` declaration guarantee for an
> `IDisposable` object?

## 6. The Standard `Dispose(bool)` Pattern

Use the full pattern only when a class owns unmanaged resources or needs to
support inheritance and managed-resource disposal.

```csharp
public class UnmanagedResourceHolder : IDisposable
{
    private IntPtr _handle;
    private bool _disposed;

    public UnmanagedResourceHolder()
    {
        _handle = Marshal.AllocHGlobal(100);
    }

    ~UnmanagedResourceHolder()
    {
        Dispose(disposing: false);
    }

    public void Dispose()
    {
        Dispose(disposing: true);
        GC.SuppressFinalize(this);
    }

    protected virtual void Dispose(bool disposing)
    {
        if (_disposed)
        {
            return;
        }

        if (disposing)
        {
            // Dispose managed resources that this object owns.
        }

        // Free unmanaged resources directly.
        if (_handle != IntPtr.Zero)
        {
            Marshal.FreeHGlobal(_handle);
            _handle = IntPtr.Zero;
        }

        _disposed = true;
    }
}
```

| Parameter | Called From | Resources It May Dispose |
|---|---|---|
| `disposing == true` | Public `Dispose()` | Managed and unmanaged resources |
| `disposing == false` | Finalizer | Unmanaged resources only |

> **Question 5:** Why should a finalizer generally avoid disposing managed
> resources?

## 7. Why Call `GC.SuppressFinalize()`?

`GC.SuppressFinalize(this)` tells the garbage collector that the object's
finalizer does not need to run.

Call it after successful explicit disposal because:

- It prevents the finalizer from performing cleanup a second time.
- It avoids placing the object in the finalization queue.
- It improves garbage collection performance.
- It makes resource cleanup deterministic when `Dispose()` is used.

```csharp
public void Dispose()
{
    Dispose(disposing: true);
    GC.SuppressFinalize(this);
}
```

The disposed flag and the finalizer/`Dispose` pattern prevent double disposal.

> **Question 6:** What is the purpose of `_disposed` or another disposed flag?

## 8. Why Use a Finalizer If `Dispose()` Exists?

A finalizer is a safety net for objects that own unmanaged resources and whose
consumer forgets to call `Dispose()`.

| Cleanup Mechanism | Timing | Recommended Use |
|---|---|---|
| `Dispose()` | Deterministic and immediate | Normal explicit resource cleanup |
| `using` | Deterministic at scope exit | Preferred for `IDisposable` objects |
| Finalizer | Non-deterministic | Last-resort cleanup of unmanaged resources |

Finalizers do not guarantee timely cleanup. If a native resource is scarce,
call `Dispose()` explicitly or use `using`.

> **Question 7:** Why should an application not rely only on a finalizer?

## 9. Why Does the Finalizer Call `Dispose(false)`?

A shared `Dispose(bool)` method centralizes cleanup logic:

- `Dispose()` calls `Dispose(true)` because managed code is available.
- The finalizer calls `Dispose(false)` because managed resources may no longer
  be safe to use.
- `Dispose(bool)` always frees native resources if they are still owned.

This design separates cleanup modes while keeping native-resource cleanup in
one location.

## 10. Complete Disposal Example

```csharp
public sealed class FileHandleWrapper : IDisposable
{
    private IntPtr _handle;
    private FileStream? _managedStream;
    private bool _disposed;

    public FileHandleWrapper(string path)
    {
        _handle = Marshal.AllocHGlobal(100);
        _managedStream = new FileStream(path, FileMode.Create);
    }

    ~FileHandleWrapper()
    {
        Dispose(disposing: false);
    }

    public void Dispose()
    {
        Dispose(disposing: true);
        GC.SuppressFinalize(this);
    }

    private void Dispose(bool disposing)
    {
        if (_disposed)
        {
            return;
        }

        if (disposing)
        {
            _managedStream?.Dispose();
            _managedStream = null;
        }

        if (_handle != IntPtr.Zero)
        {
            Marshal.FreeHGlobal(_handle);
            _handle = IntPtr.Zero;
        }

        _disposed = true;
    }
}
```

> **Question 8:** Why can `Dispose(bool)` free unmanaged resources when
> `disposing` is false?

## 11. Using `IDisposable`

The `using` statement guarantees that `Dispose()` is called when leaving the
block, including when an exception is thrown.

```csharp
using (var resource = new ResourceHolder("example.txt"))
{
    resource.Write("Hello, world!");
}
```

The compiler-equivalent cleanup behavior runs before control leaves the scope.

Modern C# also supports the `using` declaration:

```csharp
using var resource = new ResourceHolder("example.txt");
resource.Write("Hello, world!");
```

## Summary

- The stack stores method frames and local value-related data and is released
  automatically.
- The heap stores objects and is managed by garbage collection.
- `Dispose()` provides deterministic cleanup.
- `GC.SuppressFinalize()` avoids unnecessary finalization after disposal.
- Finalizers are a best-effort fallback for unmanaged resources.
- A disposed flag prevents cleanup from running multiple times.
