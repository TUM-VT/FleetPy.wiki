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

![Difference Simulation Flows for ImmediateDecisionSimulation and BatchOfferSimulation.](./figures/2_immediate_vs_batch.jpg)

New simulation flows can be derived from FleetSimulationBase by for example overwriting the "step(...)", which defines the simulation flow in each time step.

* short introduction of classes Vehicle, VehicleRouteLeg (they define vehicle trajectory output)

Currently, the following simulation flows can be chosen.

The simulation module is controlled by the parameter `sim_env`.

### BatchOfferSimulation

Customers request trips from a single ride-pooling operator continously in time.
Offers are only created after the optimisation step of the operator and fetched from the time_trigger function.

The "step(...)" function consists of the following steps:

* 1) update fleets and network
* 2) get new travelers, add to undecided request
* 3) make request (without immediate response) to operators
* 4) periodically for waiting requests: run decision process -> possibly leave system (cancellation)
* 5) call time trigger -> offer to all undecided assigned requests
* 6) sequential processes for each undecided request: user-decision
* 7) trigger charging ops

file: `src/BatchOfferSimulation.py`

### ImmediateDecisionsSimulation

In this simulation each request immediatly decides for or against an offer.

The "step(...)" function consists of the following steps:

* 1) update fleets and network
* 2) get new travelers, add to undecided request
* 3) sequential processes for each undecided request: request -> offer -> user-decision
* 4) periodically for waiting requests: run decision process -> possibly leave system (cancellation)
* 5) periodically operator: call ride pooling optimization, repositioning, charging management
* 6) trigger charging infra

file: `src/ImmediateDecisionsSimulation.py`

### BrokerDecisionSimulation

This fleet simulation class is used in the publication

Competition and Cooperation of Autonomous Ridepooling Services: Game-Based Simulation of a Broker Concept; Engelhardt, Malcolm, Dandl, Bogenberger (2022)

In this case, offers from two different fleetcontrols are collected and a broker decides which of these
offers will be forwarded to the customer.

The customer always chooses this offer.

The BrokerDescisionFleetCtrl has to be used for operators to create all needed offer attributes for the broker deciscion.

file: `src/BrokerDecisionSimulation.py`

## Network Module

Network modules can be found in the folder `src/routing`.

The tasks of network modules is on the one hand represent the road network which is accessable to the vehicles to perform movements a provide a representation of the traffic state. On the other hand efficient routing methods are provided to calculate paths and travel times between different locations in the network.

Different network representations (modules) inherit from the base class defined in `src/routing/NetworkBase.py`.

![Impact of different network modules on computational time of routing queries.](./figures/3_network_module_comptime.png)

Following network modules are currently available.

The selected network modules are controlled by the parameter `network_type`.

### NetworkBasic

This routing class does all routing computations based on Dijkstra's algorithm implemented in Python.

file: `src/routing/NetworkBasic.py`

### NetworkBasicWithStore

This routing class does all routing computations based on Dijkstra's algorithm.

Compared to NetworkBasic.py, this class stores already computed travel infos in a dictionary and returns the values from this dictionary if queried again.

file: `src/routing/NetworkBasicWithStore.py`

### NetworkPartialPreprocessed

This network uses numpy traveltime tables which are processed beforehand and stored in the data folder.

Instead of preprocessing the whole network, only the travel time of the shortest routes between first x nodes are preprocessed.

Note, that nodes should be sorted first based on their expected usage as routing targets.

see:

* `src/preprocessing/networks/create_partially_preprocessed_travel_time_tables.py` for creating the numpy tables

This network stores additionally computed traveltimes in a dictionary and reuses this data.

As fallback, Dijkstra's algorithm implemented in Python is used.

file: `src/routing/NetworkPartialPreprocessed.py`

### NetworkTTMatrix

Routing based on a preprocessed TT-Matrix. For changing travel-times, tt-scaling factors can be read from a file.

see: `src/preprocessing/networks/create_travel_time_tables.py` for creating the numpy tables.

file: `src/routing/NetworkTTMatrix.py`

### NetworkBasicCpp

This routing class does all routing computations based on dijkstras algorithm.

Compared to NetworkBasic, this module has the same methods but is implemented in C++ and included via Cython.

To install the coupling to C++, you need to run `src\routing\cpp_router\setup.py`

