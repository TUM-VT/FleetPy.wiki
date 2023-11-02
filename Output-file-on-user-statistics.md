In this page, parameters in the file `1_user_stats.csv` are described. 

General notes about the units:

- If it is time: The unit is seconds starting from midnight. Some examples:
    - 0: 12 am (midnight)
    - 16871.94: about 4.40 am in the morning
    - 36600.32: about 10.07 am in the morning

- If it is fare: The unit is in cents.
    - 100: 1 Euro

parameter | data type | description
-- | -- | --
request_id | If request is for passenger: int, if request if for parcel: string, starting with “p_” | The unique ID of the request
rq_type | str | The name of the request module based on in the simulation: - BasicRequest (passenger request) - BasicParcelRequest (parcel request)
number_passenger | int | The number of passengers (set in the input request file)
rq_time | int | Time of the request in seconds
earliest_pickup_time | int | Constrain for the earliest pick-up time. Is only filled if different to rq_time, which is the case if in the passenger demand file an extra column is filled for this, see 2_input_data/trips_X.csv
start | str | Network position representation of the start location. For example, 959;-1;-1 means that the start node is 959 and the starting position is exactly at this node.
end | str | Network position representation of end location, see “start”
pickup_location | str | The pick-up location. Generally, this field is not filled as it does not differ from “start”. In order for it to be filled, one had to create a fleet control module.
dropoff_location | str | The drop-off location. Analogous logic as pickup_location
access_time | float | The time from start to pickup_location. This is only filled if pickup_location is filled
egress_time | float | The time from end to dropoff_location. This is only filled if dropoff_location is filled
direct_route_travel_time | float | Fastest travel time from start to end at request_time (in seconds)
direct_route_distance | float | Distance of the fastest route from start to end at request_time (in meters)
offers | str | A list of offers that have been made. For example, if only one offer has been made: 0:t_wait:12.3;t_drive:98.2;fare:100 Operator 0 offers to pickup the costumer in 12.3 seconds, drive her to the destination in 98.2 seconds and demand 1 Euro for it.
decision_time | float | Time that a request accepts an offer (request time if not specified)
chosen_operator_id | id | TODO Only filled if request has been served
operator_id | id | Operator id that served the request Only filled if request has been served
vehicle_id | id | The id of the vehicle that executed the request Only filled if request has been served
pickup_time | float | Time of the actual pick-up in seconds Only filled if request has been served
dropoff_time | float | Time of the actual drop-off in seconds Only filled if request has been served
fare | integer | Fare in cents Only filled if request has been served
modal_state | integer | 0 if monomodal trip, else TODO

