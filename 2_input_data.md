# Input Data

The required input data can be divided into two categories: input parameters and data files. 

Input parameters describe the FleetPy modules and configuration to use for the simulation. Input parameters are divided into two:

-   `constant_config`: contains all constant parameters
-   `scenario_config`: consists of the parameters that vary among simulations

Data files provide structured inputs, which are necessary to describe e.g., networks, zones, customer demand, vehicles, infrastructure, etc. Data files are loaded along with the modules in the initialization of the simulation (e.g., FleetSimulationBase, the parent class for the core simulation). 

## Network Data

-   base directory 
-   preprocessing methods

## Zone Systems

[optional input data]

## Demand Data

(disaggregated) trip data 

[optional] aggregated forecast data 

## Vehicle Data

tbc

## Infrastructure Data

[optional input data] 

* boarding points 

* depots 

* public charging infrastructure

## Public Transportation Data

tbc

## Fleet-Control Data

tbc

## Data Collection

tbc
