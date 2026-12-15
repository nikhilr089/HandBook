# Less Common .NET Synchronization Primitives

`EventWaitHandle` and its implementations, `ManualResetEvent` and
`AutoResetEvent`, are fundamental synchronization primitives. However, modern
C# applications often use more specialized primitives for particular
coordination problems or simpler options such as `lock` for basic mutually
exclusive access.

This guide summarizes common alternatives and the scenarios for which they
are designed.

## ManualResetEventSlim and AutoResetEventSlim

`ManualResetEventSlim` and `AutoResetEventSlim` are lightweight counterparts to
`ManualResetEvent` and `AutoResetEvent`.

- They are optimized for synchronization within a single process.
- They spin in user mode briefly instead of immediately entering a kernel wait.
- They fall back to kernel-level synchronization for longer waits.
- They do not support inter-process synchronization.

Use slim events when threads within the same application need event-based
signaling and expected waits are short.

> **Question 1:** Why might `ManualResetEventSlim` perform better than
> `ManualResetEvent` for short waits?

```csharp
using var ready = new ManualResetEventSlim();

Task worker = Task.Run(() =>
{
    ready.Wait();
    Console.WriteLine("Worker started");
});

ready.Set();
await worker;
ready.Reset();
```

## Semaphore and SemaphoreSlim

Unlike `lock`, which permits one thread to enter a critical section,
`Semaphore` permits a configured number of threads to enter concurrently.

| Primitive | Scope | Async Support | Primary Use |
|---|---|---|---|
| `Semaphore` | Intra-process or named inter-process | Usually blocking waits | Limited resources shared by processes or applications |
| `SemaphoreSlim` | Intra-process | `WaitAsync()` | Throttling concurrent asynchronous operations |

Semaphores are useful for connection pools, bounded processing slots, and API
concurrency limits.

```csharp
await semaphoreSlim.WaitAsync();
try
{
    // Perform the limited operation.
}
finally
{
    semaphoreSlim.Release();
}
```

> **Question 2:** What is the key difference between `lock` and a semaphore?

```csharp
using var semaphore = new SemaphoreSlim(2);

async Task DownloadAsync(string url)
{
    await semaphore.WaitAsync();
    try
    {
        await httpClient.GetStringAsync(url);
    }
    finally
    {
        semaphore.Release();
    }
}
```

## CountdownEvent

`CountdownEvent` lets one or more threads wait until a counter has been
decremented to zero.

Each completed operation calls `Signal()`. A waiting thread calls `Wait()` until
the count reaches zero.

`Task.WhenAll` often provides a simpler alternative for asynchronous operations
when every operation is represented by a `Task`.

> **Question 3:** What modern async primitive commonly replaces
> `CountdownEvent` for waiting on multiple `Task` instances?

```csharp
using var countdown = new CountdownEvent(3);

for (int i = 0; i < 3; i++)
{
    Task.Run(() =>
    {
        try
        {
            ProcessItem(i);
        }
        finally
        {
            countdown.Signal();
        }
    });
}

countdown.Wait();
Console.WriteLine("All items processed");
```

## Barrier

A `Barrier` synchronizes multiple threads at multiple phases of an algorithm.
All participants must reach the barrier before any of them proceeds to the next
phase.

Barriers are useful for phased parallel algorithms, such as simulations or
image-processing pipelines. They are not general-purpose locking mechanisms.

> **Question 4:** What is the role of a barrier in phased parallel execution?

```csharp
using var barrier = new Barrier(3);

Task.Run(() =>
{
    PreparePhase();
    barrier.SignalAndWait();
    RunPhase();
});

Task.Run(() =>
{
    PreparePhase();
    barrier.SignalAndWait();
    RunPhase();
});

PreparePhase();
barrier.SignalAndWait();
RunPhase();
```

## ReaderWriterLockSlim

`ReaderWriterLockSlim` allows multiple readers to access a resource concurrently
while granting a single writer exclusive access.

Use it when reads are frequent and writes are rare. `lock` may be simpler when
reads and writes are both uncommon or not significant enough to justify the
additional complexity.

| Access | Rule |
|---|---|
| Read | Multiple readers may enter concurrently |
| Write | Only one writer may enter; readers are excluded |

```csharp
var cache = new Dictionary<string, string>();
var cacheLock = new ReaderWriterLockSlim();

string? Read(string key)
{
    cacheLock.EnterReadLock();
    try
    {
        return cache.TryGetValue(key, out string? value) ? value : null;
    }
    finally
    {
        cacheLock.ExitReadLock();
    }
}

void Write(string key, string value)
{
    cacheLock.EnterWriteLock();
    try
    {
        cache[key] = value;
    }
    finally
    {
        cacheLock.ExitWriteLock();
    }
}
```

## SpinLock

`SpinLock` is a low-level mutual-exclusion primitive that repeatedly waits,
or spins, instead of immediately blocking the thread.

Spinning may avoid context-switch costs for extremely brief critical sections,
but it can consume CPU when contention lasts too long.

Use `SpinLock` only for rare, highly performance-sensitive scenarios where
blocking would be more expensive.

