Android compilation is a bit troublesome.<br><br>

If you're on Windows, you can compile Assimp using these:<br><br>

https://ninja-build.org/ <-Ninja for building<br>
https://github.com/taka-no-me/android-cmake/blob/master/android.toolchain.cmake <-Toolchain for Android compilation
https://cmake.org/download/ <-CMake for generating projects<br>
https://developer.android.com/studio/index.html <-Android SDK and NDK (required, you will also need to download the minimum Assimp Android API level, which is level 9)<br><br>

Sorry for not posting the details, as I'm a little busy now, but basically, you will:<br>
*Install the SDK and NDK (that are downloadable from Android Studio)<br>
*Thats important to check if all Android SDK envoriment variables are configured (here I have: ANDROID_NDK, JAVA_HOME, JDK_ROOT, NDK_HOME, NDKROOT)<br>
*Extract Android CMake Toolchain to any folder you want<br>
*Extract CMake-GUI, and preferentially, extract Ninja at the same folder<br>
*Thats important to check if your system can find Ninja via envoriment variables. You should have your PATH variable pointing to Ninja folder<br>
*Start CMake-GUI, point the input folder to the folder where you extracted Assimp source<br>
*Set the output folder to any folder where you want the project to be build<br>
*Click on "Configure", and at the settings, select "Ninja Makefiles" specifying the toolchain<br>
*Select your extracted toolchain path in the textbox<br>
*If everything is ok, CMake-GUI will expand all Assimp compilation options, you can leave them that way, only disabling STL importer, as it´s not compilable for Android afaik<br>
*By clicking "Generate", CMake-GUI will generate the project at the folder you've previously selected<br>
*Start a Windows CMD session at the project folder (Shift+Right click on Explorer)<br>
*Type "Ninja" and press ENTER<br>
*If everything is ok, Ninja will build "libassimp.so" inside project "Code" folder<br>

To build the project for x86 architectures, you will have to change the toolchain "android.toolchain.cmake" file a little bit, as at least at my tests, CMake won´t find any valid x86 architecture. Make a backup of your file and rename. Replace the file contents by:<br>
https://pastebin.com/pdbkttNR
