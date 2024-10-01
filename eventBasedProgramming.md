# Introduction

## What Is an Event-Based System?

A software system is said to be event-based if its parts **interact** primarily using event notifications.
In this context, a part is anything containing code, such as a module of functions, an object, or a
component made up by classes and objects. **Notifications are basically signals sent from one part to
another, in response to an event**. The focus of this book is not so much on how to structure individual
parts internally, but on how to use events and notifications as an **interconnection fabric**.

## Event-Based Architectures Are Better

Why is an event-based approach useful? An event-based system is made up of a collection of independent parts that
interact using event notifications. A system designed this way is easier to build, test, and maintain

What problem does an event-based design try to solve? The answer is this: **coupling**.

An event-based system **reduces the overall complexity of a system**. A side effect is an **increase in
complexity at the local level**. Parts that interact in an event-based system are generally simpler from
a coding standpoint, but their operation may be more difficult to understand without seeing the rest
of the system.

# Chapter 1

## Coupling

stovepipe system:

The expression came about several years
ago to denote large, monolithic systems, in which none of the system could be used unless all of the
code was present. Stovepipe systems are the **epitome of nonreusability**. To enhance reusability, you
should design components with an eye toward the **minimization of dependencies on other components**.

![Stovepipe system](images/stovepipeSystem.jpg)

Thirty years ago, Stevens, Myers, and Constantine1 first defined coupling in a software system
as the measure of the strength of association established by a connection from one module to another.
Coupling is frequently cited with another parameter called cohesion. In their paper, Stevens et al.
defined cohesion as the degree of connectivity among the elements of a single module. Together, coupling
and cohesion are important indicators of the quality of a software system. While coupling looks at
the external dependencies between modules, cohesion looks at the internal ones of a single module.
In the context of event-based systems, the word module should be understood as component.
In the broadest terms, coupling indicates the presence of interdependencies between classes

**Axiom 1:**  The more complex a class or component is, the more decoupled it should be.

Axiom 1 might appear to be paradoxical, because the more complex a part is, the more coupled
it tends to be with other parts. The point is that coupling introduces complexity, so if a part is complex
to start with, due to its internal business logic, then you want to avoid increasing this complexity
further with coupling. The following is an immediate consequence of the first axiom:

**Axiom 2:**  Coupling should be introduced into simpler classes and components first.

The idea here is that you don’t want to introduce coupling into parts that are inherently complex,
unless you have no other choice. Together, you should consider these two axioms the guiding principles
of system design.

### Coupling Is Inevitable

**Theorem 1:** It is impossible to build a software system in which all components are completely decoupled from each
other.

You may remove all the coupling from some of the parts; you can even remove some of the
coupling from all the parts; but you can’t remove all of the coupling from all the parts.

An important job during the design phase is to reduce the overall coupling in a system to the
lowest level possible. But a problem arises: How do you know when you’re finished? In other words,
**how do you know when coupling is at the lowest level possible?** The goal is to ensure that all complex
classes and components are entirely decoupled from other components. To accomplish this, and
because you know that you can’t eliminate coupling completely from a system, you must find ways
to **shift coupling around in the system until it occurs only in desirable places**.

## The Coupling Symbol

The symbol is not a Greek letter and should be read as coupling or is coupled to.

![Coupling symbol](images/couplingSymbol.jpg)

## Is Coupling Bad?

Yes, coupling is bad, but not all forms of coupling are equal.

However, concluding that coupling is the root of all
evils in software development would not be correct. For one thing, there are many evils that aren’t
dependent on coupling. Moreover, coupling isn’t really the root of anything. Rather than a cause, it
is **an effect**. It is the consequence of problems introduced at analysis, design, or implementation time.

## The Nature of Coupling

Just how bad the effects of coupling are depends on where it was introduced in the system and which development phases
are impacted by it.
I’ll discuss the two key phases: **build time and run time**.

### Static Coupling

Static coupling occurs between classes A and B when A **contains references** to symbols defined
in B. A symbol is a name that can indicate anything from a constant to an enumeration to a method
to a type declared inside B (such as a field or inner class).

![Static Coupling](images/staticCoupling.jpg)

Just as static coupling can occur between classes, it can also occur between components. Statically
coupled components must always be kept in sync with each other during the development process.
Changing one component might break the compilation of other components that are statically
coupled to it, requiring you to change those components as well. As a result, changes in one component
can produce a ripple of changes throughout the system and involve several members of the development
team.

Mathematical Properties of Static Coupling

#### Commutativity vs. Transitivity

Commutativity refers to the property that the order in which two numbers are added or multiplied does not affect the
result. For example, in addition, the commutative property states that a + b = b + a for any two numbers a and b. In
multiplication, the commutative property states that a * b = b * a for any two numbers a and b.

Transitivity, on the other hand, refers to the property that if a certain relation holds between two elements, and the
same relation holds between the second element and a third element, then the same relation must hold between the first
and third elements. For example, if a = b and b = c, then it follows that a = c.

#### Commutativity

Static coupling is not commutative.

##### Transitivity with Languages That Separate Declarations and Implementations

With languages that separate the class declaration from the implementation, static coupling is transitive,
if coupling is due to items in the declaration.

##### Transitivity with Languages That Merge Declarations and Implementations

With languages that merge the class declaration and implementation together, **static coupling is not
transitive**. To understand why, let class A be statically coupled to class B, by embedding a reference
to class B. Let class B be statically coupled to class C, by embedding a reference to class C. To compile B,
you need to have C. To compile A, you need to have B, but not C, because A doesn’t reference anything
defined in class C. Everything the compiler needs to compile A is contained in the compiled code for
B, so C is not necessary.

### Dynamic Coupling

Dynamic coupling is a **run-time dependency**.

![Dynamic coupling is introduced through a direct typed reference.](images/dynamicCouplingDirectTypesReference.jpg)

In this example, assume class A uses the typed reference named myReference to call B.Method1.
Class A is dynamically coupled to B because the executable code for B.Method1 must be present at
run time in order to run A. Note that class A is also statically coupled to B, because A references the
type B (through the typed reference myReference). It is possible to eliminate the static coupling by
separating the interface of B from the implementation of B, as shown in Figure 1-7.

![Dynamic coupling is introduced through a reference to an interface of a class.](images/dynamicCouplingDCallingInterface.jpg)

Now class A holds a reference to type B, but the executable code for Method1 is in class C, derived
from B. If you assume that A.myReference is initialized using a reference received from another object,
A will have dynamic, but not static, coupling to C. A will think myReference points to a B object, while
it actually points to a C object. Class A does’t know about the existence of C, and calls C.Method1
through B’s interface. Class A is statically coupled to B because the compiler needs to know the
layout of type B in order for A to call B.Method1. At run time, C needs to be present, because A calls
C’s implementation of B.Method1.

#### Mathematical Properties of Dynamic Coupling

##### Commutativity

Dynamic coupling is not commutative.

##### Transitivity

Dynamic coupling is transitive.

### Static vs. Dynamic Coupling

Which type of coupling is worse: static or dynamic? The short answer is static coupling, because it
manifests itself at compile time.

The **changeability** and the **Safety** is the matter of difference here.

## Coupling Flavors

In this book, I’ll look at the coupling kaleidoscope in yet a different way, identifying three
orthogonal flavors of coupling that you can treat as dimensions in a mathematical coupling space:

- Logic coupling: This flavor is the least desirable of the three and is also the most abstract and
  insidious. Logic coupling does’t impede the software development process, but it can result
  in run-time errors that are hard to find. Logic coupling often causes headaches during the
  maintenance phase.
- Type coupling: This flavor is probably the most recognizable form of coupling. It arises when
  one component or class uses a type defined in a different component or class.
- Signature coupling: This flavor occurs only at run time and **has the potential to completely
  decouple classes from each other**.

### Logic Coupling

If two classes **share information** or **make assumptions about each other**, then they are coupled at the
logic level.

![Logic coupling](images/logicCoupling.jpg)

Let T1 and T2 be two classes. Don’t worry whether T1 and T2 are part of the same component
or not. There are basically two different ways in which T1 can share something with T2, in terms of
logic coupling:

- Algorithmic logic coupling: This type of sharing is a subflavor of logic coupling where T1
  contains an algorithm that is related to an algorithm contained in T2.

- Literal logic coupling: This type of sharing is a subflavor of logic coupling where T1 contains a
  literal value that is also contained in T2 and is used for the same conceptual purpose.

#### Algorithmic Logic Coupling

The easiest way to describe algorithmic logic coupling (ALC) is with an example. Let T1 and T2 be
two classes. T1 uses an algorithm F to encrypt data, which is then sent to T2. If T2 needs to decrypt
the data, it needs a decryption algorithm that I’ll call G. It is obvious that the algorithm G is dependent
on the algorithm F. If T1 changes the way it encrypts the data, then T2 also needs to change the
way it decrypts the data. Class T2 is said to have algorithmic logic coupling, or simply algorithmic
coupling, to T1, as shown in Figure 1-9.

![Algorithmic logic coupling between T1 and T2](images/algorithmicLogic.jpg)

##### Complementary Algorithms

An algorithm G is the complement of an algorithm F if G completes an operation begun by F.
You can find complementary algorithms for any operation that is characterized by two facets or
phases. There are many examples, but here are a few:

- Compression/decompression
- Encryption/decryption
- Writer/readers
- Producer/consumers
- Start/stop operations
- Open/close operations

```shell
Listing 1-1. An Example of Complementary Writer and Reader Algorithms
public class T1
{
    public void WriteMessages(StreamWriter theWriter, ArrayList theMessages)
    {
        // write all the messages
        foreach (string s in theMessages)
            theWriter.WriteLine(s);
    }
}

public class T2
{
    public void ReadMessages(StreamReader theReader, ArrayList theMessages)
    {
        // read all the messages
        while (true)
        {
            string s = theReader.ReadLine();
            if (s == null)
                break; // end of file
            theMessages.Add(s);
        }
    }
}
```

Note that the relationship “is the complement of” is not commutative. If T2 is the complement
of T1, you can’t conclude that T1 is the complement of T2. For example, the reader algorithm in this
example logically completes the writer algorithm, so the reader is the complement of the writer. The
writer is not the complement of the reader, because the writer does not logically complete any operation
begun by the reader.

###### Inverse Algorithms

Given two algorithms F and G, you can state that G = Inverse(F), for a given initial system state
S0, if G(F(S0)) = S0.

When G can invert F only for a certain subset of the possible initial system states, then G is the bounded
inverse of F, where the bound denotes the set of system states for which G is able to invert F. For
example, if G is able to invert F only for the initial states {S0, S2}, then G is the bounded inverse of F
for the set of initial states {S0, S2}. Using mathematical symbols, I’ll state this using this formula:

```text
G = InverseT(F) where T = {S0, S2}
```

When G can invert F for any arbitrary initial state, then G is the unbounded inverse of G, or simply the inverse of
F. An unbounded inverse of F, G can be described using this equation, where Sx is an arbitrary initial
system state:

```text
G(F(Sx)) = Sx
        Using the Inverse function, you can also write this:
G = Inverse(F)
```

###### Symmetric Algorithms

