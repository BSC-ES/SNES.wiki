# SNES - User guide

## How to configure

Activate the environment where SNES is installed; see [Installation](Installation). This guide
describes the current documented SNES behavior.

SNES can be configured using a configuration file as in:

```bash
snes_monarch -c "<PATH_TO_CONFIGURATION_FILE>/SNES.ini"

# mpirun -np 16 snes_monarch -c "<PATH_TO_CONFIGURATION_FILE>/SNES.ini"
```

Or by passing the same configuration options as arguments:

```bash
snes_monarch --original_file "<ORIGINAL_FILE_PATH>" --csv_path "<CSV_PATH>" --final_path "<FINAL_PATH>"
```

**Note:** If you use both, the configuration file and the arguments, the arguments will replace the
values in the configuration file.

To get the most updated description of the configuration parameters you can call the SNES help:

```bash
snes_monarch -h
```

### Minimal configuration and workflow

Create `/absolute/path/variables.csv` (semicolon-separated). Replace `O3` and its units with a
variable and units from your input file:

```csv
var_name;formula;units;vert_interp;horiz_interp;daily_stats;sum_levels
O3;O3;ppbv;False;False;;False
```

Create `/absolute/path/SNES.ini`:

```ini
[General]
original_file = /absolute/path/MONARCH.nc
csv_path = /absolute/path/variables.csv
data_type = float32
order = vert_interp, horiz_interp, daily_stats

[Outputs]
final_path = /absolute/path/output/<var_name>_<YYYYMMDDHH>.nc
final_format = netcdf
compression_level = 0
parallel_write = False
```

Run `snes_monarch -c /absolute/path/SNES.ini`. This example extracts one variable without
interpolation or statistics. Use absolute paths to avoid dependence on the launch directory.

For `snes_monarch` and `snes_esarchive`, a processing step runs only if it appears in `order` and is
enabled for that variable in the CSV. `daily_stats` must contain a statistic name; the interpolation
and summation flags are booleans. Their defaults are disabled. Changing `order` alone does not
enable the CSV flags. Reduction/formula evaluation precedes the listed steps in the MONARCH
workflow.

To sum levels, set `sum_levels=True` in the variable row and include `sum_levels` in `order`, for
example `order = sum_levels`. It is absent from the default order. To interpolate vertically, enable
`vert_interp`, provide `vertical_coordinate` and a comma-separated `level_list`, and include
`vert_interp` in `order`. Target levels must use the units of the selected coordinate (for example
metres for height or pascals for pressure, when those are the input coordinate units).

Intermediate output requires both an INI path (for example `reduced_path`) and a true CSV flag of
the same name. CSV output flags default to `True`, but INI intermediate paths default to `None`, so
no intermediate files are written by default. `final_path` follows the same path-plus-flag rule.
Processing can run without producing files if no output paths are configured.

### Choosing the saved data type

The global `data_type` option accepts `float32` (default), `float64`, or `None`/an empty value
(preserving native types):

```ini
[General]
data_type = float64
```

Override an INI value from the command line:

```bash
snes_monarch -c /absolute/path/SNES.ini --data_type float64
```

With an explicit `float32` or `float64`, SNES calls NES `to_dtype`, which converts loaded variable
arrays and sets each variable's `dtype` metadata. Both must agree: the standard NES NetCDF writer
uses this metadata to choose the stored type and can cast arrays back to the metadata type if they
differ.

- `snes_monarch` converts loaded input variables before formula evaluation and converts formula
  results.
- `snes_esarchive` and `snes_interp` load and convert input data in the formatting step, including
  runs with no interpolation or statistics.
- Daily statistics, vertical/horizontal interpolation and level summation convert their results to
  the configured type.
- Before every intermediate or final NetCDF write, SNES synchronizes arrays and dtype metadata. With
  an explicit type it uses `to_dtype`; in native mode it keeps arrays unchanged and updates dtype
  metadata to match their actual type. With `final_format=netcdf`, data variables are therefore
  saved as the configured `float32` or `float64`, for serial and parallel writes.

To preserve original/native variable types, either configuration is equivalent:

```ini
data_type = None
```

