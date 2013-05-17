## Shane Brinkman-Davis' Thoughts

Here is a random summary of all the implications I'm aware of:

### Language Options

* Option: optional, never-null pointers. Note: You still need nullable pointers otherwise your linked-lists never end. This can work, but IMO, it's "static-typing-creep". I've become pretty anti typing-for-safety.

* Option: Special types which are used instead of NULL, like the blog linked above, don't seem to me to solve anything. They are just creating a different kind of NULL. You can still get runtime errors unless they fall into the never-null category above.

* Option: method invocation on NULL returns NULL (ala Objective-C). I'm not convinced this is useful in all contexts. In Ruby whenever I have a Nil-invocation it is a bug that needs fixing. This technique would hide my errors. I do agree that once the code it shipped it may be better to "carry on as best as possible", but I wonder if this is really the best way to achieve that effect. Another thing to note - Objective-C is only part object-oriented. Would this still work well in ObjC if everything were an object? Functions, integers, etc? (just an interesting question)

* Option: Hoare talks about disjoint sets as an alternative to pointers, but he correctly points out it is unrealistically cumbersome.

### The Ruby Way

Part of the problem is syntactical. Testing to see if a pointer is NULL before using it is tedious in many languages.

Ruby does several things here that, to me at least, minimize the problem.

* Ruby's logic system, specifically && and || make dealing with NULL pointers syntactically elegant: 
  ```ruby
  my_obj && my_obj.invoke_method # logically equivalent to Objective-C
  ```
* The ruby "AndAnd" gem provides a nice, steamlined version: 
  ```ruby
  my_obj.andand.invoke_method
  ```
* (not in ruby) an obvious syntactic solution would be to refine it down to:
  ```ruby
  my_obj &&. invoke_method

  # or

  # ruby already has a ".." operator, but it would be a nice alternative. 
  # &&. is "logically" consistent, but '..' is visually nicer
  # of course, in model-based programming, this is just a "view" option
  my_obj..invoke_method 
  ```
* In Ruby, Nil is an instance of NilClass and is fully functional, customizable object. You can convert Ruby to work like Objective-C with the following three lines of code:

  ```ruby
  class NilClass
    def method_missing(method_name,*args); nil; end
  end
  ```

### Libraries, Erlang and the Larger Problem
Another part of the problem is libraries. In ObjC, a NULL dereference crashes your program. This is clearly unfortunate. But in Javascript, a NULL reference simply terminates the event that was being processed. In any type-safe language (Java, C#, Javascript, Ruby, etc...), it is straightforward to create event systems with this behavior.

Erlang's notion of "let it fail" is pretty good. Instead of preventing crashing, Erlang encourages it. On any error, crash!. Their solution to is making it easy to setup monitoring processes that get notified when other processes crash. A monitor can then trivially restart the crashed process. This isn't too different from Javascript event termination on error.

### My Language Design Choice

At the language level, I think Ruby's system, possibly with the &&. operator, is the right answer. Specifically:

* Nil is an instance of NilClass - and is a fully functional object
* We use Ruby-Truth ("false and nil are false, everything else is true")
* The && and || operators are implemented as (a ? b : nil) and (a ? a : b) respectively

I think we can achieve Erlang-like elegance for process management through good libraries.

It is likely Interactive-Execution and visualizations will make any remaining nil-pointer problems obvious.