Although the relationship is-the-inverse-of is not generally commutative, there
is a subset of inverse algorithms in which the relationship is commutative.

Two algorithms F and G are symmetric of each other if F is the inverse of G and vice versa.

```text
G = Symmetric T(F) where T = {S0, S1}
    
    You could express exactly the same symmetry using this expression:

F = Symmetric T(G) where T = {S0, S1}
```

```csharp
Listing 1-3. Checking to See If Two Algorithms Are Mutually Symmetric
bool AreFunctionsSymmetric(char theChar, int theDigit)
{
    if (theChar != DigitToAscii(AsciiToDigit(theChar)))
        return false;
    if (theDigit != AsciiToDigit(DigitToAscii(theDigit)))
        return false;
    return true;
}
```

###### Equipotent Algorithms

Given two algorithms F and G, and an initial system state S0, F and G are equipotent if they both produce
the final state S1.

Two algorithms are equipotent if they achieve the same goals.

![Equipotent Algorithms](images/equipotentAlgorithms.jpg)

```csharp
Listing 1-4. Two Methods That Contain Equipotent Algorithms
char commandCode;
char parameters;
void GetSimpleCommand(string theCommand)
{
    commandCode = theCommand[0];
}
void GetLongCommand(string theCommand)
{
    commandCode = theCommand[0];
    parameters = theCommand[1];
}
```

#### Literal Logic Coupling

![Literal logic coupling](images/literalCoupling.jpg)

In Listing 1-4, the two methods contained equipotent algorithms for extracting the command code
from a message. To get the command code, the algorithms used a hard-coded literal value to denote
the position of the command code in the message.

```text
hashtable["MyKey"] = "MyValue";

then T2 retrieves the value with the code

object myValue = hashtable["MyKey"];
```

Another example:

```csharp
A[0] = "Frankenstein";
A[1] = "Mary Shelley";
A[2] = "1-593-08005-0";
```

The message contains a sequence of strings. The first element of the message contains the book
title, the second contains the author, and the third contains the book’s ISBN. In order for T2 to extract
meaningful information, T2 needs to know several things about the message, such as:

1. The message describes checked-out books.
2. The message contains strings.
3. The strings describe a book title, author, and ISBN, in that specific order.

**TIP-** A special case of LLC can occur even when no literal values are embedded explicitly in the code,
but are implied: This type of LLC occurs when using streams to exchange information. If the writer
adds items to the stream, those items have an **implicit order in the stream**. Although the writer doesn’t
use literals to indicate where items go in the stream, every item has its place. A class that reads the
stream must know the ordering of items in the stream. Streams are a subset of a broader class of
shared resources called implicitly ordered resources. **Any time an implicitly ordered resource is used
to send information between two parties, those parties incur literal logic coupling**.

#### Mathematical Properties of Logic Coupling

##### Commutativity

Logic coupling is commutative.

##### Transitivity

Logic coupling is transitive.

### Type Coupling

Type coupling occurs when an external type is referenced.

![Classes that have type coupling](images/typeCoupling.jpg)

What’s an external type? Given a type T1, a type T2 is external to T1 if defined outside T1. Type
coupling can be static and/or dynamic. To understand when it’s static and when it’s dynamic, you
have to be more specific about what T1 references in T2 and how T1 uses the reference. Type
coupling is introduced in two basic situations:

- If T1 creates instances of T2
- If T1 contains references to T2

#### Unambiguous Type Coupling

Assume a type T1 has a reference to a type T2. If T1 uses the reference to **create instances** of T2, then
T1 must have access to T2 at run time in order to invoke the constructor for T2.

There are two common situations in which UTC occurs: between

- unrelated classes
- related classes

![Unambiguous type coupling between unrelated classes](images/unrelatedUnambiguousTypeCoupling.jpg)

If T1 and T2 are related through inheritance, T1 implicitly calls the constructor for T2 when T1
is being instantiated. Assume T1 is derived from T2, as shown in Figure 1-13.
This call is made to the unambiguous type T2, and **no substitutes** (e.g., derived classes) are acceptable.

![Unambiguous type coupling between T1 and T2, due to inheritance](images/relatedUnambiguousTypeCoupling.jpg)

##### K-coupling

K-coupling occurs between two classes Class1 and Class2 when Class2 defines some constant K that
Class1 uses explicitly. To show K-coupling on diagrams, I’ll use the symbol 􀁶 subscripted with the
letter K. Figure 1-14 shows an example.

![K-coupling between classes](images/kcoupling.jpg)

If Class1 uses a pointer to get the constant’s value, then the coupling between Class1 and Class2 is not considered
K-coupling.

```csharp
public class Class2
{
    public const string MyString = "whatever";
}
```

Assume that Class1 is defined like this:

```csharp
public class Class1
{
    string whatever;
    public Class1()
    {
        string whatever = Class2.MyString;
    }
}
```

The compiler can see that the string value in Class2 is constant. When compiling Class1, the
compiler might be able to embed the characters of the string “whatever” somewhere in the executable
code of the Class1. If so, then Class1 would be K-coupled to Class2. If the compiler did’t embed the
characters in the Class1 code, it might generate code to use a pointer to Class2.MyString, which
would then induce unambiguous type coupling between Class1 and Class2.

#### Ambiguous Type Coupling

If type coupling can be unambiguous, it might not be too surprising to learn that it can also be
ambiguous. If a class T1 contains a reference to a class T2, and T1 **does’t create any instances of T2**,
then T1 has ambiguous type coupling (ATC) to T2, as shown in Figure 1-15.

![Ambiguous type coupling between classes](images/ambiguousTypeCoupling.jpg)

The coupling is called ambiguous because the reference in T1 can be set to point to an instance of T2 or to a class
derived
from T2. Figure 1-16 shows T1 using a class T3 derived from T2.

![Ambiguous type coupling between classes 2](images/ambiguousTypeCoupling2.jpg)

#### Platform Coupling

The coupling that exists between a class and a built-in type is a special case of type coupling
called platform type coupling, or simply platform coupling.

All OO software incurs platform coupling, but
the presence of this form of coupling does’t typically reduce the quality of a software system. The
assumption here is that the built-in components and types are stable and well tested.

![Platform coupling](images/platformCoupling.jpg)

#### Mathematical Properties of Type Coupling

##### Commutativity

Type coupling is not commutative.

##### Transitivity with Languages That Separate Declarations from Implementations

With languages that separate the class declaration from the implementation, static coupling is transitive
if coupling is due to type references in a class declaration.

Things change if the referenced types are not in header files but in implementation files.
Assume A.cpp contains a reference to B. It follows that A.cpp needs to include the file B.h. Assume
also that B.cpp contains a reference to C, so B.cpp needs to include the file C.h. To compile B, the
compiler needs C.h. To compile A, the compiler needs B.h. This time, B.h contains no references to C, so
the compiler won’t need C. The implication is that, in this scenario, type coupling is not transitive.

##### Transitivity with Languages That Merge Declarations from Implementations

With languages that merge the class declaration and implementation together, type coupling is not
transitive.

### Signature Coupling

Fields are really just classes (or scalars) used inside a class, so you can treat coupling to a field exactly like
ordinary type coupling.
Methods are a completely different kind of entity from classes. They are not described by a
formal type, but by their signature.

a signature represents the type of a method. As an example, consider the following C# class:

```csharp
public class A
{
    public int GetAge(string theName)
    {
        // ...
    }
}
```

The signature for the GetAge method is:

```csharp
int f(string theName)
```

There are three things missing from the signature:

- The type to which the method belongs: Signatures describe methods **outside the context of
  classes and interfaces**, so they don’t specify a class or interface.
- The method’s access qualifier: The signature does’t have an access qualifier (e.g., public or
  private), because qualifiers don’t describe the method, but rather the method’s accessibility,
  which is a **class-level property**.
- The method name: The signature does’t have any particular method name, because signatures
  are abstract: They don’t identify a concrete method.**A given signature can apply to any
  number of methods**. The letter “f” is used in the signature above to act as a placeholder for the
  method name.

Signature coupling occurs when one object has a reference pointing to a method in another object.

![Signature Coupling](images/signatureCoupling.jpg)

```csharp
namespace Signature_Coupling.Example1
{
    // declare a reference-to-method type
    public delegate void SimpleDelegate();

    public class A
    {
        // declare a reference-to-method field
        public SimpleDelegate methodReference;

        // use the reference
        public void MakeIndirectCall()
        {
            // call the method pointed at by
            // the method reference
            methodReference();
        }
    }

    public class B
    {
        public void Method1()
        {
        }
    }

    public class BuilderBinder
    {
        A object1;
        B object2;

        public BuilderBinder()
        {
            object1 = new A();
            object2 = new B();

            object1.methodReference = new SimpleDelegate(object2.Method1);
        }
        public void TestSystem()
        {
            object1.MakeIndirectCall();
        }
    }
}
```

C# delegates are types that you can use to declare **method pointers**. The pointer must be initialized
before being used; otherwise, it will point to nothing.

It is worth reiterating the fact that method references **work at the object level, not the class level**.
Regarding the example, it would be incorrect to say that A.methodReference is initialized to point at
B.Method1, because that would imply that class A has some form of coupling to class B, which is not the case.

The method reference introduces signature coupling between
object1 and object2, but not between A and B. At build time, there is no relationship whatsoever
between A and B, and therefore no coupling.

Signature coupling applies to instances (e.g., objects), not types (e.g., classes).

At run time, you could set object1.methodReference to point to any signature-compatible
method. That method could be practically anywhere: in object1, in a different instance of A, or in an
instance of a different class. The method could be in the same component as the caller, in a different
component, or in a different thread. Moreover, **at run time you can change repeatedly the method
that object1.methodReference points to**. However, the reference might go to one object on the first
call and to a different object on the next call.

#### Signatures As Types

Earlier I stated that signatures are to methods as interfaces are to objects. In other words, signatures
are similar to types.
![Signature as Type Coupling](images/signatureAsTypeCoupling.jpg)

Let’s now compare the coupling between a class and an interface with the coupling between a
method reference and a method signature. Assume that class C1 has a method reference that defines
a certain signature S1. If you consider the signature a type, you could describe the system as shown
in Figure 1-24.

![Signature Coupling](images/signatureAsType.jpg)

Assume the item myReference to be a field of a class. If MyType is a class or interface, then at run
time you can point myReference at any object that implements the class or interface. If MyType is a
signature, then at run time you can point the reference at any method that implements the signature. In
both cases, you can use myReference to call a method. In the first case, you can call any method defined
by the interface. In the second case, you can only call one method. From this perspective, a signature
looks a lot like an interface that only defines one method.

#### Mathematical Properties of Signature Coupling

##### Commutativity

Signature coupling is not commutative.

##### Transitivity

Signature coupling is not transitive.

## Coupling Space

Since there are multiple flavors of coupling, you need to
measure the amount of coupling for each flavor separately.

![The logic- and type-coupling planes of coupling space](images/planesOfCouplingSpace.jpg)

To measure the coupling of a class, you need to measure the value of the five coupling values:
􀁶Ll, 􀁶La, 􀁶Ta, 􀁶Tu, and 􀁶s. You can consider these five entities as dimensions in a five-dimensional
coupling space, and you can treat the space mathematically like a vector space.

