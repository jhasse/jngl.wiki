# Tutorial 1 - First Window

To start using JNGL you need to import its module:

```py
import jngl
```

The first function to call is showWindow. You pass the title of the new window and its width and height.

```py
jngl.showWindow("Tutorial 1 - First Window", 800, 600)
```

Then we start with the main loop. The Function jngl.running will always return True until the user closes the Window.

```py
while jngl.running():
	jngl.updateInput()
	# Here we can do all the drawing
	jngl.swapBuffers()
```

The SwapBuffers function actually displays everything you have drawn before to the screen. For now we don't want to draw anything, a blank window is enough.

Try to run this program and you should see a blank window. When you close it our program should end.

[[Next tutorial|Tutorial2Python]]