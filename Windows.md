The windows installer needs the Icon as a .ico file.
With with this command ImageMagic creates the .ico file in the right dimensions. 

```
convert data/icon.webp -define icon:auto-resize="128,96,64,48,32,16" windows/logo.ico
```