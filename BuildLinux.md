# Building JNGL on Linux

First install JNGL's build dependencies according to the [README](https://github.com/jhasse/jngl/blob/master/README.md). Then clone JNGL:

```
git clone https://github.com/jhasse/jngl.git
cd jngl
```

Build JNGL using:

```
meson build --buildtype release
ninja -C build
```

Install it using:

```
sudo ninja -C build install
```

To build a program using JNGL use:

```
g++ main.cpp -std=c++11 $(pkg-config jngl --cflags --libs)
```

## Python bindings

When installing JNGL you should see a log message similar to this:

```
Installing jngl.so to /usr/local/lib64/python3.6/site-packages/jngl.so
```

Which means you are ready to use JNGL from Python 3.