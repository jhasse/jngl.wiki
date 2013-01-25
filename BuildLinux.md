# Building JNGL on Linux

To install JNGL's build dependencies use the following command on Ubuntu:

```
sudo apt-get install libglib2.0-dev libglu1-mesa-dev libgl1-mesa-dev libfreetype6-dev libfontconfig1-dev libxxf86vm-dev libxext-dev libjpeg62-dev libpng12-dev libvorbis-dev libopenal-dev scons libglew1.5-dev libboost-dev g++ libwebp-dev git
```

Then clone JNGL:

```
git clone https://github.com/jhasse/jngl.git
cd jngl
```

Build JNGL using:

```
scons
```

Intall it using:

```
sudo ./install.sh /usr
```

To build a program using JNGL use:

```
g++ main.cpp $(pkg-config jngl --cflags --libs)
```

## Python bindings

```
sudo apt-get install libboost-python-dev python3-dev
scons python=1
sudo cp python/libjngl.so /usr/lib/python3/dist-packages/jngl.so
```