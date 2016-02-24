![Reis](https://github.com/marcelomesmo/Reis/blob/master/Reis/assets/Reis-logo-small.png)

1. [What is Reis?](#what-is-reis)
2. [Install Guide](#install-guide)

# What is Reis?

**Reis** is a cross-platform 2D game engine writen in C++11 and SDL2.

Reis is in development since 2015. Currently refactoring since February, 2016.

# Install Guide

Download the latest version here:

Or clone repository and add to your project.

## Visual Studio 2013

Follow these steps:

1. Extract Reis to your local directories. Place it anywhere you'd like. You should preferably put it in a folder that you dedicate to holding all your development libraries for Visual Studio. 
We will be using C:\vs_libs.

2. Open Visual Studio and create a new Empty Project.

![Create Project](https://github.com/marcelomesmo/Reis/blob/master/wiki-imgs/install1.png)

3. Go to Project Properties.

![Project Properties](https://github.com/marcelomesmo/Reis/blob/master/wiki-imgs/install2.png)

4. Path: **Configuration Properties** > **VC++ Directories** > **Include Directories**  
Now we have to tell Visual Studio to search for header files in the include folder. 
Under Configuration Properties in the VC++ Directories menu, select the Include Directories field, click the tiny down arrow button, and click edit.

![Include Headers](https://github.com/marcelomesmo/Reis/blob/master/wiki-imgs/install3.png)

5. Click the folder icon, and then click the button that pops up.

![Add folder](https://github.com/marcelomesmo/Reis/blob/master/wiki-imgs/install4.png)

6. Now find the folders you extracted and select the include folder and click OK.

![Add folder](https://github.com/marcelomesmo/Reis/blob/master/wiki-imgs/install5.png)

Now Visual Studio knows where to find the header files.  
If you get an error that the compiler can't find Reis.h, it means you messed up this step.  

7. Path: **Configuration Properties** > **VC++ Directories** > **Library Directories**  
Next we're going to tell Visual Studio to search for library files in the library folder we just extracted. Select the Library Directories field, and again go for the tiny down arrow button and then click edit.

![Include Lib](https://github.com/marcelomesmo/Reis/blob/master/wiki-imgs/install6.png)

8. Click the folder icon, and then click the button that pops up.

![Add folder](https://github.com/marcelomesmo/Reis/blob/master/wiki-imgs/install7.png)

9. Now go find the lib folder you extracted.

![Add folder](https://github.com/marcelomesmo/Reis/blob/master/wiki-imgs/install8.png)

This is important: most compilers still compile 32bit binaries by default to maximize compatibility. We will be using the 32bit binaries for this tutorial set. It doesn't matter if you have a 64bit operating system, since we are compiling 32bit binaries we will be using the 32bit library.

10. Path: **Configuration Properties** > **Linker** > **Input** > **Additional Dependencies**  
In order to compile code, we have to tell the Visual C++ to link against the libraries. 
Go under Linker in the Input menu, edit the additional dependencies.

![Linker](https://github.com/marcelomesmo/Reis/blob/master/wiki-imgs/install9.png)

11. Now paste **Reis.lib;** into the Additional dependencies field and click OK.

![Linker](https://github.com/marcelomesmo/Reis/blob/master/wiki-imgs/install10.png)

Now Visual Studio knows to link against the extension library.  
**Possible Error:** *Undefined reference error after compiling*.

12. Path: **Configuration Properties** > **Linker** > **System** > **SubSystem**  
Under Linker in the System menu, set the subsystem.

![SubSystem](https://github.com/marcelomesmo/Reis/blob/master/wiki-imgs/install11.png)

You can set it to Windows if you don't want console output, and Console if you do want console output. For this tutorial set, errors will be printed on the console, so I recommend leaving it as a console application as you are still learning and prototyping. If you get an error about an entry point not being defined or unresolved external symbol _main it means you skipped this step.  

13. Now operating system needs to be able to find the .dll files for the extension library while running.

Go find the lib folder you extracted from the extension library and copy all of the dll files and put them either your project's working directory (where the vcxproj file is at), or inside of the system directory. C:\WINDOWS\SYSTEM32 is the 32bit windows system directory and C:\Windows\SysWOW64 is the 64bit system directory of 32bit applications. I'm assuming we're making 32bit applications.  
  
14. Have fun.


Learn more about [How To Use](https://github.com/marcelomesmo/Reis/wiki/How-to-Use).