How do you measure coupling for each dimension?
The approach I’ll use to measure
coupling for a given dimension is to count every single occurrence of coupling in that dimension.

For example, the value for 􀁶Tu might be 0 or 4, but it can’t be 1.2 or -5. Let’s summarize
what you now know about coupling space:

1. It is a discrete space.
2. It is defined only in one quadrant.

The overall coupling magnitude is defined as follows:

![overall coupling magnitude](images/overallCouplingMagnitude.jpg)

## Coupling Charts

To analyze the coupling in a system, a sorted table of magnitudes does’t give you a good
picture of the overall coupling of a system. A better approach is to use a bar chart, in which the
vertical axis measures the coupling magnitude, and each vertical bar shows the magnitude of a class.

![A coupling chart for a system having five classes](images/couplingChart.jpg)

Given that you can distribute coupling in any way among the parts of a system, is there a type of
distribution that is better than others? Is there a pattern you should be looking for in a coupling
chart?

**Which distribution is more desirable?**

evenly distributed coupling:

![A system with evenly distributed coupling](images/evenlyDistributedCoupling.jpg)

unevenly distributed coupling:

![A system with unevenly distributed coupling](images/unevenlyDistributedCoupling.jpg)

It might appear that an even distribution is a good thing,
but this is not the case. Remember Axiom 2, stated at the beginning of the chapter: Coupling should
be introduced into simpler classes and components first. If you distribute complexity unevenly across
the components of a system, you could concentrate complexity in some components and keep other
components simple. You would then want to offload coupling from the more complex components
by transferring it to the simpler ones. As you’ll see in later chapters, class factories (which I call Builders
in this book) are extremely simple components, whose only task is to create instances of other classes.
A Builder incurs unambiguous type coupling to each class or type it instantiates, so Builders tend to
be heavily coupled. **Using one or more Builders to create all the classes of a system, you could offload
a great deal of coupling from the classes that do the heavy lifting in a system**. As a result, the coupling
chart would show a small number of classes (the Builders) with a very large coupling magnitude. The
other classes would have a small amount of residual coupling.

## Coupling Diagrams

![A simple coupling diagram](images/couplingDiagram.jpg)

### Coupling Diagrams As Guides for System Changes

Assume a system has the coupling diagram shown in Figure 1-33.

![The coupling diagram of a system that needs to be changed](images/couplingofChangingSystem.jpg)

In the diagram, all the classes are type-coupled. For this example, don’t worry whether type
coupling is ambiguous or unambiguous. Say you need to add a new feature, requiring C1 to interact
with B2. To be more exact, assume C1 needs to call the method B2.DoThis. There are two ways you
can add the interaction:

- Using direct method calls
- Using event notifications

#### Using Direct Method Calls

![The coupling diagram if C1 calls B2 directly](images/addDireclyCoupling.jpg)

The coupling diagram has become more complex, but you might be able to live with this new
design. Even so, the diagram should raise a red flag, because it is starting to degenerate from the clean
top-down design you started with. Now you have classes at lower levels in the design getting coupled
to classes higher up. **Coupling from bottom to top could easily introduce circular coupling with future
changes**, if you’re not careful. Every time you make a change that introduces new static coupling, you
have to ask yourself if the new coupling is consistent with the goals of the original coupling diagram
or not.

![The coupling diagram if C1 calls B2 through a separate interface](images/addInterfaceCoupling.jpg)

## Coupling Transforms

The dimensions of coupling space are all linearly independent, but it is nonetheless possible to
convert one coupling flavor into another using a coupling transform.

How malignant a certain flavor of coupling is depends often on the characteristics of the software
system being built, but the following two statements are generally true:

1. Logic coupling is less desirable than type coupling.
2. Static coupling is less desirable than dynamic coupling.

**Although it is possible to convert all forms of coupling into signature
coupling, it might not always be advisable to do so, because conversions generally come at the expense
of performance, complexity, and loss of compiler type checking**.

### Logic-Coupling Transforms

Logic coupling is often caused by **duplications** of some sort in the source
code, and it is **invisible to the compiler**.

#### Converting LLC to UTC

If two classes, A and B, contain duplicate literals, do the following:

1. Remove the duplicated values from A and B.
2. Migrate the values to a third class C.
3. Change A and B to use the common values stored in C.

![The original logic coupling between A and B](images/originalLogicCoupling.jpg)

To remove the logic coupling between A and B, one solution is to create a third class
C that contains a single copy of the two literals. A and B then reference the common literal values in
class C. Figure 1-37 shows the coupling diagram for this new arrangement.

![The coupling diagram for A and B, after removing the logic coupling](images/removingLogicCoupling.jpg)

#### Converting LLC to ATC

If two classes, A and B, contain duplicate literals, do the following:

1. Remove the duplicated values from A and B.
2. Migrate the values as initialized fields into a third class C.
3. Change A and B to access the fields using a reference to C.
4. Initialize the reference to point to an object of type C or derived from C.

```csharp

Listing 1-10. A New Class to Store the Literal Values That Were Duplicated in A and B
public class C
{
    public int MessageTypeIndex = 0;
    public byte VehicleSoldMessage = 15;
}

Listing 1-11. The New Implementation for Classes A and B
public class A
{
    public C c; // must be initialized at run time
    public void SendVehicleSoldMessage(byte[] theMessage)
    {
        theMessage[c.MessageTypeIndex] = c.VehicleSoldMessage;
        // ... write the rest of the message
    }
}
public class B
{
    public C c; // must be initialized at run time
    public void ProcessMessage(byte[] theMessage)
    {
        byte commandCode = theMessage[c.MessageTypeIndex];
        if (commandCode == c.VehicleSoldMessage)
        {
            // ... handle the message
        }
    }
}

Listing 1-12. Using a Separate Class to Initialize A and B
public class D : C
{
    // ...
}
public class Z
{
    void InitializeAandB()
    {
        A a = new A();
        B b = new B();
        D d = new D();
        a.c = d;
        b.c = d;
    }
}
```

![The coupling diagram for A and B, after removing the logic coupling](images/removingLogicCoupling2.jpg)

There are other ways to transform LLC into UTC. One interesting alternative is to use **virtual
methods in C** to return the value of the literals. Doing so gives derived classes the opportunity to
change the literal values by overriding the base class virtual methods.

#### Converting ALC to UTC

two classes, A and B, contain logically coupled algorithms, do the following:

1. Remove the coupled algorithms from A and B.
2. Migrate the algorithms to a third class C.
3. Change A and B to reference the algorithms in C.

Regardless of whether the coupled algorithms are complementary or equipotent, the solution is
the same: Package the coupled algorithms in the same class, as shown in Figure 1-40.

![The system after removing the logic coupling between A and B](images/removingLogicCoupling3.jpg)

### Type-Coupling Transforms

Of the two subflavors of type coupling—**unambiguous and ambiguous—the latter is often more
desirable than the former, because it provides more flexibility**, so knowing how to convert UTC into
ATC is very important. All forms of type coupling are static in nature.

#### Converting UTC to ATC

If a class A references another class B, UTC occurs when A can only work if B itself is present. Classes
derived from B are not acceptable to A. As discussed in the section “Unambiguous Type Coupling,”
there are two most common ways A incurs UTC to B:

1. A is derived from B.
2. A creates instances of B.

```csharp
Listing 1-13. A Simple C# Implementation of A and B
public class A
{
    B b;
    public void UseB()
    {
        b = new B();
        b.DoSomething();
    }
}
public class B
{
    public void DoSomething()
    {
        // ...
    }
}
```

Since A calls B’s constructor explicitly, B must be present both at compile time and run time, so
class A is both statically and dynamically coupled to B. Class A doesn’t accept substitutes for class B,
such as derived classes. To convert the UTC between A and B into ATC, you must change the design
so that A accepts B or a derived class. There are two common strategies, both of which entail the use
of a class builder, increasing somewhat the complexity of the system. Two types of builder approaches
are possible:

1. Using a reactive builder
2. Using an active builder

##### Using a Reactive Builder

If class A needs to create an instance of class B, you can transform the coupling between A and B from UTC into ATC by
using a reactive builder as follows:

1. Introduce a Builder class, responsible for instantiating B.
2. Make A call the Builder when it needs an instance of B. The Builder might return an instance of B or a derived class.

A builder works in reactive mode if it creates objects on demand and returns them to client objects.
The builder is not responsible for deciding when to create objects. Reactive builders are similar to
the Builder OO design pattern.9 Figure 1-44 shows how you might use a reactive builder to solve the
UTC-to-ATC transform problem.

![Using a reactive builder to eliminate UTC between A and B](images/reactiveBuilder.jpg)

On the con side, A is now coupled to two classes: B and Builder. The subflavor of type coupling that
occurs between A and Builder depends on whether A instantiates the Builder (causing 􀁶Tu) or A
receives a reference to Builder from another object (causing 􀁶Ta).
We’re now in a position to state the first Builder pattern for converting UTC into ATC.

##### Using an Active Builder

If class A needs to create an instance of class B, you can transform the coupling between A and B from UTC into ATC by
using an active builder as follows:

1. Introduce a Builder class.
2. Make the Builder create an instance of A.
3. Make the Builder create an instance of B, or a derived class.
4. Have the builder pass a reference to B (or derived class) to the created instance of A.

It is possible to use a builder in a slightly different manner, without adding to the coupling woes of
class A. Looking at the coupling diagram in the previous section, you need to reverse the direction of
the coupling relationship between A and Builder, resulting in the coupling diagram shown in Figure 1-45.

![Using an active builder to avoid adding coupling to class A](images/activeBuilder.jpg)

How does Builder know when to call A?

There are two typical cases: at
initialization time, or later on demand, when A signals a need for a new B object. I’ll discuss both
situations in much more detail in Chapter 10, when dealing with the Builder role.
Figure 1-45 is obviously more complex than the original system, so let’s look at the pros and
cons to decide whether the new design is any better than the original one. The design in Figure 1-45
has less coupling than the design in Figure 1-43, but Figure 1-45 has one additional class (Builder).
This new class, in turn, is unambiguously coupled to both A and B. The new design essentially moves
to Builder, from A, the burden of unambiguous type coupling to B. It seems you’ve only reshuffled
the coupling around at the expense of extra complexity. Are you just playing musical chairs with
coupling, with no tangible benefits for the system? No. The introduction of an active Builder class is
often a good solution, and for two reasons. First, Builders are typically very simple classes, providing
the sole service of instantiating classes. Remember Axiom 2, stated at the beginning of the chapter:
Coupling should be introduced into simpler classes and components first. If the Builder class is simpler
than class A, you should try to offload as much coupling from A onto Builder. The second reason the
Builder approach might be a good idea is because somewhere in the system there might be other
classes that are in the same predicament as A: They need to create instances of B. Those other classes
could also use your Builder class, so Builder would be the only class in the system with unambiguous
type coupling to B. You could also use Builder to instantiate other classes.
As with reactive builders, active builders can provide A with objects of

#### Converting ATC into Signature Coupling