> **Question 5:** When can spinning become a disadvantage?

## SpinWait

`SpinWait` provides support for efficient busy-wait loops. It combines short
spinning with eventual blocking or yielding behavior.

It is primarily useful for low-level synchronization implementations and
performance-critical code.

## Mutex

A `Mutex` provides mutually exclusive access like `lock` or `Monitor`.

However, `lock` is generally lighter and faster for synchronization within
one process. A mutex is especially useful for inter-process synchronization
through a named mutex.

Use a named mutex when separate applications or separate instances of an
application must coordinate access to a shared resource.

> **Question 6:** Why is `Mutex` often preferred over `lock` for
> inter-process synchronization?

```csharp
using var mutex = new Mutex(initiallyOwned: false, "MyApp.FileProcessor");

if (!mutex.WaitOne(TimeSpan.FromSeconds(5)))
{
    throw new TimeoutException("Another process is already running.");
}

try
{
    ProcessSharedResource();
}
finally
{
    mutex.ReleaseMutex();
}
```

## BlockingCollection

`BlockingCollection<T>` provides a thread-safe collection that supports
bounded capacity and blocking producer/consumer operations.

It can simplify coordination between one or more producers and consumers,
including signaling when no more items will be added.

```csharp
var work = new BlockingCollection<int>(boundedCapacity: 10);

Task producer = Task.Run(() =>
{
    foreach (int item in Enumerable.Range(1, 10))
    {
        work.Add(item);
    }

    work.CompleteAdding();
});

Task consumer = Task.Run(() =>
{
    foreach (int item in work.GetConsumingEnumerable())
    {
        Console.WriteLine(item);
    }
});

await Task.WhenAll(producer, consumer);
```

## ConcurrentBag

`ConcurrentBag<T>` is a thread-safe, unordered collection optimized for
scenarios where each thread primarily adds and removes its own items.

It is useful for per-thread work pools, but it may not preserve a particular
order.

## AsyncLocal

`AsyncLocal<T>` makes data flow with an asynchronous execution context.

Use it to maintain context across `async` calls, such as correlation IDs or
request-scoped values. It should not be used as a general synchronization
mechanism.

```csharp
var requestId = new AsyncLocal<string?>();

await Task.Run(async () =>
{
    requestId.Value = "REQ-123";
    await Task.Delay(10);
    Console.WriteLine(requestId.Value);
});
```

## Volatile

The `volatile` modifier and `Volatile` class methods control memory visibility
and ordering for certain field operations.

They do not replace locks or provide atomic compound operations. They are
rarely needed in ordinary application code.

## Channel<T>

`Channel<T>` provides a producer/consumer communication pipeline. It supports
bounded or unbounded queues and can be consumed asynchronously.

Channels are useful in modern C# designs that prefer passing messages rather
than sharing mutable state.

```csharp
var channel = Channel.CreateBounded<int>(10);
ChannelWriter<int> writer = channel.Writer;
ChannelReader<int> reader = channel.Reader;

await writer.WriteAsync(42);
int value = await reader.ReadAsync();
```

## NamedPipe

Named pipes are a communication mechanism for transferring data between
processes. They can also support communication between processes on different
machines, depending on platform configuration.

Named pipes are useful for IPC, such as communication between a desktop
application and a service.

## EventWaitHandle

`EventWaitHandle` is a kernel-based signaling primitive and the base for
`ManualResetEvent` and `AutoResetEvent`.

- `ManualResetEvent` remains signaled until it is reset.
- `AutoResetEvent` releases a waiting thread and automatically resets.
- Event wait handles can be named for inter-process signaling.

> **Question 7:** Which event type automatically resets after releasing one
> waiting thread?

```csharp
using var signal = new AutoResetEvent(initialState: false);

Task worker = Task.Run(() =>
{
    signal.WaitOne();
    Console.WriteLine("One worker released");
});

signal.Set();
await worker;
```

## Summary

| Primitive | Best-Fit Scenario |
|---|---|
| `lock` / `Monitor` | Simple intra-process mutual exclusion |
| `ManualResetEventSlim` / `AutoResetEventSlim` | Lightweight intra-process event signaling |
| `SemaphoreSlim` | Async throttling of a bounded number of operations |
| `CountdownEvent` | Waiting until a fixed count of operations completes |
| `Barrier` | Synchronizing multiple threads across algorithm phases |
| `ReaderWriterLockSlim` | Concurrent reads with exclusive writes |
| `SpinLock` / `SpinWait` | Extremely short, low-level synchronization waits |
| `Mutex` | Named inter-process mutual exclusion |
| `BlockingCollection<T>` | Thread-safe producer/consumer processing |
| `ConcurrentBag<T>` | Thread-safe unordered item storage |
| `AsyncLocal<T>` | Data flow through asynchronous execution contexts |
| `Volatile` | Low-level memory visibility and ordering |
| `Channel<T>` | Async producer/consumer message passing |
| Named pipes | Data transfer between processes |
| `EventWaitHandle` | Named or local kernel-level event signaling |
