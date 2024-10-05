# ATLAS9 Model Parameters

The **ATLAS9** model grid provides stellar atmosphere models over a comprehensive range of metallicity, surface gravity, and effective temperature. This allows for the modeling of various stellar types, from cool dwarf stars to hot, massive stars, and everything in between. 

### Overview
The ATLAS9 model includes grids for the following parameters:

- **Metallicity [M/H]**: Metallicity reflects the abundance of elements heavier than hydrogen and helium relative to the solar composition. The grid spans a range of metallicity values, from highly metal-poor stars to stars with higher-than-solar metal content.
- **Gravity log(g)**: Surface gravity, a measure of the gravitational acceleration at the surface of a star, is represented in the grid with a wide range of values suitable for different types of stars, from giants (low gravity) to dwarfs (high gravity).
- **Effective Temperature (Teff)**: The grid covers a wide range of effective temperatures, from relatively cool stars to very hot stars, with uneven spacing to capture relevant changes in stellar atmospheres across the temperature spectrum.

### Model Parameters

| **Parameter**           | **Values**                                                                                                                                  |
|-------------------------|--------------------------------------------------------------------------------------------------------------------------------------------|
| **Metallicity [M/H]**    | -0.5, -1.0, -1.5, -2.0, -2.5, -0.0, 0.0, +0.0, +0.2, 0.2, +0.5, 0.5                                                                       |
| **Gravity log(g)**       | 0.0, 0.5, 1.0, 1.5, 2.0, 2.5, 3.0, 3.5, 4.0, 4.5, 5.0, +0.0, +0.5, +1.0, +1.5, +2.0, +2.5, +3.0, +3.5, +4.0, +4.5, +5.0                  |
| **Effective Temperature**| 3500 K to 50000 K (with an uneven grid)                                                                                                    |

### Detailed Descriptions

- **Metallicity [M/H]**: 
    - This parameter defines the abundance of metals (all elements heavier than hydrogen and helium) relative to solar metallicity.
    - Available values: **-2.5, -2.0, -1.5, -1.0, -0.5, 0.0, +0.2, +0.5**
    
- **Gravity log(g)**: 
    - The logarithm of surface gravity (g) measured in cm/s².
    - Available values: **0.0 to 5.0** in steps of **0.5**, where lower values represent giant stars and higher values correspond to dwarf stars.
    
- **Effective Temperature (Teff)**: 
    - The surface temperature of a star, with the grid covering temperatures from **3500 K** to **50000 K**. The grid is uneven, with more models at certain temperature ranges.

### Usage
The ATLAS9 model grid provides a flexible framework for studying stellar atmospheres across a wide range of conditions, making it suitable for different astrophysical research and applications, including the study of stellar evolution, stellar populations, and synthetic photometry.
