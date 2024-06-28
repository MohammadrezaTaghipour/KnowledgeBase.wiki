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



### Static Coupling

### Dynamic Coupling

### Static vs. Dynamic Coupling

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











