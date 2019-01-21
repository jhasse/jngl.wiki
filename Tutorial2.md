We now want to print "Hello World!" on the screen. This can be easily done by calling `jngl::print` and passing the coordinates.

```cpp
#include <jngl.hpp>

JNGL_MAIN_BEGIN {
	jngl::showWindow("Tutorial 2 - Printing Text", 800, 600);
	while (jngl::running()) {
		jngl::updateInput();
		jngl::print("Hello World!", -100, -10);
		jngl::swapBuffers();
	}
} JNGL_MAIN_END
```

For this window size (800x600) JNGL's coordinate system has (0|0) at the center of the window and (-399|-299) at the top left and (400|300) at the bottom right.

[[Next Tutorial|Tutorial3]]