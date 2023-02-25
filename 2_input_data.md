# Input Data

Data files provide structured inputs, which are necessary to describe e.g., networks, zones, customer demand, vehicles, infrastructure, etc. Data files are loaded along with the modules in the initialization of the simulation (e.g., FleetSimulationBase, the parent class for the core simulation).

The files to be loaded for a simulation can be selected in the scenario config files (see `4_scenario_setup`).

Input data files are stored in the `data`-folder. Example files can be found there. Generally, data-files are included in git-ignore.

## Network Data

* {network_name} denotes the title of a network
* there are various routing-modules which are based on different preprocessing scripts; the preprocessed data are also saved in the respective network directory
* the specification of all network csv and geojson files is given in the respective files under `documentation/data_specification/*.md`
* each network has to have following mandatory directory and file structure:
<br/>`data/networks/`
<br/>`data/networks/{network_name}/`
<br/>`data/networks/{network_name}/base/`
<br/>`data/networks/{network_name}/base/nodes.csv`
<br/>`data/networks/{network_name}/base/edges.csv`
<br/>`data/networks/{network_name}/base/nodes_all_infos.geojson`
<br/>`data/networks/{network_name}/base/edges_all_infos.geojson`
* if the coordinate frame is not WGS84, an additional file states the used reference system
<br/>`data/networks/{network_name}/base/crs.info`
* in case network travel times are deterministic, but vary over time, the edge travel times are saved in following structure:
<br/>`data/networks/{network_name}/{scenario_time}/`
<br/>`data/networks/{network_name}/{scenario_time}/edges_td_att.csv`
* additionally, the NetworkTable routing module requires fastest node-to-node travel time and distance tables for each travel time directory
<br/>`data/networks/{network_name}/ff/`
<br/>`data/networks/{network_name}/ff/tables/`
<br/>`data/networks/{network_name}/ff/tables/nn_fastest_distance.npy`
<br/>`data/networks/{network_name}/ff/tables/nn_fastest_travel_time.npy`
<br/>`data/networks/{network_name}/{scenario_time}/tables/`
<br/>`data/networks/{network_name}/{scenario_time}/tables/nn_fastest_distance.npy`
<br/>`data/networks/{network_name}/{scenario_time}/tables/nn_fastest_travel_time.npy`
* network dynamics: this file defines loading of time dependent travel time files or(!) travel time factors (optional)

## Zone Systems

[optional input data]

* spatial aggregation into zones is necessary for several use cases, e.g. vehicle repositioning, pricing, tolling, NFD clustering
* {zone_system_name} denotes the name of a GIS zone division
* in the {network_name} subdirectory, the GIS data are matched to an existing network
* definition of respective file formats in `documentation/data_specification/*.md`
* data structure:
<br/> `data/zones/`
<br/> `data/zones/{zone_system_name}/`
<br/> `data/zones/{zone_system_name}/general_information.csv`
<br/> `data/zones/{zone_system_name}/polygon_definition.geojson`
<br/> `data/zones/{zone_system_name}/crs.info`
<br/> `data/zones/{zone_system_name}/{network_name}/`
<br/> `data/zones/{zone_system_name}/{network_name}/node_zone_info.csv`
<br/> `data/zones/{zone_system_name}/{network_name}/edge_zone_info.csv`

## Demand Data

* {data_title} should be a name reflecting the data source
* raw data and scripts that reduce them to an unmatched trip format (see specification for unmatched trip data) should also remain on the server for clarity
<br/> `data/`
<br/> `data/demand/`
<br/> `data/demand/{data_title}/`
<br/> `data/demand/{data_title}/raw`

### Trip/Request/User Data

* the script matching trip data to a given network {network_name} can be found in src/demand/pp/
* see `documentation/data_specification/trips.md` for a format specification of trips_X.csv (where "X" can be replaced with any title given to the trip file)
* data structure:
<br/> `data/demand/{data_title}/matched/`
<br/> `data/demand/{data_title}/matched/{network_name}/`
<br/> `data/demand/{data_title}/matched/{network_name}/trips_X.csv`

### Demand Forecast Data

* {zone_system_name} refers to the name of a zone-system definition
* {temporal_resolution} refers to the time aggregation given in "hh_mm"
* different forecasts methods are saved as different columns; "trips" refers to a perfect forecast for the given spatio-temporal resolution
* see documentation/data_specification/agg_X.csv for a format specification of agg_X.csv (where "X" can be replaced with any title given to the forecast file)
* data structure:
<br/> `data/demand/{data_title}/aggregated/`
<br/> `data/demand/{data_title}/aggregated/{zone_system_name}/`
<br/> `data/demand/{data_title}/aggregated/{zone_system_name}/{temporal_resolution}`
<br/> `data/demand/{data_title}/aggregated/{zone_system_name}/{temporal_resolution}/agg_{X}.csv`
<br/> `data/demand/{data_title}/aggregated/{zone_system_name}/{temporal_resolution}/agg_od_{X}.csv`

## Vehicle Data

* saving vehicle data on the server reduces the time to research for new studies
* specification under `documentation/data_specification/vehicle_type.csv`
<br/> `data/vehicles/`
<br/> `data/vehicles/EV_type1_20200411.csv`
<br/> `data/vehicles/EV_type2_20200411.csv`

## Infrastructure Data

* infrastructure data can be used to add additional information to certain network nodes, e.g. access points for customers, boarding points, charging stations, depots, parking spaces
* the format of these data files are specified in documentation/data_specification/*.md
* {gis_name} reflects the spatial area of the data and in this directory, all data are referenced by coordinates
* if the data are stored in another reference system then WGS84, a crs.info is saved as well
<br/> `data/infra/`
<br/> `data/infra/{gis_name}`
<br/> `data/infra/{gis_name}/crs.info`
<br/> `data/infra/{gis_name}/access_points.geojson`
<br/> `data/infra/{gis_name}/boarding_points.geojson`
<br/> `data/infra/{gis_name}/public_charging_stations.geojson`
<br/> `data/infra/{gis_name}/depots.geojson`
* after matching to a network, the respective files are saved in csv file in the {network_name} directory subdirectory
<br/> `data/infra/{gis_name}/{network_name}`
<br/> `data/infra/{gis_name}/{network_name}/access_points.csv`
<br/> `data/infra/{gis_name}/{network_name}/boarding_points.csv`
<br/> `data/infra/{gis_name}/{network_name}/public_charging_stations.csv`
<br/> `data/infra/{gis_name}/{network_name}/depots.csv`

## Public Transportation Data

tbc

## Fleet-Control Data

### Active Fleet Size Data

* can be used for simulations with flexible fleet size, where fleet size is time controlled
* specification under `documentation/data_specification/active_vehicles.csv`
<br/> `data/fleetctrl/elastic_fleet_size/`
<br/> `data/fleetctrl/elastic_fleet_size/active_vehicle_sample.csv`

### Initial Vehicle Distribution

* can be used to specify the vehicle distribution of the initially created vehicles
* specification at `documentation/data_specification/init_veh_dist.csv`
* {network_name} corresponds to the network the nodes of the init distribution are matched onto
<br/> `data/fleetctrl/initial_vehicle_distribution/`
<br/> `data/fleetctrl/initial_vehicle_distribution/{network_name}/init_veh_dist.csv`

### Pricing Data

* can be used to define time dependent elastic pricing or utilization dependent pricing
* {pricing_file} corresponds to the name of the applied pricing_file [possible scenario input]
<br/> `data/fleetctrl/elastic_pricing/{pricing_file}.csv`
* # TO-DO # 

## Data Collection

tbc
