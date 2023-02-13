# Module Structure

The flowchart of the `FleetPy` can be shown from the following figure.

![Main simulation flow of FleetyPy](./figures/1_flowchart.jpg)

The simulation modules will be selected in the input parameters, which determine the codes to execute during the `step` method of the simulation flow. The simulation creates disaggregated records for vehicles, users, and the infrastructure (if applicable).

## Main Directory

* tbc

## Fleet Simulation Code 

## Simulation Module

There are two general structural flowcharts of simulation flow

* event-based, i.e. requests accept/reject immediately after request (sequentially)

* time-based, i.e. requests accept/reject in batch

New simulation flows can be derived from FleetSimulationBase 

* short introduction of classes Vehicle, VehicleRouteLeg (they define vehicle trajectory output)

## Network Module

(TBC) description of network classes and routers 

(TBC) performance flowchart: RAM vs CPU time (for Munich network) 

## Traveler Module

(TBC) currently implemented traveler models

* customer output 

* different choice models

## Fleet Control Modules

(TBC) 

## Miscellaneous Contents

They are stored under `src/misc`.

`FleetPy\src\misc\globals.py` stores all global variables that are useful in the simulation.

