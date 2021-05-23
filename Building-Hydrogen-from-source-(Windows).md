## Introduction

Since Hydrogen 1.1, the easiest way to build Hydrogen from source is by using msys2. Msys2 is "Software Distribution and Building Platform for Windows" which provides all necessary packages for Hydrogen's dependencies. The packages already contain binaries, so the time-consuming compilation of dependencies can be omitted.

We're providing a powershell build script which automates the process of building Hydrogen (including the installation of most of the necessary dependencies). By using the script, the build process can also be done by non-developers and requires (in the best case..) only very basic skills. 

In addition, this pages describes how to Debug Hydrogen on windows.

Limitation of this approach: There is currently no support for the Jack Audio Driver if you build Hydrogen via msys2.

## Prepare your build system

### Install msys2

Go to [https://www.msys2.org/](https://www.msys2.org) and download the Installer. Run the installer on your system. Run the msys2 application afterwards. A terminal window will open. Install git:

`pacman -S git`

Create a directory (whereever you want) and clone the Hydrogen git repository:

`mkdir /c/hydrogen-src`

`cd /c/hydrogen-src`

`git clone https://github.com/hydrogen-music/hydrogen.git`

You can close the msys2 terminal window now.

### Install python: 

Install python from  [https://www.python.org/downloads/](https://www.python.org/downloads/). The most recent version should be fine. 

If you use the "Install now" feature, please memorize or write down the installation directory of Python. If you choose "Customize installation", make sure that pip support is enabled.

## Building Hydrogen 


## Debugging Hydrogen 

