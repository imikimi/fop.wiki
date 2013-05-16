# Programming Language Design

* [[Typing for Performance]]

## Delay as long as Possible

### Principle
> Remove any and all possible obstacles between a programmer's idea and running code.

### Potential obstacles
* optimization
* lack of visibility into how a library works
* declarations (type, etc)
* syntax errors
* setting up an environment
* compiling, linking, preprocessing, etc...

### For Productivity

This is good for productivity almost by definition. 

A counter-argument may be tools optimized for new projects sacrifice productivity on larger projects. For example, many still believe static typing is beneifical for managing large projects.

### For Performance

In addition to increased productivity, I believe this is the best way to get maximum performance out of a system. Today's computers are so complex and varied that any (lossy) pre-computation on one machine can lead to inferior performance on all others. Maximum performance requires full knowledge of the source code and the particular runtime environment and up-to-the-moment resource availability.

## Everything at Runtime (corolary)

### Principle
> Anything a programmer can do should be doable at runtime.

### Examples

* "eval"
* add classes
* add/remove methods
* add/remove members
* typing-for-performance

### For Power

If everything is available at runtime then the programmer has the power to script anything within the language itself. 