```ini
data_type =
```

The corresponding CLI options are `--data_type None` and `--data_type ""`. Omitting the option
entirely selects `float32`. Set `None` or an empty value explicitly to avoid forced dtype
conversions.

In native mode SNES does not force dtype conversions. A pass-through variable keeps its loaded type,
and different variables can keep different types. Formulas, statistics and interpolation follow
NumPy/NES type promotion: a result may have a different dtype from its input. SNES keeps that
resulting dtype rather than casting it back to the original input type. Before writing standard
NetCDF, metadata is aligned with the array dtype so NES does not silently cast the result to stale
input metadata. Packed inputs may be decoded by NetCDF on load; native mode preserves the
loaded/decoded dtype, not necessarily the on-disk packed integer type.

This option affects processing as well as output storage. Choosing `float64` cannot recover
precision already lost in a `float32` input. It is global, with no dedicated per-variable dtype
option, and does not change coordinate types.

**Format exceptions:** the NES `CAMS_RA` writer explicitly creates `float32` data variables
regardless of `data_type`, uses compression level 7 and `least_significant_digit=3`. Selecting
`data_type=float64` still affects SNES processing but does not make that format store doubles. GRIB
encoding and packing are configured separately through GRIB keys; `data_type` is not a GRIB
storage-type selector.

To inspect a standard NetCDF output, use `ncdump -h /absolute/path/output.nc`: data variables should
appear as `float` for `float32` or `double` for `float64`. Check the data variables rather than the
coordinate variables.

### Dates and input patterns

Without `start_date`, `original_file` names a single input file. For a sequence, use for example:

```ini
original_file = /absolute/path/input/MONARCH_<YYYYMMDDHH>.nc
start_date = 2022050300
end_date = 2022050500
chunk_size = day
```

The loop includes the end date when reached. Supported date formats include `YYYYMMDD`,
`YYYYMMDDHH`, `YYYYMMDD.HH`, `YYYY/MM/DD`, `DD/MM/YYYY`, and `YYYY-MM-DD_HH:mm:ss` (also
slash-separated dates and a space instead of the underscore). Chunk sizes are day/daily,
month/monthly and year/yearly.

Use `<YYYYMMDDHH>` or `<dateH>` for hourly dates and `<date>` for daily dates in input patterns.
`parse_path` also replaces `<YYYYMMDD>`, but the current input-pattern validator does not recognize
that alias; `<YYMMDD>` is recognized by that validator but is not replaced. Avoid both aliases for
dated inputs until the implementation is aligned. `<dateJ>` currently expands using `%Y%m%j` (year,
month, day of year), rather than a simple year/day-of-year representation.

Output paths support `<dateH>`, `<YYYYMMDDHH>`, `<date>`, `<YYYYMMDD>`, `<dateJ>`,
`<time_resolution>`, `<var_name>` and `<VAR_NAME>`. Output dates come from the first time value of
the dataset being written. `<STEP>` is additionally replaced for GRIB output. Timing paths use
`<SIZE>`, `<SPLIT_METHOD>` and `<NES_METHOD>`.

### Commands and input layouts

- `snes_monarch`: original MONARCH input, formulas and a variables CSV. Supports the first-hour
  filling options.
- `snes_esarchive`: inputs separated by variable; use an `original_file` pattern containing
  `<var_name>` and a variables CSV. Files needed for a variable are concatenated by NES.
- `snes_interp`: interpolation workflow using `--variables_list O3,NO2` instead of a variables CSV.
  `csv_path` is unused. `split_method` defaults to `balanced` and accepts `serial` or `balanced`.
  Interpolation flags are generated from `order`; configure the destination grid/vertical levels
  explicitly. This command shares the ES archive input reader.

Inspect each command with `-h`. Unknown parameters currently generate a warning, so review the
launch output for misspelled options.

### Restrictions and troubleshooting

- Horizontal interpolation needs either `dst_grid_from_file` or the parameters for `dst_grid_type`.
  A supplied grid file takes precedence. `rotated_nested` and its parent-grid options are not
  accepted by the current SNES parser.
