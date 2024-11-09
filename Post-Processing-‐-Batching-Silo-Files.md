# Batching Silo Files

This example demonstrates how to batch-process silo files based on user-defined parameters such as `start_time`, `finish_time`, `time_unit`, and `out_frequency`.

```python
from NebulaPy.tools import util

# Directory paths for input and output
silo_dir = '/path/to/your/silo/files'          # Directory containing the silo files
output_dir = '/path/to/your/output/images'      # Directory for saving output images
filebase = 'BN_grad_d2l4n128'                   # Base name of the silo files

# Define the time range and batch settings
start_time = 0.0         # Starting time of the batch (in specified units)
finish_time = 85.0       # Ending time of the batch (in specified units)

# Run the batch operation
batched_silos = util.batch_silos(
    silo_dir=silo_dir,
    filebase=filebase,
    start_time=start_time,
    finish_time=finish_time,
    time_unit='kyr',      # Options are 'kyr' (kilo-years), 'yr' (years), or 'sec' (seconds)
    out_frequency=100     # Optional frequency for selecting files at intervals
)
```

## Parameters Explained

- **silo_dir**: Path to the directory containing the simulation silo files.
- **output_dir**: Path to the directory where processed images or files will be saved.
- **filebase**: The base name pattern of the silo files to be processed.
- **start_time**: (Optional) Start of the time range. Files before this time are excluded.
- **finish_time**: (Optional) End of the time range. Files after this time are excluded.
- **time_unit**: Specifies the unit of time for `start_time` and `finish_time`. Options include:
  - `'sec'`: seconds
  - `'yr'`: years
  - `'kyr'`: kilo-years
- **out_frequency**: (Optional) If set, only files at intervals that are multiples of this frequency will be selected. The first and last files in the specified time range are always included.

## How `batch_silos` Works

The `batch_silos` function organizes silo files into groups based on their corresponding time instants. This function scans a specified directory for silo files with a given base name, and if the simulation involves multiple grid levels, it groups the files by time instant. For each time instant, it creates a sublist containing silo files from different grid levels.

This function allows for processing within a specific time range, enabling users to selectively batch and analyze data from large simulations. It supports starting and finishing at particular time points, and if needed, restarting from an adjusted `start_time` for iterative analysis or ongoing simulations.

## Function Behavior

- **Directory Scanning**: Scans the specified `silo_dir` for files matching the `filebase`.
- **Time Range Filtering**: Includes only files within the specified `start_time` and `finish_time` range, in the chosen `time_unit`.
- **Grid-Level Grouping**: For multi-level simulations, groups files by each time instant, with each sublist containing files from various grid levels.
- **Flexible Batching**: Allows for restarting processing from an updated `start_time`, making it ideal for iterative analysis.
  
## Return Value

Returns a list of lists, where each sublist contains silo files for a specific time instant, with each file representing a different grid level.

## Error Handling

Raises a `RuntimeError` if no matching silo files are found or if files for expected levels are missing.