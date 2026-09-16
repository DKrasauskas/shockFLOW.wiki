# Event Handle

shockFLOW uses an Event Handle to capture moments in time during the simulation. These Events can be used to change flow properties, activate probes, or, primarily, to export "snapshots" of the simulation variables at a given timestep. 

There are two Event types: events, and capture events. Events are the primary capture method, and measure time from the simulation start.
Capture events behave similarly, but do not measure time until a triger (by, say, a shock passing through) is activated. Both are defined in the configuration file:

```yaml
events:
  EXT:
    time: 300
capture_events:
  EXT:
    time: 300
```
Note that both *require* EXT events to be defined. 
## Exporting as HDF5
The solver's default export mode is HDF5 (Hierarchical Data Format version 5). To export in this mode, you simply need to define an extra event:

```yaml
events:
  store_1:
    time: 200
  EXT:
    time: 300
capture_events:
  EXT:
    time: 300
```
This will export simulation data 200us after simulation start. Data will be stored in a output path directory, named "200.hdf5". 

### HDF5 File Contents

Each exported `.hdf5` file contains a set of global attributes describing the simulation setup, plus a set of field datasets holding the actual simulation variables.

#### Attributes

| Attribute     | Type                | Description                                              |
|---------------|---------------------|------------------------------------------------------------|
| `nx`          | unsigned long long  | Number of grid cells in the x-direction                    |
| `ny`          | unsigned long long  | Number of grid cells in the y-direction                    |
| `dx`          | double              | Grid spacing in the x-direction                             |
| `dy`          | double              | Grid spacing in the y-direction                             |
| `mx`          | double              | Mach number in the x-direction (`config->mx`)               |
| `px`          | double              | Reference/freestream pressure ratio (`config->px`)          |
| `res`         | double              | Domain height / resolution parameter (`params.height`)      |
| `noseX`       | double              | X-coordinate of the body/nose reference point               |
| `noseY`       | double              | Y-coordinate of the body/nose reference point               |
| `P0`          | double              | Reference (initial) pressure                                 |
| `T0`          | double              | Reference (initial) temperature                              |
| `rho0`        | double              | Reference (initial) density                                  |
| `GasConstant` | double              | Specific gas constant used in the simulation                 |
| `Gamma`       | double              | Ratio of specific heats (γ)                                  |
| `origin`      | unsigned long long  | Location/origin index of the simulation domain               |

> **Note:** `dy` is currently written from the same source value as `dx` (`params.dx`) in the code. If your domain uses non-square cells, double-check this before relying on `dy` for anisotropic grids.

#### Fields

Each field is written with a **stride** (its offset/slot in the underlying data buffer) and a **scale factor** applied to the raw simulation value before writing.

| Field               | Stride (× buffer stride) | Scale Factor                                   | Notes                                           |
|---------------------|:-------------------------:|-------------------------------------------------|--------------------------------------------------|
| `pressure`          | 0                          | `1.0 / 0.697954`                                 | Non-dimensionalized pressure                     |
| `density_gradient`  | 1                          | `1.0`                                            | Raw density gradient, unscaled                   |
| `density`           | 2                          | `4.0 × ρ0` (reference density)                   | Scaled by 4× the reference density               |
| `vx`                | 3                          | `v_ref`                                          | X-velocity, scaled by reference velocity         |
| `vy`                | 4                          | `v_ref`                                          | Y-velocity, scaled by reference velocity         |
| `temperature`       | 5                          | `T0 / 0.697954`                                  | Reference temperature, non-dimensionalized       |

> The `0.697954` factor appearing in both `pressure` and `temperature` looks like a shared non-dimensionalization constant — worth documenting elsewhere if it's a fixed physical constant (e.g. tied to γ or a reference Mach number) so future readers don't treat it as a magic number.

