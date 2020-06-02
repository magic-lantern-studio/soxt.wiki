This page documents the modifications made to the SoXT GUI library for Magic Lantern. The modifications are dependent upon the changes made to the [sogui git submodule](https://github.com/magic-lantern-studio/sogui/wiki/sogui-Modifications), where most of the patches have been applied.

## Table of Contents
* [SoXt Modifications](#soxt-modifications)

# **SoXt Modifications**

The following modifications were made to the **soxt** library:

  1. Moved _setSeekMode(SbBool enable)_ method in **SoXtViewer.h** from 'protected' to 'public'. This was done by modifying the template **SoGuiViewer.h.in** in the _sogui_ submodule since **SoXtViewer.h** is generated via **SoGuiViewer.h.in**. 
  2. Moved _isSeekMode()_ method in **SoXtViewer.h** from 'protected' to 'public'. This was done by modifying the template **SoGuiViewer.h.in** in the _sogui_ submodule since **SoXtViewer.h** is generated via **SoGuiViewer.h.in**.
  3. Moved _setSeekMode(SbBool enable)_ method in **SoXtExaminerViewer.h** from 'protected' to 'public'. This was done by modifying the template **SoGuiExaminerViewer.h.in** in the _sogui_ submodule since **SoXtExaminerViewer.h** is generated via **SoGuiExaminerViewer.h.in**.
  4. Moved _setSeekMode(SbBool enable)_ method in **SoXtFlyViewer.h** from 'protected' to 'public'. This was done by modifying the template **SoGuiFlyViewer.h.in** in the _sogui_ submodule since **SoXtFlyViewer.h** is generated via **SoGuiFlyViewer.h.in**.
  5. Moved _setSeekMode(SbBool enable)_ method in **SoXtPlaneViewer.h** from 'protected' to 'public'. This was done by modifying the template **SoGuiPlaneViewer.h.in** in the _sogui_ submodule since **SoXtPlaneViewer.h** is generated via **SoGuiPlaneViewer.h.in**. 
  6. Moved _setSeekMode(SbBool enable)_ method in **SoXtWalkViewer.h** from 'protected' to 'public'. This was done by modifying the template **SoGuiWalkViewer.h.in** in the _sogui_ submodule since **SoXtWalkViewer.h** is generated via **SoGuiWalkViewer.h.in**. 

These modifications are now available in the *magiclantern* branch in the **soxt** Github project. Refer to https://github.com/magic-lantern-studio/soxt/tree/magiclantern for the source code.
