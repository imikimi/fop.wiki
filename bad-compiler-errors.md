# Bad Compiler Errors

### Insufficient Details (POETic failure)

This is the entirety of the OpenGL ES 2.0 linker error (iOS6):

```
ERROR: OpenGL ES 2.0 requires exactly one vertex and one fragment shader to validly link.
```

My code appears to be adding exactly one vertex and one fragment shader. Could you please show me exactly what you DID get? It would almost certainly make it clear to me how I screwed up. Thank you.

> Resolution: The problem ended up being I was passing to shader IDs, but the second one was garbage because it never actually got compiled. That in turn was cause by an uninitialized variable (got set to junk instead of 0).

> If the compiler error would have shown that the second shader ID was invalid, I would have discovered this much faster. If I had interactive-execution I would have noticed that my second shader ID was complete garbage. It should have been a clean "2".