file: `src/routing/NetworkBasicCpp.py`

### NetworkBasicWithStoreCpp

This routing class does all routing computations based on dijkstras algorithm.

Compared to NetworkBasicWithStore, this module has the same methods but is implemented in C++ and included via Cython.

Compared to NetworkBasicCpp.py, this class stores already computed travel infos in a dictionary and returns the values from this dictionary if queried again.

To install the coupling to C++, you need to run `src\routing\cpp_router\setup.py`

file: `src/routing/NetworkBasicWithStoreCpp.py`

### NetworkPartialPreprocessedCpp

This network uses numpy traveltime tables which are processed beforehand and stored in the data folder.

Instead of preprocessing the whole network, only the travel time of the shortest routes between first x nodes are preprocessed.

Note that nodes should be sorted first based on their expected usage as routing targets.

see: src/preprocessing/networks/create_partially_preprocessed_travel_time_tables.py for creating the numpy tables.

This network stores additionally computed traveltimes in a dictionary and reuses this data.

As fallback, Dijkstra's algorithm implemented in Python is used.

Compared to NetworkPartialPreprocessed, this module has the same methods but is implemented in C++ and included via Cython.

To install the coupling to C++, you need to run `src\routing\cpp_router\setup.py`

file: `src/routing/NetworkPartialPreprocessedCpp.py`

## Traveler Module

Traveler modules define how customers/requests behave when performing trips in the simulation environment.

These classes are used to store characteristics of a customer (e.g. behavioral parameters), collect information of a conducted trip during the simulation and writes the information to the user-output file.

All interface methods used during the simulation can be found by exploring the base class `RequestBase`.

If a new traveler has to be implemented, the class should inherit from `RequestBase`.

In the following some already implemented customer classes are described.

The selected traveler modules are controlled by the parameter `rq_type`.

file: `src\demand\TravelerModels.py`

![Impact of different customer models on user statistics.](./figures/4_customer_models.png)

### BasicRequest

This request only performs a mode choice based on if it recieved an offer or not. if an offer is recieved, it accepts the offer. if multiple offers are recieved an error is thrown.

file: `src\demand\TravelerModels.py`

### IndividualConstraintRequest

This request class makes decisions based on hard constraints; individual constraints can be read from demand file columns. If an operator offer satisfies these, it will be accepted. Moreover, it can be used to communicate earliest and latest pick-up time to the operators.

file: `src\demand\TravelerModels.py`

### PriceSensitiveIndividualConstraintRequest

This request class can be used to communicate earliest and latest pick-up time to the operators. Moreover, the requests have a maximum price they are willing to pay.

file: `src\demand\TravelerModels.py`

### WaitingTimeSensitiveLinearDeclineRequest

This request is sensitive to waiting_times:

* all offers are accepted if waiting time is below G_AR_MAX_WT

* all offers are decline if waiting time is higher than G_AR_MAX_WT_2

* linear decrease of probability of acceptance between G_AR_MAX_WT and G_AR_MAX_WT_2

file: `src\demand\TravelerModels.py`

### PreferredOperatorRequest

this request is used for the broker scenarios as base case of (quasi) independent operators. 

The customer chooses:

* self.preferred op, if an offer is recieved from this op

* declines else

This is used to meassure if the unpreferred op was able to create an offer.

Requires simulation class PreferredOperatorSimulation.

file: `src\demand\TravelerModels.py`

### BrokerDecisionRequest

This request class is used for the broker decision simulation where a broker instead of the customer decides on which offer to take.

The broker marks offers, that it has been chosen by the flag G_OFFER_BROKER_FLAG which is unique.

This request class will only accept these marked offers.

Requires simulation class BrokerDecisionSimulation !

file: `src\demand\TravelerModels.py`

### UserDecisionRequest

This request class is used for the easyride user decision simulation.

The user chooses the offer with the lowest overall travel time.

file: `src\demand\TravelerModels.py`

### MasterRandomChoiceRequest

This request class randomly chooses between options.

file: `src\demand\TravelerModels.py`

### SlaveRequest

This request class does not have any choice functionality. (i.e. is used when mode choice is performed outside of FleetPy)

file: `src\demand\TravelerModels.py`

## Fleet Control Modules

Fleet control modules define how operators of MoD services control their fleets.

