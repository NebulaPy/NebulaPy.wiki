
# Multi-Ion Emissivity Map Calculation and Visualization

## Overview
This script is designed to calculate and visualize the emissivity maps of specific ion emission lines, using astrophysical simulation data. It leverages the `NebulaPy` package and other libraries like `Astropy`, `Matplotlib`, and `Numpy` to process simulation data (silo files) and generate emissivity maps for ions such as `O2+` (Oxygen IV). These maps are then saved as high-resolution images in a specified output directory.

The primary goal of this script is to compute line emissivity for different grid levels and to visualize these emissivities through color maps, which represent physical properties of astrophysical plasmas.

## Requirements
- **NebulaPy**: A package for astrophysical simulations.
- **Astropy**: For handling physical units like time (`kyr`), temperature, etc.
- **Matplotlib**: For generating visual plots of the emissivity maps.
- **Numpy**: For numerical array operations.
- **Python 3.x**: Recommended Python version for compatibility with the libraries.

### Libraries Used:
- **NebulaPy.src**: Main simulation package for astrophysical models.
- **pypion.ReadData**: For reading silo files containing simulation data.
- **Astropy.units**: For consistent handling of physical units.
- **Matplotlib**: For plotting and visualizing data.
- **Numpy**: For numerical operations like array manipulations.
- **time**: For measuring execution time.
- **os**: For handling file system operations.

## Input Parameters

- **`silo_dir`**: Directory containing the simulation data in the form of silo files.
- **`filebase`**: Base name of the simulation data files (e.g., `'BN_grad_d2l4n128'`).
- **`pion_ion`**: The ion of interest (e.g., `'O2+'` for Oxygen IV).
- **`lines`**: A list of wavelengths of the emission lines to be calculated (e.g., `[4960.295, 5008.240]`).
- **`output_dir`**: Directory where the output emissivity maps (images) will be stored.
- **`electron_tolerance`**: A small threshold value used to avoid zero values for electron density.

## Key Steps

1. **Batching Silo Files**: 
   The script first batches the simulation data silo files based on time intervals, allowing for easy processing of multiple simulation steps.

2. **Loading Chemistry and Geometry**: 
   It loads the chemical and geometric parameters from the first silo file, which includes information on grid structure, coordinate systems, and simulation boundaries.

3. **Emissivity Calculation**: 
   For each grid level and row in the simulation:
   - It calculates the temperature and electron density.
   - A Chianti object is created to compute line emissivities for the specified emission lines.
   - The results are stored in an emissivity map for each line.

4. **Visualization**: 
   - For each emission line, the emissivity map is plotted using a logarithmic color scale.
   - The plot includes axes labels, a color bar, and annotations to indicate the simulation time.
   - Each plot is saved as a high-resolution PNG image with a specific naming convention.

5. **Runtime Tracking**: 
   The script tracks the runtime for each simulation step to optimize performance and ensure proper execution.

## Output

- **Emissivity Maps**: The script generates emissivity maps for each ion and emission line, which are saved as PNG images in the specified `output_dir`. Each image represents the spatial distribution of emissivity for a given ion and emission line.

- **Image Format**: The emissivity maps are saved with filenames that include the ion name, emission line wavelength, and simulation step number (e.g., `BN_grad_d2l4n128_coolmap_O2p_4960.295_0001.png`).

## Example Output
The generated image will look like the following, representing the emissivity of the `O2+` ion at a specific emission line wavelength (e.g., `4960.295` Å):

- **File name**: `BN_grad_d2l4n128_coolmap_O2p_4960.295_0001.png`
- **Content**: A color map visualizing the logarithmic scale of emissivity, with axis labels for the grid coordinates (e.g., `R (pc)` and `z (pc)`) and a color bar indicating the emissivity range.

## Runtime

- **Execution Time**: The script tracks the total runtime and the time taken for each simulation step. This helps in identifying any bottlenecks or performance issues, especially when working with large datasets.

## Usage Example

1. Set the path to your simulation data directory and specify the output directory:
   ```python
   silo_dir = '/path/to/silo/files'
   filebase = 'simulation_data_base_name'
   output_dir = '/path/to/output/images'
   ```

2. Set the ion of interest and the emission lines:
   ```python
   pion_ion = 'O2+'
   lines = [4960.295, 5008.240]
   ```

3. Run the script:
   ```bash
   python emissivity_map.py
   ```

The script will process the simulation data and generate emissivity maps for the specified lines and ion, saving them as images in the output directory.

## Code Walkthrough

### Batch Silo Files

The code starts by batching the silo files based on the time range:

```python
batched_silos = util.batch_silos(silo_dir, filebase, start_time=None, finish_time=None, time_unit=None, out_frequency=None)
```

### Loading Chemistry and Geometry

It loads the chemical properties and grid geometry from the simulation data:

```python
pion.load_chemistry()
pion.load_geometry(batched_silos[0])
```

### Emissivity Map Calculation

The main computation occurs within loops that process each grid level and row, calculating the emissivity for the chosen emission lines:

```python
for level in range(N_grid_level):
    for row in range(rows):
        # Calculate emissivity for each row
        chinati = nebula.chianti(temperature_row, ne_row, pion_ion=pion_ion, pion_elements=None)
        lines_emissivity_row = chinati.get_line_emissivity(line_list=lines)
```

### Plotting the Results

After calculating the emissivity, it generates a plot for each emission line:

```python
fig, ax = plt.subplots(figsize=(8, 6))
ax.imshow(np.log10(emissivity_map_dict[line][level]), cmap='inferno')
```

### Saving the Image

The final emissivity map is saved as a PNG image:

```python
plt.savefig(filepath, bbox_inches="tight", dpi=300)
```

## Future Improvements

- **Parallel Processing**: The script can be optimized by parallelizing the emissivity calculation across multiple cores.
- **Interactive Visualizations**: Incorporate interactive visualization tools for better analysis of emissivity maps (e.g., using `plotly`).
- **Error Handling**: Add more robust error handling for invalid data inputs and missing files.

## References

- [NebulaPy Documentation](https://nebula-py.readthedocs.io/)
- [Astropy Documentation](https://docs.astropy.org/en/stable/)
- [Matplotlib Documentation](https://matplotlib.org/stable/contents.html)
- [Chianti Atomic Database](https://www.chiantidatabase.org/)