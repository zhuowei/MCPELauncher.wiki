BlockLauncher supports a simplified version of [sliceofcode](https://github.com/sliceofcode)'s MPEP format.

A simplified MPEP package is a renamed .zip file with the extension of .modpkg, and is basically a texture pack with a script included. All features of texture packs are supported, including atlas overriding.

A script can be placed in the script/ folder, and BlockLauncher will load this script. (Adding more than one script in that folder will load both of them, but this is not currently supported)

Download the sample simplified MPEP package: [modpkgtest.modpkg](https://drive.google.com/file/d/0B50ApLKOyu8beTNyY2wzd0JiYjg/view?usp=sharing).

The contents of the sample package:
images/terrain-atlas/log_0.png: texture overriding the oak tree trunk
script/main.js: ModPE script (just prints "I'm alive")