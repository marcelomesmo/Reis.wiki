![Reis](https://github.com/marcelomesmo/Reis/blob/master/Reis/assets/Reis-logo-small.png)

1. [What is Reis?](#what-is-reis)
2. [Installing](#installing)

# What is Reis?

**Reis** is a cross-platform 2D game engine writen in C++11 and SDL2.

Reis is in development since 2015. Currently refactoring since February, 2016.

# Installing

Download the latest version here:

Or clone repository and add to your project.

## Visual Studio

--UNDER CONSTRUCTION --

Follow these steps:

1. Extract Reis to your local directories.
2. Open your project and go to project properties.
(image)
3. Now we have to tell Visual C++ to search for header files in the include folder. 
Under Configuration Properties in the VC++ Directories menu, select the Include Directories field, click the tiny down arrow button, and click edit.
(image)
4. Click the folder icon, and then click the button that pops up.
(image)
5. Now find the folders you extracted and select the include folder and click OK.
(image)
Now Visual Studio knows where to find the header files. If you get an error that the compiler can't find Reis.h, it means you messed up this step.
6. Next we're going to tell Visual C++ to search for library files in the library folder we just extracted. Select the Library Directories field, click the tiny down arrow button, and click edit.
(image)
7. Click the folder icon, and then click the button that pops up.
(image)
8. Now go find the lib folder you extracted.
(image)
This is important: most compilers still compile 32bit binaries by default to maximize compatibility. We will be using the 32bit binaries for this tutorial set. It doesn't matter if you have a 64bit operating system, since we are compiling 32bit binaries we will be using the 32bit library.
9. In order to compile code, we have to tell the Visual C++ to link against the libraries. Go under Linker in the Input menu, edit the additional dependencies.
(image)
10. Now paste
    Reis.lib;
into the Additional dependencies field and click OK.
Now Visual Studio knows to link against the extension library. If you get a bunch of undefined reference error after compiling, it means you messed up this step.
11. Now operating system needs to be able to find the dll files for the extension library while running.

Go find the lib folder you extracted from the extension library and copy all of the dll files and put them either your project's working directory (where the vcxproj file is at), or inside of the system directory. C:\WINDOWS\SYSTEM32 is the 32bit windows system directory and C:\Windows\SysWOW64 is the 64bit system directory of 32bit applications. I'm assuming we're making 32bit applications.
12. Have fun.



Learn more about [How To Use]().
