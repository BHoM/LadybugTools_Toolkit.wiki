This page is a WIP of plot types and examples. Plots are in active development and this page may quickly become out of date. 

Python files related to plots are available under C:\ProgramData\BHoM\Extensions\PythonCode\LadybugTools_Toolkit\src\ladybugtools_toolkit\plot

## Getting started

A useful workflow is to create a Jupyter notebook, using the BHoM LadybugTools_Toolkit environment. The code below sets up some simulation results we can use to create some plots below. 

```
from ladybugtools_toolkit.external_comfort.typology import Typologies, Typology, Shelter
from ladybugtools_toolkit.external_comfort.simulate import SimulationResult
from ladybugtools_toolkit.external_comfort.material import Materials
from ladybugtools_toolkit.external_comfort.external_comfort import ExternalComfort

# Add a path to an epw file here
epw_path = r"C:\Users\jramsden\Downloads\weather_file.epw"

typologies = [
    Typologies.OPENFIELD.value,
    Typologies.SKY_SHELTER.value
]

sr_conc = SimulationResult(epw_path, Materials.LBT_ConcretePavement.value, Materials.LBT_MetalSurface.value)
if not sr_conc.is_run():
    sr_conc.run()

comparison_comforts = []
for typology in typologies:
    comparison_comforts.append(ExternalComfort(sr_conc, typology))
```

## timeseries_diurnal.py
![download](https://github.com/BHoM/LadybugTools_Toolkit/assets/142492848/2d6cba74-2417-4fe6-b183-ad500527b041)
```
from ladybugtools_toolkit.plot import diurnal
from ladybugtools_toolkit.ladybug_extension.datacollection import collection_to_series

plot = diurnal(collection_to_series(comparison_comforts[0].universal_thermal_climate_index), period="monthly")
```

## timeseries_heatmap.py
![download](https://github.com/BHoM/LadybugTools_Toolkit/assets/142492848/0c71bda6-828c-4acb-99fb-11f21d6c7127)
```
from ladybugtools_toolkit.plot import heatmap
from ladybugtools_toolkit.ladybug_extension.datacollection import collection_to_series

plot = heatmap(collection_to_series(comparison_comforts[0].universal_thermal_climate_index))
```

## utci_comfort_band_comparison.py
![download](https://github.com/BHoM/LadybugTools_Toolkit/assets/142492848/be02d2b9-8bf3-4d11-ae7b-31cd1257d1e4)
```
from ladybugtools_toolkit.plot import utci_comfort_band_comparison

utcis = [u.universal_thermal_climate_index for u in comparison_comforts]

plot = utci_comfort_band_comparison(utcis, identifiers=["Concrete Pavement", "Reflective Metal"])
```

## utci_comparison_diurnal.py
![download](https://github.com/BHoM/LadybugTools_Toolkit/assets/142492848/56ef78c3-cad8-4a10-a20f-0358a0d5b0ae)
```
from ladybugtools_toolkit.plot import utci_comparison_diurnal_day

utcis = [u.universal_thermal_climate_index for u in comparison_comforts]

plot = utci_comparison_diurnal_day(utcis, month=1, collection_ids=["Concrete Pavement", "Reflective Metal"])
```

## utci_heatmap_difference.py
![download](https://github.com/BHoM/LadybugTools_Toolkit/assets/142492848/4257100a-a979-4873-beb1-db2faddfc721)
```
from ladybugtools_toolkit.plot import utci_heatmap_difference

plot = utci_heatmap_difference(comparison_comforts[0].universal_thermal_climate_index, comparison_comforts[1].universal_thermal_climate_index)
```

## utci_distance_to_comfortable.py
![download](https://github.com/BHoM/LadybugTools_Toolkit/assets/142492848/09be1d52-1e76-40b6-971b-03c4bf81b3a0)
```
from ladybugtools_toolkit.plot import utci_distance_to_comfortable

plot = utci_distance_to_comfortable(comparison_comforts[0].universal_thermal_climate_index)
```

## utci_heatmap.py
![download](https://github.com/BHoM/LadybugTools_Toolkit/assets/142492848/334c02ce-6a24-4bbb-a458-76bf06890fe6)
```
from ladybugtools_toolkit.plot import utci_heatmap

plot = utci_heatmap(comparison_comforts[0].universal_thermal_climate_index)
```

## utci_pie.py
![download](https://github.com/BHoM/LadybugTools_Toolkit/assets/142492848/c387cd22-32a3-4efe-a089-a39805582cc7)
```
from ladybugtools_toolkit.plot import utci_pie

plot = utci_pie(comparison_comforts[0].universal_thermal_climate_index)
```

## week_profile.py
![download](https://github.com/BHoM/LadybugTools_Toolkit/assets/142492848/82e6c0db-6e89-4b5b-94c5-0cbc71a95191)
```
from ladybugtools_toolkit.plot import diurnal
from ladybugtools_toolkit.ladybug_extension.datacollection import collection_to_series

plot = diurnal(collection_to_series(comparison_comforts[0].universal_thermal_climate_index), period="weekly")
```

## wind_speed_direction_frequency.py
![download](https://github.com/BHoM/LadybugTools_Toolkit/assets/142492848/ffcf13f4-2753-47f0-b887-d8923729a879)
```
from ladybugtools_toolkit.plot._wind import wind_speed_direction_frequency
from ladybug.epw import EPW

epw = EPW(epw_path)

plot = wind_speed_direction_frequency(
    epw.wind_speed,
    epw.wind_direction
)
```

## windrose_py
![download](https://github.com/BHoM/LadybugTools_Toolkit/assets/142492848/c0dc3f63-809b-46ff-a911-c90439356575)
```
from ladybugtools_toolkit.plot import windrose
from ladybug.epw import EPW

epw = EPW(epw_path)

plot = windrose(
    epw.wind_direction,
    epw.wind_speed
)
```

## Axes and figures

Some plot types return an axis object rather than a figure object. This provides more flexibility as multiple axes can now be added to the same figure. 

To set up a figure with a single axis:

```
import matplotlib.pyplot as plt
from ladybugtools_toolkit.plot import utci_journey

fig, ax = plt.subplots(1, 1, figsize=(10,3))
utci_journey([23,34,12], ax=ax)
```

This sets up a figure with a single subplot (the `1, 1` means 1 subplot along and 1 subplot down), sets its size, and adds a utci_journey to the figure. 