If a class A uses a typed reference to call a method M1 in a class B, eliminate the ATC between A and B by doing
the following:

1. Remove the typed reference from A.
2. Create a public method reference in A, using the signature of B.M1.
3. Create a Builder class to instantiate A and B as objects objA and objB.
4. Make the Builder initialize the method reference in objA to point at objB.M1.

![Using an active Builder to eliminate all type coupling between A and B](images/activeBuilderToEliminateAllCoupling.jpg)

```csharp
Listing 1-15. Using Signature Coupling to Eliminate ATC Between A and B
public class Builder
{
    A a = new A();
    B b = new B();
    public void InitializeSystem()
    {
        a.methodReference = new A.SimpleMethod(b.M1);
    }
}
public class A
{
    public delegate void SimpleMethod();
    public SimpleMethod methodReference;
    public void UseB()
    {
        if (methodReference != null)
            methodReference();
    }
}
public class B
{
    public void M1()
    {
        // ...
    }
}
```

### Common Coupling Scenarios

In the following sections, I’ll discuss some popular designs from a coupling perspective.

#### Client-Server Coupling

In client-server systems, **the servers are reactive. Servers don’t contact clients, and they do
nothing on behalf of clients until they receive a request of some kind**. Clients begin interactions with
the server by calling server methods or sending messages to the server. The kind of coupling that
exists between the client and server depends on how the two interact. Here are two common modes:

1. The client has a reference to an object exposed by the server.
2. The client knows the address of the server.

##### Client Calls Server Using a Typed Reference

![The coupling that occurs if Class1 creates an instance of a Class2 object](images/clientServerCoupling.jpg)

If the client classes have a nontrivial amount of logic, you want the classes to have minimal
coupling. One solution is to convert the type coupling between client and proxy classes into signature
coupling. To do so, **you need to introduce a Builder component on the client side**. The Builder is
responsible for instantiating the server proxy objects. The client classes C1_1 through C1_5 use
method references to invoke server methods. The delegates are initialized by the Builder to point to
methods of the server proxy objects. The client classes then have zero type coupling to the server
proxy classes. The coupling chart for the system might then look something like the one in Figure 1-51.

![The coupling chart after the introduction of an active Builder](images/clientServerCoupling2.jpg)

Since the Builder is the only class in the client that has coupling to the server proxies, the classes
C1_1 through C1_5 incur less coupling, making their development and testing simpler.

##### Client Sends Messages to the Server

In many distributed systems, the client talks to the server over a network connection by sending
messages. The server runs a listener process of some kind to process incoming client requests. For
this type of system to work, the client obviously must know the address of the server. If the client
embeds the server address as an embedded literal in its code, logic coupling exists between the
client and the server.

![Using a directory service as a focal point of logic coupling](images/clientServerCoupling3.jpg)

#### Parent-Child Coupling

A parent-child relationship occurs typically when one class (the parent) manages lower-level classes
(the children). An example might be a Window class that acts as a parent to child Decorator classes
like status bars, menu bars, and toolbars. Figure 1-55 shows the class diagram.

![An example of a parent-child relationship](images/parentChildCoupling.jpg)

In parent-child relationships, usually the parent creates instances of the children, so the parent
has unambiguous type coupling, and therefore static coupling, to each specific child class.

To reduce coupling, you can introduce a separate active Builder object to handle the instantiation
of the child classes. Once a child object is created, the Builder can hand it over to the parent
Window object. With the Builder, the coupling between parent and child classes is substantially
reduced, as shown in Figure 1-57.

![Using a Builder to reduce the coupling between parent and child classes](images/betterParentChildCoupling.jpg)

In some parent-child relationships, the parent and child can be of the same type. For example,
a TreeNode class, used to represent the nodes of a UI Tree control, can act recursively as a parent to
child nodes that are also TreeNode objects, as shown in Figure 1-59.
In Figure 1-59, coupling is obviously not a problem in this case, since there is only one class
involved.

![A parent that has children of the same type](images/recursiveParentChildCoupling.jpg)

#### Circular Coupling

When you keep the Parent and Child classes in separate components, there are two common
ways to break the circular coupling between them: using interfaces and using signature coupling.
I’ll discuss each separately.

![Circular coupling between components](images/componentCircularCoupling.jpg)

##### Breaking the Circle Using Interfaces

The decoupling between the Parent and Child classes has come at the expense of a new component
containing a Builder. Although the system is more complex in terms of the number of components,
the development of each component is much simpler. The Builder typically contains only code to
create instances of Child objects, passing them to the Parent. **Component C3 contains only interfaces,
with no implementation, so C3 is also very simple**. The only complexity remains in the Parent and
Child classes, which you can now compile—and even run—separately from each other.

![Eliminating all static coupling between the Parent and Child classes](images/parentChildCoupling2.jpg)

##### Breaking the Circle Using Signature Coupling

You can remove all static coupling between the Parent and Child by using a separate Builder
class that creates Child objects on behalf of the Parent. Both the Parent and Child call each other
through method pointers, and the Builder is responsible for initializing those method pointers.

```csharp
Listing 1-17.Using a Builder to Remove All Static Coupling Between Parent and Child
public class Builder
{
    public Parent parent;
    public Child child;

    public Builder()
    {
        // build the parent and child objects
        parent = new Parent();
        child = new Child();
        // bind parent and child together
        parent.OnSetVisible += new Parent.EventVisible(child.Show);
        child.OnModified += new Child.EventModified(parent.UpdateScreen);
    }
}

public class Parent
{
    public delegate void EventVisible();
    public event EventVisible OnSetVisible;

    public void ShowChild()
    {
        if (OnSetVisible != null)
            OnSetVisible();
    }

    public void UpdateScreen()
    {
        // redraw the screen and show the child
        ShowChild();
    }
}

public class Child
{
    public delegate void EventModified();
    public event EventModified OnModified;

    public void DoSomething()
    {
        // notify the parent that we were modified
        if (OnModified != null)
            OnModified();
    }

    public void Show()
    {
        // show the child on the screen...
    }
}
```

## Coupling with User-Defined Types

### Coupling Due to Interfaces

Most interfaces in nontrivial software systems are user-defined. Making outbound calls through
a user-defined interface T invariably type-couples the caller and the callee to the component defining
T.

Most interfaces in nontrivial software systems are user-defined. Making outbound calls through
a user-defined interface T invariably type-couples the caller and the callee to the component defining
T. Assume a simple system contains a component C1 with a class T1 that uses the object.method
notation to call a class T2 contained in a component C2. Also assume that T2 implements the interface
T, and that T defines only a single method M1 that takes no parameters and returns none. The
coupling in this system between C1 and C2 is due solely to the use of the interface T in the method
call. From a packaging standpoint, T can be defined in only three places:

1. In C1, requiring C2 to be statically coupled to C1
2. In C2, requiring C1 to be statically coupled to C2
3. In a separate component C3, requiring both C1 and C2 to be statically coupled to C3

![Static coupling when T is packaged with T1](images/packagingUserDefinedTypes1.jpg)

![Static coupling when T is packaged with T2](images/packagingUserDefinedTypes2.jpg)

![Static coupling when T is packaged separately from T1 and T2](images/packagingUserDefinedTypes3.jpg)

### Coupling Due to Method Parameters

![Packaging common user-defined types together](images/packagingUserDefinedTypes.jpg)

The diagram tells you that changes to C3 require you to rebuild all the other components, but
changes to C1, C2, C4, and C5 don’t impact any other components. An ideal system has a star-shaped
static coupling diagram, with the user-type component at the center. The system would require C3
to be built first. You could then build the remaining components in any order.

# Chapter 2: Events and Notifications

## Defining Events and Notifications

In the software context, the definitions of events and notifications are inextricably bound,
with one being defined in terms of the other. **Events are a cause; notifications are an effect**.

**Definition** An event is a **detectable condition** that can trigger a notification.
**Definition** A notification is an event-triggered signal sent to **a run-time–defined recipient**.

The condition that is associated with an event might be based on any number of predicates—
for example, that today is Tuesday, that the time is 10:30 a.m., or that my cat licked his left front paw
for the seventh time in the last five minutes. **The detection of the condition must be associated with
a notification**. Software systems detect all sorts of conditions. Of all those conditions, **the only ones
I’ll call events are those that can trigger a notification**.

Let’s analyze a bit more what is and is not in the definitions. For starters, a condition must be
detectable to be called an event. For example, consider the following C# code snippet:

```csharp
void DoSomething()
{
    for (int x = 0; x < 10; i++)
        Console.Out.Write("hello");
}
```

According to the definition of event, can you consider the condition in which x assumes
the value 3 to be an event? **No, because the condition is not detectable in the code**.
When x assumes the value 3, nothing special happens. Let’s add some code to detect the condition:

```csharp
void DoSomething()
{
    for (int x = 0; x < 10; x++)
    {
        if (x == 3)
        Console.Out.Write("hello");
    }
}
```

Is the condition an event now? **The answer is still no. Although the condition is detectable, no
notification mechanism is associated with the condition**. The code prints a string, but it does’t use
a notification to do so. The call to Console.Out.Write is not a notification, because the callee is identified
at **compile time**. The caller always knows who the callee is. Let’s change the code again:

```csharp
public delegate void Updater(string theMessage);
public Updater xHasValueThreeHandler;

void DoSomething()
{
    for (int x = 0; x < 10; i++)
    {
        if (x == 3)
        if (xHasValueThreeHandler != null)
        xHasValueThreeHandler ("Third iteration");
    }
}
```

**Now you can say that the condition (in which x assumes the value 3) is an event**.
When the event is detected, a notification is sent in the form of a call to
the method pointed at by xHasValueThreeHandler, if such a method exists.

Let’s look at notifications in more detail. A notification is essentially a signal sent when an event
occurs. The signal can be sent in two basic ways:

- by transferring data
- by transferring execution control.

When the signal transfers data, the signal is a **message written to a resource that is shared** by the
sender and receiver. In order for the notification to have an effect, the receiver must monitor the shared resource and
be able to
detect any new data written to it.

When the signal transfers execution control, the signal is sent as a **procedure call*. Depending on
the relative locations of the sender and receiver, the procedure call might be local or remote. The
signal is the call itself, with optional data passed as parameters or returned values. Figure 2-1 shows
the steps involved in the production of a notification:

![Notifications as signals sent from one place to another](images/notificationsSsSignals.jpg)

Notifications can be sent pretty much anywhere, limited only by their implementation strategy.
Notifications can cross process boundaries, machine boundaries, and even network boundaries. Notifications
sent by one component sometimes trigger events in others, producing a sequence of
notifications and events that propagate through a system in a chain reaction. One component’s notifications
are another component’s events, as shown in Figure 2-2.

![Notifications and events in a chain reaction](images/NotificationsinAChainReaction.jpg)

## Event Subscription

Event subscription is **the process of linking an event publisher to an event subscriber**.
When a subscriber subscribes to an event, it essentially signs up to receive future notifications from the publisher.
Event publishers are usually capable of detecting several types of events and sending different types of notifications.
During the subscription process, the subscriber must identify the type of event it is interested in.
The publisher stores the subscriber’s subscription.
Any time an event is detected, the publisher sends a notification to the subscriber of the event.

