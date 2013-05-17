# Typing for Performance

Dynamic languages are slow, but why? 

## Modern Hardware

### Cache Misses

When optimizing for modern hardware, the most important thing to be aware of is cache-misses. This is what happens when you request a piece if memory you haven't read recently had therefore it isn't in the CPU's cache. Consequently you have to go out to relatively slow main memory to fetch it's value.

> Cache misses are approximately 100-300 instructions long. 

In other words, you can do 100-300 computations as long as you stay 100% on-cpu while waiting for one fetch from main memory. 

When you fetch data from main memory, the CPU will fetch more than just the data you requested. It will fetch a full "cache line" - which may be 16-128 bytes (TODO - nail that down more precisely). If your next data access is near-by the last one then you will get your answer quickly. 

The key to high-performance computation is placing data close together in the order you need to access it.

## This isn't the problem...

### Dynamic Definitions
It isn't dynamic class & method definition. Class and method definitions don't typically change much after the setup phase of a program. We can optimize method invocation as aggressively as static languages as long as we know how to invalidate our optimizations if there are new class/method definitions.

### Dynamic Method Invocation

The problem is when you invoke a method on an object you have to look up what method should respond to the message. This is effectively a hash look up. In a static language the caller can have a direct address of the method code an immediately begin execution without any lookups. This seemingly large cost can be minimized with a few basic algorithms such as keeping a list of the most used methods for an object. For invocations on objects you have a pointer to, Objective-C has shown dynamic invocation can be competitive with static invocation. (TODO: get #s on Objective-C vs non-virtual C++ vs virtual C++ invocations).

With JIT you can even generate optimistic code which assumes the object is going to be a certain type and is optimized to invoke the correct method (possibly inlined) immediately. This still requires a quick check to see if the object actually is the expected type, but if the object-class-id can be inlined in the code and the object respectively, then a simple equality check would not cause any cache misses a purely static language would.

### Dynamic Data Structures

The problem is dynamic data structures:

* every object is a hash - every member get/set is a hash lookup (poor cache locality)
* Fixnums auto-promote to BigInts (ruby)
* every non-basic object requires pointer traversal to access (poor cache locality)
* large arrays of non-basic objects are stored very inefficiently
* large arrays of basic objects (int/float) still have significant per-object overhead