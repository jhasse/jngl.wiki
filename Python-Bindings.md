JNGL had bindings to Python 3, but they were discontinued, as it is quite hard to get them to work on iOS, Android or consoles like the Switch.

You can still build them by switching to the [python branch](https://github.com/jhasse/jngl/tree/python):

```sh
sudo apt install meson python3-dev pybind11-dev # Debian/Ubuntu
git switch python
meson build-python -Dpython=true
sudo ninja -Cbuild-python install
```

When installing you should see a log message similar to this:

```
Installing jngl.so to /usr/local/lib64/python3.6/site-packages/jngl.so
```

Which means you are ready to use JNGL from Python 3. That's it, now `import jngl` should work!

# Games in Python using JNGL

* [**Somyeol2D**](https://github.com/jhasse/somyeol2d)<br>
  Platformer created for the Global Game Jam 2011
* [**Tudi**](https://github.com/jhasse/tudi)<br>
  Platformer created for a 10 days coding competition in 2009

# Pre-built Installer for Windows

Download and install Python 3.6 (32 bit) for Windows from [here](https://www.python.org/downloads/release/python-368/) ([direct link to the web-based installer](https://www.python.org/ftp/python/3.6.8/python-3.6.8-webinstall.exe)). Then install JNGL for Python from [the release page](https://github.com/jhasse/jngl/releases/tag/v1.4.0).