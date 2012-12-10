### Problems with Dynamic Typing for Performance

1. locals are typeless pointers
2. method parameters / return values are typeless pointers
3. members are typeless pointers
4. arrays are arrays of typeless pointers
5. members can be added over time (or removed)
6. object methods can change over time
7. class inheritance can change over time (adding modules dynamically in ruby for example)

Observation: Problems 1, 2, 6 and 7 can mostly be overcome with a [tracing JIT](http://en.wikipedia.org/wiki/Tracing_just-in-time_compilation).

The problem points that no dynamic language has overcome are 3, 4 & 5.

### Performance Problems with Typeless Pointers

a. can be nil
b. objects they point to can have different types at different times
  1. have to perform method dispatch on invocation
  2. can't inline method instructions
c. can't inline values
  1. will trigger a CPU cache miss to access
  2. bytes of overhead / object for the heap object "box"
  3. allocation / deallocation CPU costs (garbage collection)