### The Subscription Process

The subscription process includes everything that happens in order for a subscriber to become
subscribed to one or more event notifications. The subscription process occurs at run time, never at
compile time. If a subscription were made at compile time, you would’t call it a subscription and
you would’t consider the interaction to be event-based.

The subscription process can occur several ways, based on the arrangement of the publisher,
the subscriber, and ancillary objects.

#### Direct-delivery model

In the simplest arrangement, called the direct-delivery model, the subscriber submits subscriptions
directly to the publisher. The publisher fires events directly to the subscriber, as shown in
Figure 2-3.

![Subscriptions in a direct-delivery system](images/direct-deliveryystem.jpg)

#### Indirect-delivery model

In larger systems, publishers might need to handle large numbers of subscribers or provide
notification features that are computationally intensive. In such systems, a middleware system is
often allocated to offload the event source from the notification overhead. Subscribers don’t interact
directly with the event publisher; they interact only with the middleware. Figure 2-4 shows the
arrangement, called the indirect-delivery model.

![Subscriptions in an indirect-delivery system](images/indirect-deliverySystem.jpg)

When it is important for subscribers to not be coupled to publishers or middleware, a different
subscription process can be used: Instead of the subscriber requesting subscriptions itself, a separate
**binder agent** makes the request. You can use binders in both direct- and indirect-delivery systems,
as shown in Figure 2-5 and Figure 2-6.

![Using a binder with the direct-delivery and indirect-delivery model](images/binderDeliveryModel.jpg)

The binder is coupled to both the publisher and the subscriber, while the subscriber
is often completely decoupled from both the binder and the publisher and can be developed and tested on its own.

## Subscription Models

The subscription model is based on **how the subscriber identifies the events of interest**.

Many systems allow subscribers to be organized into groups. The group is an entity that
subscribes to certain events. Subscribers need only to specify which group or groups they are members of.

![The hierarchy of subscription models](images/hierarchySubscriptionModels.jpg)

### Channels

You can think of notification channels like television channels: Once you select a channel, you get all
the programs broadcast on that channel.

A channel denotes the physical or abstract construct through which event notifications leave
the publisher. In direct-delivery models, it is the responsibility of the event publisher to establish a
mapping between events and channels. In indirect-delivery models, the notification middleware
might be responsible for establishing the mapping. A channel can provide notifications for a single
event or a group of events, as shown in Figure 2-8, Figure 2-9, and Figure 2-10.

![A single channel carrying all notifications](images/singleChannelSubscription.jpg)

![The multiple channel subscription models](images/channelization.jpg)

The event-to-channel mapping, also called channelization, can also be related to notification
content. The need for channelization arises often when notifications contain textual information.
For example, a news service might expose different channels for international news, local news,
weather news, and so on, as shown in Figure 2-11.

![Channels associated with content types](images/ChannelsAssociatedWithContentTypes.jpg)

Large systems often use a separate system
to handle the job, splitting the job of event detection and channelization, as shown Figure 2-12.

![Using a separate system to channelize notifications](images/separatesystemToChannelize.jpg)

The event publisher detects events, while the channelizer uses an internal algorithm to route
notifications to the proper channel.

### Types

Conceptually, a certain amount of overlap exists between channel-based and type-based
subscriptions. Many systems associate channels with types, so that each channel relates to notifications
of a given type. However, a channel can also carry many types of notifications, so type-based
subscriptions are generally more selective and deterministic than channel-based ones.

### Filters

Filter-based subscriptions are necessary when the subscriber wants only a subset of the notifications
available. The subscriber specifies a filtering expression, and the publisher applies the filter to all the
notifications generated.

You can also use filters in conjunction with channels. In this case, the subscription identifies
both the filtering expression and the channel identifying the notifications to filter.

![Using separate systems to channelize and filter notifications](images/filtersInConjunctionWithChannels.jpg)

#### Content Filtering

Content-based subscriptions apply to systems in which **notifications always carry a payload representing
the content**. The subscription somehow describes what content is of interest.

A significant problem with content filtering is its computational cost: It is usually necessary to
**parse much (or even all) of a notification’s payload** to filter it properly and determine whether it passes
the filtration criterion.

#### Attribute Filtering

In many systems, it is possible to **classify events using a set of attributes**.
These attributes can be considered part of an n-dimensional attribute space.
An attribute-based subscription identifies notifications of interest by specifying constraints in the attribute space.
Attribute-based filtering also goes by different names in the literature, such as **topic-based*
or **subject-based** filtering.

There are two fundamental types of attribute filters: those that work with **pre-classified events**
and those that must *classify events on the fly, according to some criteria**. The first type, also known
as source-side filtering, requires the event source to add attributes to the event content. To simplify
processing at the subscriber end, attributes are usually put in a special section of the notification
payload, such as a header.

The second type of attribute filter puts the attribute extraction burden on the notification
service, based on the **event’s content**, **history**, **traffic** patterns, or other. If the attributes are based on
keywords found in the content, the notification service must parse the content of every notification,
which is computationally expensive.

Attribute-filtering performance can be very good when the attributes are **clearly defined in a
content header**. Such attribute-based filtering can have good enough performance to be used in
embedded systems.32 As an example of attribute filtering, consider a news server that receives
stories classified by headline, date, author name, country, and name of the originating newswire
service. The system’s attribute space would have the dimensions {headline, date, author, country,
wireService}. When specifying a filter, the subscription would use an expression that might look
something like this:

```text
(date: today) and (wireService: Reuters) and (location: Congo)
```

#### Sequence Filtering

Subscribers might only be interested in a certain sequence of events. Subscriptions for sequence
filters must identify the events in a sequence and their temporal constraints.
When events occur that fit the sequence filter, a notification is sent to the subscriber.

The idea is to send a notification when a certain sequence of events has occurred.

```text
(freewayTrafficAlert.route: 405) and
(freewayTrafficAlert.date: today) and
(precipitation.location: california.southern) and
(precipitation.time.hour > now.hour - 6) and
(precipitation.amount > 0)
```

You could also use a sequence filter to reduce often-occurring notifications by **specifying a cutoff
frequency**. For example, even if a notification occurs at the rate of three per second, a subscriber might
only be interested in getting them once a minute.

**TIP -** Sequence filtering generally requires the management of **internal state for each subscriber**,
which can result in a substantial amount of overhead for the filtering service. The filter state might
be required to track the notification history for a given subscriber, such as the number and type of
notifications already sent in a designated period of time.

#### Translation Filtering

Translation filters, also known as message transforming functions,35 allow the following kinds of
translations:

- Notification content: The filter might convert the content from one language to another or
  change the format of any dates found into a specific format. This type of filtering is obviously
  expensive, because it generally requires the entire payload to be processed.
- Notification type: This kind of filtering can be used to exclude specific types of notifications.
  Say a channel carries notifications related to events of type n1, n2, and n3. You could use a
  translation filter to block notification types that were’t of interest. You can also use notification
  type filtering to convert types. For example, a subscriber might wish for notifications of
  type n1, n2, and n3 to be converted to type n4, perhaps because the subscriber considers the
  three types to be equivalent.
- Notification sequence: This type of filtering is also known as composite event detection. The
  idea is to send a notification when a certain sequence of events has occurred. For example, a
  subscriber might want to be sent a notification n1 when events e1, e2, and e3 occur in a row
  and within five minutes of each other. In order to keep track of past occurrences of events, a
  translation filter needs to be stateful and maintain a separate state for each subscriber, which
  obviously can be computationally expensive in the presence of many subscribers.

### Groups

When subscribers sign up for the same events and use the same filters, it can be advantageous to
use grouping to simplify the subscription and notification-delivery process. **Groups act like virtual
subscribers** and can have an arbitrary number of members, including none.

A subscriber belonging to a group receives all the notifications the group is subscribed to.
A subscriber might belong to multiple groups. **Who determines which group or groups a subscriber
belongs to?** It depends on the system, but three general cases are possible:

- The publisher: This might determine the subscriber group based on something it knows
  about the subscriber, such the subscriber’s name, role, age, or country.
- The notification infrastructure: This might determine the group based on the subscriber’s
  connection speed, the node address, and so on. An important case is based on the subscriber’s
  **physical location**. If the notification infrastructure defines **service areas** for different geographic
  areas or network nodes, the system might use this information to determine which notifications
  to send a subscriber.
- The subscriber: This might determine the group by specifying the group explicitly in the
  subscription, or indirectly by signing up for the same events as other subscribers.

  Groups may have an overlap in the notifications they specify, as shown in Figure 2-18.

![Overlapping groups](images/overlappingGroups.jpg)

Members who belong to overlapping groups could receive duplicates of certain notifications,
depending on the implementation.

#### Predefined Groups

Predefined groups are those that are defined by an event publisher or notification service. For
example, a notification service for diagnostics events of a banking network might predefine three
groups: administrator, supervisor, and technician. Each group would come with a built-in subscription
for certain types of notifications. Members joining such groups **can’t change the group’s
subscription**, but members wanting additional notifications beyond those provided by the group
might be able to add their own private subscriptions.

#### Implicit Groups

Implicit groups are those that are **set up automatically when two or more subscribers request the
same subscription**. The event publisher or notification service handling the subscription can use an
optimized delivery mechanism to notify members of the group. Subscribers are generally not aware
that they belong to an implicit group.

#### Explicit Groups

Explicit groups must be created at run time through a system-dependent operation. You can associate
a group with any number of subscriptions. Once you create an explicit group, subscribers can
join it as members. A group acts like a virtual middleware system, with its own subscriptions and list
of subscribers. You can use such groups to classify subscribers in any number of ways, such as by
role (e.g., administrator, supervisor, guest), creditworthiness (e.g., excellent, good, bad), and so on.
A system using explicit groups must identify a policy for managing groups. Most systems identify a
special administrator to set up and administer groups, barring normal subscribers from doing so.

### Location Groups

The middleware systems are often situated in different geographic areas, and the middleware
to which a subscriber is connected identifies the location of the subscriber. You can then associate
each middleware with a predefined group, whose subscriptions determine the types of notifications
sent to a subscriber. Such location groups are important, especially if subscribers are mobile. For
example, a system could use location groups to distribute traffic information to wireless receivers in
cars. Cars would only receive notifications pertinent to their location.

![A subscriber connected to a network of middleware systems](images/locationGroups.jpg)

## Subscription Policies

Subscriptions have a **life cycle**: They can be created, administered, and canceled. A subscription
policy identifies who has the right to change subscriptions and how subscriptions behave over a
given period of time. For example, a policy might issue subscriptions that are valid per a specific
lease period, after which they expire.

The expiration policy might be based on criteria other than time, such as the total
number of messages sent to a subscriber or the number of responses the subscriber sent. Other
aspects defined in a policy are related to the following:

- Can subscriptions be changed?
- Can subscriptions be canceled?
- How many different subscriptions can a subscriber have?

**TIP -** When a subscription is changed or canceled, a certain amount of latency can exist between the
time the change request is sent and the time the event publisher receives and processes it.
During this time, which is often variable and related to system load, the publisher might send notifications
that the subscriber is no longer interested in. The subscription policy should address this issue as well.

