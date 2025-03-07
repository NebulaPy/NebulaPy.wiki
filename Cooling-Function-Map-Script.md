Python script designed to process pion multi-ion simulation data to generate cooling rate maps for visual analysis.

The cooling maps for a chemical species $X$ are calculated using **NebulaPy** by evaluating the quantity

$$
C_X = \left(m_{\rm H}/\rho_0\right)^2  n_e n_{\rm X} \, \Lambda_{\rm X} (n_e, T)
$$

at each computational cell. Here, $n_e$ and $n_{\rm X}$ represent the electron density and species density within a given cell, both of which are computed using subroutines in **NebulaPy**. The cooling rates $\Lambda_{\rm X}$, which depend on electron density and temperature, are sourced from **NebulaPy**'s database. These rates account for bremsstrahlung, line radiation, and two-photon emission processes, covering a broad temperature range of $10-10^9$ K and electron densities spanning $1.0-10^6$ cm$^{-3}$. To ensure consistency, the normalization factor is chosen as $\left(m_{\rm H}/\rho_0\right)^2$, where $m_{\rm H}$ is the atomic mass of hydrogen. The reference density $\rho_0$ is set equal to the initial interstellar medium (ISM) density $\rho_0 = 10^{-23}$ g cm$^{-3}$.


## Overview
The code processes a series of silo files (simulation data files) containing data for various ions in a multi-ion bowshock simulation. The main tasks include:
- Batching the silo files by simulation time.
- Extracting geometric and chemical information.
- Calculating cooling rate maps across grid levels.
- Compute normalized cooling fucntion maps across grid levels. 
- Visualizing and saving these cooling maps as images.

### Dependencies
This script requires the following Python libraries:
- **NumPy**: Numerical computations and array handling.
- **matplotlib**: Visualization, with additional toolkits for axis manipulation.
- **NebulaPy**: Custom library for handling bowshock simulation data (geometric, chemical data, and cooling rate calculations).

### Code Sections

#### 1. Setup and Initialization

The script sets up directories and file paths for storing simulation results and loading data.

```python
import numpy as np
import os
import time
from NebulaPy.tools import util
import NebulaPy.src as nebula
import matplotlib.pyplot as plt
from mpl_toolkits.axes_grid1 import make_axes_locatable
from matplotlib.ticker import MultipleLocator, ScalarFormatter

output_dir = '/path/to/output/images'
silo_dir = '/path/to/silo/files'
filebase = 'simulation_file_base_name'
ion = 'O4+'
```

#### 2. Batch Processing of Silo Files

The script groups simulation files by time using the `batch_silos` function from the `NebulaPy.tools` module.

```python
batched_silos = util.batch_silos(
    silo_dir,
    filebase,
    start_time=None,
    finish_time=None,
    time_unit=None,
    out_frequency=None
)
```

#### 3. Simulation Data Loading

The `NebulaPy.pion` class is used to handle silo data, including geometric and chemical data loading.

```python
pion = nebula.pion(batched_silos, verbose=True)
pion.load_geometry(batched_silos[0], scale='pc')
N_grid_level = pion.geometry_container['Nlevels']
mesh_edges_min = pion.geometry_container['edges_min']
mesh_edges_max = pion.geometry_container['edges_max']
pion.load_chemistry()
```

#### 4. Cooling Map Calculation

The `NebulaPy.cooling` class calculates cooling rates based on the density and temperature at each time step.

```python
cooling = nebula.cooling(
    database='/home/tony/Desktop/NebulaPy/NebulaPy-DB',
    pion_ion=ion,
    verbose=True
)
```

#### 5. Loop Through Time Instants and Generate Cooling Maps

The code iterates through each batched silo file, extracting parameters (density, temperature, electron number density, ion number density) and computing the cooling rate and cooling function maps.

```python
for step, silo_instant in enumerate(batched_silos):
    sim_time = pion.get_simulation_time(silo_instant, time_unit='kyr')
    density = pion.get_parameter('Density', silo_instant)
    temperature = pion.get_parameter('Temperature', silo_instant)
    ne = pion.get_ne(silo_instant)
    n_ion = pion.get_ion_number_density(ion, silo_instant)

    cooling_rate_map = [np.zeros(shape) for shape in shape_list]
    for level in range(N_grid_level):
        level_cooling_rate_map = cooling.generate_cooling_rate_map(
            temperature=temperature[level], ne=ne[level])
        cooling_rate_map[level] = level_cooling_rate_map

    cooling_function_map = [np.zeros(shape) for shape in shape_list]
    for level in range(N_grid_level):
        cooling_function_map[level] = norm * ne[level] * n_ion[level] * cooling_rate_map[level]
```

#### 6. Visualization  
   The maps are visualized using Matplotlib, with custom colorbars.

### Usage

1. **Configure Paths**: Set `silo_dir` and `output_dir` to appropriate locations for silo files and output images.
2. **Define Simulation Parameters**: Adjust `filebase`, `start_time`, and `finish_time` as needed.
3. **Which Ion**: Specify which ion you would like to calculate.
3. **Run Script**: Execute the script to generate cooling maps across time steps.

### Notes
- Ensure that `NebulaPy` and its database are installed to compute cooling maps.