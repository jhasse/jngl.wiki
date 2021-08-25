## Adding an Icon

In your `ios/Info.plist` file add

```xml
  <key>CFBundleIconFile</key>
  <string>${MACOSX_BUNDLE_ICON_FILE}</string>
```

Create an icns file:

```sh
#!/bin/bash

set -eux

mkdir AppIcon.iconset
sips -z 16 16     logo1024.png --out AppIcon.iconset/icon_16x16.png
sips -z 32 32     logo1024.png --out AppIcon.iconset/icon_16x16@2x.png
sips -z 32 32     logo1024.png --out AppIcon.iconset/icon_32x32.png
sips -z 64 64     logo1024.png --out AppIcon.iconset/icon_32x32@2x.png
sips -z 128 128   logo1024.png --out AppIcon.iconset/icon_128x128.png
sips -z 256 256   logo1024.png --out AppIcon.iconset/icon_128x128@2x.png
sips -z 256 256   logo1024.png --out AppIcon.iconset/icon_256x256.png
sips -z 512 512   logo1024.png --out AppIcon.iconset/icon_256x256@2x.png
sips -z 512 512   logo1024.png --out AppIcon.iconset/icon_512x512.png
cp logo1024.png AppIcon.iconset/icon_512x512@2x.png
iconutil -c icns AppIcon.iconset
rm -r AppIcon.iconset
```

In your CMakeLists.txt:

```cmake
	set_source_files_properties(ios/AppIcon.icns PROPERTIES MACOSX_PACKAGE_LOCATION Resources)
	target_sources(your-executable PRIVATE ios/AppIcon.icns)
```