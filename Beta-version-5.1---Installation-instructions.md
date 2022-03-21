The LadybugTools Toolkit has recently been expanded to include some methods to access Ladybug Tools from within the BHoM. This includes the ability to set up a Python environment with a single command, and then access Ladybug functionality directly from BHoM methods. 

While this toolkit continues to be developed, some additional steps are required for users who wish to try out the LadyBugTools Toolkit with Beta 5.1. In future versions, these steps will be automated, but for now these steps must be followed as set out below. 

1) Locate this folder on your computer: `C:\ProgramData\BHoM\Settings\Python`. (If the path does not exist, then create additional folders until it does.)
2) Download or save a copy of [LadybugTools_Toolkit.json](https://github.com/BHoM/LadybugTools_Toolkit/blob/main/LadybugTools_Engine/Python/LadybugTools_Toolkit.json) to `C:\ProgramData\BHoM\Settings\Python` *
3) Download or save a copy of [Python_Toolkit.json](https://github.com/BHoM/Python_Toolkit/blob/main/Python_Engine/Python/Python_Toolkit.json) to `C:\ProgramData\BHoM\Settings\Python` *

\* If you can't see a download button in these links, then just copy the file contents to the clipboard, and save as a json file in a text editor to the location in step 1.

In the end, you should have:

![image](https://user-images.githubusercontent.com/84443868/159006023-e69367e4-01e2-42fc-8794-a9e962b7c3aa.png)

To test if this has worked correctly, run the `InstallLadybugToolsPythonEnvironment` method with `run = true`.

### Q&A ###

*I already have one or both of these files in this location*

It is advised to use the .json files linked in this article, rather than any other files you may have in this location. However, it is advised to make a backup of any pre-existing files, saved to a different location. 

*I am planning to reinstall the 5.1 beta, will this affect these files?*

You may find the installer tidies up these files as part of reinstallation. If the files no longer appear in your system, you will need to redownload them as per this article.
