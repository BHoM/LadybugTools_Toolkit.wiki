_As of 24 June 2022, we now advise using the 5.2 installer (or later), which negates the need for this process._

The LadybugTools Toolkit has recently been expanded to include some methods to access Ladybug Tools from within the BHoM. This includes the ability to set up a Python environment with a single command, and then access Ladybug functionality directly from BHoM methods. 

While this toolkit continues to be developed, some additional steps are required for users who wish to try out the LadyBugTools Toolkit with Beta 5.1. In future versions, these steps will be automated, but for now these steps must be followed as set out below. 

Ensure you complete both Part A and Part B below. 

### Part A: Settings files ###

1) Locate this folder on your computer: `C:\ProgramData\BHoM\Settings\Python`. (If the path does not exist, then create additional folders until it does.)
2) Download or save a copy of [LadybugTools_Toolkit.json](https://github.com/BHoM/LadybugTools_Toolkit/blob/v5.1.%CE%B2.0/LadybugTools_Engine/Python/LadybugTools_Toolkit.json) to `C:\ProgramData\BHoM\Settings\Python` *
3) Download or save a copy of [Python_Toolkit.json](https://github.com/BHoM/Python_Toolkit/blob/v5.1.%CE%B2.0/Python_Engine/Python/Python_Toolkit.json) to `C:\ProgramData\BHoM\Settings\Python` *

\* If you can't see a download button in these links, then just copy the file contents to the clipboard, and save as a json file in a text editor to the location in step 1.

In the end, you should have:

![image](https://user-images.githubusercontent.com/84443868/159006023-e69367e4-01e2-42fc-8794-a9e962b7c3aa.png)

To test if this has worked correctly, run the `InstallLadybugToolsPythonEnvironment` method with `run = true`.

### Part B: Python files ###

1) Locate this folder on your computer: `C:\ProgramData\BHoM\Extensions\PythonCode\LadybugTools_Toolkit`. (If the path does not exist, then create additional folders until it does.)
2) Download the following ZIP folder and extract to the above folder:
[LadybugTools_Toolkit.zip](https://github.com/BHoM/LadybugTools_Toolkit/files/8317158/LadybugTools_Toolkit.zip)

In the end, you should have: 

![image](https://user-images.githubusercontent.com/84443868/159304271-be9b9ca5-997b-4b79-87cf-e4764857ed7d.png)

To test if this has worked correctly, set up the environment if required using `InstallLadybugToolsPythonEnvironment`. Then try to convert an epw file with the `EPWtoCSV` method.

### Q&A ###

*I already have one or some of these files in these locations*

It is advised to use the files linked in this article, rather than any other files you may have in these locations. However, it is advised to make a backup of any pre-existing files, saved to a different location. 

*I am planning to reinstall the 5.1 beta, will this affect these files?*

You may find the installer tidies up these files as part of reinstallation. If the files no longer appear in your system, you will need to redownload them as per this article.
