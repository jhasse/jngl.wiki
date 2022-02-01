# macOS

```
brew install emscripten
```

In your project:

```
emcmake cmake -Bbuild-web
cd build-web
make
open <your-target>.html
```