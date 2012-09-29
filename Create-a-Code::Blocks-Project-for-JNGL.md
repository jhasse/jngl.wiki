Code::Blocks is an open source IDE for developing C++ projects on Windows, Linux and Mac OS. It can be downloaded at the project page [http://www.codeblocks.org/](http://www.codeblocks.org/) or from the package repository in case you are using a Linux distribution. This tutorial uses Code::Blocks 10.05 from the Ubuntu software sources.

To create a project using JNGL you first have to start Code::Blocks. Then click **[File]->[New]->[Project...]**. A dialog box will pop up and ask you which kind of project you want to create. Choose **"Empty Project"** and click **"Go"**.
In the following wizard you will be asked for a project name and a project folder. The second wizard page contains compiler configurations. You can just leave the standard settings and press **"finish"**.

Once the project is created you will have to modify the built configuration. Click **[Project]->[Build Options...]**. In the following dialog choose the first entry (usually your project name above the entries _"Release"_ and _"Debug"_) in the left panel to ensure that you modify the build options for both build configurations _"Debug"_ and _"Release"_.

Then activate the **"Compiler Settings"** tab in the right panel and the **"Other Options"** tab within this panel. Enter `´pkg-config jngl --cflags´` into the text area below the tab's headline.

Then click the **"Linker Settings"** Tab and enter `´pkg-config jngl --libs´` into the "Other linker options" input area.

By default the project is created as a console application which means that a console window will appear if you compile and run a project. To change that you have to click **[Project]->[Properties...]**. Then hit the **"Build Targets"** tab and change the select box from _"Console application"_ to _"GUI application"_ for both build configurations _"Debug"_ and _"Release"_. Hit **"Ok"** to accept your changes.

Finally you will have to add a new cpp file. Click **[File}->[New]->[Empty File]**. __Code::Blocks__ will ask you if you want to add the file to your project. Choose **"Yes"** and type in _"main.cpp"_ as the filename. Then you will be asked if you want to add the file to all of the build configurations. Ensure that the entries _"Debug"_ and _"Release"_ are checked and hit **"Ok"**.

Then copy the following code into the file, save, compile and run the project:

```
#include <jngl.hpp>

int main()
{
	jngl::ShowWindow("Tutorial 1 - First Window", 800, 600);
	while(jngl::Running())
	{
		// Here we can do all the drawing
		jngl::SwapBuffers();
	}
	return 0;
}
```

(This is the code from the [Tutorial 1 - First Window](https://github.com/jhasse/jngl/wiki/Tutorial1) )