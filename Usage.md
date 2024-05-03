## Python
Functionality of the code provided by LadybugTools_Toolkit is best accessed via Python directly. An example Jupyter notebook demonstrating some of these capabilities can be found [here](https://github.com/BHoM/LadybugTools_Toolkit/files/9824459/LBTtk_MicroclimateExample.ipynb.zip).

The workflow demonstrated runs an EnergyPlus surface temperature simulation, a Radiance incident annual hourly radiation simulation, calculation of effective MRT using SolarCal and then the application of a contextual shelter to give a UTCI result for the given EPW file and contextual surface material properties.

## BHoM
The same workflow is also demonstrated in Grasshopper [here](https://github.com/BHoM/LadybugTools_Toolkit/files/9824447/LBTtk_MicroclimateExample.gh.zip) using BHoM wrapped Python code to simplify access to those happiest using that interface (or any other interface in which BHoM is accessible). A list of methods that can be done this way are listed [here](Usage-within-a-BHoM-UI)