# Chapter 3: Notification Delivery

Notification delivery refers to the process of getting a notification from an event publisher to a
subscriber. The complexity of the process depends on a number of issues, such as the distance of the
subscribers from the event publisher, the presence of middleware components, and the delivery
protocol used.

Different types of traffic patterns require specific event notification architectures.
To decide which notification architecture is best for a system, you need to answer the following questions,
among others:

- Should notification delivery use a centralized architecture or a point-to-point one?
- When are shared resources better than procedure calls for delivery?
- Is a messaging server useful?
- Should distributed shared memory be used?
- How scalable is a given architecture?

## Delivery Protocols

In all but the simplest systems, you can use an indirect-delivery model to get notifications from the
publisher to subscribers. In distributed systems, the notification system has a layered architecture,
with processes or systems on different layers. Figure 3-1 shows the basic idea.

![The layered architecture associated with distributed EBSs](images/EBSlayeredArchitecture.jpg)

You might think there is an almost infinite number of ways to send and receive signals in a software system,
but at the most basic level, there are only two fundamental techniques:

1. By transferring data
2. By transferring control

The first technique sends data, and the second technique transfers execution control. The first
technique requires a resource that the sender writes data to. The resource must be accessible to the
receiver, so it is called a shared resource. This resource is the conduit connecting the sender to the
receiver. The second technique uses procedure calls. Each technique gives rise to a number of
specialized protocols, as shown in Figure 3-2.

![The basic notification delivery protocols](images/notificationDeliveryProtocols.jpg)

**TIP -** Shared resource (SR) and procedure call (PC) protocols are not entirely orthogonal,
in terms of what they transfer. While shared resources only allow data to
be transferred, procedure calls allow both execution control and data to be transferred.

## Delivery Using Shared Resources

If two processes need to exchange data, there must be some kind of connection between them.
When the connection is a resource, the resource acts as a rendezvous point for the sender and
receiver. The sender writes data to the resource, and the receiver reads the data. Figure 3-3 shows the
basic arrangement.

![Sending notifications through a shared resource](images/sharedResource.jpg)

The shared delivery model provides a built-in level of security, because the sender and receiver
generally have no access to each other’s local data. Moreover, in many cases, the shared resource
can act as a buffer, allowing the system to function even if the sender and receiver aren’t running
at the same time. If the receiver is not present when a notification is sent, the shared resource can
maintain the notification until the receiver reads it later.

All shared resource protocols work in the same conceptual way: The sender writes data to the
resource, and the receiver reads it. But there are differences that arise in the details, depending on
what type of shared resource is used.

### Shared Files

Files make it very easy to share data. When the sending and receiving processes are on the same
machine and that machine has a file system, the implementation is straightforward.
Once the sender has saved the notification in the file, it can’t send any more files until the
receiver processes and deletes the shared file. To overcome this problem, there are two solutions:

1. Use multiple shared files.
2. Append notifications to an existing file.

![Using a series of numbered files to send notifications](images/numberedFilesNotificationSending.jpg)

To append notifications to a single shared file, the sender must obtain an exclusive read-write
lock on the file before appending data to it. Before reading data, the receiver would also need to
obtain an exclusive read-write lock on the file. Figure 3-5 shows the timing details.

![Using a single file to send notifications](images/singleFileNotificationSending.jpg)

### Shared Memory

![Processor and memory modules in a multiprocessor system](images/sharedMemoryMultiprocessorSystem.jpg)

All multiprocessing buses define hardware rules to prevent bus contention.
A properly designed card for a particular bus contains hardware that abides by the appropriate bus rules.

The prevention of bus contention is not sufficient to ensure proper operation of a shared memory
system. A mechanism must exist that allows each processor to lock a data structure from concurrent
alteration by other processors. The mechanism is often based on software flags. Each lockable data
structure is associated with a flag.

![Competing processors interfering with each other](images/competingProcessorsSharedMemory.jpg)

Multiprocessing buses provide so-called atomic test-and-set bus cycles to prevent this type of
interference. As long as all the processors in the system respect the software locks in shared memory,
everyone gets along. You can use software flags to lock any portion of shared memory, from a single
data structure to the entire memory.

When using shared memory to send notifications, an area of memory is set aside to handle the
notification payload.

![The timing of operations when sending a notification through shared memory](images/sharedMemoryTimingOperation.jpg)

The system essentially uses the shared data structure for two purposes:

- To control data flow between sender receiver
- To hold the data being transferred

The system described only works if the signals used
to control data flow are distinguishable from ordinary data. Such systems are said to use in-band
signaling to control the flow of notifications from sender to receiver.

Getting back to notification delivery using shared memory, you can consider the set of all
possible shared data structure values as a communication band. If the system never uses certain
values in the data structure with ordinary notifications, those values can be reserved for signaling
purposes between sender and receiver. If the shared data structure values contain no reserved values,
**a separate data structure (which is out-of-band, relative to the notification data structure) is required**.

#### Distributed Shared Memory

![A conceptual view of distributed shared memory](images/distributedMemory.jpg)

Each system participating in a DSM system can map part or all of its local memory into the
distributed shared memory, accessible to all participants. Conceptually, DSM is similar to virtual
memory, and end-user processes can access any portion of DSM without needing to know where the
physical memory is located.

### Process Synchronization Primitives

#### Semaphores

Semaphores offer a high-performance way of firing events across thread or process boundaries on
the same machine. Semaphores are operating-system kernel objects designed for process and thread
synchronization. Contrary to other types of shared resources, semaphores are pure signaling mechanisms:
They allow no data to be passed from sender to receiver. Since no data can be passed, there
is no way to use a single semaphore directly for more than one type of event notification.

![A typical semaphore use](images/typicalSemaphoreUse.jpg)

Semaphores generally allow multiple processes to wait for signals, so semaphore implementation typically
maintains a First In, First Out (FIFO) list of blocked processes.
When the semaphore gets signaled, a process is removed from the list and allowed to resume execution.

![Using semaphores as a shared resource to deliver notifications](images/semaphoresAsSharedResource.jpg)

**TIP -** One problem with semaphores is in dealing with multiple subscribers. Read about stealing notifications.

**TIP -** Semaphores are somewhat special shared resources, because they are operating-system kernel
objects. You shouldn’t use semaphores in large numbers, so it would be a bad idea to design a
system that uses thousands of them to handle notifications delivery.

#### Event Objects

### Out-of-Band Channels

Not all shared resources allow a notification payload to be sent. The semaphores described in the
previous section are a good example. Semaphores let you send a signal, but no other data. With such
shared resources, you can use a separate delivery channel to send a payload. This secondary channel
is called an out-of-band channel.

![Using a second shared resource for out-of-band payload delivery](images/out-of-bandPayloadDelivery.jpg)

When using this dual shared resource approach, the sender first writes the necessary notification
payload data to the secondary shared resource and then signals the semaphore that acts as the
primary shared resource. The semaphore releases waiting receivers, which can then read the notification
payload data from the secondary shared resource, as shown in Figure 3-13.

![Using a secondary shared resource to pass out-of-band data with a notification](images/secondarySharedResource.jpg)

Using semaphores to coordinate access to a shared resource like memory is not a new idea, of
course. What is new is the way you look at what is happening. From the perspective of event-based
systems, you consider semaphores to be a communication channel for notifications. You can consider
shared memory to be a secondary channel carrying the event notification payload. **The semaphore not
only acts as the primary signaling channel, but it also protects the secondary channel from concurrent
access by the notification sender and receiver.**

### Serialized Connections

![A serialized connection as a shared resource](images/serializedConnection.jpg)

A serialized connection can be considered a queue, with the sender adding data at one end and
the receiver removing data concurrently at the other. This model abstracts away all the physical
transmission characteristics of the connection. However, there are two important things you should
always keep in mind about serialized connections:

1. Connections might not be reliable.
2. The transmission latency might be unpredictable.

The transmission latency of a connection is related to two key parameters:

- The amount of traffic in the system and
- The system’s bandwidth

When the sender and receiver are in different computers in different places, the sender might
not know whether the receiver is online. Even if the receiver is online, it might be too busy to accept
incoming data, or the data might arrive faster than the receiver can handle it. For these situations,
middleware components like message queues can be helpful.

The marshaling/unmarshaling processes transfer objects from one address space into another.
When the transfer entails the use of a serialized connection, the marshaling process also serializes
the object, while the unmarshaler deserializes them on the other end. Omitted from the previous
figures are software layers related to networking. From this point of view, the networking software is
transparent. Of course, you need to consider certain aspects of the underlying protocol when designing
a notification system.

![Sending notifications using serialized connections](images/serializedConnection2.jpg)

**TIP -** Note that the remote procedure calls are not included in the serialized connection protocol described
here, although they do use a connection. The reason is due to the semantics of procedure calls,
which are profoundly different from shared resource semantics. Recall that procedure calls transfer
execution control from sender to receiver. Shared resources are used only to transfer data from
sender to receiver. The receiver must be able to look at the message and determine, from its contents
or its origin, what to do with it.

#### Network

#### Pipe

#### USB

#### FireWire

## Delivery Using Procedure Calls

Shared resource delivery protocols are widely used in large systems, particularly those designed for
lots of publishers and/or subscribers. For smaller systems, especially those in which events are
exchanged by components **running in the same process space**, a procedure call delivery protocol is
often more appropriate. Instead of transferring data from the sender to the receiver, execution control
(and possibly also data) is transferred.

![A notification delivered using a procedure call](images/deliveredUsingProcedureCall.jpg)

The arrow in Figure 3-16 shows the direction of travel of execution control, not the direction of
data transferred by the notification.

When sending notifications with procedure calls, the procedure call itself represents the notification
signal. Procedure calls might or might not have parameters. If they do, the arguments represent
the notification’s payload. The payload also includes data returned from the callee. Although notifications
usually push information from the sender to the receiver, they can also pull information.

Procedure calls as a notification delivery protocol have a number of interesting features,
regardless of whether they use type references or method references:

- They offer a simple computing model.
- They allow data to be passed from caller to callee and vice versa.
- They support a simple error-handling model, using exceptions.

Component models like .NET, JavaBeans, and Object Pascal support an exception-based, error-handling model.
Callees can signal errors by throwing exceptions, which the caller can catch.

While procedure calls are certainly easy to use, they also have drawbacks, which might preclude
them from being used in many situations. The main disadvantages are

- The caller and callee must be running simultaneously.
- With synchronous calls, the caller is vulnerable to failures or delays in the callee.
- There are security issues related to data safety.
- Parameter passing requires marshaling, which might be expensive.

### Local Procedure Calls

### Remote Procedure Calls

## Notification Architectures

There are two basic architectures: direct delivery and indirect delivery.
The latter has two derivatives, as shown in Figure 3-18.

![A taxonomy of event notification architectures](images/eventNotificationArchitectures.jpg)

### Direct Delivery

With a direct-delivery architecture, also known as point-to-point (PTP), there is no central notification
service, and each event publisher assumes the responsibility for delivering events directly to subscribers.
With direct delivery, no middleware components exist between the event publisher and the
subscriber.

