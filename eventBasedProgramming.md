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

Static coupling occurs between classes A and B when A contains references to symbols defined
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

Dynamic coupling is a run-time dependency.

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

### Logic Coupling

### Type Coupling

### Signature Coupling.

## Coupling Space

## Coupling Charts

## Coupling Diagrams

## Coupling Transforms

### Logic-Coupling Transforms

### Type-Coupling Transforms

### Common Coupling Scenarios

## Coupling with User-Defined Types

### Coupling Due to Interfaces

### Coupling Due to Method Parameters











