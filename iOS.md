## Adding an Icon

In your `ios/Info.plist` file add

```xml
	<key>CFBundleIconFiles</key>
	<array>
		<string>Icon-40.png</string>
		<string>Icon-40@2x.png</string>
		<string>Icon-60@2x.png</string>
		<string>Icon-76.png</string>
		<string>Icon-76@2x.png</string>
		<string>Icon-Small.png</string>
		<string>Icon-Small@2x.png</string>
		<string>Icon.png</string>
		<string>Icon@2x.png</string>
	</array>
```

Resize your source icon file:

```sh
#!/bin/bash

set -eux

#!/bin/bash

set -eux

mkdir icons
convert logo1024.png -resize 57x57 icons/Icon.png
convert logo1024.png -resize 114x114 icons/Icon@2x.png
convert logo1024.png -resize 29x29 icons/Icon-Small.png
convert logo1024.png -resize 58x58 icons/Icon-Small@2x.png
convert logo1024.png -resize 40x40 icons/Icon-40.png
convert logo1024.png -resize 80x80 icons/Icon-40@2x.png
convert logo1024.png -resize 120x120 icons/Icon-60@2x.png
convert logo1024.png -resize 76x76 icons/Icon-76.png
convert logo1024.png -resize 152x152 icons/Icon-76@2x.png
```

In your CMakeLists.txt:

```cmake
	file(GLOB ios_icons "ios/icons/*.png")
	set_source_files_properties(${ios_icons} PROPERTIES MACOSX_PACKAGE_LOCATION Resources)
	target_sources(your-executable PRIVATE ${ios_icons})
```