![The direct-delivery notification model](images/direct_deliveryNotificationModel.jpg)

#### Peer-to-Peer Delivery

All nodes in the figure can act both as event publishers and subscribers. Each node maintains a
routing table, referencing discovered nodes in relative vicinity. The discovery process begins when
a node attempts to connect to the network.

![A peer-to-peer direct-delivery notification model](images/peer_to_peer_direct-delivery_notification_model.jpg)

### Indirect Delivery

With indirect-delivery architectures, publishers send notifications to a middleware system, which
then takes responsibility for notifying subscribers. The middleware components serve as decouplers,
because publishers and subscribers no longer talk to each other directly.

#### Centralized Delivery

For letters mailed in the city, the postal service acts as a centralized notification system: It picks up mail that is
sent to you
and delivers it to your address. The sender does’t need to know how to physically get to your address.
All he or she needs to know is your postal address. E-mail services use the same conceptual model.

The middleware systems used in centralized-delivery architectures may use one computer or
multiple computers. When using one middleware system, the simplest layout is probably the huband-
spoke arrangement, shown in Figure 3-21.

![The hub-and-spoke structure of centralized-delivery systems](images/hub_and_spokeStructure.jpg)

**TIP -** There are two basic types of middleware components used in centralized-delivery models:
those based on notification services and those based on messaging services. The main difference is
in who determines the recipients. In the former case, the notification service does, while in the latter
case, the event publisher does.

##### Notification Services

Notification services use a true publish-subscribe model. Notification services are also sometimes
called event services in the literature. In order to receive notifications, subscribers must send a
subscription request to the middleware. The middleware manages the subscription itself, without
informing the event publisher. When the publisher sends a notification to the middleware, the latter
determines who the recipients are by looking at each subscriber’s subscription. A subscriber receives
all those notifications that satisfy the subscription criteria.

Systems using notification services generally use a push-push approach:
The event publisher pushes notifications to the middleware, which then pushes them to the appropriate subscribers.

##### Messaging Services

Messaging services are in widespread use today. They act as middleware between senders and receivers,
and are based on internally managed message queues. Messages are sent by writing them to the
queue associated with the intended recipient, as shown in Figure 3-22.

![Sending messages using a messaging service](images/messaging_service.jpg)

Messaging services support point-to-point delivery, because any sender can send messages to any
recipient connected to the service. The burden of choosing which recipients a message should go to
is on the message sender, not the messaging service, because it is the sender that chooses which message
queue it writes to.

Systems using messaging services can use both push-push and push-pull delivery approaches.
With the push-pull approach, the subscribers must fetch messages from the middleware. This
approach can work in two ways:

1. The messaging service notifies a client that a message has arrived. The subscriber then retrieves (pulls) the message
   from the messaging service.
2. The subscriber periodically polls the messaging service to see when messages are available.
   Once messages are detected, the subscriber retrieves them from the messaging service.

**TIP -** Centralized-delivery systems are pretty much the de facto standard for medium-sized, commercial,
event-based distributed systems. By using redundant failover servers, you can build centralized-delivery
systems with any desired degree of resilience to single points of failure. Regardless of whether a
system uses notification services or messaging services, the advantage of centralized delivery is that
it offers good scalability compared to direct delivery.

### Distributed Delivery

The simplest distributed-delivery system uses two middleware components, connected
together as shown in Figure 3-24.

![A simple distributed-notification system](images/simple_distributed_notification_system.jpg)

You can connect middleware components together in a string to support increasing numbers of
subscribers, as shown in Figure 3-25.

![Chaining multiple middleware components in a string topology](images/string_topology.jpg)

Figure 3-26 shows a simple hierarchy of middleware components.

![Middleware systems arranged hierarchically](images/middleware_systems_arranged_hierarchically.jpg)

**TIP -** In order to route things correctly, the middleware components need to share a
certain amount of information regarding the subscriptions, subscribers, and publishers they handle.
This information serves to keep all the middleware components in sync with each other.

The drawback of simple tree topologies is vulnerability to single-point failures. Given two arbitrary
nodes, there is only one path through the network that connects them. If the root node or a node
near it failed, a large number of publishers and subscribers could be affected. One solution is to use
extra links between the middleware components. Figure 3-27 shows a redundant system using three
middleware components.

![Using redundant connections for improved availability](images/redundant_connections_for_improved_availability.jpg)

Most large-scale distributed-notification systems today use the Internet as the backbone
connecting the middleware systems, which may be distributed across a wide geographic area,
as shown in Figure 3-28.

![The distributed-notification delivery model](images/distributed_notification_delivery_model.jpg)

## Delivery Synchrony

For one thing, not all EBSs use middleware, and even those that do might have reasons to prefer synchronous delivery.

Another consideration is that not all the notifications in a system need be delivered using the
same synchrony. For example, in a distributed system, notifications between systems might use
asynchronous delivery, while those between objects in the same system might use synchronous
delivery.

### Synchronous Delivery

When a notification is delivered synchronously, **the sender blocks while the receiver is busy processing
the notification**. Synchronous delivery is used most often with notifications sent via procedure calls.
The reason is **simplicity**, because the mechanics of blocking are built into the procedure call substrate.

When delivering notifications using shared resources, true synchronous delivery is not possible,
since the sender and receiver are generally in separate processes running concurrently. By resorting
to a simple stratagem, it’s possible to make a notification appear to have been delivered synchronously,
from the perspective of the sender. To produce blocking, a secondary shared resource is required to
notify the sender when the receiver has finished processing the notification. This design pattern
uses a sequence of reads and writes to emulate a single synchronous operation. Figure 3-29 shows
the details.

![Using a secondary shared resource to unblock the sender of a synchronous notification sent
using a shared resource](images/secondarySharedResource.jpg)

Two shared resources are used—one (SR 1) for the forward notification, from A to B, and one
(SR 2) for the return notification, from B to A. A writes the n1 notification to SR- and then blocks,
waiting for B to send some kind of endSignal, denoting completion and also returning optional data
from the n1 notification handler.

### Asynchronous Delivery

Asynchronous delivery is commonly used in distributed systems, in which the sender and receiver
are in different process spaces or machines. The sender sends a notification without blocking and
continues on while the receiver is busy handling the notification. There are two main scenarios, in
terms of the overall interaction between sender and receiver:

1. The sender does’t care about the outcome of processing in the receiver.
2. The sender does care about the outcome of processing in the receiver or needs to know
   when the receiver has finished handling the notification.

In the first case, called a fire-and-forget notification, the sender does’t need to get information
back from the receiver. In the second case, the sender needs to be informed when the receiver has
finished handling the notification. In the return notification, the receiver can furnish status information,
indicating the results of its processing. Figure 3-30 shows an example, in which the completion
signal is delivered using a synchronous procedure call.

![Asynchronous notification with completion signaling, based on procedure calls](images/asynchronous_notification_with_completion_signaling.jpg)

When notification delivery is based on shared resources, two resources are used—one for the
forward and one for the return notification, as shown in Figure 3-31.

![Asynchronous notification with completion, based on shared resources](images/asynchronous_notification_with_completion.jpg)

Figure 3-31 is similar to Figure 3-30. The difference is that in Figure 3-31, A doesn’t block while
waiting for the endSignal to return. A is free to continue with its internal processing, and it periodically
checks the shared resource to see if the endSignal is available.

## Delivery Fanout

In the software world, fanout denotes the maximum number of receivers a sender is capable of sending a notification to.
There are two important cases of fanout:

1. One
2. More-than-one

When the fanout is one, the event notification is said to be **unicast**: The notification can only be
sent to one receiver. If a second receiver subscribes, it generally preempts an existing subscription,
effectively stealing the notification from the prior subscriber.

When the fanout is more than one, the event notification is said to be **multicast**: The notification can
be sent to multiple subscribers. The upper limit of subscribers supported is implementation-dependent and often not
defined.

## Quality of Service

Quality of Service (QoS) basically defines a number of added-value options that a delivery system
can make available to users. In the QoS context, a service refers to a level of assurance regarding
some aspect of notification delivery.

The following categories:

- Reliability
- Priority
- Timing
- Throughput
- Order

### Reliability

- At least once
- Exactly once
- At most, n times
- Best effort
- Certified delivery

**TIP -** The first four options fall under the heading fire-and-forget, because the sender doesn’t know
if and when a notification is delivered. Keep in mind that none of the reliability options guarantees delivery.

### Priority

As long as the delivery system can keep up with the publisher in sending notifications,
priorities have no effect. If notifications can’t be delivered fast enough, or if the recipient goes offline,
the notifications will have to be queued, and only then will the prioritization order become
significant. When scanning the queue for the next notification to send, the delivery service must
select the highest-priority item. If there are many with the same priority, a scheme
must be supplied to choose which one goes first. FIFO order is generally the norm.

**TIP -** When notifications are given priorities, the system designer’s intention is to change
the delivery order. If causal order is important in a system—and it is often priority QoS attributes shouldn’t be set.

### Timing

Timing constraints are used to indicate the timing window within which a notification must be delivered.
If delivery can’t be completed within this time, the notification is considered undeliverable and
discarded.

### Throughput

Throughput indicates how much information a subscriber gets in a given period of time. In theory,
subscribers should get all the notifications directed to them. In practice, there can be reasons to not
allow all notifications to be delivered, such as insufficient bandwidth.

### Order

This category relates to the previous three and is significant only if a notification service can’t keep
up with the publisher and is forced to queue notifications. When choosing the next notification to
send from the queue, the service needs to know what criterion to use. The following are common ones:

- **Any:** The order is not important. If no other QoS services are specified, FIFO order is the
  default ordering.
- **FIFO:** Notifications are delivered on a first-come, first-served basis, disregarding constraints
  related to priority, timing, and throughput.
- **Priority:** Notifications are delivered in order of priority.
- **Deadline:** The notifications with the nearest expiration time are delivered first.

**TIP -** Supporting QoS requires a certain amount of computing power, so QoS is usually available only
if a dedicated notification service is used to handle delivery. QoS is not supported in non-distributed
systems built with technologies like JavaBeans and .NET, in which the event source is responsible for
notification delivery.

### Transaction

In some situations, it might be necessary for a group of notifications to be considered atomic, or
indivisible. The intent is to either have all or none of the notifications processed, because processing
only some of them would leave the system in an invalid state. There are two important cases in
which groups of notifications occur:

1. With one receiver
2. With multiple receivers

![Notifications to be processed as a group](images/QoSTransaction.jpg)

In the single-receiver case, you don’t want the recipient to process any of the notifications
unless it gets all of them. In the multiple-receiver case, you might not want any of the recipients to
process their notification unless all the receivers got their notifications. For example, you might
want the receiver that gets the n1 notification to wait until the other two receivers get the n2 and n3
notifications, before processing n1. You can also combine the two cases together, if you send multiple
notifications to multiple receivers.

The question at this point is how to implement transactions?

