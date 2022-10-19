# Usage

## Python
Functionality of the code provided by LadybugTools_Toolkit is best accessed via Python directly. An example Jupyter notebook demonstrating some of these capabilites can be found [here]([[/assets/LBTtk_MicroclimateExample.ipynb]]).

The workflow demonstrated runs an EnergyPlus surface temperature simulation, a Radiance incident annual hourly radiation simulation, calculation of effective MRT using SolarCal and then the application of a contextual shelter to give a UTCI result for the given EPW file and contextual surface material properties.

## BHoM
The same workflow is also demonstrated in Grasshopper [here]([[/assets/LBTtk_MicroclimateExample.gh]]) using BHoM wrapped Python code tp simplify access to those happiest using that interface (or any other interface in which BHoM is accesible).