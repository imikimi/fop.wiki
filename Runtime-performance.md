Plan is to use [[optional typing for performance]].

### Problems with Dynamic Typing for Performance

1. typeless locals
2. typeless method inputs / outputs
3. typeless members
4. typeless arrays
5. variable member lists - members can be added/removed at runtime
6. object methods can change over time
7. class inheritance can change over time (mixins)

Observation: Problems 1, 2, 6 and 7 can mostly be overcome with a [tracing JIT](http://en.wikipedia.org/wiki/Tracing_just-in-time_compilation).

Problems purely dynamic languages can't overcome: 3, 4 and 5. Dynamically typed data structures cannot compete with statically typed ones.

### Performance Problems with Variable Member Lists (#5)

Members are stored in some sort of Hash. As such, there is additional memory overhead. There is also computational runtime overhead for every get and set.

### Performance Problems with Typeless Pointers

1. can be nil
2. objects they point to can have different types at different times
  1. have to perform method dispatch on invocation
  2. can't inline methods
3. can't inline values
  1. access causes CPU cache miss
  2. byte overhead / object for the heap object "box"
  3. allocation / deallocation CPU costs (garbage collection)