The communication protocol between the sender and receiver must be able to detect transmission failures.
The single subscriber case is not too difficult to implement. What you need to do is create special
notifications to designate transactional commands. The notifications might be called BeginTransaction,
CommitTransaction, and RollbackTransaction. In the single-subscriber case in Figure 3-32,
you would wrap the notification sequence (n1, n2, n3)in a transaction by using the
sequence (BeginTransaction, n1, n2, n3, CommitTransaction), as shown in Figure 3-33.

![Using transactions with a single receiver](images/UsingTransactionsWithaSingleReceiver.jpg)

Using transacted deliveries like this, the subscriber would have to buffer all notifications received
after a BeginTransaction, executing them only after a CommitTransaction was received. If the
sender detected a failure of some kind after sending BeginTransaction but before sending Commit-
Transaction, it could send a RollbackTransaction, causing the subscriber to disregard the previous
notifications that were part of the transaction.

#### Distributed Transactions

Distributed transactions, involving multiple receivers, are more complicated because you have to
make sure two things happen:

1. All recipients get the intended notifications.
2. All recipients get the CommitTransaction command.

Because failures could occur after giving some of the receivers the CommitTransaction command,
it is necessary to use a multistage commit process. A common approach is to use a two-phase commit
process. Assume a sender needs to send notifications as part of a single transaction to three receivers,
as shown back in Figure 3-32. All multistage commit approaches require the presence of a separate
process (called the transaction coordinator) to coordinate the overall transaction. The sender instructs
the transaction coordinator when to start a new transaction. The sender then sends notifications to
each receiver, but the receivers don’t process them immediately. When the sender instructs the transaction
coordinator to commit the transaction, the coordinator starts the two-phase commit process
by doing the following:

1. The coordinator asks if each receiver would be able to commit the notifications received but
   not processed yet.
2. If all receivers answer affirmatively, the coordinator sends a CommitTransaction command
   to each receiver. If even one of the receivers answers negatively, the coordinator sends a
   RollbackTransaction command to each receiver.

Two-phase commits are not infallible and have the potential to leave the system in an undetermined
state if a failure occurs at certain critical points in the commit process. For example, the
coordinator might have received a collective affirmative answer for the first phase of the commit.
During the second phase, one of the receivers might die after some of the receivers already performed
their commit. Dealing with this type of failure scenario and others requires adding complexity to the
commit phase, the details of which are beyond the scope of this book.

## Delivery Order

When notifications reach their final destinations, they might arrive out of order, with respect to the
order in which they were sent. There are several factors that can change the order, including propagation
latency, system loading, and QoS ordering.

### Causal Order

The causal order indicates that notifications reach their destinations ordered in the same way as the events that
triggered them.

When dealing with causality, it is important to understand what I mean by event order.
Events in the real world can occur at any time. If a software system is waiting for certain conditions
to occur, there is going to be a difference between the time a condition occurs and the time it is detected
as an event.

For example, assume three conditions occur in the order e1, e2, e3. If the system uses a
loop to check for each event, it might detect e3 first, then e1 and e2, as shown in Figure 3-34.

After X checks for e1, that event occurs, so it is missed. The same thing occurs for e2, so X misses
detecting the first two events, because they occur after their presence is checked in the polling loop.
Object X does catch the third one, though. A bit later, the loop repeats, and the first two events are
detected.

![Detecting events in the wrong order](images/DetectingEventsInTheWrongOrder.jpg)

**TIP -** **To avoid detecting events out of order, the system could avoid polling and rely on real-time
hardware detection**.

Notifications sent from a sender might trigger events in the receivers.
** If notifications are delivered using procedure calls, each notification could directly invoke
the appropriate event-handler method, ensuring that the various handlers are invoked
in the same order as the incoming notifications**.
But here again there is a potential problem regarding how to handle the incoming notifications
that are **concurrent**, produced from callers in different processes or threads.

A common ordering problem occurs with multicast event notifications. Consider the example
in Figure 3-35.

![system using multicast notifications](images/systemUsingMulticastNotifications.jpg)

Object A detects event e1 and consequently sends a multicast notification, first to B and then to
C. Object B treats the arrival of n1.1 as an event (which you can call e2), producing the notification
n2 sent to C. An important issue is this: **Does n1.2 reach C before or after n2?** The diagram doesn’t
tell us. The order of arrival of n1.2 and n2 **depends entirely on the implementation**. The order is
causal if n1.2 reaches C before n2, because the event e1 occurred before event e2, which triggers n2.

One approach is to add timestamps to each notification in a system.
The timestamps are obtained from a centralized timeserver. During debugging,
timestamps allow you to see the relative ordering of notifications captured using a diagnostic tool.
At run time, however, timestamps don’t help as much as you might think. Using the example in
Figure 3-35, assume Object C receives a timestamped notification n2 before n1.2. In all likelihood, C
has no way of knowing that n1.2 is on its way, unless it waits for a certain amount of time, postponing
the handling of n2.

Another approach for ensuring the preservation of causal order is to add a number, taken from
a monotonically increasing number sequence, to each notification sent in the system. A centralized
number server would have to generate the numbers, so all notifications in a given system would use
numbers obtained from the same server. Assume the notifications in Figure 3-35 were numbered as
in Table 3-1.

![Using Sequence Numbers to Order Notifications](images/UsingSequenceNumberstoOrderNotifications.jpg)

Any numbering scheme is possible, as long as it identifies the relative order between two arbitrary
values. The scheme makes missing notifications obvious, but you still have a problem. When C
receives e2 with sequence number 2, how does it know that a notification with a smaller

An entirely different approach uses formal methods to prove or deduce causal order.32 Rather
than trying to determine causal order a posteriori, when notifications arrive, it can be more advantageous
to design the delivery mechanism so that notifications are sent in the right order to begin
with, **shifting the ordering emphasis from the receivers to the senders**.

### Partial Order

![Identifying a partial system on which a partial ordering of notifications can be applied](images/partialOrderingOfNotificationsCanBeApplied.jpg)

Partial order is much easier to deal with in a distributed system, because each system can maintain
its own internal clock and order events according to this clock. Using partial ordering, you adopt
a centrist view of notifications: The only ones you care about are those in a given subset of the overall
system. The typical subset includes one part, with its direct neighbors. There are two broad ways
notifications can be partially ordered: depth-first and breadth-first. The following sections describe
them in some detail.

#### Depth-First

With depth-first delivery, an event source must block when sending a notification and remain
blocked until the recipient is through processing the notification. The recipient’s processing might
entail sending notifications to other components or even back to the original sender. Figure 3-37
shows an example.

![A system using depth-first notification delivery order](images/depth-firstNotificationDeliveryOrder.jpg)

Following the detection of event e1, A sends a notification to B. While B is processing n1, A is
blocked. When B gets the notification, it reacts by sending a notification n2 to C. While C is
processing n2, B is also blocked. Once C is through, B unblocks and returns control to A, which now
can send the next notification n3. Figure 3-38 shows the system timing.
The delivery order might appear to be stable and predictable, but you must take care if event
handlers can make reentrant calls back to the event source. If, after receiving n2, C sends a notification
to A, A might not be prepared to handle it, since it is blocked waiting for B to finish handling n1.
If A locks a resource before sending n1 and needs access to that resource to handle the callback from
C, then the system deadlocks. A simple solution is to adopt the policy to never lock a resource while
sending a notification.

![The timing of depth-first delivery](images/timingOfdepth-firstDelivery.jpg)

When dealing with multicast notifications, depth-first order can produce an ordering that isn’t
causal. This can happen both in single-threaded and multithreaded systems. For example, consider
the diagram in Figure 3-39, in which an event e1 triggers notifications n1.1 and n1.2 that are sent to
B and C, respectively.

![A depth-first system using multicast notifications](images/depth-firstSystemUsingMulticastNotifications.jpg)

C receives the notification n2 before n1.2, because A blocks after sending n1.1. While A is blocked,
B sends the notification n2 to C, making n1.2 and n2 reach C in non-causal order.
Even though depth-first delivery doesn’t preserve causal order, it is used widely because it is
easy to implement and reliable: The delivery order is fixed and guaranteed. The order is not a function of
the delivery latency time. The only implementation requirement to support depth-first delivery is
this: When sending a notification, the sender must block until the receiver has finished handling the
notification.

#### Breadth-First

Breadth-first delivery is used primarily in concurrent systems. You can deliver notifications using
either procedure calls or shared resources, but the delivery must be asynchronous. The event source
must not block when sending a notification. Breadth-first delivery may provide causal ordering of
notifications in some cases.

![Breadth-first delivery timing](images/Breadth-firstDeliveryTiming.jpg)

In order for A to be able to send n1.1 and n1.2 in a breadth-first manner, A must not block when
sending n1.1. Right after sending n1.1, A sends n1.2. **The underpinning assumption in breadth-first
delivery is that t11 < t12**, as shown in Figure 3-41. In some situations, due to uncontrollable delivery
latencies, it might be possible to have t11 > t12. If this happens, n2 reaches C before n1.2, resulting
in non-causal order.

#### Race Conditions

Without explicit safeguards, breadth-first delivery can incur race conditions. To prevent a race
condition in the system shown in Figure 3-41, B must not deliver n2 to C before A delivers n1.2 to C.
If the values of t11 and t12 can vary, there could be situations in which C receives n2 before n1.2. The
problem with race conditions is that they are hard to duplicate and therefore hard to detect and fix,
but there are a number of workarounds.

One solution might be to rearrange the notification multicasting order. For example, if A sends
n1.1 to C first and then n1.2 to B, you can be confident that C gets the notification from A before
getting the one from B, regardless of B’s timing, as shown in Figure 3-42.

![Avoiding a race condition by reordering notifications](images/reorderingNotifications.jpg)

Another solution to race conditions is to distribute the multicasting machinery throughout the
system, as peer-to-peer architectures do. Instead of having A send two notifications, n1.1 and n1.2,
it sends only the first one. In this notification, A adds extra information telling B to send n1.2 to C
before doing anything else. The system is shown in Figure 3-43.

![Using a notification relay system to handle multicasting](images/relaySystemToHandleMulticasting.jpg)

The advantage of the relayer approach is that it is deterministically stable: C always gets n2 after
n1.2, because B is in charge of sending both. Of course, B needs to wait for n1.2 to be delivered to C
before sending n2, and can do so by using a synchronous delivery protocol.

**TIP -** Other solutions are possible for avoiding race conditions, but a completely generic solution that
is easy to implement doesn’t currently exist.

### Total Order

![A system consisting of three concurrent processes](images/totalOrderOfConcurrentProcesses.jpg)

How do you determine the partial order of ex
and ey from the point of view of P2? In other words, how do you know whether to deliver ex or ey first to P2?

Total order generally requires the presence of a centralized notification service that handles all
notifications between processes. In large systems, multiple networked machines, arranged in some
topology, can implement the service. When a notification arrives, it is delivered according to its
global timestamp.

There are two important variants of total order, first identified by Wilhelm and Schiper:34 strong
and weak. Strong total order is used in systems with mobile nodes that can disconnect from the
network and reconnect at a different physical network location. In these systems, strong total order
guarantees that messages are delivered in the same order to all intended recipients, even in the presence
of disconnections from the network and reconnections. Weak order applies to fixed systems, in
which nodes aren’t mobile and don’t disconnect and reconnect to the network.








