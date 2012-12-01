# Principle of Exposure and Transparency

> Bugs become trivial with the right kind of exposure and enough transparency. <cite>Shane Brinkman-Davis</cite>

> "Scientific advances are enabled by a technology advance that allows us to see what we have not been able to see before." -<cite>Lloyd Watts</cite> (Neuroscientist, quoted in "The Signulariy is Near" by Kerzweil p. 143)

## What We Can't See

### The Semantic Parse Tree

How did the parser interpret your code? It should be trivial to know what the parser thinks your code means.

### Compiler - Parse Tree -> Machine Code

What optimizations where used? List them. Explain them. Explain them with the explicit context of the code that it was applied to. What optimizations couldn't be used because of insufficient information? What additional information could the programmer add to enable the optimization?

### Runtime Heap

We have almost no visualization of what the runtime heap looks like. A simple start would be to organize the heap in an artificial tree. Don't who all the tree at once, but determine how big each branch is and show its relative size compared to other branches. Size is just one stat to visualize. Here are some other ideas to visualize per branch:

* bytes
* objects
* waste/overhead
* cpu time (user/system/wall)
* num objects created over time (all time / per unit-time)
* parallel/serial activity
* object age (newest/oldest/average/median)
* depth
* branching factor (min/max/av/median)

### Constant Variations

Constants which have arbitrary values often need to be visualized to figure out what the right value is. UI construction tools are one example (Interface Builder, "Visual" in Visual studio). Bret Victor has many good examples in: [learnable programming](http://worrydream.com/LearnableProgramming/).

### Error State & Exceptions

An error happens and halts execution. Now, figure out what the bug is. Stack traces is a good first step (not always available). However, even in a single-threaded app, the stack trace is just one horizontal slice of a 2D image (all stack traces over time). Often the bug is not somewhere up the current call-stack. It is in some previous call-stack.

### Execution History

What happened over time? Imagine a single-threaded app and a graph with time on the x-axis and stack-depth on the y-axis. Imagine another time-graph showing your app's cpu load over time. There are any number of time-series graphs that could be shown that would give us a much better understanding of what's happening. Now, imagine you could pick a time in these charts and "zoom in" and see the detailed state of the program at that time?