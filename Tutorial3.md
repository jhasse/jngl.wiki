# Tutorial 3 - Drawing images

To draw an image use `jngl::draw`. Let's say you have picture `jngl.png` lying next to your executable. Draw it like this:

```cpp
#include <jngl.hpp>
int main() {
	jngl::showWindow("Tutorial 3", 800, 600);
	while (jngl::running()) {
		jngl::updateInput();
		jngl::draw("jngl.png", jngl::getMouseX(), jngl::getMouseY());
		jngl::swapBuffers();
	}
}
```

As you can see the `getMouseX` and `getMouseY` functions are used to set the position. This way the picture follows your mouse position.

[[Next tutorial|Tutorial4]]