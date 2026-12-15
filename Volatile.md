# The C# `volatile` Keyword

The `volatile` keyword helps when multiple threads read and write a field.
It guarantees memory visibility and prevents some reordering optimizations,
but it does not make compound operations such as `count++` atomic.

## Volatile Stop Flag

A common example is a worker thread that runs until another thread sets a stop
flag.

### Without `volatile`

```csharp
using System;
using System.Threading;

public class Worker
{
    private bool _shouldStop;

    public void DoWork()
    {
        Console.WriteLine("Worker thread: Started.");

        while (!_shouldStop)
        {
            // Simulate work.
        }

        Console.WriteLine("Worker thread: Stopped.");
    }

    public void RequestStop()
    {
        _shouldStop = true;
        Console.WriteLine("Main thread: Set stop flag.");
    }
}
```

The worker thread may appear to run forever on some systems.

### What Can Go Wrong

1. The worker thread enters `while (!_shouldStop)`.
2. The JIT compiler or CPU may repeatedly read the field from a register or
   cache it.
3. The main thread writes `_shouldStop = true`.
4. The worker thread may continue observing an old cached value of `false`.
5. The loop may continue until the process is stopped or the cached view
   becomes visible.

> **Question 1:** Why might a worker thread fail to observe a stop flag?

## With `volatile`

```csharp
using System;
using System.Threading;

public class Worker
{
    private volatile bool _shouldStop;

    public void DoWork()
    {
        Console.WriteLine("Worker thread: Started.");

        while (!_shouldStop)
        {
            // Simulate work.
        }

        Console.WriteLine("Worker thread: Stopped.");
    }

    public void RequestStop()
    {
        _shouldStop = true;
        Console.WriteLine("Main thread: Set stop flag.");
    }
}

public class Program
{
    public static void Main()
    {
        var worker = new Worker();
        var workerThread = new Thread(worker.DoWork);

        workerThread.Start();
        Thread.Sleep(500);

        worker.RequestStop();
        workerThread.Join();

        Console.WriteLine("Main thread: Worker finished.");
    }
}
```

Adding `volatile` instructs the runtime to avoid caching or reordering the
field access in ways that would hide the latest value from another thread.
The stop request becomes visible across threads.

> **Question 2:** What does `volatile` guarantee in this example?

## Supported Field Types

C# restricts `volatile` fields to:

- Reference types
- `bool`, `byte`, `sbyte`, `char`, `short`, `ushort`, `int`, `uint`, `float`
- `IntPtr` and `UIntPtr`
- An enum type with an appropriate underlying type

It cannot be applied to arbitrary structs or the `long` and `ulong` types on
32-bit platforms.

## What `volatile` Does Not Guarantee

`volatile` does not make compound operations atomic.

For example:

```csharp
private volatile int _counter;

public void Increment()
{
    _counter++;
}
```

`_counter++` consists of a read, an add, and a write. Two threads can read the
same value and overwrite each other's result.

Use `Interlocked` for atomic operations:

```csharp
private int _counter;

public void Increment()
{
    Interlocked.Increment(ref _counter);
}

public int Count => Volatile.Read(ref _counter);
```

Use a lock when multiple operations must execute atomically as a group:

```csharp
private readonly object _sync = new();
private int _counter;

public void IncrementTwice()
{
    lock (_sync)
    {
        _counter++;
        _counter++;
    }
}
```

> **Question 3:** Why is `_counter++` unsafe even when `_counter` is volatile?

## `volatile` vs. `Volatile` Methods

The `volatile` modifier and the `System.Threading.Volatile` class serve
different syntax roles:

| API | Example | Use |
|---|---|---|
| `volatile` field modifier | `private volatile bool _ready;` | Applies to a field declaration |
| `Volatile.Read` | `Volatile.Read(ref _value)` | Volatile read of a field passed by reference |
| `Volatile.Write` | `Volatile.Write(ref _value, true)` | Volatile write to a field passed by reference |

The class methods can be useful for primitive fields that cannot use the
field modifier or when the read/write operation needs to be explicit.

## Thread-Safety Comparison

| Mechanism | Visibility | Atomicity | Compound Operations |
|---|---|---|---|
| `volatile` | Yes for field accesses | For individual supported reads/writes | No |
| `lock` | Yes | Yes for the locked region | Yes |
| `Interlocked` | Yes | Yes for individual operations | Use method-specific operations |
| `Mutex` | Yes across processes | Yes for the guarded region | Yes |

## Key Takeaways

- Use `volatile` only for independent single-variable signaling.
- It does not replace locking for shared state.
- It does not make `++`, `--`, compare-and-set, or multi-step updates atomic.
- Use `Interlocked` for atomic individual operations.
- Use `lock` when several operations must execute as one unit.

> **Question 4:** Which primitive should be used to atomically increment an
> integer shared by multiple threads?
