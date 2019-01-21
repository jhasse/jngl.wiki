We now want to print "Hello World!" on the screen. This can be easily done by calling `jngl.print` and passing the coordinates:

```cpp
import jngl

jngl.showWindow("Tutorial 2 - Printing Text", 800, 600)
while jngl.running():
    jngl.updateInput()
    jngl.print("Hello World!", -100, -10)
    jngl.swapBuffers()
jngl.hideWindow()
```

[[Next Tutorial|Tutorial3Python]]