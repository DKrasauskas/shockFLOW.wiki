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



