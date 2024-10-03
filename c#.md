# Delegates (C# Programming Guide)

A delegate is a type that represents references to methods with a particular parameter list and return type.
When you instantiate a delegate, you can associate its instance with any method with a compatible signature and return
type.
You can invoke (or call) the method through the delegate instance.

Delegates are used to pass methods as arguments to other methods.
Event handlers are nothing more than methods that are invoked through delegates.

```csharp
public delegate int PerformCalculation(int x, int y);
```

Any method from any accessible class or struct that matches the delegate type can be assigned to the delegate. The
method can be either static or an instance method. This flexibility means you can programmatically change method calls,
or plug new code into existing classes.

## Delegates Overview

- Delegates allow methods to be passed as parameters.
- Delegates can be used to define callback methods.
- Delegates can be chained together; for example, multiple methods can be called on a single event.
- Lambda expressions are a more concise way of writing inline code blocks. Lambda expressions (in certain contexts) are
  compiled to delegate types.

## Using Delegates (C# Programming Guide)

```csharp
public delegate void Callback(string message);

// Create a method for a delegate.
public static void DelegateMethod(string message)
{
    Console.WriteLine(message);
}

// Instantiate the delegate.
Callback handler = DelegateMethod;

// Call the delegate.
handler("Hello World");
```

A delegate can call more than one method when invoked. **This is referred to as multicasting**.
To add an extra method to the delegate's list of methods—the invocation list—simply requires adding two delegates using
the addition or addition
assignment operators ('+' or '+='). For example:

```csharp
var obj = new MethodClass();
Callback d1 = obj.Method1;
Callback d2 = obj.Method2;
Callback d3 = DelegateMethod;

//Both types of assignment are valid.
Callback allMethodsDelegate = d1 + d2;
allMethodsDelegate += d3;
```

At this point allMethodsDelegate contains three methods in its invocation list—Method1, Method2, and DelegateMethod. The
original three delegates, d1, d2, and d3, remain unchanged. When allMethodsDelegate is invoked, all three methods are
called in order. If the delegate uses reference parameters, the reference is passed sequentially to each of the three
methods in turn, and any changes by one method are visible to the next method.

When any of the methods throws an exception that is not caught within the method, that exception is passed to the caller
of the delegate and no subsequent methods in the invocation list are called. If the delegate has a return value and/or
out parameters, **it returns the return value and parameters of the last method invoked**.

## When to Use Delegates Instead of Interfaces (C# Programming Guide)




