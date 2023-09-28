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
//![download](https://user-images.githubusercontent.com/84443868/211318968-e9fcb2ae-f636-4a58-926f-ba19e6e34874.png)
![download](https://github.com/BHoM/LadybugTools_Toolkit/assets/142492848/2d6cba74-2417-4fe6-b183-ad500527b041)
```
from ladybugtools_toolkit.plot import diurnal
from ladybugtools_toolkit.ladybug_extension.datacollection import collection_to_series

plot = diurnal(collection_to_series(comparison_comforts[0].universal_thermal_climate_index), period="monthly")
```

## timeseries_heatmap.py
![download](https://user-images.githubusercontent.com/84443868/211319237-0813ae1e-0333-41b4-b9b1-598857addb6d.png)
```
from ladybugtools_toolkit.plot import heatmap
from ladybugtools_toolkit.ladybug_extension.datacollection import collection_to_series

plot = heatmap(collection_to_series(comparison_comforts[0].universal_thermal_climate_index))
```

## utci_comfort_band_comparison.py
![download](https://user-images.githubusercontent.com/84443868/208896167-66118f2c-6412-4eb0-a5c7-718e84c17656.png)
```
from ladybugtools_toolkit.plot import utci_comfort_band_comparison

utcis = [u.universal_thermal_climate_index for u in comparison_comforts]

plot = utci_comfort_band_comparison(utcis, identifiers=["Concrete Pavement", "Reflective Metal"])
```

## utci_comparison_diurnal.py
![download](https://user-images.githubusercontent.com/84443868/209164457-39751aa3-57e7-4290-b7d4-6cf4a3327355.png)
```
from ladybugtools_toolkit.plot import utci_comparison_diurnal_day

utcis = [u.universal_thermal_climate_index for u in comparison_comforts]

plot = utci_comparison_diurnal_day(utcis, month=1)
```

## utci_heatmap_difference.py
![download](https://user-images.githubusercontent.com/84443868/209175026-d3ced157-da91-4efc-b649-b1a7e0f1076e.png)
```
from ladybugtools_toolkit.plot import utci_heatmap_difference

plot = utci_heatmap_difference(comparison_comforts[0].universal_thermal_climate_index, comparison_comforts[1].universal_thermal_climate_index)
```

## utci_distance_to_comfortable.py
![download](https://user-images.githubusercontent.com/84443868/208897023-721b61dd-51c7-4700-a79e-5a38e38afd6a.png)
```
from ladybugtools_toolkit.plot import utci_distance_to_comfortable

plot = utci_distance_to_comfortable(comparison_comforts[0].universal_thermal_climate_index)
```

## utci_heatmap.py
![download](https://user-images.githubusercontent.com/84443868/209180250-3fd57e4a-4d52-4f29-aaaf-f0c894473690.png)
```
from ladybugtools_toolkit.plot import utci_heatmap

plot = utci_heatmap(comparison_comforts[0].universal_thermal_climate_index)
```


## utci_pie.py
![download](https://user-images.githubusercontent.com/84443868/208898704-bfa38478-4b14-4d45-805a-4f4f6db47be1.png)
```
from ladybugtools_toolkit.plot import utci_pie

plot = utci_pie(comparison_comforts[0].universal_thermal_climate_index)
```
## week_profile.py
![download](https://user-images.githubusercontent.com/84443868/210841097-a5915c34-ec36-4683-a722-ea1c836228c6.png)
```
from ladybugtools_toolkit.plot import diurnal
from ladybugtools_toolkit.ladybug_extension.datacollection import collection_to_series

plot = diurnal(collection_to_series(comparison_comforts[0].universal_thermal_climate_index), period="weekly")
```
## wind_speed_direction_frequency.py
![download](https://user-images.githubusercontent.com/84443868/210842144-73bcce02-782e-417e-8df0-57c95a388384.png)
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
![download](https://user-images.githubusercontent.com/84443868/210842731-6403c30a-a361-404a-89af-0a3fb1a75865.png)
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