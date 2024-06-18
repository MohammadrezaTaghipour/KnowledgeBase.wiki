# Part 1: Introduction to threading in .Net

This part contains the following chapters:

- Chapter 1, Managed Threading Concepts
- Chapter 2, Evolution of Multithreaded Programming in .NET
- Chapter 3, Best Practices for Managed Threading

## Chapter 1: Managed Threading Concepts

In this chapter, we will cover the following topics:
• .NET threading basics
• Creating and destroying threads
• Handling threading exceptions
• Synchronizing data across threads
• Scheduling and canceling work

### .NET threading basics

A **process** encapsulates all the execution of an application. In .NET, you can think of a process as your .exe or
hosted service.

**TIP -** Application domains (app domains):
Visit [Programming with Application Domains and Assemblies](https://github.com/MohammadrezaTaghipour/KnowledgeBase/wiki/dotnet-applicationDomains#programming-with-application-domains-and-assemblies)

A *thread** represents a single unit of execution within a process. By default, a .NET application will execute all its
logic on a **single thread** (that is, the primary or main thread).

### When should we use multithreading in .NET?

There are multiple factors both internal and external to the application deciding whether to introduce threading to an
application. Such factors include:

- The hardware in terms of resources allocated during deployment
- Mission-Critical applications need more resource to remain **responsive**
- Desktop and Mobile application need to keep the user interface (UI) **responsive**
- Executing **long-running tasks in parallel** on multiple threads can reduce the overall execution time of the task

### Background vs Foreground threads

Foreground threads are threads that will prevent the managed process from terminating if they are running. If an
application is terminated, any running background threads will be stopped so that the process can shut down.

By default, newly created threads are **foreground** threads. To create a new background thread, set the
Thread.IsBackground property to true before starting the thread.

**TIP -** Setting the IsBackground property to true is what makes our new thread a background thread. This tells our
application that the code executing inside the thread is **not critical** to the application, and the process can
terminate without needing to wait for the thread to complete its work. If you set the the IsBackground property to
false, the application will no longer terminate app.

```cs
Console.WriteLine("Hello, World!");
var bgThread = new Thread(() =>
{
	while (true)
	{
		bool isNetworkUp = System.Net.NetworkInformation
		.NetworkInterface.GetIsNetworkAvailable();
		Console.WriteLine($"Is network available? Answer: {isNetworkUp}");
		Thread.Sleep(100);
	}
});
bgThread.IsBackground = true;
bgThread.Start();
for (int i = 0; i < 10; i++)
{
	Console.WriteLine("Main thread working...");
	Task.Delay(500);
}
Console.WriteLine("Done");
Console.ReadKey();
```

### What is managed threading?

In .NET, managed threading is implemented by the System.Threading.Thread **class** that we used in the previous example.
The managed execution environment for the current process **monitors** all the threads that have been run as part of the
process. In fact, In .NET all threads are managed by the execution environment.

**TIP -** **Unmanaged threading** is how threads are managed when programming in C++ with native Win32 threading
elements. It is possible for unmanaged threads to enter a managed process through COM interop or through platform invoke
(PInvoke) calls from .NET code. If this thread is entering the managed environment for the first time, .NET will create
a new Thread object to be managed by the execution environment.

A managed thread can be uniquely identified using the **ManagedThreadId** property of the Thread object. This property
is an integer that is guaranteed to be unique across all threads and will not change over time regardless of the app
domain from which you obtain this value.

The ThreadState property is a read-only property that provides the current execution state of the Thread object. Here is
a full list of the ThreadState enum values:

- Aborted: The thread has been aborted
- AbortRequested: An abort has been requested but has not yet been completed
- Background: The thread is running in the background (IsBackground has been set
  to true)
- Running: The thread is currently running
- Stopped: The thread has been stopped
- StopRequested: A stop has been requested but has not yet been completed
- Suspended: The thread has been suspended
- SuspendRequested: Thread suspension has been requested but has not yet been completed
- Unstarted: The thread has been created but not yet started
- WaitSleepJoin: The thread is currently blocked

**TIP -** The Thread.IsAlive property is a less specific property that can tell you whether a thread is currently
running. It is a boolean property that will return true if the thread has started and has not been stopped or aborted in
some way.

**TIP -** Threads also have a Name property that defaults to null if they have never been set. Once a Name property is
set on a thread, it cannot be changed. If you attempt to set the Name property of a thread that is not null, it will
throw InvalidOperationException.

### Creating and destroying threads

#### Creating managed threads

- Thread(ParameterizedThreadStart)
- Thread(ThreadStart)
- Thread(ParameterizedThreadStart, Int32)
- Thread(ThreadStart, Int32)

Our first example used the Thread(ThreadStart) constructor. Let’s look at a version of that code that uses
ParameterizedThreadStart to pass a value by limiting the number of iterations of the while loop:

```cs
Console.WriteLine("Hello, World!");
var bgThread = new Thread((object? data) =>
{
	if (data is null) return;
	int counter = 0;
	var result = int.TryParse(data.ToString(),
	
	out int maxCount);
	if (!result) return;
	while (counter < maxCount)
	{
		bool isNetworkUp = System.Net.NetworkInformation
		.NetworkInterface.GetIsNetworkAvailable();
		Console.WriteLine($"Is network available? Answer: {isNetworkUp}");
		Thread.Sleep(100);
		counter++;
	}
});

bgThread.IsBackground = true;
bgThread.Start(12);
for (int i = 0; i < 10; i++)
{
	Console.WriteLine("Main thread working...");
	Task.Delay(500);
}
Console.WriteLine("Done");
Console.ReadKey();
```

#### Pausing thread execution

Sometimes, it is necessary to pause the execution of a thread. A common real-life example of this is a retry mechanism
on a background thread. If you have a method that sends log data to a network resource, but the network is unavailable,
you can call Thread.Sleep to wait for a specific interval before trying again. Thread.Sleep is a static method that will
block the current thread for the number of milliseconds specified. It is not possible to call Thread.Sleep on a thread
other than the current one.

Additionally, it is possible to pass Timeout.Infinite to Thread.Sleep. This will cause the thread to pause until it is
interrupted or aborted by another thread or the managed environment. Interrupting a blocked or paused thread is
accomplished by calling Thread.Interrupt. When a thread is interrupted, it will receive a ThreadInterruptedException
exception.

The exception handler should allow the thread to continue working or clean up any remaining work. If the exception is
unhandled, the runtime will catch the exception and stop the thread.

**TIP -** Calling Thread.Interrupt on a running thread will have *no effect* until that thread has been *blocked*. In
fact, if the thread is not currenctly in a **wait, sleep or join** state, it will be interupted when it next begins to
block.

**TIP -** **ThreadInteruptedException** is thrown in the interupted thread, but not until the thread blocks. If the
thread never blocks, the exception is never thrown, and thus the thread might complete without ever being intrupted.

```cs
using System;
using System.Security.Permissions;
using System.Threading;

class ThreadInterrupt
{
    static void Main()
    {
        StayAwake stayAwake = new StayAwake();
        Thread newThread = 
            new Thread(new ThreadStart(stayAwake.ThreadMethod));
        newThread.Start();

        // The following line causes an exception to be thrown 
        // in ThreadMethod if newThread is currently blocked
        // or becomes blocked in the future.
        newThread.Interrupt();
        Console.WriteLine("Main thread calls Interrupt on newThread.");

        // Tell newThread to go to sleep.
        stayAwake.SleepSwitch = true;

        // Wait for newThread to end.
        newThread.Join();
    }
}

class StayAwake
{
    bool sleepSwitch = false;

    public bool SleepSwitch
    {
        set{ sleepSwitch = value; }
    }

    public StayAwake(){}

    public void ThreadMethod()
    {
        Console.WriteLine("newThread is executing ThreadMethod.");
        while(!sleepSwitch)
        {
            // Use SpinWait instead of Sleep to demonstrate the 
            // effect of calling Interrupt on a running thread.
            Thread.SpinWait(10000000);
        }
        try
        {
            Console.WriteLine("newThread going to sleep.");

            // When newThread goes to sleep, it is immediately 
            // woken up by a ThreadInterruptedException.
            Thread.Sleep(Timeout.Infinite);
        }
        catch(ThreadInterruptedException e)
        {
            Console.WriteLine("newThread cannot go to sleep - " +
                "interrupted by main thread.");
        }
    }
}

```

#### Thread.Sleep() vs Thread.SpinWait()

- SpinLock: SpinLock is a synchronization primitive in .NET that allows multiple threads to access a shared resource
  concurrently while ensuring that only one thread can modify the resource at a time. It uses a spinning loop to wait
  for the lock to become available, which can be more efficient than other locking mechanisms in cases where the lock is
  held for a short period of time.

- SpinWait: SpinWait is a utility class in .NET that provides methods for spinning in a loop while waiting for a
  condition to become true. It is often used in combination with SpinLock to implement efficient spinning loops.
  SpinWait contains methods such as SpinOnce() and Pause() that can be used to wait for a certain condition to be met
  before continuing execution.

In summary, SpinLock is a synchronization primitive for managing access to shared resources, while SpinWait is a utility
class for implementing spinning loops. Both can be used together to create efficient synchronization mechanisms in
multi-threaded applications.

#### Destroying managed threads

Generally, destroying a managed thread is considered an unsafe practice. That is why .NET 6 no longer supports the
Thread.Abort method.

If some code needs to be forcibly stopped, it is recommended that you run it in a **separate process** from your
other code and use Process.Kill to terminate the other process.

Any other thread termination should be handled cooperatively using cancelation.

### Handling threading exceptions

It is important to implement comprehensive exception handling in multithreaded applications. If code in managed threads
begins to fail silently without any logging or causing the process to terminate, the application can fall into an
invalid state. This can also result in degrading performance and unresponsiveness. While this kind of degradation might
be noticed quickly for many applications, some services, and other non-GUI-based applications, could continue for some
time without any issues being noticed. Adding logging to the exception handlers along with a process to alert users when
logs are reporting failures will help to prevent problems with undetected failing threads.

### Synchronizing data across threads

Shared data across threads can be one of the primary pain points of multithreaded development if not handled properly.
Classes in .NET that have protections in place for threading are said to be **thread-safe**.

Data in multithreaded applications can be synchronized in several different ways:

- **Synchronized code regions**: Only synchronize the block of code that is necessary using the Monitor class or with
  some help from the .NET compiler
- **Manual synchronization**: There are several **synchronization primitives** in .NET that can be used to manually
  synchronize data
- **Synchronized context**: This is only available in .NET Framework and Xamarin applications
- **System.Collections.Concurrent classes**: There are specialized .NET collections to handle concurrency

### Synchronizing code regions

#### Monitor class

You can surround a block of code that can be accessed by multiple threads with calls to Monitor.Enter and Monitor.Exit:

```cs
Monitor.Enter(order);
order.AddDetails(orderDetail);
Monitor.Exit(order);
```

**TIP -** Use the Monitor class to lock objects other than strings (that is, reference types other than String), not
value types or this, System.Type.

##### MethodImplAttribute

If a critical section spans an entire method, the locking facility can be achieved by placing the
**System.Runtime.CompilerServices.MethodImplAttribute** on the method, and specifying the Synchronized value in the
constructor of System.Runtime.CompilerServices.MethodImplAttribute. When you use this attribute, the Enter and Exit
method calls are not needed. The following code fragment illustrates this pattern:

```csharp
[MethodImplAttribute(MethodImplOptions.Synchronized)]
void MethodToLock()
{
    // Method implementation.
}
```

##### Monitors and wait handles

It is important to note the distinction between the use of the Monitor class and WaitHandle objects.

- The Monitor class is purely managed, fully portable, and might be more efficient in terms of operating-system resource
  requirements.
- WaitHandle objects represent operating-system waitable objects, are useful for synchronizing between managed and
  unmanaged code, and expose some advanced operating-system features like the ability to wait on many objects at once.

#### lock statement

It can be used to lock access to a block of code to only a single thread. The lock statement is a language construct
implemented using the .NET Monitor.Enter and Monitor.Exit operations.

```cs
lock (x)
{
    // Your code...
}
```

When x is a reference type, the code above is equal to:

```cs
object __lockObj = x;
bool __lockWasTaken = false;
try
{
    System.Threading.Monitor.Enter(__lockObj, ref __lockWasTaken);
    // Your code...
}
finally
{
    if (__lockWasTaken) System.Threading.Monitor.Exit(__lockObj);
}
```

**TIP -** There is some built-in compiler support for the lock and Monitor blocks. If an exception is thrown inside one
of these blocks, the lock is automatically released. The C# compiler generates a try/finally block around the
synchronized code and makes a call to Monitor.Exit in the finally block.

#### InterLocked class

It provides several methods for performing atomic operations on objects shared across multiple threads.

```cs
var src = Enumerable.Range(1, 10_000);
long sum = 0;
Parallel.ForEach(src, n =>
{
    // Other code if needed...

    Interlocked.Add(ref sum, n)
});

// The result IS 50,005,000
```

The following list of methods is part of the Interlocked class:

- Add: This adds two integers, replacing the first one with the sum of the two
- And: This is a bitwise and operation for two integers
- CompareExchange: This compares two objects for equality and replaces the first if they are equal
- Decrement: This decrements an integer
- Exchange: This sets a variable to a new value
- Increment: This increments an integer
- Or: This is a bitwise or operation for two integers

##### Interlocked.Increment scenario

```cs
long sum = 0;
Parallel.ForEach(src, n =>
{
    if (predicate(n))
    {
        Interlocked.Increment(ref sum);
    }
});
return sum;
```

##### Interlocked.Exchange scenario

We can use an integer as a flag. If that integer is 1 then we can call the method, but if it is 0 then a different
thread is already calling it.

```cs
Parallel.For(0, load, (i, loop) =>
{
    // Other code if needed...

    // Try to set _isSafe to 0 and check the original value.
    // If the original value is 1 then we can safely call the method.
    if (Interlocked.Exchange(ref _isSafe, 0) == 1)
    {
        DummyDoWork();

        // Remember to set _isSafe back to 1 so that other threads can call the method.
        Interlocked.Exchange(ref _isSafe, 1);
    }
});
```

##### Why is Interlocked so fast?

Not all synchronization constructs are created equal. There are three types of synchronization constructs in .NET.

- **User-mode constructs**: use special **CPU instructions** to coordinate threads. If a thread cannot acquire some
  resource, it will keep spinning in user-mode and waits until that resource becomes available. Because the coordination
  happen in **hardware**, user-mode constructs are very fast. Example: volatile, Interlocked.

- **Kernel-model constructs**: require coordination from the **operating system**. These constructs cause the calling
  thread to transit between managed code, native user-mode code, and native kernel-mode code. All those contexts
  switching can greatly affect performance. Example: Semaphore, Mutex.

- **Hybrid constructs**: is as fast as user-mode constructs when there is no **contention**, and only change to
  kernel-mode when multiple threads are trying to access the same resource at the same time. Example: Monitor,
  SemaphoreSlim, ReaderWriterLockSlim.

Multiple .NET synchronization primitives derive from the System.Threading.WaitHandle class, which encapsulates a native
operating system synchronization handle and uses a **signaling mechanism** for thread interaction. Those classes
include:

| Rely on operating system synchronization handles |
|--------------------------------------------------|
| System.Threading.Mutex                           |
| System.Threading.Semaphore                       |
| System.Threading.EventWaitHandle                 |
| System.Threading.AutoResetEvent                  |
| System.Threading.ManualResetEvent                |

Lightweight synchronization types don't rely on underlying operating system handles and typically provide better
performance. However, they cannot be used for the inter-process synchronization. Use those types for thread
synchronization within one application.

| Don't Rely on operating system synchronization handles |
|--------------------------------------------------------|
| System.Threading.Interlocked                           |
| System.Threading.Monitor                               |
| System.Threading.SemaphoreSlim                         |
| System.Threading.ManualResetEventSlim                  |
| System.Threading.ReaderWriterLockSlim                  |
| System.Threading.SpinLock                              |
| System.Threading.SpinWait                              |

### Manual synchronization

The use of manual synchronization is common when synchronizing **data** across multiple threads. Some types of data
cannot be protected in other ways, such as these:

- Global **fields**: These are variables that can be accessed globally across the application.
- Static **fields**: These are static variables in a class.
- Instance **fields**: These are instance variables in a class.

**These fields do not have method bodies**, so there is no way to put a synchronized code region aroun them. With manual
synchronization, you can protect all the areas where these objects are used. These regions can be protected with lock
statements in C#, but some other synchronization primitives provide access to shared data and can coordinate the
interactions between threads on a more **granular level**.

#### Mutex class

The Mutex class is similar to the Monitor class in that it blocks access to a region of code, but it can also provide
the ability to **grant access to other processes**.

```cs
private static Mutex orderMutex = new Mutex();
...
orderMutex.WaitOne();
order.AddDetails(orderDetail);
orderMutex.ReleaseMutex();
...
```

If you want to enforce a timeout period on the Mutex class, you can call the WaitOne overload with a timeout value:

```cs
orderMutex.WaitOne(500);
```

It is important to note that Mutex is a disposable type. You should always call Dispose() on the
object when you are finished using it.

**TIP -** Mutex is a synchronization primitive that grants exclusive access to the shared resource to only one thread.
If a thread acquires a mutex, the second thread that wants to acquire that mutex is **suspended until** the first thread
releases the mutex.

**Mutex and thread identity:**

The **Mutex** class enforces thread identity, so a mutex can be released only by the thread that acquired it. By
contrast, the **Semaphore** class does not enforce thread identity. A mutex can also be passed across application domain
boundaries.

**Local and system mutexes:**

Mutexes are of two types: local mutexes and named system mutexes. If you create a Mutex object using a constructor that
accepts a name, it is associated with an operating-system object of that name. Named system mutexes are visible
throughout the operating system and can be used to synchronize the activities of processes. You can create multiple
Mutex objects that represent the same named system mutex, and you can use the OpenExisting method to open an existing
named system mutex.

A local mutex exists only within your process. It can be used by any thread in your process that has a reference to the
local Mutex object. Each Mutex object is a separate local mutex.

**TIP -** The thread that owns a mutex can request the same mutex in repeated calls to WaitOne without blocking its
execution. However, the thread must call the ReleaseMutex method the same number of times to release ownership of the
mutex. For instance, let's say you have a worker thread that needs to wait for two separate events to occur before
continuing. You could use a WaitHandle like ManualResetEvent to block the thread until both events have occurred.

**TIP -** The Mutex class uses more system resources than the Monitor class, but it can be **marshalled** across
application domain boundaries.

#### ReaderWriterLockSlim class

It is referred to as "multiple readers, single writer."

Use it when You don’t want to lock access to the object in the blocks of code that are reading data, but you do want to
prevent reading while the object is being updated or simultaneously written.

```cs
public class ContactListManager
{

	private readonly List<Contact> contacts;
	private readonly ReaderWriterLockSlim contactLock =
	new ReaderWriterLockSlim();

	public ContactListManager(List<Contact> initialContacts)
	{
		contacts = initialContacts;
	}

	public void AddContact(Contact newContact)
	{
		try
		{
			contactLock.EnterWriteLock();
			contacts.Add(newContact);
		}
		finally
		{
			contactLock.ExitWriteLock();
		}
	}
	
	public Contact GetContactByPhoneNumber(stringphoneNumber)
	{
		try
		{	
			contactLock.EnterReadLock();
			return contacts.FirstOrDefault(x => x.PhoneNumber == phoneNumber);
		}
		finally
		{
			contactLock.ExitReadLock();
		}
	}
}
```

**TIP -** A thread can hold a reader lock or a writer lock, but not both at the same time. Instead of releasing a reader
lock in order to acquire the writer lock, you can use UpgradeToWriterLock and DowngradeFromWriterLock.

**How it works internally?**

Readers and writers are queued separately. When a thread releases the writer lock, all threads waiting in the reader
queue at that instant are granted reader locks; when all of those reader locks have been released, the next thread
waiting in the writer queue, if any, is granted the writer lock, and so on. In other words, ReaderWriterLock alternates
between a collection of readers, and one writer.

While a thread in the writer queue is waiting for active reader locks to be released, threads requesting new reader
locks accumulate in the reader queue. Their requests are not granted, even though they could share concurrent access
with existing reader-lock holders; this helps protect writers against indefinite blockage by readers.

Blocking new readers when writers are queued is a lock fairness policy that favors writers. The current fairness policy
balances fairness to readers and writers, to promote throughput in the most common scenarios.

**TIP -** ReaderWriterLockSlim has managed thread affinity; that is, each Thread object must make its own method calls
to enter and exit lock modes. No thread can change the mode of another thread.

#### Semaphore class

Limits the number of threads that can access a **resource** or **pool of resources** concurrently.

How it works internally:

It is a thin wrapper around the Win32 semaphore object. Win32 semaphores are **counting semaphores**, which can be used
to control access to a pool of resources. So, It is a **Kernel-model construct** that requires coordination from the
operating system.

The count on a semaphore is decremented each time a thread enters the semaphore, and incremented when a thread releases
the semaphore. When the count is zero, subsequent requests **block** until other threads release the semaphore. When all
threads have released the semaphore, the count is at the maximum value specified when the semaphore was created.

There is no guaranteed order, such as FIFO or LIFO, in which blocked threads enter the semaphore.

**Semaphores and Thread Identity:**

The semaphore type do not enforce thread identity on calls to the WaitOne, Wait, Release, and SemaphoreSlim.Release
methods. For example, a common usage scenario for semaphores involves a producer thread and a consumer thread, with one
thread always incrementing the semaphore count and the other always decrementing it.

**Named Semaphores:**

Semaphores are of two types: **local semaphores** and named **system semaphores**. If you create a Semaphore object
using a constructor that accepts a name, it is associated with an operating-system semaphore of that name. Named system
semaphores are visible throughout the **operating system (At the moment only The Windows operating system allows
semaphores to have names.)**, and can be used to synchronize the activities of processes.

A **local semaphore** exists only within your process. It can be used by any thread in your process that has a reference
to the local Semaphore object. Each Semaphore object is a separate local semaphore.

```cs
using System;
using System.Threading;

public class Example
{
    // A semaphore that simulates a limited resource pool.
    //
    private static Semaphore _pool;

    // A padding interval to make the output more orderly.
    private static int _padding;

    public static void Main()
    {
        // Create a semaphore that can satisfy up to three
        // concurrent requests. Use an initial count of zero,
        // so that the entire semaphore count is initially
        // owned by the main program thread.
        //
        _pool = new Semaphore(initialCount: 0, maximumCount: 3);

        // Create and start five numbered threads. 
        //
        for(int i = 1; i <= 5; i++)
        {
            Thread t = new Thread(new ParameterizedThreadStart(Worker));

            // Start the thread, passing the number.
            //
            t.Start(i);
        }

        // Wait for half a second, to allow all the
        // threads to start and to block on the semaphore.
        //
        Thread.Sleep(500);

        // The main thread starts out holding the entire
        // semaphore count. Calling Release(3) brings the 
        // semaphore count back to its maximum value, and
        // allows the waiting threads to enter the semaphore,
        // up to three at a time.
        //
        Console.WriteLine("Main thread calls Release(3).");
        _pool.Release(releaseCount: 3);

        Console.WriteLine("Main thread exits.");
    }

    private static void Worker(object num)
    {
        // Each worker thread begins by requesting the
        // semaphore.
        Console.WriteLine("Thread {0} begins " +
            "and waits for the semaphore.", num);
        _pool.WaitOne();

        // A padding interval to make the output more orderly.
        int padding = Interlocked.Add(ref _padding, 100);

        Console.WriteLine("Thread {0} enters the semaphore.", num);
        
        // The thread's "work" consists of sleeping for 
        // about a second. Each thread "works" a little 
        // longer, just to make the output more orderly.
        //
        Thread.Sleep(1000 + padding);

        Console.WriteLine("Thread {0} releases the semaphore.", num);
        Console.WriteLine("Thread {0} previous semaphore count: {1}",
            num, _pool.Release());
    }
}
```

#### SemaphoreSlim class

Represents a lightweight alternative to Semaphore that limits the number of threads that can access a **resource** or *
*pool of resources** concurrently.

**How it works internally:**

The SemaphoreSlim is a lightweight alternative to the Semaphore class that **doesn't use Windows kernel** semaphores.
SemaphoreSlim relies as much as possible on synchronization primitives provided by the common language runtime (CLR).
However, it also provides lazily initialized, kernel-based wait handles as necessary to support waiting on multiple
semaphores. So, It is a Hybrid construct that is as fast as user-mode constructs when there is no contention, and only
change to kernel-mode when multiple threads are trying to access the same resource at the same time.

Unlike the Semaphore class, the SemaphoreSlim class doesn't support named system semaphores. You can use it as a local
semaphore only. The SemaphoreSlim class is the recommended semaphore for synchronization within a single app.

**TIP -** SemaphoreSlim is a class in C# that provides a lightweight alternative to traditional semaphores for managing
concurrent access to resources. In this context, synchronization primitives refer to built-in mechanisms in the CLR that
allow for synchronization between multiple threads. These primitives include locks, thread-safe collections, and other
constructs that help ensure **thread safety**.

In the case of SemaphoreSlim, it aims to leverage these CLR-provided primitives whenever possible for efficient and
reliable synchronization. However, there are situations where kernel-based wait handles are needed to handle more
complex scenarios, such as waiting on multiple semaphores concurrently. These wait handles are initialized lazily,
meaning they are only created when needed, to minimize overhead and improve performance.

Overall, SemaphoreSlim strikes a balance between using CLR synchronization primitives and implementing additional
functionality, like kernel-based wait handles, to provide a versatile and efficient synchronization mechanism for
multi-threaded applications.

```cs
' Enter semaphore by calling one of the Wait or WaitAsync methods.
SemaphoreSlim.Wait()
'
' Execute code protected by the semaphore.
'
SemaphoreSlim.Release()
```

#### EventWaitHandle, AutoResetEvent, ManualResetEvent, and ManualResetEventSlim classes

The System.Threading.EventWaitHandle class represents a thread synchronization event.

A synchronization event can be either in an **unsignaled** or **signaled** state. When the state of an event is
unsignaled, a thread that calls the event's WaitOne overload is blocked until an event is signaled. The
EventWaitHandle.Set method sets the state of an event to signaled.

The behavior of an EventWaitHandle that has been signaled depends on its reset mode:

- An EventWaitHandle created with the EventResetMode.AutoReset flag resets automatically after releasing a single
  waiting thread. It's like a turnstile that allows only one thread through each time it's signaled. The
  System.Threading.AutoResetEvent class, which derives from EventWaitHandle, represents that behavior.
- An EventWaitHandle created with the EventResetMode.ManualReset flag remains signaled until its Reset method is called.
  It's like a gate that is closed until signaled and then stays open until someone closes it. The
  System.Threading.ManualResetEvent class, which derives from EventWaitHandle, represents that behavior.

**Named Events**

The Windows operating system allows event wait handles to have names. A named event is system wide. That is, once the
named event is created, it is visible to all threads in all processes. Thus, named events can be used to synchronize the
activities of processes as well as threads.

**TIP -** Unlike the EventWaitHandle class, the derived classes AutoResetEvent and ManualResetEvent can represent only
local wait handles. They cannot represent named system events.

```csharp
using System;
using System.Threading;

public class Example
{
    // The EventWaitHandle used to demonstrate the difference
    // between AutoReset and ManualReset synchronization events.
    //
    private static EventWaitHandle ewh;

    // A counter to make sure all threads are started and
    // blocked before any are released. A Long is used to show
    // the use of the 64-bit Interlocked methods.
    //
    private static long threadCount = 0;

    // An AutoReset event that allows the main thread to block
    // until an exiting thread has decremented the count.
    //
    private static EventWaitHandle clearCount = 
        new EventWaitHandle(false, EventResetMode.AutoReset);

    [MTAThread]
    public static void Main()
    {
        // Create an AutoReset EventWaitHandle.
        //
        ewh = new EventWaitHandle(false, EventResetMode.AutoReset);

        // Create and start five numbered threads. Use the
        // ParameterizedThreadStart delegate, so the thread
        // number can be passed as an argument to the Start 
        // method.
        for (int i = 0; i <= 4; i++)
        {
            Thread t = new Thread(
                new ParameterizedThreadStart(ThreadProc)
            );
            t.Start(i);
        }

        // Wait until all the threads have started and blocked.
        // When multiple threads use a 64-bit value on a 32-bit
        // system, you must access the value through the
        // Interlocked class to guarantee thread safety.
        //
        while (Interlocked.Read(ref threadCount) < 5)
        {
            Thread.Sleep(500);
        }

        // Release one thread each time the user presses ENTER,
        // until all threads have been released.
        //
        while (Interlocked.Read(ref threadCount) > 0)
        {
            Console.WriteLine("Press ENTER to release a waiting thread.");
            Console.ReadLine();

            // SignalAndWait signals the EventWaitHandle, which
            // releases exactly one thread before resetting, 
            // because it was created with AutoReset mode. 
            // SignalAndWait then blocks on clearCount, to 
            // allow the signaled thread to decrement the count
            // before looping again.
            //
            WaitHandle.SignalAndWait(ewh, clearCount);
        }
        Console.WriteLine();

        // Create a ManualReset EventWaitHandle.
        //
        ewh = new EventWaitHandle(false, EventResetMode.ManualReset);

        // Create and start five more numbered threads.
        //
        for(int i=0; i<=4; i++)
        {
            Thread t = new Thread(
                new ParameterizedThreadStart(ThreadProc)
            );
            t.Start(i);
        }

        // Wait until all the threads have started and blocked.
        //
        while (Interlocked.Read(ref threadCount) < 5)
        {
            Thread.Sleep(500);
        }

        // Because the EventWaitHandle was created with
        // ManualReset mode, signaling it releases all the
        // waiting threads.
        //
        Console.WriteLine("Press ENTER to release the waiting threads.");
        Console.ReadLine();
        ewh.Set();
    }

    public static void ThreadProc(object data)
    {
        int index = (int) data;

        Console.WriteLine("Thread {0} blocks.", data);
        // Increment the count of blocked threads.
        Interlocked.Increment(ref threadCount);

        // Wait on the EventWaitHandle.
        ewh.WaitOne();

        Console.WriteLine("Thread {0} exits.", data);
        // Decrement the count of blocked threads.
        Interlocked.Decrement(ref threadCount);

        // After signaling ewh, the main thread blocks on
        // clearCount until the signaled thread has 
        // decremented the count. Signal it now.
        //
        clearCount.Set();
    }
}
```

**TIP -** There's no guarantee that every call to the Set method will release a thread. If two calls are too close
together, so that the second call occurs before a thread has been released, only one thread is released. It's as if the
second call did not happen. Also, if Set is called when there are no threads waiting and the AutoResetEvent is already
signaled, the call has no effect.

#### CountdownEvent class

System.Threading.CountdownEvent is a synchronization primitive that unblocks its waiting threads after it has been
signaled a certain number of times.

The System.Threading.CountdownEvent class represents an event that becomes set when its count is zero. While
CountdownEvent.CurrentCount is greater than zero, a thread that calls CountdownEvent.Wait is blocked. Call
CountdownEvent.Signal to decrement an event's count.

In contrast to ManualResetEvent or ManualResetEventSlim, which you can use to unblock multiple threads with a signal
from one thread, you can use CountdownEvent to unblock one or more threads with signals from multiple threads.
CountdownEvent is designed for scenarios in which you would otherwise have to use a ManualResetEvent or
ManualResetEventSlim and manually decrement a variable before signaling the event.

For example, in a fork/join scenario, you can just create a CountdownEvent that has a signal count of 5, and then start
five work items on the thread pool and have each work item call Signal when it completes. Each call to Signal decrements
the signal count by 1. On the main thread, the call to Wait will block until the signal count is zero.

**TIP -** The wait operation can be canceled by using cancellation tokens.

```csharp
class CancelableCountdownEvent
{
    class Data
    {
        public int Num { get; set; }
        public Data(int i) { Num = i; }
        public Data() { }
    }

    class DataWithToken
    {
        public CancellationToken Token { get; set; }
        public Data Data { get; private set; }
        public DataWithToken(Data data, CancellationToken ct)
        {
            this.Data = data;
            this.Token = ct;
        }
    }
    static IEnumerable<Data> GetData()
    {
        return new List<Data>() { new Data(1), new Data(2), new Data(3), new Data(4), new Data(5) };
    }
    static void ProcessData(object obj)
    {
        DataWithToken dataWithToken = (DataWithToken)obj;
        if (dataWithToken.Token.IsCancellationRequested)
        {
            Console.WriteLine("Canceled before starting {0}", dataWithToken.Data.Num);
            return;
        }

        for (int i = 0; i < 10000; i++)
        {
            if (dataWithToken.Token.IsCancellationRequested)
            {
                Console.WriteLine("Cancelling while executing {0}", dataWithToken.Data.Num);
                return;
            }
            // Increase this value to slow down the program.
            Thread.SpinWait(100000);
        }
        Console.WriteLine("Processed {0}", dataWithToken.Data.Num);
    }

    static void Main(string[] args)
    {
        EventWithCancel();

        Console.WriteLine("Press enter to exit.");
        Console.ReadLine();
    }

    static void EventWithCancel()
    {
        IEnumerable<Data> source = GetData();
        CancellationTokenSource cts = new CancellationTokenSource();

        //Enable cancellation request from a simple UI thread.
        Task.Factory.StartNew(() =>
             {
                 if (Console.ReadKey().KeyChar == 'c')
                     cts.Cancel();
             });

        // Event must have a count of at least 1
        CountdownEvent e = new CountdownEvent(1);

        // fork work:
        foreach (Data element in source)
        {
            DataWithToken item = new DataWithToken(element, cts.Token);
            // Dynamically increment signal count.
            e.AddCount();
            ThreadPool.QueueUserWorkItem(delegate(object state)
             {
                 ProcessData(state);
                 if (!cts.Token.IsCancellationRequested)
                     e.Signal();
             },
             item);
        }
        // Decrement the signal count by the one we added
        // in the constructor.
        e.Signal();

        // The first element could be run on this thread.

        // Join with work or catch cancellation.
        try
        {
            e.Wait(cts.Token);
        }
        catch (OperationCanceledException oce)
        {
            if (oce.CancellationToken == cts.Token)
            {
                Console.WriteLine("User canceled.");
            }
            else
            {
                throw; //We don't know who canceled us!
            }
        }
        finally {
            e.Dispose();
            cts.Dispose();
        }
        //...
    } //end method
} //end class
```

#### Barrier class

Enables multiple tasks to cooperatively work on an algorithm in parallel through multiple phases.

The System.Threading.Barrier class represents a thread execution barrier. A thread that calls the Barrier.SignalAndWait
method signals that it reached the barrier and waits until other participant threads reach the barrier. When all
participant threads reach the barrier, they proceed and the barrier is reset and can be used again.

You might use Barrier when one or more threads require the results of other threads before proceeding to the next
computation phase.

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;

class BarrierDemo
{
    // Demonstrates:
    //      Barrier constructor with post-phase action
    //      Barrier.AddParticipants()
    //      Barrier.RemoveParticipant()
    //      Barrier.SignalAndWait(), incl. a BarrierPostPhaseException being thrown
    static void BarrierSample()
    {
        int count = 0;

        // Create a barrier with three participants
        // Provide a post-phase action that will print out certain information
        // And the third time through, it will throw an exception
        Barrier barrier = new Barrier(3, (b) =>
        {
            Console.WriteLine("Post-Phase action: count={0}, phase={1}", count, b.CurrentPhaseNumber);
            if (b.CurrentPhaseNumber == 2) throw new Exception("D'oh!");
        });

        // Nope -- changed my mind.  Let's make it five participants.
        barrier.AddParticipants(2);

        // Nope -- let's settle on four participants.
        barrier.RemoveParticipant();

        // This is the logic run by all participants
        Action action = () =>
        {
            Interlocked.Increment(ref count);
            barrier.SignalAndWait(); // during the post-phase action, count should be 4 and phase should be 0
            Interlocked.Increment(ref count);
            barrier.SignalAndWait(); // during the post-phase action, count should be 8 and phase should be 1

            // The third time, SignalAndWait() will throw an exception and all participants will see it
            Interlocked.Increment(ref count);
            try
            {
                barrier.SignalAndWait();
            }
            catch (BarrierPostPhaseException bppe)
            {
                Console.WriteLine("Caught BarrierPostPhaseException: {0}", bppe.Message);
            }

            // The fourth time should be hunky-dory
            Interlocked.Increment(ref count);
            barrier.SignalAndWait(); // during the post-phase action, count should be 16 and phase should be 3
        };

        // Now launch 4 parallel actions to serve as 4 participants
        Parallel.Invoke(action, action, action, action);

        // This (5 participants) would cause an exception:
        // Parallel.Invoke(action, action, action, action, action);
        //      "System.InvalidOperationException: The number of threads using the barrier
        //      exceeded the total number of registered participants."

        // It's good form to Dispose() a barrier when you're done with it.
        barrier.Dispose();
    }
}
```

#### SpinWait structure

The System.Threading.SpinWait structure provides support for spin-based waiting. You might want to use it when a thread
has to wait for an event to be signaled or a condition to be met, but when the actual wait time is expected to be less
than the waiting time required by using a wait handle or by otherwise blocking the thread.

By using SpinWait, you can specify a short period of time to spin while waiting, and then yield (for example, by waiting
or sleeping) only if the condition was not met in the specified time.

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;

class SpinWaitDemo
{
    // Demonstrates:
    //      SpinWait construction
    //      SpinWait.SpinOnce()
    //      SpinWait.NextSpinWillYield
    //      SpinWait.Count
    static void Main()
    {
        bool someBoolean = false;
        int numYields = 0;

        // First task: SpinWait until someBoolean is set to true
        Task t1 = Task.Factory.StartNew(() =>
        {
            SpinWait sw = new SpinWait();
            while (!someBoolean)
            {
                // The NextSpinWillYield property returns true if
                // calling sw.SpinOnce() will result in yielding the
                // processor instead of simply spinning.
                if (sw.NextSpinWillYield) numYields++;
                sw.SpinOnce();
            }

            // As of .NET Framework 4: After some initial spinning, SpinWait.SpinOnce() will yield every time.
            Console.WriteLine("SpinWait called {0} times, yielded {1} times", sw.Count, numYields);
        });

        // Second task: Wait 100ms, then set someBoolean to true
        Task t2 = Task.Factory.StartNew(() =>
        {
            Thread.Sleep(100);
            someBoolean = true;
        });

        // Wait for tasks to complete
        Task.WaitAll(t1, t2);
    }
}
```

#### SpinLock structure

Provides a mutual exclusion lock primitive where a thread trying to acquire the lock waits in a loop repeatedly checking
until the lock becomes available.

SpinLock should only be used after you have been determined that doing so will improve an application's performance. It
is also important to note that SpinLock is a value type, for performance reasons. For this reason, you must be very
careful not to accidentally copy a SpinLock instance, as the two instances (the original and the copy) would then be
completely independent of one another, which would likely lead to erroneous behavior of the application. If a SpinLock
instance must be passed around, it should be passed by reference rather than by value.

Do not store SpinLock instances in readonly fields.

```csharp
class SpinLockDemo2
{
    const int N = 100000;
    static Queue<Data> _queue = new Queue<Data>();
    static object _lock = new Object();
    static SpinLock _spinlock = new SpinLock();

    class Data
    {
        public string Name { get; set; }
        public double Number { get; set; }
    }
    static void Main(string[] args)
    {

        // First use a standard lock for comparison purposes.
        UseLock();
        _queue.Clear();
        UseSpinLock();

        Console.WriteLine("Press a key");
        Console.ReadKey();
    }

    private static void UpdateWithSpinLock(Data d, int i)
    {
        bool lockTaken = false;
        try
        {
            _spinlock.Enter(ref lockTaken);
            _queue.Enqueue( d );
        }
        finally
        {
            if (lockTaken) _spinlock.Exit(false);
        }
    }

    private static void UseSpinLock()
    {

          Stopwatch sw = Stopwatch.StartNew();

          Parallel.Invoke(
                  () => {
                      for (int i = 0; i < N; i++)
                      {
                          UpdateWithSpinLock(new Data() { Name = i.ToString(), Number = i }, i);
                      }
                  },
                  () => {
                      for (int i = 0; i < N; i++)
                      {
                          UpdateWithSpinLock(new Data() { Name = i.ToString(), Number = i }, i);
                      }
                  }
              );
          sw.Stop();
          Console.WriteLine("elapsed ms with spinlock: {0}", sw.ElapsedMilliseconds);
    }

    static void UpdateWithLock(Data d, int i)
    {
        lock (_lock)
        {
            _queue.Enqueue(d);
        }
    }

    private static void UseLock()
    {
        Stopwatch sw = Stopwatch.StartNew();

        Parallel.Invoke(
                () => {
                    for (int i = 0; i < N; i++)
                    {
                        UpdateWithLock(new Data() { Name = i.ToString(), Number = i }, i);
                    }
                },
                () => {
                    for (int i = 0; i < N; i++)
                    {
                        UpdateWithLock(new Data() { Name = i.ToString(), Number = i }, i);
                    }
                }
            );
        sw.Stop();
        Console.WriteLine("elapsed ms with lock: {0}", sw.ElapsedMilliseconds);
    }
}
```

### Scheduling and canceling work

#### Scheduling managed threads

There is no mechanism to tell the operating system to kick off work at specific times or to execute within certain
intervals.

The process of scheduling managed threads is simply managed by setting priorities on the threads. To do this, set the
Thread.Priority property to one of the available ThreadPriority values: Highest, AboveNormal, Normal (default),
BelowNormal, or Lowest.

Generally, higher priority threads will execute before those of lower priority. Usually, a thread of Lowest priority
will not execute until all the higher priority threads have been completed. If the
Lowest priority thread has started and a Normal thread kicks off, the Lowest priority thread will be suspended so that
the Normal thread can be run. These rules are not absolute, but you can use them as a guide. Most of the time, you will
leave the default of Normal for your threads.

When there are multiple threads of the same priority, the operating system will cycle through them, giving each thread
up to a maximum allotment of time before suspending work and moving on to the next thread of the same priority.

#### Canceling managed threads

important concept to understand about managed threading.

If you have long-running operations running on **foreground** threads, they should support cancellation. There are times
when you might want to allow users to cancel the processes through your application’s UI, or the cancelation might be
part of a cleanup process while the **application is closing**.

```csharp
public class Example
{
    public void CheckNetworkStatus(object data)
    {
        var cancelToken = (CancellationToken)data;
        while (!cancelToken.IsCancellationRequested)
        {
            bool isNetworkUp = System.Net.NetworkInformation.NetworkInterface.GetIsNetworkAvailable();
            Console.WriteLine($"Is network available?
            Answer: {isNetworkUp}");
        }
    }    
    
    public static void Main()
    {
        var pingThread = new Thread(networkingWork.CheckNetworkStatus);
        var ctSource = new CancellationTokenSource();
        pingThread.Start(ctSource.Token);
        
        for (int i = 0; i < 10; i++)
        {
            Console.WriteLine("Main thread working...");
            Thread.Sleep(100);
        }
        
        // After the for loop is complete, invoke the Cancel() method, join the thread back to the
        // main thread, and dispose of the ctSource object. The Join method will block the current
        // thread and wait for pingThread to complete using this thread:
        ctSource.Cancel();
        pingThread.Join();
        ctSource.Dispose();
        
        // Now the network checker application is gracefully canceling the threaded work before listening for
        // a keystroke to close the application.
    }
}
```

**TIP -** When you have a long-running process on a managed thread, you should check for cancellation as the code
iterates through loops, begins a new step in a process, and at other logical checkpoints in the process. If the
operation uses a timer to periodically perform work, the token should be checked each time the timer executes.

if you have multiple parts of your code that need to listen for a cancellation request there is another way to **listen
for cancellation** is by registering a **delegate** to be invoked when a cancellation has been requested.

```csharp
public void CheckNetworkStatus2(object data)
{
    bool finish = false;
    var cancelToken = (CancellationToken)data;
    cancelToken.Register(() => {
        // Clean up and end pending work
        finish = true;
    });
    
    while (!finish)
    {
        bool isNetworkUp = System.Net.NetworkInformation.NetworkInterface.GetIsNetworkAvailable();
        Console.WriteLine($"Is network available? Answer: {isNetworkUp}");
    }
}
```

A callback method can call several cleanup methods or set another flag that is monitored throughout the thread. It
encapsulates the cleanup operation nicely.

<a href="https://www.bytehide.com/blog/csharp-multithreading-interview-questions">More samples and questions</a>

## Chapter 2: Evolution of Multithreaded Programming in .NET

In this chapter, you will learn about the following:

- .NET threading through the years
- Beyond threading basics
- Introduction to parallelism
- Introduction to concurrency
- Basics of async and await
- Choosing the right path forward

### .NET threading through the years

**C# 1 and .Net framework 1**

Working with threads in .NET and C# has undergone much evolution since .NET Framework 1.0
and C# 1.0 were introduced in 2002. Most of the concepts discussed in Chapter 1, regarding the
System.Threading.Thread objects have been available since those early days of .NET. While
the Thread object is still available in .NET 6 and can be useful for simple scenarios, there are more
elegant and modern solutions that are available today.

**C# 4 and .NET Framework 4.0**

- Thread-safe collections: This collection was added to the System.Collections. Concurrent namespace to provide safe
  access to collections of data in multithreaded code.

- Parallel class: This provided support for parallel loops via Parallel.For and Parallel.ForEach and for invoking
  parallel operations with Parallel.Invoke.

- Parallel LINQ (PLINQ): This exposed a parallel implementation of the LINQ operations with extensions such as
  AsParallel, WithCancellation, and WithDegreeOfParallelism.

**C# 5 and 6 and .NET Framework 4.5.x**

- Asynchronous programming with async and await keywords. The centerpiece of the TPL was the Task class in the new
  System.Threading.Tasks namespace.

- Async debugging features to the **Call Stack** and **Tasks** windows in Visual Studio 2013.

**C# 6**

- Ability for developers to await asynchronous operations in the **catch** and **finally** blocks of exception handlers

**C# 7.x and .NET Core 2.0**

- ValueTask and ValueTask<TResult> types.
  A [ValueTask](https://devblogs.microsoft.com/dotnet/understanding-the-whys-whats-and-whens-of-valuetask/) type is a
  structure that wraps a Task or an IValueTaskSource instance and includes some additional fields.
- **Discard** in C# is represented by a single underscore character (_) to replace an intentionally unused variable.
- the ability to declare the Main method of a class as async.

**C# 8 and .Net Core 3**

- async stream feature. As the name implies, async streams allow developers to use the new IAsyncEnumerable type to
  provide a streaming source of asynchronous data.
- [System.IAsyncDisposable](https://learn.microsoft.com/en-us/dotnet/standard/garbage-collection/implementing-disposeasync#implement-both-dispose-and-async-dispose-patterns)
  interface.

**C# 10 and .NET 6**

- The ability of System.Text.Json to serialize and deserialize an IAsyncEnumerable type.
- Updated templates to use async Main method.

### Beyond threading basics

#### Managed thread pool

The ThreadPool class in the System.Threading namespace has been part of .NET since the beginning. It provides developers
with a pool of worker threads that they can leverage to perform tasks in the background. They are background threads
that run at the default priority.

You can queue as many tasks to the thread pool as the available memory will support, but the number of active threads is
limited by the number that the operating system can allocate to your application, based on the processor capacity and
other running processes.

```csharp
Console.WriteLine("Hello, World!");
ThreadPool.QueueUserWorkItem((o) =>
{
    for (int i = 0; i < 20; i++)
    {
        bool isNetworkUp = System.Net.NetworkInformation.
            NetworkInterface.GetIsNetworkAvailable();
        Console.WriteLine($"Is network available? Answer:
        {isNetworkUp}");
        Thread.Sleep(100);
    }
});
for (int i = 0; i < 10; i++)
{
    Console.WriteLine("Main thread working...");
    Task.Delay(500);
}
Console.WriteLine("Done");
Console.ReadKey();
```

#### Threading and timers

In this section, we will examine two timer classes that use ThreadPool. Both of these types are safe to use with managed
threading and are available on every platform.

##### System.Timers.Timer

The Timer component is a server-based timer that raises an Elapsed event in your application after the number of
milliseconds in the Interval property has elapsed. You can configure the Timer object to raise the event just once or
repeatedly using the AutoReset property.

```csharp
public class TimerSample
{
    private System.Timers.Timer? _timer;

    private void InitializeTimer()
    {
        _timer = new System.Timers.Timer
        {
            Interval = 1000
        };
        _timer.Elapsed += _timer_Elapsed;
    }

    private void _timer_Elapsed(object? sender,
        System.Timers.ElapsedEventArgs e)
    {
        int messageCount = CheckForNewMessageCount();
        if (messageCount > 0)
        {
            AlertUser(messageCount);
        }
    }

    public void StartTimer()
    {
        if (_timer == null)
        {
            InitializeTimer();
        }

        if (_timer != null && !_timer.Enabled)
        {
            _timer.Enabled = true;
        }
    }

    public void StopTimer()
    {
        if (_timer != null && _timer.Enabled)
        {
            _timer.Enabled = false;
        }
    }
}
```

**TIP -** If the SynchronizingObject property is null, the Elapsed event is raised on a ThreadPool thread. If processing
of the Elapsed event lasts longer than Interval, the event might be raised again on another ThreadPool thread. In this
situation, the event handler should be reentrant.

**TIP -** If processing of the Elapsed event lasts longer than Interval, the event might be raised again on another
ThreadPool thread. In this situation, the event handler should be reentrant.

##### System.Threading.Timer

After instantiating the timer, it will immediately start. There is no Enabled property to start or stop this timer. When
you are done with it, you should dispose of it with either the Dispose method or the DisposeAsync method.

```csharp
public class TimerSample
{
    private System.Threading.Timer? _timer;
    
    private void InitializeTimer()
    {
        var updater = new MessageUpdater();
        _timer = new System.Threading.Timer(
            callback: new TimerCallback(TimerFired),
            state: updater,
            dueTime: 500,
            period: 1000);
    }
    
    public void StartTimer()
    {
        if (_timer == null)
        {
            InitializeTimer();
        }
    }
    public async Task DisposeTimerAsync()
    {
        if (_timer != null)
        {
            await _timer.DisposeAsync();
        }
    }
    
    internal class MessageUpdater
    {
        internal void Update(int messageCount)
        {
            Debug.WriteLine($"You have {messageCount} new messages!");
        }
    }
    
    private void TimerFired(object? state)
    {
        int messageCount = CheckForNewMessageCount();
        if (messageCount > 0 && state is MessageUpdater updater)
        {
            updater.Update(messageCount);
        }
    }
    
    
}
```

**TIP -** The callback method executed by the timer should be reentrant, because it is called on ThreadPool threads. The
callback can be executed simultaneously on two thread pool threads if the timer interval is less than the time required
to execute the callback, or if all thread pool threads are in use and the callback is queued multiple times.

**Timers.Timer vs Threading.Timer**

The two timers serve similar purposes; however, most of the time, you will want to use System.Threading.Timer to
leverage its **async nature**. However, if you need to frequently stop and start your timer processes, the
System.Timers.Timer class is a better choice.

### Introduction to parallelism

In this section, we will explore the aspects exposed in the TPL through the System.Threading.Tasks.Parallel class.

**Parallelism:** At a high level, parallelism is the concept of executing multiple tasks in parallel. These tasks could
be related to one another, but this is not a requirement. In fact, related tasks running in parallel run a greater risk
of encountering synchronization issues or blocking one another.

#### Using Parallel.Invoke

Parallel.Invoke is a method that can execute multiple actions, and they could be executed in parallel. There is **no
guarantee of the order** in which they will execute. Each action will be queued in the **thread pool**. The Invoke call
will return when **all** the actions have been **completed**.

```csharp
internal class ParallelInvokeExample
{
    internal void DoWorkInParallel()
    {
        Parallel.Invoke(
            DoComplexWork,
            () =>
            {
                Console.WriteLine(@$"Hello from lambda expression.Thread id:{Thread.CurrentThread.ManagedThreadId}");
            },
            new Action(() =>
            {
                Console.WriteLine(@$"Hello from Action.Thread id:{Thread.CurrentThread.ManagedThreadId}");
            }),
            delegate()
            {
                Console.WriteLine(@$"Hello from delegate. Thread id:{Thread.CurrentThread.ManagedThreadId}");
            }
        );
    }

    private void DoComplexWork()
    {
        Console.WriteLine($"Hello from DoComplexWork method.Thread id:{ Thread.CurrentThread.ManagedThreadId }");
    }
}

// the output is:
// Hello from delegate. Thread id:8
// Hello from lambda expression.Thread id:6
// Hello from Action.Thread id:7
// Hello from DoComplexWork method.Thread id:1

```

#### Using Parallel.ForEach

```csharp
internal void ExecuteParallelForEach(IList<int> numbers)
{
    Parallel.ForEach(numbers, number =>
    {
        bool timeContainsNumber = DateTime.Now.ToLongTimeString().Contains(number.ToString());
        if (timeContainsNumber)
        {
            Console.WriteLine($"The current time contains number {number}. Thread id: {Thread.CurrentThread.ManagedThreadId}");
        }
        else
        {
            Console.WriteLine($"The current time does not contain number {number}. Thread id: {Thread.CurrentThread.ManagedThreadId}");
        }
    });
}
```

**TIP -** when introducing any parallelism into a code base, you must be sure that the code being invoked is
thread-safe.

### Introduction to concurrency

We will use the term concurrency when discussing patterns to follow when designing for managed threading. Additionally,
we will discuss concurrency in the context of the concurrent collections that were introduced to .NET developers in .NET
Framework 4.0.

.NET has several collections that have been created with **thread safety built-in**. These collections can all be found
in
the System.Collections.Concurrent namespace.

#### ConcurrentBag<T>

Whenever the ordering of items is not requirement, it excellent thread-safe replacement for any IEnumerable<T>
instances.

Duplicate values are allowed, as are null values when T is a nullable type.

Internally, ConcurrentBag<T> stores **a linked list of items for each thread adding items**. As items are taken or
peeked at from the collection, priority will be given to the internal list, which had
items added by the current thread. Let’s suppose thread 1 adds items A, B, and C and thread 2 adds items D, E, F, and G.
If thread 1 calls TryPeek or TryTake four times, ConcurrentBag<T>will get items from the A, B, and C list first before
taking items from the linked list containing items from thread 2.

Most likely to use methods:

- Add(T): This adds an object to the bag.
- TryPeek(out T): This tries to fetch a value from the bag with an out parameter but does not remove that item.
- TryTake(out T): This attempts to fetch a value from the bag with an out parameter and removes it.

#### ConcurrentQueue<T>

The .NET ConcurrentQueue<T> collection is similar in implementation to its thread-unsafe counterpart, Queue<T>. As such,
it makes a great replacement for Queue<T> when managed threading is introduced to an existing code base.
ConcurrentQueue<T> is a strongly typed list of objects that enforces first in, first out (FIFO) logic, which is the
definition of a queue.

Most likely to use methods:

- Enqueue(T): This adds a new object to the queue.
- TryPeek(out T): This attempts to get the object at the front of the queue without removing it.
- TryDequeue(out T): This tries to get the object at the front of the queue and removes it.

**TIP -** **FIFO logic** is commonly seen in the manufacturing industry and in warehouse management software. When
working with perishable goods, it is important to use your oldest raw materials first. Therefore, those pallets of goods
that were the first to be put into the warehouse should be the first to be pulled when a pallet of that type is
requested by the system.

#### ConcurrentStack<T>

ConcurrentStack<T> can be thought of as ConcurrentQueue<T>, but it uses last in, first out (LIFO), or stack, logic
instead of FIFO.

Most likely to use methods:

- Push(T): inserts an element at the top of the ConcurrentStack<T>.
- TryPop(T): removes an element from the top of the ConcurrentStack<T>, or returns false if the item cannot be removed.
- TryPeek(T): returns an element that is at the top of the ConcurrentStack<T> but does not remove it from the
  ConcurrentStack<T>.
- TryPopRange(T[]): and PushRange methods provide efficient pushing and popping of multiple elements in a single
  operation.

#### BlockingCollection<T>

BlockingCollection<T> is a thread-safe collection of objects that implements several interfaces, including
IProducerConsumerCollection<T>. The IProducerConsumerCollection<T> interface provides a set of members intended to
support applications that need to implement the **producer/consumer pattern**.

Most likely to use methods:

- Add(T), TryAdd(T): Adds the item to the BlockingCollection<T>.
- CompleteAdding(): Once this method is called, no more items can be added to the collection with the Add or TryAdd
  methods.
- Take(), TryTake(T): Items are removed from BlockingCollection<T> by a consumer process with the Take or TryTake
  methods.

#### ConcurrentDictionary<TKey, TValue>

As you have probably guessed, ConcurrentDictionary<TKey, TValue> is a great replacement for Dictionary<TKey, TValue>
when working with managed threading.

Most likely to use methods:

- TryAdd: This tries to add a new key/value pair to the dictionary and returns a Boolean value indicating whether the
  object was successfully added to the dictionary. If the key already exists, the method will return false.
- TryUpdate: This operation passes a key along with the existing and new values for the item. It will update the
  existing item to the new value if it exists in the dictionary with the existing value provided. The Boolean value that
  is returned indicates whether the object was successfully updated in the dictionary.
- AddOrUpdate: This method will add or update an item in the dictionary based on whether the key exists and uses an
  update delegate to perform any logic based on the current and new values for the item.
- GetOrAdd: This method will add an item if the key does not already exist. If it does exist, the existing value is
  returned.

### Basics of async and await

async/await and the TPL have become an integral part of building robust, scalable .NET applications. You might be
wondering why it is so important to adopt async programming in your applications.

**Understanding the async keyword**

- If you’re writing server-side code on a web server, using async allows the server to handle additional requests while
  your code is awaiting a long-running operation.
- On a client application, freeing the UI thread to perform other operations with async code allows your UI to remain
  responsive to users.
- in .NET is that many third-party and open source libraries are using async/await. Even .NET itself is exposing more
  APIs as async in every release, especially those involving IO operations: networking, file, and database access.

```csharp

public class Main
{
    internal async Task CheckNetworkStatusAsync()
    {
        Task t = NetworkCheckInternalAsync();
        for (int i = 0; i < 8; i++)
        {
            Console.WriteLine("Top level method
            working...");
            await Task.Delay(500);
        }

        await t;
    }

    private async Task NetworkCheckInternalAsync()
    {
        for (int i = 0; i < 10; i++)
        {
            bool isNetworkUp = System.Net.NetworkInformation.NetworkInterface
                .GetIsNetworkAvailable();
            Console.WriteLine($"Is network available?
            Answer:
            {
                isNetworkUp
            }
            ");
            await Task.Delay(100);
        }
    }

    public static void MainAsync()
    {
        using AsyncConsoleExample ;
        Console.WriteLine("Hello, async!");
        var networkHelper = new NetworkHelper();
        await networkHelper.CheckNetworkStatusAsync();
        Console.WriteLine("Main method complete.");
        Console.ReadKey();
    }
}
```

**TIP -** Using and awaiting Task.Delay will ensure that no code after this point will execute until the awaited method
has been completed. However, during this time, the active thread can be released to perform other work elsewhere.

## Chapter 3: Best Practices for Managed Threading

In this chapter, you will learn the following concepts:

- Handling static objects
- Managing deadlocks and race conditions
- Threading limits and other recommendations

### Handling static objects

#### Static data and constructors

#### Controlling shared access to static objects

##### Lock or other locking mechanisms

##### ThreadStatic attribute

Indicates that the value of a static field is unique for each thread.

The attribute can be added to a static field (not property) to indicate that a **separate static instance of the object
** should be created for **each thread**.

Fields marked as ThreadStatic should not have their data initialized in a constructor, as the initialization will only
apply to the current thread. The value on all other threads will be null or the default value for that type.
In other words, initialization occurs only once, when the class constructor executes, and therefore affects only one
thread.

```csharp
using System;
using System.Threading;

public class Example
{
   [ThreadStatic] static double previous = 0.0;
   [ThreadStatic] static double sum = 0.0;
   [ThreadStatic] static int calls = 0;
   [ThreadStatic] static bool abnormal;
   static int totalNumbers = 0;
   static CountdownEvent countdown;
   private static Object lockObj;
   Random rand;
   
   public Example()
   { 
      rand = new Random();
      lockObj = new Object();
      countdown = new CountdownEvent(1);
   } 

   public static void Main()
   {
      Example ex = new Example();
      Thread.CurrentThread.Name = "Main";
      ex.Execute();
      countdown.Wait();
      Console.WriteLine("{0:N0} random numbers were generated.", totalNumbers);
   }

   private void Execute()
   {   
      for (int threads = 1; threads <= 10; threads++)
      {
         Thread newThread = new Thread(new ThreadStart(this.GetRandomNumbers));
         countdown.AddCount();
         newThread.Name = threads.ToString();
         newThread.Start();
      }
      this.GetRandomNumbers();
   }

   private void GetRandomNumbers()
   {
      double result = 0.0;

      for (int ctr = 0; ctr < 2000000; ctr++)
      {
         lock (lockObj) {
            result = rand.NextDouble();
            calls++;
            Interlocked.Increment(ref totalNumbers);
            // We should never get the same random number twice.
            if (result == previous) {
               abnormal = true;
               break;
            }
            else {
               previous = result;
               sum += result;
            }   
         }
      }
      // get last result
      if (abnormal)
         Console.WriteLine("Result is {0} in {1}", previous, Thread.CurrentThread.Name);
       
      Console.WriteLine("Thread {0} finished random number generation.", Thread.CurrentThread.Name);
      Console.WriteLine("Sum = {0:N4}, Mean = {1:N4}, n = {2:N0}\n", sum, sum/calls, calls);        
      countdown.Signal();
   }
}
// The example displays output similar to the following:
//    Thread 1 finished random number generation.
//    Sum = 1,000,556.7483, Mean = 0.5003, n = 2,000,000
//    
//    Thread 6 finished random number generation.
//    Sum = 999,704.3865, Mean = 0.4999, n = 2,000,000
//    
//    Thread 2 finished random number generation.
//    Sum = 999,680.8904, Mean = 0.4998, n = 2,000,000
//    
//    Thread 10 finished random number generation.
//    Sum = 999,437.5132, Mean = 0.4997, n = 2,000,000
//    
//    Thread 8 finished random number generation.
//    Sum = 1,000,663.7789, Mean = 0.5003, n = 2,000,000
//    
//    Thread 4 finished random number generation.
//    Sum = 999,379.5978, Mean = 0.4997, n = 2,000,000
//    
//    Thread 5 finished random number generation.
//    Sum = 1,000,011.0605, Mean = 0.5000, n = 2,000,000
//    
//    Thread 9 finished random number generation.
//    Sum = 1,000,637.4556, Mean = 0.5003, n = 2,000,000
//    
//    Thread Main finished random number generation.
//    Sum = 1,000,676.2381, Mean = 0.5003, n = 2,000,000
//    
//    Thread 3 finished random number generation.
//    Sum = 999,951.1025, Mean = 0.5000, n = 2,000,000
//    
//    Thread 7 finished random number generation.
//    Sum = 1,000,844.5217, Mean = 0.5004, n = 2,000,000
//    
//    22,000,000 random numbers were generated.
```

#### Working with singletons

A singleton presents the same challenges as a static class. All shared data should be protected by locks if they can be
accessed concurrently by managed threads.

### Managing deadlocks and race conditions

- A **deadlock** happens when multiple threads are **trying to lock the same resource** and as a result, cannot continue
  executing.
- **Race conditions** happen when multiple threads are proceeding toward **updating** a particular routine, and a
  correct outcome is dependent on the **order** in which they execute it.

![Two threads in contention for the same resources, causing a deadlock](images/deadlock.png)

#### Mitigating deadlocks

The non-UI threads are deadlocked, it can be harder to diagnose the problem.

Deadlocked thread pool threads will prevent an application from closing, but deadlocked background threads will not.

To prevent deadlocks is by adding a timeout to the lock attempt

#### Avoiding race conditions

A race condition occurs when multiple threads are reading and writing the same variables simultaneously. Without any
locks in place, the outcome can be wildly unpredictable. Some operations can be overwritten by other parallel threads’
results. Even with locks in place, the order of two thread operations can change the result.

Using the ContinueWith method on the Task returned from previous operation can make execution in desired order.

Using The Interlocked class can also be used to perform mathematics operations on shared resources.

```csharp
public class RaceConditionSample
{
    public class InterlockedSample
    {
        private long _runningTotal;

        public void PerformCalculations()
        {
            _runningTotal = 3;
            Parallel.Invoke(() => { AddValue().Wait(); }, () => { MultiplyValue().Wait(); });
            Console.WriteLine($"Running total is {_runningTotal}");
        }

        private async Task AddValue()
        {
            await Task.Delay(100);
            Interlocked.Add(ref _runningTotal, 15);
        }

        private async Task MultiplyValue()
        {
            await Task.Delay(100);
            var currentTotal = Interlocked.Read(ref _runningTotal);
            Interlocked.Exchange(ref _runningTotal, currentTotal * 10);
        }
    }
    
    // The two operations could still perform in different orders,
    // but the uses of _runningTotal are now locked and thread-safe. 
    // The Interlocked class is more efficient than using a lock statement and
    // will yield greater performance for simple changes like these.
}
```

### Threading limits and other recommendations

The number of threads that can execute simultaneously is limited by the number of processors and processor cores on the
system.

**TIP -** There is no way around hardware limitations, as the CPU (or virtual CPU when running on a virtual machine) can
only run so many threads. In addition, your application
must share these CPUs with other processes running on the system. If your CPU has four cores, it is actively running
five other applications, and your program is trying to execute a process with multiple threads, the system is not likely
to accept more than one of your threads at a time.

#### ParallelOptions

Some parallel operations such as Parallel.ForEach can limit how many threads the loop will try to use. You can provide a
ParallelOptions object to the operation and set the MaxDegreeOfParallelism option.
By default, the loop will use as many threads as the scheduler will provide.

```csharp
public void ProcessParallelForEachWithLimits(List<string> items)
{
    int max = Environment.ProcessorCount > 1 ? Environment.ProcessorCount / 2 : 1;
    var options = new ParallelOptions
    {
        MaxDegreeOfParallelism = max
    };
    Parallel.ForEach(items, options, y =>
    {
        // Process items
    });
}
```

#### Thread pool maximum values

An application can also adjust the thread pool maximum values, if necessary. By calling ThreadPool.SetMaxThreads, you
can change the maximum values for workerThreads and completionPortThreads.
completionPortThreads is the number of async I/O threads on the thread pool. It is usually not required to change these
values, and there are some limits to the values you can set. The maximum cannot be set to less than the number of cores
on the system or less than the current minimum values on the thread pool.

```csharp
private void UpdateThreadPoolMax()
{
    ThreadPool.GetMinThreads(out int workerMin, out int completionMin);
    int workerMax = GetProcessingMax(workerMin);
    int completionMax = GetProcessingMax(completionMin);
    ThreadPool.SetMaxThreads(workerMax, completionMax);
}

private int GetProcessingMax(int min)
{
    return min < Environment.ProcessorCount ? Environment.ProcessorCount * 2 : min * 2;
}
```

#### Multiple thread on shared resource

Try to avoid assigning multiple threads to operations that share a resource. For example, if you have a service that
logs activity to a file, you should not assign more than one background worker to do the logging. The blocking file I/O
operations will prevent the second thread from writing until the first one is complete. You are not gaining any
efficiency in this case.

#### Task distribution

If you find yourself adding extensive locking to objects in your application, you are either using too many threads or
the task distribution needs to be changed to reduce contention for resources.
Try to divide threaded task responsibility by the types of data being consumed. You might have many parallel tasks
calling services to fetch data, but only one or two threads are needed to process the data once it is returned.

#### Thread starvation

It happens when too many threads are blocking or waiting for resources to become available. There are some common
scenarios where
this happens:

- **Locks**: There are too many threads competing for the same locked resources. Analyze your code to determine how to
  reduce contention.
- **No async/await**: When working with ASP.NET Core, all controller methods should be marked as async. This allows the
  webserver to serve other requests while yours are waiting for operations to complete.
- **Too much threading**: Creating too many thread pool threads will result in more idle threads waiting to be
  processed. It also increases the likelihood of thread contention and starvation.

## Chapter 4: User Interface Responsiveness and Threading

In this chapter, we will do the following:

- Leveraging background threads
- Using the thread pool
- Updating the UI thread without exceptions

### Leveraging background threads

In Chapter 1, we learned how to create background threads and discussed some of their uses. **Background
threads have a lower priority than the primary thread of the process and other thread pool threads**.
In addition, active background threads will not prevent the user or the system from terminating
the application.

This means that background threads are perfect for tasks such as the following:

- Writing log and analytics data
- Monitoring network or filesystem resources
- Reading data into the application

Do not use background threads for critical application operations such as the following:

- Saving application state
- Performing database transactions
- Application data processing

#### Which threads are background threads?

We have learned that a thread can be explicitly created as a background thread by setting its
IsBackground property to true. All other threads created by calling a Thread constructor
are foreground threads by default. The application’s primary (or main) thread is a foreground thread.
All ThreadPool threads are background threads. This includes all asynchronous operations started
by the Task Parallel Library (TPL).

So, if all task-based operations such as async methods are executing on background threads, should
you avoid using them for saving important application data? Will .NET allow your application to
close while these async / await operations are in process? **If there is a foreground thread awaiting
an async operation, the application will not terminate until the operation is complete. If you do
not use await, or you start an operation on the thread pool with Task.Run, it is possible for the
application to terminate normally before the actions have finished**.

#### Using async, await, tasks, and WhenAll

**Using async and await in your code is the easiest way to introduce some background work using
ThreadPool**. An asynchronous method must be decorated with the async keyword and will
return a System.Threading.Tasks.Task type instead of a void return.

**TIP -** Async methods return Task so the calling method can await the result of the method. If
you were to create an async method with a void return type, it could not be awaited, and
the calling code would continue processing subsequent code before the async method had
completed. It is important to note that only event handlers should be declared as async with
a void return type.

When you call an async method, there are two common patterns to follow.

- First, you can await the call and set the return type to a variable of the type returned inside the method:

```shell
await ProcessDataAsync();
string data = await GetStringDataAsync();
```

- The second option is to use Task variables when invoking the methods and await them later:

```shell
Task dataTask = ProcessDataAsync();
Task<string> stringDataTask = GetStringDataAsync();
DoSomeOtherSynchronousWork();
string data = await stringDataTask;
await dataTask;
```

Using this second method, the application can execute some synchronous work while the two
async methods continue to run on background threads. Once the synchronous work is complete,
the application will await the two async methods.

### Using the thread pool

There are other ways to use ThreadPool threads in a .NET application. Let’s discuss a situation
where you want to accomplish the same result that was achieved with async and await in the
previous example, but the methods to fetch the order data are not marked as async. One option
is to update the methods to be async. If that code is not within your control to change, you have
some other options available.

The ThreadPool class has a method called QueueUserWorkItem. This method accepts a
method to call and queues it for execution on the thread pool. We could use it with our project like this:

```shell
ThreadPool.QueueUserWorkItem(GetCurrentOrders);
```

There are a few problems with using this method. **The primary issue is that there is no return value
to get the list of orders from the method call**. You could work around this issue with some wrapper
methods that update a shared thread-safe collection such as the BlockingCollection. That
isn’t a great design, and there is a better option.

**The QueueUserWorkItem method was more commonly used before the introduction of the TPL.
In today’s task-based world, you can use Task.Run to execute a synchronous method as async**.

```shell
private async Task LoadOrderDataAsync()
{
  Task<List<Order>> currentOrdersTask = Task.Run(GetCurrentOrders);
  Task<List<Order>> archivedOrdersTask = Task.Run(GetArchivedOrders);
  List<Order>[] results = await Task.WhenAll(new Task<List<Order>>[] {
    currentOrdersTask, archivedOrdersTask
  }).ConfigureAwait(false);
  ProcessOrders(results[0], results[1]);
}
```

This is an excellent way to start incorporating async and await into existing code, but always use
caution when adding threading to your applications. In this application, the two methods being called
do not access any shared data. So, there was no need to think about thread safety.

Before we move on to a discussion of the UI thread, there is one other Task method to discuss. The
Task.Factory.StartNew method is similar in use to Task.Run. In fact, you can use them
in the same way. This code uses Task.Run to get a Task with the current orders:

```shell
Task<List<Order>> currentOrdersTask = Task.Run (GetCurrentOrders);
```

This code does the same thing with Task.Factory.StartNew:

```shell
Task<List<Order>> currentOrdersTask = Task.Factory.StartNew (GetCurrentOrders);
```

In this case, you should use Task.Run. It is a newer method and is simply a shortcut meant to
simplify the most common use cases. The Task.Factory.StartNew method has some additional overloads for specific uses.
This example uses StartNew to call GetCurrentOrders with some
optional parameters:

```shell
Task<List<Order>> currentOrdersTask = Task.Factory.StartNew(GetCurrentOrders,
  CancellationToken.None,
  TaskCreationOptions.AttachedToParent,
  TaskScheduler.Default);
```

### Updating the UI thread without exceptions

When working with managed threading in .NET applications, there are many pitfalls that developers
must learn to avoid. One of the common mistakes developers make is writing code that updates a UI
control in a Windows application from a non-UI thread. This kind of error will not be detected by
the compiler. Developers will receive a runtime error indicating that a control created on the main
thread cannot be modified on another thread.

So, how do you avoid these runtime errors? The best way to avoid them is by not updating UI controls
from background threads at all.

If you are updating UI controls directly in your code, either in a WinForms application or in the
code-behind file of a WPF control, you can use an Invoke call to push the execution to the main
thread.

```shell
public partial class Form1 : Form
{
  public Form1()
  {
    InitializeComponent();
  }
  private void btnRunInBackground_Click(object sender, EventArgs e)
  {
    Task.Run(UpdateUsername);
  }
  private void btnRunOnMainThread_Click(object sender, EventArgs e)
  {
    UpdateUsername();
  }
  private void UpdateUsername()
  {
      var updateAction = new Action(() => {
        usernameTextBox.Text = "John Doe";
    });
    
    if (this.InvokeRequired)
    {
      this.Invoke(updateAction);
    }
    else
    {
      updateAction();
    }
  }
}
```

Keep in mind that if the main
thread is busy with other work, your background thread will wait here for this action to complete.

# Part 2: Parallel Programming and Concurrency with C#

This part contains the following chapters:

- Chapter 5, Asynchronous Programming with C#
- Chapter 6, Parallel Programming Concepts
- Chapter 7, Task Parallel Library (TPL) and Dataflow
- Chapter 8, Parallel Data Structures and Parallel LINQ (PLINQ)
- Chapter 9, Working with Concurrent Collections in .NET

## Chapter 5: Asynchronous Programming with C#

This chapter will explain asynchronous programming in C#, explore how to use Task objects, and delve into best practices
of using async and await for I/O-bound and CPU-bound scenarios with .NET.

In this chapter, you will learn about the following:

- More about asynchronous programming in .NET
- Working with Task objects
- Interop with synchronous code
- Working with multiple background tasks
- Asynchronous programming best practices

### More about asynchronous programming in .NET

There are two types of scenarios where async code is usually introduced:

- I/O-bound operations: These involve resources fetched from the network or disk.
- CPU-bound operations: These are in-memory, CPU-intensive operations.

#### I/O-bound operations

Two examples:

```csharp
//Example 1:
public async Task<List<string>> GetDataAsync(string filePath)
{
    using var file = File.OpenText(filePath);
    var data = await file.ReadToEndAsync();
    return data.Split(new[] { Environment.NewLine }, StringSplitOptions.RemoveEmptyEntries).ToList();
}

//Example 2:
public async Task<List<string>> GetOnlineDataAsync(string url)
{
    var httpClient = new HttpClient();
    var data = await httpClient.GetStringAsync(url);
    return data.Split(new[] { Environment.NewLine }, StringSplitOptions.RemoveEmptyEntries).ToList();
}
```

#### CPU-bound operations

In this case, your application is not waiting for an external process to complete. The application itself is performing
a CPU-intensive operation that takes time to complete, and you want the **application to remain responsive until the
operation has finished**.

```csharp
[Serializable]
public class JournalEntry
{
    public string Title { get; set; }
    public string Description { get; set; }
    public DateTime EntryDate { get; set; }
    public string EntryText { get; set; }
}

public List<JournalEntry> DeserialzeJsonEntries(List<string> journalData)
{
    var deserializedEntries = new List<JournalEntry>();
    foreach (var jsonEntry in journalData)
    {
        if (string.IsNullOrWhiteSpace(jsonEntry)) continue;
        deserializedEntries.Add(JsonSerializer.Deserialize<JournalEntry>(jsonEntry)!);
    }
    return deserializedEntries;
}

public async Task<List<JournalEntry>> DeserializeJsonEntriesAsync(List<string> journalData)
{
    var deserializedEntries = new List<JournalEntry>();
    foreach (var jsonEntry in journalData)
    {
        if (string.IsNullOrWhiteSpace(jsonEntry)) continue;
        using var stream = new MemoryStream(Encoding.Unicode.GetBytes(jsonEntry));
        deserializedEntries.Add((await JsonSerializer.DeserializeAsync<JournalEntry>(stream))!);
    }
    return deserializedEntries;
}
```

#### Nested async methods

```csharp
public class TaskSample
{
    public static async task Main()
    {
        Console.WriteLine("Start processing...");
        var taskSample = new TaskSample();
        await taskSample.DoThingsAsync();
        Console.WriteLine("Continue processing...");
        await taskSample.DoingThingsWrongAsync();
        Console.WriteLine("Continue processing...");
        await taskSample.DoBlockingThingsAsync();
        Console.WriteLine("Done processing...");
    }
    
    public async Task DoThingsAsync()
    {
        Console.WriteLine($"Doing things in {nameof(DoThingsAsync)}");
        await DoFirstThingAsync();
        await DoSecondThingAsync();
        Console.WriteLine($"Did things in {nameof(DoThingsAsync)}");
    }
    private async Task DoFirstThingAsync()
    {
        Console.WriteLine($"Doing something in {nameof(DoFirstThingAsync)}");
        await DoAnotherThingAsync();
        Console.WriteLine($"Did something in {nameof(DoFirstThingAsync)}");
    }
    private async Task DoSecondThingAsync()
    {
        Console.WriteLine($"Doing something in {nameof(DoSecondThingAsync)}");
        await Task.Delay(500);
        Console.WriteLine($"Did something in {nameof(DoSecondThingAsync)}");
    }
    private async Task DoAnotherThingAsync()
    {
        Console.WriteLine($"Doing something in {nameof(DoAnotherThingAsync)}");
        await Task.Delay(1500);
        Console.WriteLine($"Did something in {nameof(DoAnotherThingAsync)}");
    }
    public async Task DoingThingsWrongAsync()
    {
        Console.WriteLine($"Doing things in {nameof(DoingThingsWrongAsync)}");
        DoFirstThingAsync();
        await DoSecondThingAsync();
        Console.WriteLine($"Did things in {nameof(DoingThingsWrongAsync)}");
    }
    public async Task DoBlockingThingsAsync()
    {
        Console.WriteLine($"Doing things in {nameof(DoBlockingThingsAsync)}");
        DoFirstThingAsync().Wait();
        await DoSecondThingAsync();
        Console.WriteLine($"Did things in {nameof(DoBlockingThingsAsync)}");
    }
}
```

**What the above code does?**

- The execution of DoSecondThingAsync will begin before DoFirstThingAsync has been completed.
- In the preceding case, any unhandled exceptions in DoFirstThingAsync will go undetected.
- The DoBlockingThings method will maintain the correct order of operations, but by calling DoFirstThingAsync().Wait()
  instead of awaiting the call, the thread executing DoBlockingThings will be blocked. It will wait for the call to
  DoFirstThingAsync to complete instead of being free to pick up other work until the long-running async method
  completes.

**TIP -** Any unhandled exceptions inside a method that is not awaited will not automatically bubble up to the calling
method.

**TIP -** If you have a case where you are not awaiting a Task instance, be sure to monitor the status of the Task
instance in case of exceptions. This is one of the reasons why you should never have an async void method. It does not
return a Task instance to be awaited.

**TIP -** Using blocking calls such as Wait() or Result can quickly deplete the available threads in ThreadPool.

**TIP -** Things can get very unpredictable when async tasks are not awaited. You should always await a task unless you
have a good reason not to do so.

### Working with Task objects

Working directly with Task objects can be extremely useful when introducing threading to **existing projects**.
As we saw in the previous section, it is important to update the entire call stack when introducing async and await. On
a large code base, those changes could be extensive and would require quite a bit of regression testing.

You can instead use Task and Task<TResult> to **wrap the existing methods** that you want to run asynchronously.

#### Exploring Task methods

The four Task methods used are as follows:

- **Task.Run**: Runs a method on a thread on the thread pool
- **Task.Factory.StartNew**: Runs a method on a thread on the thread pool, with TaskCreationOptions provided
- **processOrdersTask.ContinueWith**: When the previous task completes, it will execute the method provided on the *
  *same thread pool thread**.
- **Task.WaitAll**: This method will **block the current thread** and wait for all tasks in the array.
- **RunSynchronously**: This starts a task but executes it synchronously on the **current thread**.

```csharp
public void ProcessOrders(List<Order> orders, int customerId)
{
    // step 1
    Task<List<Order>> processOrdersTask = Task.Run(() => PrepareOrders(orders));
    // step 2
    Task labelTask = Task.Factory.StartNew(() => CreateLabels(orders), TaskCreationOptions.LongRunning);
    // step 3
    Task sendTask = processOrdersTask.ContinueWith(task =>
        SendOrders(task.Result));
    // step 4
    Task.WaitAll(new[] { labelTask, sendTask });
    // step 5
    SendConfirmation(customerId);
    
    // Using tasks in this way can achieve the same result as an async method that awaits tasks to achieve
    // parallel processing. The main difference is that the current thread will be blocked at step 4 when
    // WaitAll is called.
}
```

```csharp
public void ProcessData(object data, bool uiRequired)
{
    Task processTask = new(() => DoDataProcessing(data));
    if (uiRequired)
    {
// Run on current thread (UI thread assumed for example)
        processTask.RunSynchronously();
    }
    else
    {
// Run on ThreadPool thread in background
        processTask.Start();
    }
}
```

##### TaskCreationOptions Enum

- AttachedToParent
- DenyChildAttach
- HideScheduler
- LongRunning: It provides a hint to the TaskScheduler that oversubscription may be warranted. Oversubscription lets you
  create more threads than the available number of hardware threads. It also provides a hint to the task scheduler that
  an additional thread might be required for the task so that it does not block the forward progress of other threads or
  work items on the local thread-pool queue.
- None
- PreferFairness
- RunContinuationsAsynchronously

#### Exploring Task properties

Most of the properties are related to the status of a task, so we will start with the *Status* property. The Status
property returns TaskStatus, which is an enumeration with eight possible values:

- **Created(0)**: The task has been created and initialized but has not been scheduled on ThreadPool.
- **WaitingForActivation (1)**: The task is waiting to be scheduled by .NET.
- **WaitingToRun (2)**: The task has been scheduled but has not started executing yet.
- **Running (3)**: The task is currently running.
- **WaitingForChildrenToComplete (4)**: The task has been completed but there are attached child tasks that are still
  **running or waiting to run**.
- **RanToCompletion (5)**: The task successfully ran to completion.
- **Canceled (6)**: The task was canceled and acknowledged the cancellation.
- **Faulted (7)**: An unhandled exception was encountered while executing the task.
- **Exception**: Returns an **AggregateException** instance containing unhandled exceptions encountered while the task
  was running. Wait or WaitAll should be called in a try/catch block that handles the AggregateException type.
- **Id**: A system-assigned identifier for the task

Look at how to correctly catch an **AggregateException** instance:

```csharp
Task ordersTask = Task.Run(() => ProcessOrders(orders, 123));
try
{
    ordersTask.Wait();
    Console.WriteLine($"ordersTask Status: {ordersTask.Status}");
}
catch (AggregateException)
{
    Console.WriteLine($"Exception in ordersTask! Error message: {ordersTask.Exception.Message}");
}
```

**TIP -** You should always use AggregateException with blocking Wait and Result calls and use Exception with async and
await.

### Interop with synchronous code

In this section, we will focus on that interop in both directions: sync calling async and async calling sync.

#### Executing async from synchronous methods

We can uses the **Result** property to synchronously wait for the async method to complete and return
the value. **Using Result is the same as using the Wait() method** on an async method that returns no value. The current
thread is blocked until the method completes.

```csharp
public Patient? GetPatientAndMedications(int patientId)
{
    Patient? patient = null;
    try
    {
        patient = _healthcareService.GetPatientInfoAsync(patientId).Result;
    }
    catch (AggregateException ae)
    {
        Console.WriteLine($"Error loading patient. Message: {ae.Flatten().Message}");
    }
    if (patient != null)
    {
        patient = ProcessPatientInfo(patient);
        return patient;
    }
    else
    {
        return null;
    }
}
```

#### Executing synchronous code as async

We can wrapped the synchronous method in a call to **await Task.Run**, which will wait for the call **without blocking
the current thread** from performing other work.

```csharp
public async Task<Patient?> GetPatientAndMedsAsync(int patientId)
{
    Patient? patient = null;
    try
    {
        patient = await Task.Run(() => _patientService.GetPatientInfo(patientId));
    }
    catch (Exception e) // now using Exception instead of AggregateException in the catch block.
    {
        Console.WriteLine($"Error loading patient. Message: {e.Message}");
    }
    if (patient != null)
    {
        patient = await ProcessPatientInfoAsync(patient);
        return patient;
    }
    else
    {
        return null;
    }
}
```

### Working with multiple background tasks

In the following code, which uses a **blocking WaitAll** call, will perform faster than making separate synchronous
calls to the three methods.

```csharp
public Patient LoadPatient(int patientId)
{
    var taskList = new List<Task>
    {
        LoadPatientInfoAsync(patientId),
        LoadProviderAsync(patientId),
        LoadMedicationsAsync(patientId)
    };
    Task.WaitAll(taskList.ToArray());
    _patient.Medications = _medications;
    _patient.PrimaryCareProvider = _provider;
    return _patient;
}
```

### Asynchronous programming best practices

- Do not use Thread.Sleep in async methods. If your code must wait for a fixed period,
  use await Task.Delay.
- Do not mix blocking code and asynchronous code. Use async calls through the call stack.
- Use Task.Run instead of Task.Factory.StartNew unless you need to pass additional parameters to one of the StartNew
  overloaded methods.
- Do not use async void. Your async methods should always return Task, Task<TResult>, ValueTask, or ValueTask<TResult>.
  The only exceptions are event handlers that have existing signatures that return void.

## Chapter 6: Parallel Programming Concepts

The Task Parallel Library (TPL) encompasses various .NET programming constructs, including:

- Parallel loops
- Parallel invocations
- PLINQ
- Task-based async programming

This chapter will delve deeper into the **System.Threading.Tasks.Parallel** members in the TPL and some additional
tasking concepts for handling **related tasks**.

In this chapter, you will learn the following:

- Getting started with the TPL
- Parallel loops in .NET
- Relationships between parallel tasks
- Common pitfalls with parallelism

### Getting started with the TPL

The TPL consists of the types that were added to the **System.Threading** and **System.Threading.Tasks** namespaces in
.NET Framework 4.0. The TPL provides features that make parallelism and concurrency simpler for .NET developers.
There is no need to manage the ThreadPool tasks in your code. The TPL handles thread management and automatically scales
the number of active threads based on processor capability and availability.

#### I/O-bound operations

When dealing with I/O-bound operations such as file operations, database calls, or web service calls, asynchronous
programming with Task objects and C# async/await operations are your best choice.

**I/O-bound operations are usually not suited to parallel operations**, but there are exceptions to every rule.
If you need to iterate through a set of folders and subfolders in the filesystem, a parallel loop can be well-suited for
this.
However, **it is important that none of the iterations of your loop attempt to access the same file in order to avoid
locking issues**.

#### CPU-bound operations

CPU-bound operations are not reliant on outside resources such as the filesystem, network, or the internet. They involve
**processing data in memory** within your application’s process.

These types of operations make sense for and **parallel loops** in particular, with a couple of exceptions.

If each iteration is not very CPU intensive, using the TPL is not worth the overhead it introduces. If the process is
very intensive, but there are very few objects to iterate over, consider using Parallel.Invoke instead of one of the
parallel loops, Parallel.For or Parallel.ForEach. Using parallel constructs for less CPU-intense operations can often
slow your code due to the overhead of using the TPL.

### Parallel loops in .NET

The parallel versions of the C# for and foreach loops, Parallel.For and Parallel.ForEach, are part of the
System.Threading.Tasks.Parallel namespace.

#### Basic Parallel.For loops

```csharp
public class FileData
{
    public List<FileInfo> FileInfoList { get; set; } = new();
    public long TotalSize { get; set; } = 0;
    public string LastWrittenFileName { get; set; } = "";
    public DateTime LastFileWriteTime { get; set; }
}

public static FileData GetInfoForFiles(string[] files)
{
    var results = new FileData();
    var fileInfos = new List<FileInfo>();
    long totalFileSize = 0;
    DateTime lastWriteTime = DateTime.MinValue;
    string lastFileWritten = "";
    object dateLock = new();
    Parallel.For(0, files.Length,
        index =>
        {
            FileInfo fi = new(files[index]);
            long size = fi.Length;
            DateTime lastWrite = fi.LastWriteTimeUtc;
            lock (dateLock)
            {
                if (lastWriteTime < lastWrite)
                {
                    lastWriteTime = lastWrite;
                    lastFileWritten = fi.Name;
                }
            }

            Interlocked.Add(ref totalFileSize, size);
            fileInfos.Add(fi);
        });
    results.FileInfoList = fileInfos;
    results.TotalSize = totalFileSize;
    results.LastFileWriteTime = lastWriteTime;
    results.LastWrittenFileName = lastFileWritten;
    return results;
}
```

#### Parallel loops with thread-local variables

The Parallel.For construct has an overload that will allow our code to keep a running subtotal of the total file size
for each thread participating in the loop. What that means is that we will only need to use Interlocked.Add when
aggregating the subtotal from each thread to totalFileSize.
This is accomplished by providing a thread-local variable to the loop. The subtotal in the following code is stored
discretely for each thread. So, if the loop has 200 iterations, but only 5 threads participate in the loop,
Interlocked.Add will only be called 5 times instead of 200 times without losing any thread safety:

```csharp
public static object GetInfoForFilesThreadLocal(string[] files)
{
    var results = new object();
    var fileInfos = new List<FileInfo>();
    long totalFileSize = 0;
    DateTime lastWriteTime = DateTime.MinValue;
    string lastFileWritten = "";
    object dateLock = new();

    Parallel.For<long>(0, files.Length, () => 0,
        (index, loop, subtotal) =>
        {
            FileInfo fi = new(files[index]);
            long size = fi.Length;
            DateTime lastWrite = fi.LastWriteTimeUtc;
            lock (dateLock)
            {
                if (lastWriteTime < lastWrite)
                {
                    lastWriteTime = lastWrite;
                    lastFileWritten = fi.Name;
                }
            }

            subtotal += size;
            fileInfos.Add(fi);
            return subtotal;
        },
        (runningTotal) => Interlocked.Add(ref
            totalFileSize, runningTotal)
    );
    results.FileInfoList = fileInfos;
    results.TotalSize = totalFileSize;
    results.LastFileWriteTime = lastWriteTime;
    results.LastWrittenFileName = lastFileWritten;
    return results;
}
```

To summarize the preceding changes, you will notice we are using the Parallel.For<long> generic method to indicate that
the subtotal thread-local variable should be long instead of int (the default type). The size is added to subtotal in
the first lambda expression without any locking expression. We now have to return subtotal, so the other iterations have
access to the data. Finally, we have added a final parameter to For with a lambda expression that adds each thread’s
runningTotal to totalFileSize using Interlocked.Add.

#### Simple Parallel.ForEach loops

```csharp
public static List<Bitmap> ConvertFilesToBitmaps(List<string> files)
{
    var result = new List<Bitmap>();
    Parallel.ForEach(files, file =>
    {
        FileInfo fi = new(file);
        string ext = fi.Extension.ToLower();
        if (ext == ".jpg" || ext == ".jpeg")
        {
            result.Add(ConvertJpgToBitmap(file));
        }
    });
    return result;
}
```

#### Cancel a Parallel.ForEachAsync loop

The Parallel.ForEachAsync is an **awaitable** version of Parallel.ForEach with an async lambda expression as its body.

```csharp
public static async Task<List<Bitmap>> ConvertFilesToBitmapsAsync(List<string> files,
    CancellationTokenSource cts)
{
    ParallelOptions po = new()
    {
        CancellationToken = cts.Token,
        MaxDegreeOfParallelism =
            Environment.ProcessorCount == 1
                ? 1
                : Environment.ProcessorCount - 1
    };
    var result = new List<Bitmap>();
    try
    {
        await Parallel.ForEachAsync(files, po, async
            (file, _cts) =>
        {
            FileInfo fi = new(file);
            string ext = fi.Extension.ToLower();
            if (ext == ".jpg" || ext == "jpeg")
            {
                result.Add(ConvertJpgToBitmap(file));
                await Task.Delay(2000, _cts);
            }
        });
    }
    catch (OperationCanceledException e)
    {
        MessageBox.Show(e.Message);
    }
    finally
    {
        cts.Dispose();
    }

    return result;
}
```

### Relationships between parallel tasks

#### Under the covers of Parallel.Invoke

```csharp
Parallel.Invoke(DoFirstAction, DoSectionAction);
```

This is what is happening behind the scenes:

```csharp
List<Task> taskList = new();
taskList.Add(Task.Run(DoFirstAction));
taskList.Add(Task.Run(DoSectionAction));
Task.WaitAll(taskList.ToArray()); // The calling method will block the current thread, waiting for the parallel tasks to complete.
```

if you don’t want to block the calling thread, there are a couple of options. First, let’s make a change to the second
example to use await:

```csharp
List<Task> taskList = new();
taskList.Add(Task.Run(DoFirstAction));
taskList.Add(Task.Run(DoSectionAction));
await Task.WhenAll(taskList.ToArray()); // By awaiting Task.WhenAll instead of using Task.WaitAll, 
                                        // we’re allowing the current thread to do other work while waiting for the two child tasks to finish processing in parallel.
```

To achieve the same result with Parallel.Invoke, we can wrap it in Task:

```csharp
await Task.Run(() => Parallel.Invoke(DoFirstTask, DoSecondTask));
```

The same technique can be used with Parallel.For to avoid blocking the calling thread while waiting for the loop to
complete.

#### Understanding parallel child tasks

```csharp
public class ParallelWork
{
    public void DoFirstItem()
    {
        Console.WriteLine("Starting DoFirstItem");
        Thread.SpinWait(1000000);
        Console.WriteLine("Finishing DoFirstItem");
    }

    public void DoSecondItem()
    {
        Console.WriteLine("Starting DoSecondItem");
        Thread.SpinWait(1000000);
        Console.WriteLine("Finishing DoSecondItem");
    }

    public void DoThirdItem()
    {
        Console.WriteLine("Starting DoThirdItem");
        Thread.SpinWait(1000000);
        Console.WriteLine("Finishing DoThirdItem");
    }

    public void DoAllWork()
    {
        Console.WriteLine("Starting DoAllWork");
        Task parentTask = Task.Factory.StartNew(() =>
        {
            var child1 = Task.Factory.StartNew(DoFirstItem);
            var child2 = Task.Factory.StartNew(DoSecondItem);
            var child3 = Task.Factory.StartNew(DoThirdItem);
        });
        parentTask.Wait();
        Console.WriteLine("Finishing DoAllWork");
    }

    public void DoAllWorkAttached()
    {
        Console.WriteLine("Starting DoAllWorkAttached");
        Task parentTask = Task.Factory.StartNew(() =>
        {
            var child1 = Task.Factory.StartNew
            (DoFirstItem, TaskCreationOptions
                .AttachedToParent);
            var child2 = Task.Factory.StartNew
            (DoSecondItem, TaskCreationOptions
                .AttachedToParent);
            var child3 = Task.Factory.StartNew
            (DoThirdItem, TaskCreationOptions
                .AttachedToParent);
        });
        parentTask.Wait();
        Console.WriteLine("Finishing DoAllWorkAttached");
    }
}

public static void Main()
{
    var parallelWork = new ParallelWork();
     parallelWork.DoAllWork();
    parallelWork.DoAllWorkAttached();
    Console.ReadKey();
}

//You can see by calling DoAllWorkAttached() method that even though we are not explicitly waiting for the child tasks, the parent task does not complete until its children do.
```

Now, suppose you have another parent that should not wait for its child tasks, regardless of whether they are started
with the TaskCreationOptions.AttachedToParent option. Let’s create a new method that can handle this scenario:

```csharp
public void DoAllWorkDenyAttach()
{
    Console.WriteLine("Starting DoAllWorkDenyAttach");
    Task parentTask = Task.Factory.StartNew(() =>
    {
        var child1 = Task.Factory.StartNew
        (DoFirstItem, TaskCreationOptions
            .AttachedToParent);
        var child2 = Task.Factory.StartNew
        (DoSecondItem, TaskCreationOptions
            .AttachedToParent);
        var child3 = Task.Factory.StartNew
        (DoThirdItem, TaskCreationOptions
            .AttachedToParent);
    }, TaskCreationOptions.DenyChildAttach);
    
    parentTask.Wait();
    Console.WriteLine("Finishing DoAllWork DenyAttach");
    
    // You can see that DenyChildAttach did override the AttachToParent option set
    // on each child task. The parent completed without waiting for the children, as it did when calling DoAllWork.
}
```

**TIP -** You may have noticed that we used Task.Factory.StartNew instead of Task.Run, even when we didn’t need to set
TaskCreationOption. **That is because Task.Run will prohibit any child tasks from attaching to a parent**.
If you used Task.Run for the parent task in the DoAllWorkAttached method, the parent would have completed first, as it
did in the other methods.

### Common pitfalls with parallelism

#### Parallelism is not guaranteed

#### Parallel loops are not always faster

If each loop iteration runs quickly, the overhead of adding parallelism can slow down your application.

#### Beware of blocking the UI thread

Remember that Parallel.For and Parallel.ForEach are blocking calls.

#### Thread safety

Do not make calls to .NET methods that are not thread-safe within parallel loops.

Limit the use of static .NET methods in parallel loops, even if they are marked as thread-safe. They
will not cause errors or problems with data consistency, but they can negatively impact the loop
performance. Even calls to Console.WriteLine should only be used for testing or demonstration
purposes. Do not use these in production code.

#### UI controls

In Windows client applications, do not try to access UI controls within parallel loops.

#### ThreadLocal data

Remember to take advantage of ThreadLocal variables in your parallel loops.

## Chapter 7: Task parallel library (TPL) and Dataflow

The Task Parallel Library (TPL) dataflow library contains building blocks to orchestrate asynchronous workflows in .NET.

This dataflow model promotes actor-based programming by providing in-process message passing for coarse-grained dataflow
and pipelining tasks.

The dataflow library can be useful when:

- processing large amounts of data in multiple stages
- your application receives data in a continuous stream (process data as it becomes available)

In this chapter, we will cover the following topics:

- Introducing the TPL Dataflow library
- Implementing the producer/consumer pattern
- Creating a data pipeline with multiple blocks
- Manipulating data from multiple data sources

### Introducing the TPL Dataflow library

#### Programming Model

The TPL Dataflow Library provides a foundation for message passing and parallelizing CPU-intensive and I/O-intensive
applications that have high throughput and low latency.
It also gives you explicit control over how data is buffered and moves around the system.
To better understand the dataflow programming model, consider an application that asynchronously loads images from disk
and creates a composite of those images.
Traditional programming models typically require that you use callbacks and synchronization objects, such as locks, to
coordinate tasks and access to shared data.
By using the dataflow programming model, you can create dataflow objects that process images as they are read from disk.
Under the dataflow model, you declare how data is handled when it becomes available, and also any dependencies between
data.
Because the runtime manages dependencies between data, you can often avoid the requirement to synchronize access to
shared data.
In addition, because the runtime schedules work based on the asynchronous arrival of data, dataflow can improve
responsiveness and throughput by efficiently managing the underlying threads.

#### Sources and Targets

The members of the dataflow library are part of the System.Threading.Tasks.Dataflow namespace.
The dataflow library is made up of foundational classes called **blocks**.

The dataflow library consists of three basic types of blocks:

- Source blocks: These blocks implement the ISourceBlock<TOutput> interface. A source block acts as a source of data and
  can be read from.
- Target blocks: This type of block implements the ITargetBlock<TInput> interface. A target block acts as a receiver of
  data and can be written to.
- Propagator blocks: These blocks act as both source and target. They implement the IPropagatorBlock<TInput, TOutput>
  interface. A propagator block acts as both a source block and a target block, and can be read from and written to.

#### Connecting Blocks

You can connect dataflow blocks to form pipelines, which are linear sequences of dataflow blocks, or networks, which are
graphs of dataflow blocks. A pipeline is one form of network. In a pipeline or network, sources asynchronously propagate
data to targets as that data becomes available.
The ISourceBlock<TOutput>.LinkTo method links a source dataflow block to a target block.The predefined dataflow block
types handle all thread-safety aspects of linking and unlinking.

#### Filtering

When you call the ISourceBlock<TOutput>.LinkTo method to link a source to a target, you can supply a delegate that
determines whether the target block accepts or rejects a message based on the value of that message.
This filtering mechanism is a useful way to guarantee that a dataflow block receives only certain values. For most of
the predefined dataflow block types, if a source block is connected to multiple target blocks, when a target block
rejects a message, the source offers that message to the next target.
The order in which a source offers messages to targets is defined by the source and can vary according to the type of
the source.
Most source block types stop offering a message after one target accepts that message. One exception to this rule is the
BroadcastBlock<T> class, which offers each message to all targets, even if some targets reject the message.

**TIP -** Because each predefined source dataflow block type **guarantees that messages are propagated out in the order
in which they are received**, every message must be read from the source block before the source block can process the
next message. Therefore, when you use filtering to connect multiple targets to a source, make sure that at least one
target block receives each message.
Otherwise, your application might **deadlock**.

#### Message Passing

The dataflow programming model is related to the concept of message passing, where independent components of a program
communicate with one another by sending messages.
One way to propagate messages among application components is to call the Post (synchronous) and SendAsync (
asynchronous) methods to send messages to target dataflow blocks, and the Receive, ReceiveAsync, and TryReceive methods
to receive messages from source blocks.
You can also use the Choose method to read from the first of the provided sources that has data available and perform
action on that data.

Source blocks offer data to target blocks by calling the ITargetBlock<TInput>.OfferMessage method. The target block
responds to an offered message in one of three ways: it can accept the message, decline the message, or postpone the
message. When the target accepts the message, the OfferMessage method returns Accepted. When the target declines the
message, the OfferMessage method returns Declined.
When the target requires that it no longer receives any messages from the source, OfferMessage returns
DecliningPermanently.
The predefined source block types do not offer messages to linked targets after such a return value is received, and
they automatically unlink from such targets.

When a target block postpones the message for later use, the OfferMessage method returns Postponed. A target block that
postpones a message can later call the ISourceBlock<TOutput>.ReserveMessage method to try to reserve the offered
message.
At this point, the message is either still available and can be used by the target block, or the message has been taken
by another target.
When the target block later requires the message or no longer needs the message, it calls the ISourceBlock<TOutput>
.ConsumeMessage or ReleaseReservation method, respectively.
Instead of reserving a postponed message, a target block can also use the ISourceBlock<TOutput>.ConsumeMessage method to
attempt to directly consume the postponed message.

#### Dataflow Block Completion

Dataflow blocks also support the concept of completion.
A dataflow block that is in the completed state does not perform any further work.
Each dataflow block has an associated System.Threading.Tasks.Task object, known as a **completion task**, that
represents the completion status of the block.
Because you can wait for a Task object to finish, by using completion tasks, you can wait for one or more terminal nodes
of a dataflow network to finish.

There are two ways to determine whether a dataflow block completed without error, encountered one or more errors, or was
canceled. The first way is to call the Task.Wait method on the completion task in a try-catch block.

```csharp
// Create an ActionBlock<int> object that prints its input
// and throws ArgumentOutOfRangeException if the input
// is less than zero.
var throwIfNegative = new ActionBlock<int>(n =>
{
   Console.WriteLine("n = {0}", n);
   if (n < 0)
   {
      throw new ArgumentOutOfRangeException();
   }
});

// Post values to the block.
throwIfNegative.Post(0);
throwIfNegative.Post(-1);
throwIfNegative.Post(1);
throwIfNegative.Post(-2);
throwIfNegative.Complete();

// Wait for completion in a try/catch block.
try
{
   throwIfNegative.Completion.Wait();
}
catch (AggregateException ae)
{
   // If an unhandled exception occurs during dataflow processing, all
   // exceptions are propagated through an AggregateException object.
   ae.Handle(e =>
   {
      Console.WriteLine("Encountered {0}: {1}",
         e.GetType().Name, e.Message);
      return true;
   });
}

/* Output:
n = 0
n = -1
Encountered ArgumentOutOfRangeException: Specified argument was out of the range
 of valid values.
*/
```

This example demonstrates the case in which an exception goes unhandled in the delegate of an execution dataflow block.
We recommend that you handle exceptions in the bodies of such blocks.
However, if you are unable to do so, the block behaves as though it was canceled and does not process incoming messages.

The second way to determine the completion status of a dataflow block is to use a continuation of the completion task,
or to use the asynchronous language features of C# and Visual Basic to asynchronously wait for the completion task. The
delegate that you provide to the Task.ContinueWith method takes a Task object that represents the antecedent task.
The following example resembles the previous one, except that it also uses the ContinueWith method to create a
continuation task that prints **the status of the overall dataflow operation**.

```csharp
// Create an ActionBlock<int> object that prints its input
// and throws ArgumentOutOfRangeException if the input
// is less than zero.
var throwIfNegative = new ActionBlock<int>(n =>
{
   Console.WriteLine("n = {0}", n);
   if (n < 0)
   {
      throw new ArgumentOutOfRangeException();
   }
});

// Create a continuation task that prints the overall
// task status to the console when the block finishes.
throwIfNegative.Completion.ContinueWith(task =>
{
   Console.WriteLine("The status of the completion task is '{0}'.",
      task.Status);
});

// Post values to the block.
throwIfNegative.Post(0);
throwIfNegative.Post(-1);
throwIfNegative.Post(1);
throwIfNegative.Post(-2);
throwIfNegative.Complete();

// Wait for completion in a try/catch block.
try
{
   throwIfNegative.Completion.Wait();
}
catch (AggregateException ae)
{
   // If an unhandled exception occurs during dataflow processing, all
   // exceptions are propagated through an AggregateException object.
   ae.Handle(e =>
   {
      Console.WriteLine("Encountered {0}: {1}",
         e.GetType().Name, e.Message);
      return true;
   });
}

/* Output:
n = 0
n = -1
The status of the completion task is 'Faulted'.
Encountered ArgumentOutOfRangeException: Specified argument was out of the range
 of valid values.
*/
```

#### Predefined Dataflow Block Types

##### Buffering Blocks

Buffering blocks **hold data** for use by data consumers. The TPL Dataflow Library provides three buffering block types:

- System.Threading.Tasks.Dataflow.BufferBlock<T>
- System.Threading.Tasks.Dataflow.BroadcastBlock<T>
- System.Threading.Tasks.Dataflow.WriteOnceBlock<T>

###### BufferBlock< T>

The BufferBlock<T> class represents a general-purpose asynchronous messaging structure. This class stores a first in,
first out **(FIFO) queue of messages** that can be written to by multiple sources or read from by multiple targets.
When a target receives a message from a BufferBlock<T> object, **that message is removed from the message queue**.
Therefore, although a BufferBlock<T> object can have multiple targets, **only one target will receive each message**.
The BufferBlock<T> class is useful when you want to pass multiple messages to another component, and that component must
receive each message.

**TIP -** The BufferBlock<T> class buffers messages and behaves as both a message source and a message target.

**TIP -** both Post and Receive methods block the current thread.

```csharp
// Create a BufferBlock<int> object.
var bufferBlock = new BufferBlock<int>();

// Post several messages to the block.
for (int i = 0; i < 3; i++)
{
   bufferBlock.Post(i);
}

// Receive the messages back from the block.
for (int i = 0; i < 3; i++)
{
   Console.WriteLine(bufferBlock.Receive());
}

/* Output:
   0
   1
   2
 */
```

###### BroadcastBlock< T>

The BroadcastBlock<T> class is useful when you must pass multiple messages to another component, but that component
needs only the most recent value.
This class is also useful when you want to broadcast a message to multiple components.

```csharp
// Create a BroadcastBlock<double> object.
var broadcastBlock = new BroadcastBlock<double>(null);

// Post a message to the block.
broadcastBlock.Post(2.2);
broadcastBlock.Post(Math.PI);

// Receive the messages back from the block several times.
for (int i = 0; i < 3; i++)
{
   Console.WriteLine(broadcastBlock.Receive());
}

/* Output:
   3.14159265358979
   3.14159265358979
   3.14159265358979
 */
```

###### WriteOnceBlock< T>

The WriteOnceBlock<T> class resembles the BroadcastBlock<T> class, except that a WriteOnceBlock<T> object can be written
to one time only.
You can think of WriteOnceBlock<T> as being similar to the C# readonly keyword, except that a WriteOnceBlock<T> object
becomes immutable after it receives a value instead of at construction.
Like the BroadcastBlock<T> class, when a target receives a message from a WriteOnceBlock<T> object, that message is not
removed from that object. Therefore, multiple targets receive a copy of the message.
The WriteOnceBlock<T> class is useful when you want to propagate only the first of multiple messages.

```csharp
// Create a WriteOnceBlock<string> object.
var writeOnceBlock = new WriteOnceBlock<string>(null);

// Post several messages to the block in parallel. The first
// message to be received is written to the block.
// Subsequent messages are discarded.
Parallel.Invoke(
   () => writeOnceBlock.Post("Message 1"),
   () => writeOnceBlock.Post("Message 2"),
   () => writeOnceBlock.Post("Message 3"));

// Receive the message from the block.
Console.WriteLine(writeOnceBlock.Receive());

/* Sample output:
   Message 2
 */
```

##### Execution Blocks

Execution blocks call a user-provided delegate for each piece of received data. The TPL Dataflow Library provides three
execution block types:

- ActionBlock< TInput >
- System.Threading.Tasks.Dataflow.TransformBlock<TInput,TOutput>
- System.Threading.Tasks.Dataflow.TransformManyBlock<TInput,TOutput>

###### ActionBlock< T>

The ActionBlock<TInput> class **is a target block** that calls a delegate when it receives data.
Think of a ActionBlock<TInput> object as a delegate that **runs asynchronously when data becomes available**.
The delegate that you provide to an ActionBlock<TInput> object can be of type Action<T> or type System.Func<TInput,
Task>.
When you use an ActionBlock<TInput> object with Action<T>, processing of each input element is considered completed when
the delegate returns.
When you use an ActionBlock<TInput> object with System.Func<TInput, Task>, processing of each input element is
considered completed only when the returned Task object is completed.
By using these two mechanisms, you can use ActionBlock<TInput> for both synchronous and asynchronous processing of each
input element.

```csharp
// Create an ActionBlock<int> object that prints values
// to the console.
var actionBlock = new ActionBlock<int>(n =>
{
    Thread.Sleep(1000);
    Console.WriteLine(n);
});

// Post several messages to the block.
for (int i = 0; i < 3; i++)
{
   actionBlock.Post(i * 10);
}

Console.WriteLine("Message production finished.");

// Set the block to the completed state and wait for all
// tasks to finish.
// Signals to the dataflow block that it shouldn't accept
// or produce any more messages and shouldn't consume any more postponed messages.
actionBlock.Complete();

actionBlock.Completion.Wait();

/* Output:
   0
   10
   20
 */
```

###### TransformBlock<TInput, TOutput>

The TransformBlock<TInput,TOutput> class resembles the ActionBlock<TInput> class, except that it acts as both a source
and as a target.
The delegate that you pass to a TransformBlock<TInput,TOutput> object returns a value of type TOutput.
The delegate that you provide to a TransformBlock<TInput,TOutput> object can be of type System.Func<TInput, TOutput> or
type System.Func<TInput, Task<TOutput>>.
When you use a TransformBlock<TInput,TOutput> object with System.Func<TInput, TOutput>, processing of each input element
is considered completed when the delegate returns.
When you use a TransformBlock<TInput,TOutput> object used with System.Func<TInput, Task<TOutput>>, processing of each
input element is considered completed only when the returned Task<TResult> object is completed.
As with ActionBlock<TInput>, by using these two mechanisms, you can use TransformBlock<TInput,TOutput> for both
synchronous and asynchronous processing of each input element.

```csharp
// Create a TransformBlock<int, double> object that
// computes the square root of its input.
var transformBlock = new TransformBlock<int, double>(n => Math.Sqrt(n));

// Post several messages to the block.
transformBlock.Post(10);
transformBlock.Post(20);
transformBlock.Post(30);

// Read the output messages from the block.
for (int i = 0; i < 3; i++)
{
   Console.WriteLine(transformBlock.Receive());
}

/* Output:
   3.16227766016838
   4.47213595499958
   5.47722557505166
 */
```

###### TransformManyBlock<TInput, TOutput>

The TransformManyBlock<TInput,TOutput> class resembles the TransformBlock<TInput,TOutput> class, except that
TransformManyBlock<TInput,TOutput> produces zero or more output values for each input value, instead of only one output
value for each input value. The delegate that you provide to a TransformManyBlock<TInput,TOutput> object can be of type
System.Func<TInput, IEnumerable<TOutput>> or type System.Func<TInput, Task<IEnumerable<TOutput>>>.
When you use a TransformManyBlock<TInput,TOutput> object with System.Func<TInput, IEnumerable<TOutput>>, processing of
each input element is considered completed when the delegate returns.
When you use a TransformManyBlock<TInput,TOutput> object with System.Func<TInput, Task<IEnumerable<TOutput>>>,
processing of each input element is considered complete only when the returned System.Threading.Tasks.Task<
IEnumerable<TOutput>> object is completed.

```csharp
// Create a TransformManyBlock<string, char> object that splits
// a string into its individual characters.
var transformManyBlock = new TransformManyBlock<string, char>(
   s => s.ToCharArray());

// Post two messages to the first block.
transformManyBlock.Post("Hello");
transformManyBlock.Post("World");

// Receive all output values from the block.
for (int i = 0; i < ("Hello" + "World").Length; i++)
{
   Console.WriteLine(transformManyBlock.Receive());
}

/* Output:
   H
   e
   l
   l
   o
   W
   o
   r
   l
   d
 */
```

##### Degree of Parallelism

Every ActionBlock<TInput>, TransformBlock<TInput,TOutput>, and TransformManyBlock<TInput,TOutput> object buffers input
messages until the block is ready to process them.
By default, these classes process messages in the order in which they are received, one message at a time. You can also
specify the degree of parallelism to enable ActionBlock<TInput>, TransformBlock<TInput,TOutput> and TransformManyBlock<
TInput,TOutput> objects to process multiple messages concurrently.

##### Grouping Blocks

Grouping blocks combine data from one or more sources and under various constraints. The TPL Dataflow Library provides
three join block types:

- BatchBlock< T>
- JoinBlock<T1, T2>
- BatchedJoinBlock<T1, T2>.

###### BatchBlock< T>

The BatchBlock<T> class combines sets of input data, which are known as batches, into arrays of output data. You specify
the size of each batch when you create a BatchBlock<T> object.
When the BatchBlock<T> object receives the specified count of input elements, it asynchronously propagates out an array
that contains those elements.
If a BatchBlock<T> object is set to the completed state but does not contain enough elements to form a batch, it
propagates out a final array that contains the remaining input elements.

The BatchBlock<T> class operates in either greedy or non-greedy mode. In greedy mode, which is the default, a
BatchBlock<T> object accepts every message that it is offered and propagates out an array after it receives the
specified count of elements.
In non-greedy mode, a BatchBlock<T> object postpones all incoming messages until enough sources have offered messages to
the block to form a batch.
Greedy mode typically performs better than non-greedy mode because it requires less processing overhead.
However, you can use non-greedy mode when you must coordinate consumption from multiple sources in an atomic fashion.
Specify non-greedy mode by setting Greedy to False in the dataflowBlockOptions parameter in the BatchBlock<T>
constructor.

```csharp
// Create a BatchBlock<int> object that holds ten
// elements per batch.
var batchBlock = new BatchBlock<int>(10);

// Post several values to the block.
for (int i = 0; i < 13; i++)
{
   batchBlock.Post(i);
}

// Print the sum of both batches.

Console.WriteLine("The sum of the elements in batch 1 is {0}.",
   batchBlock.Receive().Count());

// Set the block to the completed state. This causes
// the block to propagate out any remaining
// values as a final batch.
batchBlock.Complete();

Console.WriteLine("The block is set to the completed state.");

Console.WriteLine("The sum of the elements in batch 2 is {0}.",
   batchBlock.Receive().Count());

/* Output:
   The count of the elements in batch 1 is 10.
   The block is set to the completed state.
   The count of the elements in batch 2 is 3.
 */
```

###### JoinBlock<T1, T2, ...>

Provides a dataflow block that joins across multiple dataflow sources, not necessarily of the same type, waiting for one
item to arrive for each type before they're all released together as a tuple consisting of one item per type.

The JoinBlock<T1,T2> and JoinBlock<T1,T2,T3> classes collect input elements and propagate out System.Tuple<T1,T2> or
System.Tuple<T1,T2,T3> objects that contain those elements.
The JoinBlock<T1,T2> and JoinBlock<T1,T2,T3> classes do not inherit from ITargetBlock<TInput>.
Instead, they provide properties, Target1, Target2, and Target3, that implement ITargetBlock<TInput>.

Like BatchBlock<T>, JoinBlock<T1,T2> and JoinBlock<T1,T2,T3> operate in either greedy or non-greedy mode. In greedy
mode, which is the default, a JoinBlock<T1,T2> or JoinBlock<T1,T2,T3> object accepts every message that it is offered
and propagates out a tuple after each of its targets receives at least one message. In non-greedy mode, a JoinBlock<
T1,T2> or JoinBlock<T1,T2,T3> object postpones all incoming messages until all targets have been offered the data that
is required to create a tuple.
At this point, the block engages in a two-phase commit protocol to atomically retrieve all required items from the
sources.
This postponement makes it possible for another entity to consume the data in the meantime, to allow the overall system
to make forward progress.

```csharp
using System;
using System.Threading;
using System.Threading.Tasks.Dataflow;

// Demonstrates how to use non-greedy join blocks to distribute
// resources among a dataflow network.
class Program
{
   // Represents a resource. A derived class might represent
   // a limited resource such as a memory, network, or I/O
   // device.
   abstract class Resource
   {
   }

   // Represents a memory resource. For brevity, the details of
   // this class are omitted.
   class MemoryResource : Resource
   {
   }

   // Represents a network resource. For brevity, the details of
   // this class are omitted.
   class NetworkResource : Resource
   {
   }

   // Represents a file resource. For brevity, the details of
   // this class are omitted.
   class FileResource : Resource
   {
   }

   static void Main(string[] args)
   {
      // Create three BufferBlock<T> objects. Each object holds a different
      // type of resource.
      var networkResources = new BufferBlock<NetworkResource>();
      var fileResources = new BufferBlock<FileResource>();
      var memoryResources = new BufferBlock<MemoryResource>();

      // Create two non-greedy JoinBlock<T1, T2> objects.
      // The first join works with network and memory resources;
      // the second pool works with file and memory resources.

      var joinNetworkAndMemoryResources =
         new JoinBlock<NetworkResource, MemoryResource>(
            new GroupingDataflowBlockOptions
            {
               Greedy = false
            });

      var joinFileAndMemoryResources =
         new JoinBlock<FileResource, MemoryResource>(
            new GroupingDataflowBlockOptions
            {
               Greedy = false
            });

      // Create two ActionBlock<T> objects.
      // The first block acts on a network resource and a memory resource.
      // The second block acts on a file resource and a memory resource.

      var networkMemoryAction =
         new ActionBlock<Tuple<NetworkResource, MemoryResource>>(
            data =>
            {
               // Perform some action on the resources.

               // Print a message.
               Console.WriteLine("Network worker: using resources...");

               // Simulate a lengthy operation that uses the resources.
               Thread.Sleep(new Random().Next(500, 2000));

               // Print a message.
               Console.WriteLine("Network worker: finished using resources...");

               // Release the resources back to their respective pools.
               networkResources.Post(data.Item1);
               memoryResources.Post(data.Item2);
            });

      var fileMemoryAction =
         new ActionBlock<Tuple<FileResource, MemoryResource>>(
            data =>
            {
               // Perform some action on the resources.

               // Print a message.
               Console.WriteLine("File worker: using resources...");

               // Simulate a lengthy operation that uses the resources.
               Thread.Sleep(new Random().Next(500, 2000));

               // Print a message.
               Console.WriteLine("File worker: finished using resources...");

               // Release the resources back to their respective pools.
               fileResources.Post(data.Item1);
               memoryResources.Post(data.Item2);
            });

      // Link the resource pools to the JoinBlock<T1, T2> objects.
      // Because these join blocks operate in non-greedy mode, they do not
      // take the resource from a pool until all resources are available from
      // all pools.

      networkResources.LinkTo(joinNetworkAndMemoryResources.Target1);
      memoryResources.LinkTo(joinNetworkAndMemoryResources.Target2);

      fileResources.LinkTo(joinFileAndMemoryResources.Target1);
      memoryResources.LinkTo(joinFileAndMemoryResources.Target2);

      // Link the JoinBlock<T1, T2> objects to the ActionBlock<T> objects.

      joinNetworkAndMemoryResources.LinkTo(networkMemoryAction);
      joinFileAndMemoryResources.LinkTo(fileMemoryAction);

      // Populate the resource pools. In this example, network and
      // file resources are more abundant than memory resources.

      networkResources.Post(new NetworkResource());
      networkResources.Post(new NetworkResource());
      networkResources.Post(new NetworkResource());

      memoryResources.Post(new MemoryResource());

      fileResources.Post(new FileResource());
      fileResources.Post(new FileResource());
      fileResources.Post(new FileResource());

      // Allow data to flow through the network for several seconds.
      Thread.Sleep(10000);
   }
}

/* Sample output:
File worker: using resources...
File worker: finished using resources...
Network worker: using resources...
Network worker: finished using resources...
File worker: using resources...
File worker: finished using resources...
Network worker: using resources...
Network worker: finished using resources...
File worker: using resources...
File worker: finished using resources...
File worker: using resources...
File worker: finished using resources...
Network worker: using resources...
Network worker: finished using resources...
Network worker: using resources...
Network worker: finished using resources...
File worker: using resources...
*/
```

To enable efficient use of the shared pool of MemoryResource objects, this example specifies a
GroupingDataflowBlockOptions object that has the Greedy property set to False to create JoinBlock<T1,T2> objects that
act in non-greedy mode.
A non-greedy join block postpones all incoming messages until one is available from each source.
If any of the postponed messages were accepted by another block, the join block restarts the process.
Non-greedy mode enables join blocks that share one or more source blocks to make forward progress as the other blocks
wait for data.
In this example, if a MemoryResource object is added to the memoryResources pool, the first join block to receive its
second data source can make forward progress.
If this example were to use greedy mode, which is the default, one join block might take the MemoryResource object and
wait for the second resource to become available.
However, if the other join block has its second data source available, it cannot make forward progress because the
MemoryResource object has been taken by the other join block.

**Robust Programming**

The use of non-greedy joins can also help you prevent deadlock in your application. In a software application, deadlock
occurs when two or more processes each hold a resource and mutually wait for another process to release some other
resource.
Consider an application that defines two JoinBlock<T1,T2> objects. **Both objects each read data from two shared source
blocks**.
In greedy mode, if one join block reads from the first source and the second join block reads from the second source,
the application might deadlock because both join blocks mutually wait for the other to release its resource.
In non-greedy mode, each join block reads from its sources only when all data is available, and therefore, the risk of
deadlock is eliminated.

###### BatchedJoinBlock<T1, T2, ...>

The BatchedJoinBlock<T1,T2> and BatchedJoinBlock<T1,T2,T3> classes collect batches of input elements and propagate out
System.Tuple(IList(T1), IList(T2)) or System.Tuple(IList(T1), IList(T2), IList(T3)) objects that contain those elements.
Think of BatchedJoinBlock<T1,T2> as a combination of BatchBlock<T> and JoinBlock<T1,T2>.
Specify the size of each batch when you create a BatchedJoinBlock<T1,T2> object.
BatchedJoinBlock<T1,T2> also provides properties, Target1 and Target2, that implement ITargetBlock<TInput>.
When the specified count of input elements are received from across all targets, the BatchedJoinBlock<T1,T2> object
asynchronously propagates out a System.Tuple(IList(T1), IList(T2)) object that contains those elements.

```csharp
// For demonstration, create a Func<int, int> that
// returns its argument, or throws ArgumentOutOfRangeException
// if the argument is less than zero.
Func<int, int> DoWork = n =>
{
   if (n < 0)
      throw new ArgumentOutOfRangeException();
   return n;
};

// Create a BatchedJoinBlock<int, Exception> object that holds
// seven elements per batch.
var batchedJoinBlock = new BatchedJoinBlock<int, Exception>(7);

// Post several items to the block.
foreach (int i in new int[] { 5, 6, -7, -22, 13, 55, 0 })
{
   try
   {
      // Post the result of the worker to the
      // first target of the block.
      batchedJoinBlock.Target1.Post(DoWork(i));
   }
   catch (ArgumentOutOfRangeException e)
   {
      // If an error occurred, post the Exception to the
      // second target of the block.
      batchedJoinBlock.Target2.Post(e);
   }
}

// Read the results from the block.
var results = batchedJoinBlock.Receive();

// Print the results to the console.

// Print the results.
foreach (int n in results.Item1)
{
   Console.WriteLine(n);
}
// Print failures.
foreach (Exception e in results.Item2)
{
   Console.WriteLine(e.Message);
}

/* Output:
   5
   6
   13
   55
   0
   Specified argument was out of the range of valid values.
   Specified argument was out of the range of valid values.
 */
```

##### Configuring Dataflow Block Behavior

You can enable additional options by providing a System.Threading.Tasks.Dataflow.DataflowBlockOptions object to the
constructor of dataflow block types.
These options control behavior such the scheduler that manages the underlying task and the degree of parallelism. The
DataflowBlockOptions also has derived types that specify behavior that is specific to certain dataflow block types.

###### Specifying the Task Scheduler

To read more
visit [How to: Specify a Task Scheduler in a Dataflow Block](https://learn.microsoft.com/en-us/dotnet/standard/parallel-programming/how-to-specify-a-task-scheduler-in-a-dataflow-block)

###### Specifying the Degree of Parallelism

The default maximum degree of parallelism is 1 which causes the dataflow block to process messages **serially**.

By default, each predefined dataflow block propagates out messages in the order in which the messages are received.
Although multiple messages are processed simultaneously when you specify a maximum degree of parallelism that is greater
than 1, they are still propagated out in the order in which they are received.

Because the MaxDegreeOfParallelism property represents the maximum degree of parallelism, the dataflow block might
execute with a lesser degree of parallelism than you specify.
The dataflow block can use a lesser degree of parallelism to meet its functional requirements or to account for a lack
of available system resources.
A dataflow block never chooses a greater degree of parallelism than you specify.

To read more
visit [Specifying the Degree of Parallelism](https://learn.microsoft.com/en-us/dotnet/standard/parallel-programming/how-to-specify-the-degree-of-parallelism-in-a-dataflow-block)

###### Specifying the Number of Messages per Task

The predefined dataflow block types use tasks to process multiple input elements. This helps minimize the number of task
objects that are required to process data, which enables applications to run more efficiently.
However, when the tasks from one set of dataflow blocks are processing data, the tasks from other dataflow blocks might
need to wait for processing time by queuing messages.
To enable better fairness among dataflow tasks, set the MaxMessagesPerTask property.
When MaxMessagesPerTask is set to DataflowBlockOptions.Unbounded, which is the default, the task used by a dataflow
block processes as many messages as are available.
When MaxMessagesPerTask is set to a value other than Unbounded, the dataflow block processes at most this number of
messages per Task object.
Although setting the MaxMessagesPerTask property can increase fairness among tasks, it can cause the system to create
more tasks than are necessary, which can decrease performance.

###### Enabling Cancellation

The TPL provides a mechanism that enables tasks to coordinate cancellation in a cooperative manner.
To enable dataflow blocks to participate in this cancellation mechanism, set the CancellationToken property.
When this CancellationToken object is set to the canceled state, all dataflow blocks that monitor this token finish
execution of their current item but do not start processing subsequent items.
These dataflow blocks also clear any buffered messages, release connections to any source and target blocks, and
transition to the canceled state.
By transitioning to the canceled state, the Completion property has the Status property set to Canceled, unless an
exception occurred during processing.
In that case, Status is set to Faulted.

###### Specifying Greedy Versus Non-Greedy Behavior

Several grouping dataflow block types can operate in either greedy or non-greedy mode. By default, the predefined
dataflow block types operate in greedy mode.

For join block types such as JoinBlock<T1,T2>, greedy mode means that the block immediately accepts data even if the
corresponding data with which to join is not yet available.
Non-greedy mode means that the block postpones all incoming messages until one is available on each of its targets to
complete the join.
If any of the postponed messages are no longer available, the join block releases all postponed messages and restarts
the process.
For the BatchBlock<T> class, greedy and non-greedy behavior is similar, except that under non-greedy mode, a
BatchBlock<T> object postpones all incoming messages until enough are available from distinct sources to complete a
batch.

###### Unlink Dataflow Blocks

```csharp
using System;
using System.Threading;
using System.Threading.Tasks.Dataflow;

// Demonstrates how to unlink dataflow blocks.
class DataflowReceiveAny
{
   // Receives the value from the first provided source that has
   // a message.
   public static T ReceiveFromAny<T>(params ISourceBlock<T>[] sources)
   {
      // Create a WriteOnceBlock<T> object and link it to each source block.
      var writeOnceBlock = new WriteOnceBlock<T>(e => e);
      foreach (var source in sources)
      {
         // Setting MaxMessages to one instructs
         // the source block to unlink from the WriteOnceBlock<T> object
         // after offering the WriteOnceBlock<T> object one message.
         source.LinkTo(writeOnceBlock, new DataflowLinkOptions { MaxMessages = 1 });
      }
      // Return the first value that is offered to the WriteOnceBlock object.
      return writeOnceBlock.Receive();
   }

   // Demonstrates a function that takes several seconds to produce a result.
   static int TrySolution(int n, CancellationToken ct)
   {
      // Simulate a lengthy operation that completes within three seconds
      // or when the provided CancellationToken object is cancelled.
      SpinWait.SpinUntil(() => ct.IsCancellationRequested,
         new Random().Next(3000));

      // Return a value.
      return n + 42;
   }

   static void Main(string[] args)
   {
      // Create a shared CancellationTokenSource object to enable the
      // TrySolution method to be cancelled.
      var cts = new CancellationTokenSource();

      // Create three TransformBlock<int, int> objects.
      // Each TransformBlock<int, int> object calls the TrySolution method.
      Func<int, int> action = n => TrySolution(n, cts.Token);
      var trySolution1 = new TransformBlock<int, int>(action);
      var trySolution2 = new TransformBlock<int, int>(action);
      var trySolution3 = new TransformBlock<int, int>(action);

      // Post data to each TransformBlock<int, int> object.
      trySolution1.Post(11);
      trySolution2.Post(21);
      trySolution3.Post(31);

      // Call the ReceiveFromAny<T> method to receive the result from the
      // first TransformBlock<int, int> object to finish.
      int result = ReceiveFromAny(trySolution1, trySolution2, trySolution3);

      // Cancel all calls to TrySolution that are still active.
      cts.Cancel();

      // Print the result to the console.
      Console.WriteLine("The solution is {0}.", result);

      cts.Dispose();
   }
}

/* Sample output:
The solution is 53.
*/
```

Because the WriteOnceBlock<T> class accepts only the first message that it is offered, the ReceiveFromAny(T) method
produces its result by calling the Receive method.
This produces the first message that is offered to the WriteOnceBlock<T> object.
The LinkTo method has an overloaded version that takes an DataflowLinkOptions object with a MaxMessages property that,
when it is set to 1, instructs the source block to unlink from the target after the target receives one message from the
source.

###### Cancel a Dataflow Block

This example sets the CancellationToken property when it constructs the members of the pipeline.
Because the CancellationToken property permanently cancels dataflow block execution, the whole pipeline must be
recreated after the user cancels the operation and then wants to add more work items to the pipeline.

```csharp
var cancellationSource = new CancellationTokenSource();

// Create the first node in the pipeline.
var startWork = new TransformBlock<WorkItem, WorkItem>(workItem =>
    {
        // Perform some work.
    },
    new ExecutionDataflowBlockOptions
    {
        CancellationToken = cancellationSource.Token
    });
```

## Chapter 9: Working with Concurrent Collections in .NET

In this chapter, we will do the following:

- Using BlockingCollection
- Using ConcurrentBag
- Using ConcurrentDictionary
- Using ConcurrentQueue
- Using ConcurrentStack

### Using BlockingCollection

the BlockingCollection<T> was created to be an implementation of the producer/consumer pattern for .NET.

#### BlockingCollection details

- it can be swapped to replace List<T>. The difference with BlockingCollection< T> is that calling Add() to add an item
  will **block the current thread** if another read or write operation is in process.
- The Take() and TryTake() methods will **take and remove the first remaining item** that was added to the collection.
  This is because the default underlying collection type within BlockingCollection< T> is **ConcurrentQueue< T>**.
- Alternatively, you can specify that the collection uses ConcurrentStack< T>, ConcurrentBag< T>, or any collection that
  implements the IProducerConsumerCollection< T> interface.

```csharp
var itemCollection = new BlockingCollection<string>(new
ConcurrentStack<string>(), 100);
```

- If your application needs to iterate over the items in BlockingCollection<T>, the GetConsumingEnumerable() method can
  be used in a for or foreach loop. However, keep in mind that this iteration over the collection is also removing
  items, and it will complete the collection if the enumeration continues until the collection is empty. This is the
  consuming part of the GetConsumingEnumerable() method name.

### Using ConcurrentBag

### Using ConcurrentDictionary

### Using ConcurrentQueue

### Using ConcurrentStack

# Part 3: Advanced Concurrency Concepts

This part contains the following chapters:

- Chapter 11, Canceling Asynchronous Work
- Chapter 12, Unit Testing Async, Concurrent, and Parallel Code

## Chapter 11: Canceling Asynchronous Work

The methods in this chapter will provide alternative ways to cancel background operations using callbacks, polling, and
wait handles.
You will gain a deeper understanding of how to safely cancel asynchronous work with a variety of methods using some
practical scenarios.

In this chapter, you will learn about the following topics:

- Canceling managed threads
- Canceling parallel work
- Discovering patterns for thread cancellation
- Handling multiple cancelation sources

### Canceling managed threads

Canceling asynchronous work in .NET is based on the use of a cancellation token.
A token is a simple object that is used to signal that a cancellation request has been made to another thread.
The CancellationTokenSource object manages these requests and contains a token.

A CancellationTokenSource instance has a Token property to access the CancellationToken property and pass it to one or
more asynchronous operations.
The request to cancel can only be made from the CancellationTokenSource object.
The CancellationToken property provided to the other operations receives the signal to cancel but cannot initiate a
cancellation.

It is important to understand that cancellation is not forced on the listening code.
The asynchronous code that receives a cancellation request must determine whether it can currently cancel its work.
It might decide to immediately cancel, cancel after finishing some intermediate tasks, or finish its work and ignore the
request.
There can be valid reasons why a routine will ignore a request to cancel.
It is possible that the work is almost complete or that canceling in the current state will cause some data corruption.
The decision to cancel must be mutual between the requester and the listener.

```csharp

public static void Main(string[] args)
{
    CancelThread();
    Console.ReadKey();
}

private static void ProcessText(object? cancelToken)
{
    var token = cancelToken as CancellationToken?;
    string text = "";
    for (int x = 0; x < 75000; x++)
    {
        if (token != null && token.Value.IsCancellationRequested)
        {
            Console.WriteLine($"Cancellation request received. String value: {text}");
            break;
        }
        text += x + " ";
        Thread.Sleep(500);
    }
}

private static void CancelThread()
{
    using CancellationTokenSource tokenSource = new();
    Console.WriteLine("Starting operation.");
    ThreadPool.QueueUserWorkItem(new WaitCallback(ManagedThreadsExample.ProcessText), tokenSource.Token);
    Thread.Sleep(5000);
    Console.WriteLine("Requesting cancellation.");
    tokenSource.Cancel();
    Console.WriteLine("Cancellation requested.");
}
```

### Canceling parallel work

#### Canceling a parallel loop

- First, we are setting token.Value to the CancellationToken property of a ParallelOptions object. These options are
  passed as the third parameter to the Parallel.For method.
- The second major difference is that we handle the cancellation request by catching an OperationCanceledException type.
  This exception type will be thrown when our other code in Program.cs requests a cancellation.

```csharp
public static void Main(string[] args)
{
    CancelParallelFor();
    Console.ReadKey();
}

static void ProcessTextParallel(object? cancelToken)
{
    var token = cancelToken as CancellationToken?;
    if (token == null) return;
    string text = "";
    ParallelOptions options = new()
    {
        CancellationToken = token.Value,
        MaxDegreeOfParallelism = Environment.ProcessorCount
    };
    try
    {
        Parallel.For(0, 75000, options, (x) =>
        {
            text += x + " ";
            Thread.Sleep(500);
        });
    }
    catch (OperationCanceledException e)
    {
        Console.WriteLine($"Text value: {text}.{Environment.NewLine} Exception encountered: {e.Message}");
    }
}

static void CancelParallelFor()
{
    using CancellationTokenSource tokenSource = new();
    Console.WriteLine("Press a key to start, then press 'x' to send cancellation.");
    Console.ReadKey();
    Task.Run(() =>
    {
        if (Console.ReadKey().KeyChar == 'x')
            tokenSource.Cancel();
        Console.WriteLine();
        Console.WriteLine("press a key");
    });
    ManagedThreadsExample.ProcessTextParallel(tokenSource.Token);
}
```

#### Canceling a PLINQ query

### Discovering patterns for thread cancellation

So far, we have seen examples of managing cancellation requests by either handling the **OperationCanceledException**
type or checking the value of **IsCancellationRequested**.

The pattern of checking IsCancellationRequested, usually inside a loop, is called **polling**.

The second pattern we will examine is **receiving the notification** by registering a **callback method**.

The final pattern that we will cover in this section is **listening to cancellation requests with wait handles** using
ManualResetEvent or ManualResetEventSlim

#### Canceling with polling

In this section, we will create another example that uses polling to cancel a background task.

```csharp
public class Sample1
{
    public void Run()
    {
        Console.WriteLine("Hello, World! Press a key to start, then press 'x' to cancel.");
        Console.ReadKey();
        CancelWithPolling();
    }

    static void CancelWithPolling()
    {
        using CancellationTokenSource tokenSource = new();
        Task.Run(() => FindSmallXValues(GeneratePoints(1000000), tokenSource.Token), tokenSource.Token);
        if (Console.ReadKey(true).KeyChar == 'x')
        {
            tokenSource.Cancel();
        }
    }

    static void FindSmallXValues(List<Point>
        points, CancellationToken token)
    {
        foreach (Point point in points)
        {
            if (point.X < 50)
            {
                Console.WriteLine($"Point with small X coordinate found.Value: {point.X} ");
            }

            if (token.IsCancellationRequested)
            {
                break;
            }

            Thread.SpinWait(5000);
        }
    }

    private static List<Point> GeneratePoints(int count)
    {
        var rand = new Random();
        var points = new List<Point>();
        for (int i = 0; i <= count; i++)
        {
            points.Add(new Point(rand.Next(1, count * 2),
                100));
        }

        return points;
    }
}
```

#### Canceling with callbacks

#### Canceling with wait handles

```csharp
public class Sample
{
    private static ManualResetEventSlim resetEvent = new(false);

    public async Task Run()
    {
        await CancelWithResetEvent();
        Console.ReadKey();
    }


    static async Task CancelWithResetEvent()
    {
        using CancellationTokenSource tokenSource = new();
        var numbers = Enumerable.Range(0, 100000);
        _ = Task.Run(() => ProcessNumbers(numbers, tokenSource.Token), tokenSource.Token);
        Console.WriteLine("Use x to cancel, p to pause, or s to start or resume,");
        Console.WriteLine("Use any other key to quit the program.");
        bool running = true;
        while (running)
        {
            char key = Console.ReadKey(true).KeyChar;
            switch (key)
            {
                case 'x':
                    tokenSource.Cancel();
                    break;
                case 'p':
                    resetEvent.Reset();
                    break;
                case 's':
                    resetEvent.Set();
                    break;
                default:
                    running = false;
                    break;
            }

            await Task.Delay(100, tokenSource.Token);
        }
    }

    static void ProcessNumbers(IEnumerable<int> numbers, CancellationToken token)
    {
        foreach (var number in numbers)
        {
            if (token.IsCancellationRequested)
            {
                Console.WriteLine("Cancel requested");
                token.ThrowIfCancellationRequested();
            }

            try
            {
                resetEvent.Wait(token);
            }
            catch (OperationCanceledException)
            {
                Console.WriteLine("Operation canceled.");
                break;
            }

            if (number % 2 == 0)
                Console.WriteLine($"Found even number:{number} ");
            Thread.Sleep(500);
        }
    }
}
```

### Handling multiple cancellation sources

```csharp
public class Sample
{
    public void Run()
    {
        CancellationTokenSource tokenSource = new();
        CancelWithMultipleTokens(tokenSource.Token);
    }
    
    static void CancelWithMultipleTokens(CancellationToken parentToken)
    {
        using CancellationTokenSource tokenSource = new();
        using CancellationTokenSource combinedSource = CancellationTokenSource
            .CreateLinkedTokenSource(parentToken, tokenSource.Token);
        CancelWithPolling(combinedSource);
        Thread.Sleep(1000);
        tokenSource.Cancel();
    }
    
    static void CancelWithPolling(CancellationTokenSource tokenSource)
    {
        Task.Run(() => FindSmallXValues(GeneratePoints(1000000), tokenSource.Token), tokenSource.Token);
        if (Console.ReadKey(true).KeyChar == 'x')
        {
            tokenSource.Cancel();
            Console.WriteLine("Press a key to quit");
        }
    }
    
    static void FindSmallXValues(List<Point>
        points, CancellationToken token)
    {
        foreach (Point point in points)
        {
            if (point.X < 50)
            {
                Console.WriteLine($"Point with small X coordinate found.Value: {point.X} ");
            }

            if (token.IsCancellationRequested)
            {
                break;
            }

            Thread.SpinWait(5000);
        }
    }

    private static List<Point> GeneratePoints(int count)
    {
        var rand = new Random();
        var points = new List<Point>();
        for (int i = 0; i <= count; i++)
        {
            points.Add(new Point(rand.Next(1, count * 2),
                100));
        }

        return points;
    }
}
```

**TIP -** A background Task will also end if you throw an exception within the Task.
This has a similar effect of ending the background processing, but TaskStatus will be Faulted instead of Canceled.




<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
Advanced .Net programming
- TAS
- EAP
- APM
# I/O Completion Ports
