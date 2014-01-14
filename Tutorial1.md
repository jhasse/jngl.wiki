# Tutorial 1 - First Window

To start using JNGL you need to include its header file:

```cpp
#include <jngl.hpp>
```

Then we can start with the main function. The first function to call is showWindow. You pass the title of the new window and its width and height.

All functions are in the namespace jngl.

```cpp
int main() {
	jngl::showWindow("Tutorial 1 - First Window", 800, 600);
```

Then we start with the main loop. The Function jngl::running will always return true until the user closes the Window.

```cpp
	while (jngl::running()) {
		jngl::updateInput();
		// Here we can do all the drawing
		jngl::swapBuffers();
	}
}
```

The SwapBuffers function actually displays everything you have drawn before to the screen. For now we don't want to draw anything, a blank window is enough.

Try to compile this program and you should see a blank window. When you close it our program should end.

[[Next tutorial|Tutorial2]]