Interface methods to the simulation class are defined in the base class `FleetControlBase` in the file `src\fleetctrl\FleetControlBase.py`.

If a new Fleet control class is to be implemented, the new class has to inherit from this base class.

The fleet control module defines how the service is adopted for example with respect to time-triggers or new requests and usually implements how new vehicle routes are assigned to fleet vehicles e.g. by applying an assignment algorithm (VRP) or rebalance the fleet according to expected future demand.

Depending on the setting, different sub-modules can be selected that implement specific aspects of the control tasks. These sub-modules include:

* Assignment-algorithm

* Rebalancing-algorithm

* Charging-tasks

* Long-term reservation tasks

* Dynamic pricing

* Dynamic fleet sizing

In the following the implemented upper level fleet control modules are described, followed by the different sub-modules.

The selected fleet control module is controlled by the parameter `op_module`.

![Impact of different fleet control modules.](./figures/5_fleet_control_impacts.png)

### PoolingInsertionHeuristicOnly

This class applies an Insertion Heuristic, in which new requests are inserted in the currently assigned
vehicle plans and the insertion with the best control objective value is selected.

IMPORTANT NOTE:
Both the new and the previously assigned plan are stored and await an instant response of the request. Therefore,
this fleet control module is only consistent for the ImmediateOfferSimulation class.

file: `src\fleetctrl\PoolingIRSOnly.py`

### RidePoolingBatchOptimizationFleetControlBase

This is a further base class for ride-pooling fleet controls that perform batch optimization algorithm.

THIS CLASS IS FOR INHERITANCE ONLY.
this class can be used for common ride-pooling studies using a batch assignmant algorithm for optimisation
triggered in the _time_trigger_request_batch() method
customers are introduced by the user_request() function, for each customer requesting a trip, either the method
user_confirms_booking() or user_cancels_request has to be called!

DEPENDING ON THE MODELLED CUSTOMER-FLEETOPERATOR-INTERACTION-FOLLOWING METHODS HAVE TO BE EXTENDED.

* user_request()
* user_confirms_booking()
* user_cancels_request()
* time_trigger()

file: `src\fleetctrl\RidePoolingBatchOptimizationFleetControlBase.py`

### PoolingIRSAssignmentBatchOptimization

Pooling class that combines an immediate response and batch optimization:

* requests enter system continuously
* offer has to be created immediately by an insertion heuristic
* request replies immediately
    -> there can never be 2 requests at the same time waiting for an offer!
* re-optimization of solution after certain time interval

file: `src\fleetctrl\PoolingIRSAssignmentBatchOptimization.py`

### RidePoolingBatchAssignmentFleetcontrol

This class assigns and returns offers to customer only in batches.

Ride pooling optimisation is called after every optimisation_time_step and offers are created in the time_trigger function.

file: `src\fleetctrl\RidePoolingBatchAssignmentFleetcontrol.py`

### BrokerDecisionCtrl

this fleetcontrol is used for simulations with a central broker which assigns users to operators in the publication

Competition and Cooperation of Autonomous Ridepooling Services: Game-Based Simulation of a Broker Concept; Engelhardt, Malcolm, Dandl, Bogenberger (2022)

therefore, in this fleetcontrol the attribute "add fleet vmt" (the addtional driving distance to serve a customer calculated after the insertion heuristic) is added to the offer parameters which is used by the broker as a decision variable.

file: `src\fleetctrl\BrokerAndExchangeFleetControl.py`

## Fleet Control - Pooling

The ride-pooling batch optimizer is controlled by the parameter `op_rp_batch_optimizer`.

## Fleet Control - Repositioning

The selected repositioning strategy is controlled by the parameter `op_repo_method`.

## Fleet Control - Reservation

The selected reservation strategy is controlled by the parameter `op_reservation_module`.

## Fleet Control - Charging

The selected charging strategy is controlled by the parameter `op_charging_method`.

## Fleet Control - Pricing

The selected pricing strategy is controlled by the parameter `op_dyn_pricing_method`.

## Fleet Control - Fleet Sizing

The selected fleet sizing strategy is controlled by the parameter `op_dyn_fs_method`.

## Miscellaneous Contents

They are stored under `src/misc`.

`FleetPy\src\misc\globals.py` stores all global variables that are useful in the simulation.

