# Introduction

The Python extensions provided here aim to simplify several workflows integrating Ladybug Tools as part of general engineering workstreams. They are distributed as part of the BHoM, and constitute a mirror-image of the LadybugTools Python environment created when installing Pollination. Currently Pollination version 1.3.3 is supported.

# Prerequisites
You must have the following installed in order for this toolkits Python environment installation to work fully:
- [Pollination 1.3.3](https://www.pollination.cloud/grasshopper-plugin) (other versions may work, but are untested)

... and that's it! Unless you want to use the tools via your BHoM UI of chioce (Grasshopper, Revit, Excel, ...). 

# Installing the LadybugTools_Toolkit Python environment
In your BHoM UI of choice, run the following method:
```
>>> BH.Engine.LadybugTools.Compute.InstallPythonEnv_LBT
```
Running this method will, if necessary, install the base BHoM Python environment. Once the base has been installed, then it will be used as the basis from which a new virtual Python environment is created, mirroring the Python environment provided by Pollination - but with the addition of the code available here.