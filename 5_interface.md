![alt](url)# Interfaces with other Tools

## FleetPy–SUMO Coupling

The FleetPy–SUMO coupling provides a co-simulation framework that combines **FleetPy** as a mobility-on-demand (MoD) fleet simulation and control framework with **SUMO (Simulation of Urban MObility)** as a microscopic traffic simulation.

### Overview

The coupled simulation consists of two interacting simulation environments:

- **FleetPy** manages customer requests, fleet operations, vehicle states, fleet-control decisions, and routing.
- **SUMO** simulates microscopic vehicle movements and the resulting traffic conditions.
- **TraCI** or **Libsumo** provide the interfaces through which FleetPy communicate with SUMO.
- **Travel times** measured in SUMO can periodically be transferred back to FleetPy and used to update its routing network.

### Prerequisites

Before running a coupled FleetPy–SUMO simulation, the following components need to be available:

1. **A working FleetPy installation.**
2. **A working [SUMO Installation](https://sumo.dlr.de/docs/Downloads.php).** The framework was developped based on SUMO 1.21. 
3. **The Python `traci` package.**
```bash
pip install traci
```
4. **A FleetPy network and demand corresponding to the SUMO network.** 
This is usually done by transforming a SUMO network into a corresponding FleetPy network with the tool `src\preprocessing\networks\network_from_sumo.py` in the same way the demand needs to be transformed with `src\preprocessing\demand_from_sumo.py`. The coupling expects the FleetPy network to contain:
```text
network/
└── base/
    ├── edges.csv
    └── nodes.csv
```
The `edges.csv` file must contain the SUMO source edge identifier in the `source_edge_id` column. The coupling uses this information to establish the mapping between FleetPy edges and SUMO edges.

5. **FleetPy constant and scenario configuration files.**
This refers to [Scenario Setup](1_scenario_setup.md). In general, FleetPy parameters can be chosen in the same way as for any other FleetPy study. However, for the SUMO coupling, the following parameters need to be configured accordingly.

| Parameter | Required | Description | Default |
|---|:---:|---|---|
| **`network_type`** | Yes | Defines the network implementation used by FleetPy. Can be set to `NetworkBasicSumoCoupling` or `NetworkBasicWithStoreCpp`. The latter provides faster routing but requires the C++ router. | — |
| **`sim_env`** | Yes | Defines the simulation environment and must be set to `SUMOcontrolledSim` when using the SUMO coupling. | — |
| **`random_seed`** | Yes | Defines the random seed for the simulation. The same seed is used for both FleetPy and SUMO to ensure reproducible simulation runs. | — |
| **`time_step`** | Yes | Defines the simulation step length. The current framework has been tested with SUMO and FleetPy using the same simulation step length of **1 s**. | `1` |
| **`sumo_t_update`** | No | Defines the interval at which realized travel times are transmitted from SUMO to FleetPy. If set to `None`, the transmission of real-time travel times is deactivated by using a very large update interval. | `None` |
| **`sumo_fcd_vehicles`** | No | Defines which vehicles provide their realized travel times as Floating Car Data (FCD) to the MoD vehicle control. `all`: all vehicles (private and MoD vehicles); `mod-only`: only MoD vehicles. | `None` |

6. **Prepare SUMO-Files**

| File / Parameter | Required | Description |
|---|:---:|---|
| **SUMO network file (`.net.xml`)** | Yes | Defines the road network used by the SUMO simulation. |
| **`FP_vType.xml`** | Yes | Defines the vehicle type for vehicles controlled by FleetPy in SUMO. **Important:** `has.rerouting.device` must be set to `false` to allow FleetPy to control the exact route (edge by edge) for every route leg. |
| **SUMO `.sumocfg` configuration file** | Yes | Defines all SUMO-relevant simulation parameters and settings required for the coupling. The file specifies, among other things, the network, route files, simulation settings, and other SUMO-specific parameters. |
| **SUMO route file (`.rou.xml`)** | No | Defines routes for vehicles **not controlled by the MoD operator**, such as private vehicles, public transport, trucks, and other traffic. |
| **Traffic light configuration files** | No | Additional files for defining traffic light programs and signal control. |


6. **The `SUMO_HOME` environment variable should point to the SUMO installation.** Check this in Windows:
```powershell
echo $env:SUMO_HOME
```
or in Linux:
```powershell
echo $SUMO_HOME
```
### Configuration

The coupling main file `SUMOFleetPyServer.py` requires three mandatory command-line arguments:

#### Command-line Arguments

| Argument | Required | Description |
|---|---|---|
| `constant_config_path` | Yes | Path to the FleetPy constant configuration |
| `scenario_config_path` | Yes | Path to the FleetPy scenario configuration |
| `sumo_config` | Yes | Path to the SUMO `.sumocfg` file |
| `sumoBinary` | No | SUMO executable either `sumo` or `sumo-gui` if  a GUI is required. If no GUI is needed `libsumo` can be optionally used instead of traci as it is much faster. To implement it, just add the line 'import libsumo as traci' in your running script before you start the setup of SUMO; defaults to `sumo-gui` |
| `log_level` | No | Logging level; defaults to `info` |


### Starting the Coupling
#### 1. FleetPy Setup

`setup_fleetsimulation()`

Initializes the FleetPy–SUMO simulation environment by:

- Loading and validating the **constant** and **scenario configuration files**.
- Applying runtime parameters such as **CPU allocation, evaluation, logging, and result handling**.
- Loading the FleetPy simulation environment

#### 2. SUMO Setup

`setup_sumo_simulation()` starts SUMO through `traci` 

The SUMO simulation is configured to:
- use a one-second simulation step,
- use the FleetPy simulation start time,
- use the configured random seed from FleetPy,
- generate output files,

#### 3. Translation between FleetPy and SUMO

##### Network
FleetPy and SUMO use different representations of the road network. The coupling therefore creates translation dictionaries between both representations.

The main mapping is:

```text
SUMO edge ID
      ↕
FleetPy (from_node, to_node)
```
The `source_edge_id` column in `edges.csv` is used to identify the corresponding SUMO edge. Internal Edges in SUMO are treated as normal FleetPy Edges.

##### Vehicle Identification

FleetPy identifies vehicles using a tuple:

```python
(operator_id, vehicle_id)
```

SUMO requires string-based vehicle IDs. The coupling therefore converts FleetPy vehicle IDs into SUMO IDs using the following convention:

```text
fp_<operator_id>_<vehicle_id>
```

### Running the Coupling

The main simulation is implemented in `run_coupled_simulation()`.

The simulation advances according to the SUMO simulation clock. At each simulation step, information is exchanged between FleetPy and SUMO.

The main sequence is:

<img width="1654" height="926" alt="5_Framework_Coupling" src="https://github.com/user-attachments/assets/f133150c-f4ca-4ac9-8417-a8567d5210c4" />


- Vehicles waiting for insertion are represented at the beginning of their first edge.
- Vehicles that are neither present in SUMO nor pending insertion retain their previous FleetPy position.
- FleetPy is informed when a vehicle reaches its destination in SUMO, triggering its next process.
- Routes consisting exclusively of internal edges are also handled. In these cases, no regular SUMO route is generated, and the vehicle is directly treated as having reached its destination. *(Will be fixed in the next update.)*



### Output Files

The coupling generates standard FleetPy evaluation outputs as well as SUMO-specific results.

The main SUMO output directory is:

```text
<scenario_output>/
└── SumoDumps/
```

Typical files include:

| File | Description |
|---|---|
| `TripInfo.xml.gz` | SUMO trip information |
| `vehRoutes.xml.gz` | Vehicle routes generated during the simulation |
| `collisionPath.xml` | Collision information |
| `statistics.xml` | SUMO simulation statistics |
| `EdgeData.xml.gz` | SUMO edge-based traffic data |

Travel-time measurements exchanged with FleetPy are stored in:

```text
<scenario_output>/
└── EdgeTravelTimes/
    ├── SUMO_travel_times_<time>.csv
    ├── SUMO_travel_times_<time>.csv
    └── ...
```

The total computational time is stored in:

```text
Computationaltime.csv
```

Standard FleetPy evaluation routines are executed automatically after the simulation.

### Troubleshooting

#### FleetPy Edge Cannot Be Mapped to SUMO

If a FleetPy edge does not have a corresponding SUMO edge, the coupling logs:

```text
There is a KeyError in the Route ...
```

Check that:

- the FleetPy network was generated from the correct SUMO network,
- `source_edge_id` is correctly populated in `edges.csv`,
- the SUMO network has not been modified after the FleetPy network was generated.

#### Vehicle Cannot Be Inserted

If a vehicle cannot be inserted into SUMO, check:

- the SUMO vehicle type exists,
- the first edge of the route exists,
- the route is valid in SUMO,
- the vehicle is not already present or pending,
- SUMO has not started teleporting the vehicle.

Running with:

```text
log_level = debug
```

provides additional diagnostic information.

#### No Travel-Time Updates Are Generated

Check whether:

```text
G_SUMO_STAT_INT
```

is defined in the scenario configuration.

If it is not defined, SUMO-to-FleetPy travel-time feedback is disabled.

Also check:

```text
G_SUMO_FCD_VEHICLES
```

if a restricted floating-car-data configuration is being used.

#### FleetPy and SUMO Vehicle Positions Diverge

The coupling relies on the network translation between SUMO edges and FleetPy edges. Verify that the network mapping is consistent and that all relevant SUMO edges are represented in:

```text
network/base/edges.csv
```

