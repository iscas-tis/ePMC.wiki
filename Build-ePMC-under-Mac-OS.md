## Supported OS Versions

- macOS Sierra (10.12)
- Mac OSX EI Capitan (10.11)

If you have tested this guide under any other versions, please don't hesitate to tell us the results :)

## Installing Dependencies

### Homebrew

Mac OS users do not have a built-in package manager. But fortunately, we have home-brew, which help us to install the packages and manage the dependencies.

Please follow the instructions at [homebrew](http://brew.sh) to install.

### Version Control

Currently the project is still stored in a subversion repo. This should be rewrite when it's moved to GitHub or bitbucket.

### Java Developers' Kit

You can download an Oracle JDK from there [official website](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html). Note that the version should not be older than 1.8 as we're using quite a few new language features.

Remember, after the installation you have to manually set environment variable `JAVA_HOME` to the location where JDK is installed. Otherwise `mvn` will not work properly. For example, I installed my JDK at `\C:\Program Files\Java\jdk1.8.0_111`, and I should also add this directory to the environment variable `JAVA_HOME`.

### Maven

Maven is a software project management and comprehension tool. It can be downloaded from the maven website (http://maven.apache.org/). This is needed to manage the compilation of the several components of IscasMC.

Under windows, you need to download maven manually, extract it to anywhere you like, and add the path of maven binaries to the environment variable `PATH`.

### MinGW (Minimalist GNU for Windows)

The Make utility and a C/C++ compiler is required to compile the C/C++ libraries used internally by IscasMC such as the BDD engine CuDD and a native value-iteration implementation.

MinGW provides a solution to set up them automatically on Windows. The official installation tool can be found [here](
https://sourceforge.net/projects/mingw/files/Installer/mingw-get-setup.exe/download).

The packages you need for building ePMC is listed below.

- mingw32-gcc
- mingw32-gcc-g++
- mingw-developer-toolkit
- msys-bash
- msys-make
- msys-unzip

You can either install them in the GUI, or just open cmd,

    mingw-get install mingw32-gcc
    mingw-get install mingw32-gcc-g++
    [...]

Don't forget to add paths of both MinGW and MSYS binaries to `$PATH`. In my case I installed MinGW to `C:\MinGW`, and the paths to add are `C:\MinGW\msys\1.0\bin` and `C:\MinGW\bin`.

## Get the Source Code

Go to the folder where you want to place our code, right click anywhere and choose `Tortise SVN Checkout`. In the following part, we'll use <epmc> to denote the path where you put our source code.

## Build the Core

- Open terminal `cmd`, or any other alternative terminals you like.
- Switch to the folder `<epmc>` where you checkout our code.
- Type `mvn package` and maven will start to download the packages it needs, and then build the core part of ePMC.

## Build the Plugins

- Switch to the folder `<epmc>/plugins`
- Type `sh build.sh` and the build process will start. Somehow I found that the build process on windows is a lit bit slow, so you may have to wait for a few minutes.

## Package an ALL-IN-ONE jar file

Before packaging, let's make sure the command `jar` works on your system. If `jar` is not found under cmd environment, you have to manually put your JDK binaries path to the environment variable `PATH`. In my case, it is `C:\Program Files\Java\jdk1.8.0_111\bin`.

Now let's jump to `<epmc>/distributions'. There's several pre-defined distribution. In each distribution folder, you'll find a `build.sh`, describing which plugins are included in this distribution. A detailed list of distributions can be found [here]().

Here we just show how to package the most commonly-used one, named `standard`:

    cd standard
    sh build.sh
    java -jar iscasmc-standard.jar help

Well done! Now you'll find a long list of supported commands and options. You can follow our [tutorial]() to learn how to use this model checker :)

## Alternative Solutions

As delian-based linux distributions are supported, you can also make up a similar bash environment under Windows, basically the known approaches are:

### Cygwin
TBD.

### Ubuntu on Windows

If you're using Windows 10 with the anniversary update. You can simply open cmd and type

   bash

Then install ubuntu following the instructions. After that, please follow our build guide for [debian-based linux]().