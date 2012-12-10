## SBD Proposal (December 2012)

### Creating Optimized Objects:

1. every class has a prototype object (waving hands here for the moment)
2. prototype object is like any prototyping language - you can define methods and members on it
3. then you invoke one of
```
  my_prototype.optimize
  my_prototype.optimize :inline => [:x, :y]
  my_prototype.optimize :inline => :all
```

Afterwards, the member list is fixed. Whatever members were declared at that point are all there will ever be from then on. Non-inline members are still typeless pointers, but they can be accessed faster because they have dedicated slots in the object. The type and default values for inlined members are determined by the value of the prototype's members at optimization time.

### Creating Optimized Arrays

Just an optional parameter for "new":

  ```
  Array.new :inlined => inlined_object_prototype
  ```