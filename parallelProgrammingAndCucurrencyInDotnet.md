# Parallel Programming and Cuncurrency in .Net



# Part 1: Introducation to threading in .Net

This part contains the following chapters:
- Chapter 1, Managed Threading Concepts
- Chapter 2, Evolution of Multithreaded Programming in .NET
- Chapter 3, Best Practices for Managed Threading
- Chapter 4, User Interface Responsiveness with Threading


# Chapter 1: Managed Threading Concepts

In this chapter, we will cover the following topics:
• .NET threading basics
• Creating and destroying threads
• Handling threading exceptions
• Synchronizing data across threads
• Scheduling and canceling work


## .NET threading basics

A *process* encapsulates all the execution of an application. In .NET, you can think of a process as your .exe or hosted service.

*TIP -* Application domains (app domains):


A *thread* represents a single unit of execution within a process. By default, a .NET application will execute all its logic on a *single thread* (that is, the primary or main thread).


## When should we use multithreading in .NET?

There are multiple factors both internal and external to the application deciding whether to introduce threading to an application. Such factors include:
- The hardware in terms of resources allocated during deployment
- Mission-Critical applications need more resource to remain *responsive*
- Desktop and Mobile application need to keep the user interface (UI) *responsive*
- Executing long-running tasks in parallel on multiple threads can reduce the overall execution time of the task


## Background vs Foreground threads

Foreground threads are threads that will prevent the managed process from terminating if they are running. If an application is terminated, any running background threads will be stopped so that the process can shut down.

By default, newly created threads are *foreground* threads. To create a new background thread, set the Thread.IsBackground property to true before starting the thread.

*TIP -* Setting the IsBackground property to true is what makes our new thread a background thread. This tells our application that the code executing inside the thread is *not critical* to the application, and the process can terminate without needing to wait for the thread to complete its work. If you set the the IsBackground property to false, the application will no longer terminate app.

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


## What is managed threading?

In .NET, managed threading is implemented by the System.Threading.Thread *class* that we used in the previous example. The managed execution environment for the current process *monitors* all the threads that have been run as part of the process.


A managed thread can be uniquely identified using the ManagedThreadId property of the Thread object. This property is an integer that is guaranteed to be unique across all threads and will not change over time regardless of the app domain from which you obtain this value.


The ThreadState property is a read-only property that provides the current execution state of the Thread object. Here is a full list of the ThreadState enum values:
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


*TIP -* The Thread.IsAlive property is a less specific property that can tell you whether a thread is currently running. It is a boolean property that will return true if the thread has started and has not been stopped or aborted in some way.

*TIP -* Threads also have a Name property that defaults to null if they have never been set. Once a Name property is set on a thread, it cannot be changed. If you attempt to set the Name property of a thread that is not null, it will throw InvalidOperationException.


## Creating and destroying threads

### Creating managed threads	
- Thread(ParameterizedThreadStart)
- Thread(ThreadStart)
- Thread(ParameterizedThreadStart, Int32)
- Thread(ThreadStart, Int32)

Our first example used the Thread(ThreadStart) constructor. Let’s look at a version of that code that uses ParameterizedThreadStart to pass a value by limiting the number of iterations of the while loop:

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


## Pausing thread execution

Sometimes, it is necessary to pause the execution of a thread. A common real-life example of this is a retry mechanism on a background thread. If you have a method that sends log data to a network resource, but the network is unavailable, you can call Thread.Sleep to wait for a specific interval before trying again. Thread.Sleep is a static method that will block the current thread for the number of milliseconds specified. It is not possible to call Thread.Sleep on a thread other than the current one.

Additionally, it is possible to pass Timeout.Infinite to Thread.Sleep. This will cause the thread to pause until it is interrupted or aborted by another thread or the managed environment. Interrupting a blocked or paused thread is accomplished by calling Thread.Interrupt. When a thread is interrupted, it will receive a ThreadInterruptedException exception.

The exception handler should allow the thread to continue working or clean up any remaining work. If the exception is unhandled, the runtime will catch the exception and stop the thread.

*TIP -* Calling Thread.Interrupt on a running thread will have *no effect* until that thread has been *blocked*. In fact, if the thread is not currenctly in a *wait, sleep or join* state, it will be interupted when it next begins to block.

*TIP -* *ThreadInteruptedException* is thrown in the interupted thread, but not until the thread blocks. If the thread never blocks, the exception is never thrown, and thus the thread might complete without ever being intrupted.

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


## Thread.Sleep() vs Thread.SpinWait()

??


## Destroying managed threads

Generally, destroying a managed thread is considered an unsafe practice. That is why .NET 6 no longer supports the Thread.Abort method.

If some code needs to be forcibly stopped, it is recommended that you run it in a *separate process* from your
other code and use Process.Kill to terminate the other process.

Any other thread termination should be handled cooperatively using cancelation.









