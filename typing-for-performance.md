# Typing for Performance

Dynamic languages are slow, but why? 

## Modern Hardware

### Cache Misses

When optimizing for modern hardware, the most important thing to be aware of is cache-misses. This is what happens when you request a piece if memory you haven't read recently had therefore it isn't in the CPU's cache. Consequently you have to go out to relatively slow main memory to fetch it's value.

> Cache misses are approximately 100-300 instructions long. 

In other words, you can do 100-300 computations as long as you stay 100% on-cpu while waiting for one fetch from main memory. 

When you fetch data from main memory, the CPU will fetch more than just the data you requested. It will fetch a full "cache line" - which may be 16-128 bytes (TODO - nail that down more precisely). If your next data access is near-by the last one then you will get your answer quickly. 

The key to high-performance computation data locality. Place data  accessed close together in time close together in memory. 

## Not the Problem...

### Dynamic Definitions are not performance problems
Class and method definitions don't typically change much after the setup phase of a program. We can optimize method invocation as aggressively as static languages as long as we know how to invalidate our optimizations if there are new class/method definitions.

### Dynamic Method Invocation is not a performance problem

The problem is when you invoke a method on an object you have to look up what method should respond to the message. This is effectively a hash look up. In a static language the caller can have a direct address of the method code an immediately begin execution without any lookups. This seemingly large cost can be minimized with a few basic algorithms such as keeping a list of the most used methods for an object. For invocations on objects you have a pointer to, Objective-C has shown dynamic invocation can be competitive with static invocation. (TODO: get #s on Objective-C vs non-virtual C++ vs virtual C++ invocations).

With JIT you can even generate optimistic code which assumes the object is going to be a certain type and is optimized to invoke the correct method (possibly inlined) immediately. This still requires a quick check to see if the object actually is the expected type, but if the object-class-id can be inlined in the code and the object respectively, then a simple equality check would not cause any cache misses a purely static language would.

## The Problem
### Dynamic Data Structures

The problem is dynamic data structures:

* every object is a hash - every member get/set is a hash lookup (poor cache locality)
* Fixnums auto-promote to BigInts (ruby)
* every non-basic object requires pointer traversal to access (poor cache locality)
* large arrays of non-basic objects are stored very inefficiently
* large arrays of basic objects (int/float) still have significant per-object overhead

## The Solution
### Guaranteed (Static) Data-Types
If the compiler knows the exact type of the data you are invoking a method on, it can directly invoke the correct method without any checks (except maybe null-pointer).

### Fixed Fields
If you can guarantee a certain named field will always be present, even if you don't know the type, then you don't have to do a hash-look up in the members table.

### Inline Object Fields
If you can further guarantee the field will always be non-null and no-one else ever needs a direct pointer to it, then the compiler can inline the data for that object directly inside yours. This is a solid win for data-locality. It also avoids null-pointer checks.

Inline objects require 0 checks. A method invocation on that object can be 100% inlined and directly executed with 0 overhead. For example, if the method just returns the value of a nested inline field, then the entire method can be just one machine instruction to load that data from memory which is probably already in cache.

### Arrays of Inline Custom Objects
The last key speedup is allowing you to define arrays of inline objects. This allows you to store data with zero overhead. For example, an array of Points which consiste of two inline 32-bit floats will contain exactly and only 2 32-bit floats for each object, one after the other in memory.

This is another win for data locality, especially if you typically processes chunks of the array at once. It is yet another data-locality win since it reduces memory overhead and allows you to have more data on CPU at a time.

### The GC Win
Inlining objects can be a huge boon for GC. Every inline object requires zero time to GC. If you had an array of 100,000 points, that's 100,001 objects for GC to walk everytime it passes. If it is an inline array, that's 1 object. 