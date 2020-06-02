# Welcome to the soxt wiki!

SoXt is a Linux/Unix Xt GUI library for Coin3D, a high-level, retained-mode toolkit for effective 3D graphics development. SoXt is derived from SoXt v1.4.0 with modifications made to support the Wizzer Works Magic Lantern projects.

SoXt is Free Software, published under the [BSD 3-clause license](http://opensource.org/licenses/BSD-3-Clause).

## Wizzer Works Offering

This project was created to provide a working version of SoXt that is compatible with the Wizzer Works Magic Lantern project. Future versions of Magic Lantern will continue to track any work done in the original project at (https://github.com/coin3d/soxt).

This version of SoXt should work independently of Magic Lantern and may be used for projects that are not related to the Wizzer Works technology. The ***master*** branch is the original source obtained from the Github web site. The ***magiclantern*** branch contains the modifications made to support Magic Lantern. The modifications are documented at [SoXt 1.4.0 Modifications](https://github.com/magic-lantern-studio/mle-documentation/wiki/SoXt-1.4.0-Modifications).

## Build Environment

This library is dependent on the [Coin3D](https://github.com/magic-lantern-studio/coin3d) project. Please build and install that project prior to building SoXt.

SoXt is built using CMake tools. It is maintained and tested on the Ubuntu 18.04 LTS 64-bit platform, although it should build for other Linux distributions.

For information on how to build SoXt:

* [[SoXt 1.4.0 Build Environment]]