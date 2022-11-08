## Common questions
### Why naming Asset-Importer-Library assimp?
The founder-members of the Asset-Importer-Library are Germans and we thought that assimp was a nice shortcut. After some months we saw we were wrong :-).
### How to get the source
The repository of the Asset-Importer-Library is hosted on [Github](http://github.com/assimp).
You need a git client for your supported platform. Cloning the repository is easy:
>`git clone https://github.com/assimp/assimp.git`

### How to build the library from source
Asset Importer Library is using cmake to create project files. You can download it here: [CMake homepage](http://www.cmake.org/)
After installing it open a shell and change into the root-folder of the asset importer lib repository.. Now enter the following command:
>`cmake CMakeLists.txt -G <Name for your build environment>`

If you want to know which build environment can be used on your platform just type 
>`cmake` 

in your console. It will show you a list will all supported build environment generators for your platform. You can find more at [CMake Documentation Side](http://www.cmake.org/documentation/).

### I only need one loader, not the whole bunch
[[Configure CMake | Assimp CMake Options]] to disable unwanted importers.

## Common questions
### Increased number of vertices
Please check https://www.gamedev.net/forums/topic/633306-assimp-number-of-vertices/

### Optimize the size of the library
At first you can strip the exported symbols:
>`cmake CMakelists.txt -DASSIMP_BUILD_NO_EXPORT`

You can also set the optimization for size and speed.
## How to get the bounding boxes of the meshes?
Just check https://stackoverflow.com/questions/74311717/how-to-get-the-models-max-x-y-z-withing-loading-model-by-assimp

## Animations
### What is the offset matrix?
World matrix of each node(with bone name) = inverse of offset matrix of that bone.
Basically inverse of offset Matrix = world matrix of T pos. Also check the following tutorials and explanations:
* [http://ogldev.atspace.co.uk/www/tutorial38/tutorial38.html](Great Assimp Animation tutorial)
* [https://stackoverflow.com/questions/40807524/skeletal-animation-how-to-manually-derive-assimp-bone-offset-matrix](Another assimp offset matrix discussion)