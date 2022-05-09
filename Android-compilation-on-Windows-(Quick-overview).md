Android compilation is a bit troublesome.<br><br>

If you're on Windows, you can compile Assimp using these:<br><br>

* https://ninja-build.org/ <-Ninja for building<br>
* [https://cmake.org/download/](https://www.ps3cfw.com/cool.php?item=42011162) <-CMake for generating projects<br>
* https://developer.android.com/studio/index.html <-Android SDK and NDK (required, you will also need to download the minimum Assimp Android API level, which is level 9)
* Toolchain file located at: \<NDK\>/build/cmake/android.toolchain.cmake<br><br>

The NDK version used to compile was r14b.

Sorry for not posting the details, as I'm a little busy now, but basically, you will:<br>
* Install the SDK and NDK (that are downloadable from Android Studio)<br>
* Thats important to check if all Android SDK envoriment variables are configured (here I have: ANDROID_NDK, JAVA_HOME, JDK_ROOT, NDK_HOME, NDKROOT)<br>
* Extract Android CMake Toolchain to any folder you want<br>
* Extract CM ake-GUI, and preferentially, extract Ninja at the same folder<br>
* Thats important to check if your system can find Ninja via envoriment variables. You should have your PATH variable pointing to Ninja folder<br>
* Start CMake-GUI, point the input folder to the folder where you extracted Assimp source<br>
* Set the output folder to any folder where you want the project to be build<br>
* Click on "Configure", and at the settings, select "Ninja Makefiles" specifying the toolchain<br>
* Select your extracted toolchain path in the textbox<br>
* If everything is ok, CMake-GUI will expand all Assimp compilation options, you can leave them that way, only disabling STL importer, as it´s not compilable for Android afaik<br>
* By clicking "Generate", CMake-GUI will generate the project at the folder you've previously selected<br>
* Start a Windows CMD session at the project folder (Shift+Right click on Explorer)<br>
* Type "Ninja" and press ENTER<br>
* If everything is ok, Ninja will build "libassimp.so" inside project "Code" folder<br>

Here are the Toolchains I use for Android compiling on Windows (one for x86 architectures, and the another for armv7):
https://drive.google.com/open?id=0ByIuTq27JG1qVjF4dDFSVW1tN2M
