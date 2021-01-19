
1. (Optional but recommended) Install [VS Code](https://code.visualstudio.com/) and the [C++ Addon](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools)
2. Install dependencies:
> * [Linux](https://github.com/jhasse/jngl#linux)
> * [Mac](https://github.com/jhasse/jngl#mac)
> * [Windows](https://github.com/jhasse/jngl#windows)
3. Create a project folder with tree sub folders (src, data, subprojects) and a CMakeLists.txt. Than open the project folder with VS Code
```
myproject/
├── src/
├── data/
├── subprojects/
└── CMakeLists.txt
```
4. Clone JNGL into subprojects
```
cd subprojects
git clone https://github.com/jhasse/jngl.git
```
5. Create a game.cpp file in src and add the [Hello World](https://github.com/jhasse/jngl/wiki/Tutorial2) code
> * Press F5 to Debugg your game 
6. Build for target platform
7. Setup CI for target platform with [GitLab](gitlab.com)
8. What’s next? Check out our [example game](https://gitlab.com/jhasse/ggj2020)
