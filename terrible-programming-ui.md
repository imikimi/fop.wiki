# Compile Errors and Includes
When debugging compiler error understanding the include-file stack is essential. Why is that no compiler can clearly report the include stack? First, look at the screen shot below. It's UI is terrible. You should be able to tell at a glance exactly what the include stack is.

![Monolithic Program](/images/bad_examples/xcode_4_6_compiler_error_include_info_order.png)

Second, if you click on the selected line, then the line below then the line below that, these are the files it opens:

```
art_gl_toolkit.hpp    < (3)
kimi_editor_gl.cpp    < (1)
art_gl_engine.hpp     < (2)
```

However, this is the actual include stack for the error:

```
art_gl_toolkit.hpp    < file with the error (3)
art_gl_engine.hpp     < intermediate include (2) 
kimi_editor_gl.cpp    < file being compiled (1)
``` 

Here is a mock-up of a much better presentation:

![Monolithic Program](/images/mockups/good_compiler_error_reporting.png)