- First-hour filling cannot use `nes_method=T`. Filling from `original_file` requires `start_date`
  and an input date pattern. Filling from `reduced_path` requires that path; filling from
  `final_path` requires that path and `final_format=netcdf`.
- For compression, use `compression_level` from 0 to 9 and `parallel_write=False`. Parallel NetCDF
  output cannot be compressed.
- `CAMS_RA` selects a NetCDF convention for the MONARCH final output. `BDRC` is a GRIB output type.
  Use the corresponding repository templates to configure GRIB keys; the keys CSV is
  comma-separated, unlike the semicolon-separated variables CSV.
- If an operation is skipped, check both `order` and its CSV flag. If no file is written, check the
  INI path and CSV output flag. Surface variables cannot be vertically interpolated.

### Configuration parameters (INI)

Use any of the [examples](Examples) as a template. The general INI template is included in the
[latest SNES source release](https://github.com/BSC-ES/SNES/releases/latest).

#### General parameters

##### Mandatory parameters

| Parameter       | Description                                                                                                                | Type | Default value |
| --------------- | -------------------------------------------------------------------------------------------------------------------------- | ---- | ------------- |
| `original_file` | Path to the MONARCH original file.                                                                                         | str  | **Mandatory** |
| `csv_path`      | Path to the CSV that contains all the variables information. [Variable configuration section](#variable-configuration-csv) | str  | **Mandatory** |

##### Configuration parameters

| Parameter                       | Description                                                                      | Type                                                              | Default value                            |
| ------------------------------- | -------------------------------------------------------------------------------- | ----------------------------------------------------------------- | ---------------------------------------- |
| `order`                         | Order of the workflow steps, separated by commas.                                | `daily_stats`, `vert_interp`, `horiz_interp`, `sum_levels`        | `vert_interp, horiz_interp, daily_stats` |
| `data_type`                     | Desired data type.                                                               | `float32`, `float64`, `None` or empty                             | `float32`                                |
| `avoid_first_hours`             | Number of hours to skip from the first time steps.                               | int                                                               | 0                                        |
| `avoid_last_hours`              | Number of hours to skip from the last time steps.                                | int                                                               | 0                                        |
| `start_date`                    | Starting date, substituted into `original_file` when it contains a date pattern. | str                                                               | \-                                       |
| `end_date`                      | Ending date for the `original_file` time loop. Defaults to `start_date`.         | str                                                               | Same as `start_date`                     |
| `chunk_size`                    | Chunk size between dates in the original file.                                   | `day`, `daily`, `month`, `monthly`, `year`, `yearly`              | `day`                                    |
| `fill_first_hour_from`          | Source used to fill the first hour, if needed.                                   | `original_file`, `reduced_path`, `final_path` or an absolute path | None: No fill                            |
| `fill_first_hour_days_backward` | Number of previous days to search when filling the first hour.                   | int                                                               | 3                                        |

##### Performance options

| Parameter            | Description                                               | Type                            | Default value                    |
| -------------------- | --------------------------------------------------------- | ------------------------------- | -------------------------------- |
| `time_info_path`[^4] | Path to the CSV that will contain the time information.   | str                             | None: No output                  |
| `split_method`       | Method used to split variables.                           | `default`, `serial`, `balanced` | `default`: variables in parallel |
| `nes_method`         | NES parallel method and axis used for reading or writing. | `X`, `Y`, `T`                   | `Y`                              |

#### Formatting parameters

| Parameter                               | Description                                 | Type | Default value                                     |
| --------------------------------------- | ------------------------------------------- | ---- | ------------------------------------------------- |
| `reduced_path`[^1]                      | Path to store the reduced outputs.          | str  | None: No intermediate reduced files to be written |
| `daily_stats_path`[^1].                 | Path to store the daily statistics outputs. | str  | None: No intermediate reduced files to be written |
| `sum_levels_path`[^1]                   | Path to store the sum levels outputs.       | str  | None: No intermediate reduced files to be written |

#### Vertical interpolation

| Parameter                    | Description                                                                                                                                                                                                                                           | Type | Default value           |
| ---------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---- | ----------------------- |
| `vert_interp_type`           | Vertical interpolation method. [Scipy.interp1d kind](https://docs.scipy.org/doc/scipy/reference/generated/scipy.interpolate.interp1d.html) or linear (faster with [numpy interp](https://numpy.org/doc/stable/reference/generated/numpy.interp.html)) | str  | `linear`                |
| `vertical_coordinate`        | Vertical coordinate variable name from the MONARCH original file.                                                                                                                                                                                     | str  | \-                      |
| `level_list`                 | Destination vertical levels as a list.                                                                                                                                                                                                                | str  | \-                      |
| `vert_interpolated_path`[^1] | Path to store the vertically interpolated intermediate outputs.                                                                                                                                                                                       | str  | None: No output         |
| `extrapolation_top`          | Extrapolation option for the values that are above the upper vertical level. Do extrapolation: True. (DEFAULT) Use top/down values: False. Do nothing: None (put NaNs). Use a number: -999, 0, or any other kind of numerical value                   | str  | False: No extrapolation |
| `extrapolation_bottom`       | Extrapolation option for the values that are below the lower vertical level. Do extrapolation: True. (DEFAULT) Use top/down values: False. Do nothing: None (put NaNs). Use a number: -999, 0, or any other kind of numerical value                   | str  | False: No extrapolation |

#### Horizontal interpolation

| Parameter                     | Description                                                                                                        | Type                                                                                                                                                                                                       | Default value                     |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------- |
| `horiz_interpolated_path`[^1] | Path to store the horizontally interpolated intermediate outputs.                                                  | str                                                                                                                                                                                                        | None: No output                   |
| `horiz_interp_type`           | Horizontal interpolation method.                                                                                   | str : (`NearestNeighbours` or `Conservative`)                                                                                                                                                              | `NearestNeighbours`               |
| `num_nearest_neighbours`      | Number of nearest neighbours to take into account.                                                                 | int                                                                                                                                                                                                        | 4                                 |
| `weight_matrix_path`          | Path to the weight matrix. If it doesn't exists, it will be created.                                               | str                                                                                                                                                                                                        | None: No read/write weight matrix |
| `erase_weight_matrix`         | Indicates if you want to erase pre-existent weight matrix.                                                         | bool                                                                                                                                                                                                       | False                             |
| `dst_grid_from_file`          | File with the projection of the destination grid. If it is not set, it has to be created with the next parameters. | str                                                                                                                                                                                                        | \-                                |
| `dst_grid_type`               | Projection to create the destination grid.                                                                         | str : (`lat_lon`, `lat-lon`, `regular`, `regular_ll`, `rotated`, `rotatedpole`, `rotated-pole`, `lcc`, `LCC`, `lambert`, `Lambert`, `lambert-conformal-conic`, `mercator`, `Mercator`, `global`, `Global`) | \-                                |

| Parameter | Description                          | Data Type | `dst_grid_type` |
| --------- | ------------------------------------ | --------- | --------------- |
| `inc_lat` | Grid spacing in latitude (degrees).  | float     | **global**      |
| `inc_lon` | Grid spacing in longitude (degrees). | float     | **global**      |

##### Regular Latitude Longitude domain

| Parameter  | Description                                     | Data Type | `dst_grid_type` |
| ---------- | ----------------------------------------------- | --------- | --------------- |
| `lat_orig` | Latitude origin (degrees). (Lower-left corner)  | float     | **regular**     |
| `lon_orig` | Longitude origin (degrees). (Lower-left corner) | float     | **regular**     |
| `inc_lat`  | Grid spacing in latitude (degrees).             | float     | **regular**     |
| `inc_lon`  | Grid spacing in longitude (degrees).            | float     | **regular**     |
| `n_lat`    | Number of latitude points.                      | int       | **regular**     |
| `n_lon`    | Number of longitude points.                     | int       | **regular**     |

###### Rotated domain

| Parameter        | Description                                          | Data Type | `dst_grid_type` |
| ---------------- | ---------------------------------------------------- | --------- | --------------- |
| `centre_lat`     | Latitude of rotated grid centre (degrees).           | float     | **rotated**     |
| `centre_lon`     | Longitude of rotated grid centre (degrees).          | float     | **rotated**     |
| `west_boundary`  | Western boundary of rotated grid (degrees).          | float     | **rotated**     |
| `south_boundary` | Southern boundary of rotated grid (degrees).         | float     | **rotated**     |
| `inc_rlat`       | Grid spacing in rotated latitude (rotated degrees).  | float     | **rotated**     |
| `inc_rlon`       | Grid spacing in rotated longitude (rotated degrees). | float     | **rotated**     |

###### Lambert Conformal Conic domain

| Parameter | Description                                                                                              | Data Type | `dst_grid_type` |
| --------- | -------------------------------------------------------------------------------------------------------- | --------- | --------------- |
| `lat_1`   | Standard parallel 1 (degrees). Corresponds to the `P_ALP` parameter in the GRIDDESC file.                | float     | **lcc**         |
| `lat_2`   | Standard parallel 2 (degrees). Corresponds to the `P_BET` parameter in the GRIDDESC file.                | float     | **lcc**         |
| `lon_0`   | Longitude of the central meridian (degrees). Corresponds to the `P_GAM` parameter in the GRIDDESC file.  | float     | **lcc**         |
| `lat_0`   | Latitude of the projection origin (degrees). Corresponds to the `Y_CENT` parameter in the GRIDDESC file. | float     | **lcc**         |
| `nx`      | Number of grid columns. Corresponds to the `NCOLS` parameter in the GRIDDESC file.                       | int       | **lcc**         |
| `ny`      | Number of grid rows. Corresponds to the `NROWS` parameter in the GRIDDESC file.                          | int       | **lcc**         |
| `inc_x`   | X-coordinate cell size (meters). Corresponds to the `XCELL` parameter in the GRIDDESC file.              | float     | **lcc**         |
| `inc_y`   | Y-coordinate cell size (meters). Corresponds to the `YCELL` parameter in the GRIDDESC file.              | float     | **lcc**         |
| `x_0`     | X-coordinate origin of grid (meters). Corresponds to the `XORIG` parameter in the GRIDDESC file.         | float     | **lcc**         |
| `y_0`     | Y-coordinate origin of grid (meters). Corresponds to the `YORIG` parameter in the GRIDDESC file.         | float     | **lcc**         |

###### Mercator domain

| Parameter | Description                                                                                    | Data Type | `dst_grid_type` |
| --------- | ---------------------------------------------------------------------------------------------- | --------- | --------------- |
| `lat_ts`  | Latitude of true scale (degrees). Defines where scale is preserved in the Mercator projection. | float     | **mercator**    |
| `lon_0`   | Longitude of the central meridian (degrees).                                                   | float     | **mercator**    |
| `nx`      | Number of grid columns.                                                                        | int       | **mercator**    |
| `ny`      | Number of grid rows.                                                                           | int       | **mercator**    |
| `inc_x`   | X-coordinate cell size (meters).                                                               | float     | **mercator**    |
| `inc_y`   | Y-coordinate cell size (meters).                                                               | float     | **mercator**    |
| `x_0`     | X-coordinate origin of grid (meters).                                                          | float     | **mercator**    |
| `y_0`     | Y-coordinate origin of grid (meters).                                                          | float     | **mercator**    |

#### Writing configuration

| Parameter           | Description                                                                                                | Type                                  | Default value       |
| ------------------- | ---------------------------------------------------------------------------------------------------------- | ------------------------------------- | ------------------- |
| `final_path`[^1]    | Path to store the final outputs.                                                                           | str                                   |                     |
| `final_format`      | final_path output format.                                                                                  | str : (`netcdf`, `grib2`, `CAMS_RA`)  | `netcdf`            |
| **Condition**       | `final_format=netcdf` or an intermediate file is selected.                                                 |                                       |                     |
| `compression_level` | Indicates the level of compression for the NetCDF. Integer from 0 (no compression) to 9 (max compression). | int                                   | 0 : No compression  |
| `parallel_write`    | Indicates if you want to write in parallel or not. Parallel is slow but less memory consumption.           | bool                                  | False: serial write |
| **Condition**       | `final_format=grib2`.                                                                                      |                                       |                     |
| `grib2_type`        | Type of output grib (forecast or analysis).                                                                | str: (`forecast`, `analysis`, `BDRC`) | \-                  |
| `grib2_template`    | Path to the Grib2 template file.                                                                           | str                                   | \-                  |
| `grib2_keys`        | Path to the Grib2 keys file (CSV). [Grib2 Keys CSV section](#grib2-keys-csv)                               | str                                   | \-                  |

### Variable configuration (CSV)

Use any of the [examples](Examples) as a template. The general CSV template is included in the
[latest SNES source release](https://github.com/BSC-ES/SNES/releases/latest).

| Column name               | Description                                                                                  | Usage                                                    |
| ------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------- |
| `var_name`                | Name of the output variable.                                                                 | **Mandatory**                                            |
| `formula`                 | [Formula section](#formula).                                                                 | **Mandatory**                                            |
| `units`                   | Units of the output variable.                                                                | **Mandatory**                                            |
| `reduced_path`            | Boolean to indicate if you want to write the reduced intermediate path.                      | Default: `True`                                          |
| `daily_stats`             | [Daily statistics section](#daily-statistics).                                               | Only needed if you want to calculate it.                 |
| `daily_stats_path`        | Boolean to indicate if you want to write the daily_statistics intermediate path.             | Default: `True`                                          |
| `sum_levels`              | Boolean to indicate if you want to sum all the vertical levels.                              | Only needed if you want to calculate it.                 |
| `sum_levels_path`         | Boolean to indicate if you want to write the sum levels intermediate path.                   | Default: `True`                                          |
| `horiz_interp`            | Boolean to indicate if you want to interpolate horizontally.                                 | Only needed if you want to calculate it.                 |
| `horiz_interpolated_path` | Boolean to indicate if you want to write the horizontal interpolation intermediate path.     | Default: `True`                                          |
| `flux`                    | [Flux section](#flux)                                                                        | Default: `False` (Only used in horizontal interpolation) |
| `vert_interp`             | Boolean to indicate if you want to interpolate vertically.                                   | Only needed if you want to calculate it.                 |
| `vert_interpolated_path`  | Boolean to indicate if you want to write the vertical interpolation intermediate path.       | Default: `True`                                          |
| `final_path`              | Boolean to indicate if you want to write the final path.                                     | Default: `True`                                          |
| `start_month`             | Starting month Grib2 constraint if the value only have to be writen for certain period       | Default: `1` No constraint                               |
| `end_month`               | Ending month Grib2 constraint if the value only have to be writen for certain period         | Default: `12` No constraint                              |
| `an_fc_diff`              | Not used in SNES but will not be threaten as metadata                                        |                                                          |
| `grib2:\*`                | Any column name starting with `grib2:` will be interpreted as grib2 variable dependent keys. | e.g. `grib2:constituentType`, `grib2:parameterNumber`    |
| `\*`                      | Any other column name will be interpreted as netcdf variable attribute (metadata).           | e.g. `long_name`, `description`, `short_name`, ...       |

#### Formula

The **formula** CSV column have to be filled with the mathematical expression to be calculated.

You can perform any expression if you follow the rules:

- All the variables must be the original file variable name.
- These variables have to be encapsulated with `<` and `>`
  - `<VAR_NAME>`
- If a single level has to be selected, it has to be specified inside the encapsulation
  - `<VAR_NAME[0]>`
  - `<VAR_NAME[-1]>`
- Multiple level selection follows the previous rule but separating the levels by a colon `:`
  - `<VAR_NAME[0:6]>`
- Use as many parenthesis as you can to modify each variable
  - `((<VAR_1[0]> * 0.8) + (<VAR_2[0]> * 0.9)) * <VAR_3[0]>`
- Do not operate between variables with different dimensions
  - FAIL: `<VAR_1[0]> + <VAR_2>`
- Be careful to close all the encapsulations:
  - FAIL: `<VAR_1 + <VAR_2>`
    - Possible memory error if you do this
- Exception: if the formula is a single variable you can avoid the encapsulation; even if it is only
  a single level
  - `O3` == `<O3>`
  - `O3[-1]` == `<O3[-1]>`

##### Computation of Atmospheric Column of Gases

In order to compute the summation of vertical levels for a given species, the user can use the input
CSV in the following manner:

```csv
var_name;formula;units;vert_interp;horiz_interp;daily_stats;sum_levels
VAR_1;(<VAR_1>*9.6652e-7)*<air_density>;kg/m3;False;False;;False
VAR_1_col;(<VAR_1>* 1e-6 * <mid_layer_pressure> / (8.314 * <T>)) * <layer_thickness>;mol/m2;False;False;;True
```

**It is imperative that a new variable is specified for the summation, and that the `sum_levels`
option for it is set to `True`** We can also compute the summation for a specific range of levels,
for example, from vertical level 10 to 20:

```csv
var_name;formula;units;vert_interp;horiz_interp;daily_stats;sum_levels
VAR_1;(<VAR_1>*9.6652e-7)*<air_density>;kg/m3;False;False;;False
VAR_1_col;(<VAR_1[10:20]>* 1e-6 * <mid_layer_pressure[10:20]> / (8.314 * <T[10:20]>)) * <layer_thickness[10:20]>;mol/m2;False;False;;True
```

The SNES source release includes [CSV and INI
examples](https://github.com/BSC-ES/SNES/releases/latest). Include `sum_levels` in `order` to run
the summation.

#### Daily statistics

| Statistic      | daily_stats            | Time resolution | Description                                                                |
| -------------- | ---------------------- | --------------- | -------------------------------------------------------------------------- |
| Last time step | `last_tstep`           | daily           | Only the last time step of the original file. Always one time step.        |
| Mean           | `daily_mean_calendar`  | daily_mean      | Daily mean using the metadata time value [^2].                             |
| Mean           | `daily_mean_alltsteps` | daily_mean      | Daily mean using all the available time steps [^3].                        |
| Mean           | `daily_mean_withoutt0` | daily_mean      | Daily mean using all the available time steps avoiding the first one [^3]. |
| Min            | `daily_min_calendar`   | daily_min       | Daily min using the metadata time value [^2].                              |
| Min            | `daily_min_alltsteps`  | daily_min       | Daily min using all the available time steps [^3].                         |
| Min            | `daily_min_withoutt0`  | daily_min       | Daily min using all the available time steps avoiding the first one [^3].  |
| Max            | `daily_max_calendar`   | daily_max       | Daily max using the metadata time value [^2].                              |
| Max            | `daily_max_alltsteps`  | daily_max       | Daily max using all the available time steps [^3].                         |
| Max            | `daily_max_withoutt0`  | daily_max       | Daily max using all the available time steps avoiding the first one [^3].  |

#### Grib2 Keys CSV

The [SNES source release](https://github.com/BSC-ES/SNES/releases/latest) includes a CAMS2_40
FORECAST GRIB2 keys example.

The CSV must contain these 3 column names:

| Column name | Description                                                  |
| ----------- | ------------------------------------------------------------ |
| key         | Name of the grib2 key.                                       |
| value       | Value of the key. None if it has to be filled with metadata. |
| dtype       | Data type of the value to be casted.                         |

Other columns will not be used.

#### Flux

Set `flux=True` explicitly for variables that require flux handling during conservative horizontal
interpolation. Missing or empty values in the variables CSV default to `False`. Although the
interpolation helper can infer flux handling from units when passed `None`, the normal CSV workflow
supplies a boolean and therefore does not use that inference.

## Notes

[^4]: **time_info_path** argument accepts patterns as `<SIZE>`, `<SPLIT_METHOD>` and `<NES_METHOD>`.

[^1]: The output path can be set with patterns that will be replaced with metadata values as:
  `<dateH>`, `<YYYYMMDDHH>`, `<date>`, `<YYYYMMDD>`, `<dateJ>`, `<time_resolution>`,
  `<var_name>`.

[^2]: The `_calendar` method will exclude the single time step value. e.g. 25h -\> 1 time step; 26h
  -\> 2 time steps.

[^3]: Always 1 time step as output.
