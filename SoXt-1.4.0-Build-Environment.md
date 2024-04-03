This page describes how to build version 1.4.0 the SoXt GUI for Coin 3D. These instructions use the new CMake build environment (autoconf method has been deprecated). Original instructions may be found on the [BuildWithCMake](https://github.com/coin3d/coin/wiki/BuildWithCMake) wiki page in the coin project.

## Table of Contents
* [Dependencies](#dependencies)
* [Download the Source](#download-the-source)
* [Use the Magic Lantern Branch](#use-the-magic-lantern-branch)
* [SoXt Build Instructions](#soxt-build-instructions)
  * [Run CMake](#run-cmake)
  * [Build SoXt](#build-soxt)
  * [Install SoXt](#install-soxt)

# Dependencies

SoXt has the following dependencies:

````
sudo apt-get install libmotif-dev libxmu-dev libxpm-dev cmake
````

# Download the Source

The Coin 3D SoXt source code resides on Github (https://github.com/magic-lantern-studio/soxt). It is in a Git repository and the following command can be used to retrieve the source:

````
git clone --recurse-submodules --branch magiclantern https://github.com/magic-lantern-studio/soxt soxt
````

This will create the _soqt_ directory and set the branch to _magiclantern_, bringing in the sogui modifications made for the Magic Lantern project.

Note that the master branch contains the source from the original Coin3D SoXt v1.4.0 repository on Github. The master branch will not be modified unless it is necessary to be maintained (i.e. bug fixes) outside the scope of Magic Lantern

# SoXT Build Instructions

These instructions focus on building the SoXt GUI library using CMake. The instructions are geared towards an Ubuntu 18.04 LTS host development platform.

## Run CMake

Use _cmake_ to generate a build environment with UNIX Makefiles.

````
cmake -Hsoxt -Bsoxt_build -G "Unix Makefiles" -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/usr/local -DCMAKE_PREFIX_PATH="/usr/local" -DSOXT_BUILD_DOCUMENTATION=OFF
````

This will create a **soxt_build** directory containing the build Makefile hierarchy.

> [!NOTE]
> To create a Debug version of SoXt, use "**-DCMAKE_BUILD_TYPE=Debug"**.

## Build SoXt

Build the SoXt library, **libSoXt.so**:

````
cd soxt_build
make
````

## Install SoXt

To install the library, header files and documentation, do the following:

````
make install
````

The library will be installed in _/usr/local/lib/libSoXt.so_. The header files will be installed in the _/usr/local/include_ directory. HTML pages are populated in the _/usr/local/share/doc/soxt/html_ directory. The manual pages are installed into _/usr/local/man_.