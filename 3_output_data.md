# Output Data

## Request Statistics

tbc

## Vehicle Trajectory Statistics

tbc

## Standard Evaluations

### Standard evaluations

The parameters in the file `standard_eval.csv` are described in the following table:

parameter | data type | description
-- | -- | --
operator_id | int | Unique ID of the operator
number users | int | Number of bookings made with the operator
number travelers | int | Number of travellers. This can be different from the number of users if there were group bookings (i.e. more than one person is on a booking)
modal split | float | Fraction of travellers that have been served by the operator
modal split rq | float | Fraction of bookings that have been served by the operator
reservation users | int | Number of pre-booked bookings
reservation pax | int | Number of pre-booked travellers
served reservation users [%] | float | Fraction of those pre-booked bookings, that the operator served
served reservation pax [%] | float | Fraction of those pre-booked traveller bookings, that the operator served
online users | int | Number of on-demand travellers
online pax | int | Number of on-demand travellers
served online users [%] | float | Fraction of those on-demand bookings, that the operator served
served online pax [%] | float | Fraction of those on-demand travellers, that the operator served
% created offers | float | Fraction of bookings that have received an offer by the operator. This is different to the parameter modal_split, since passengers can also reject the offer by the operator.
utility |   | TODO
travel time | float | Average travel time for all bookings served by this operator in seconds
travel distance | float | Average distance for all bookings served by this operator in seconds TODO
waiting time | float | Average waiting time (difference between request and pickup time) in seconds
waiting time from ept | float | Average waiting time (difference between earliest pickup and pickup time) in seconds
waiting time (median) | float | Median waiting time (difference between request and pickup time) in seconds
waiting time (90% quantile) | float | 90% quantile for waiting time (difference between request and pickup time) in seconds
detour time | float | Average detour time (difference between travel time and direct travel time) in seconds
rel detour | float | This is computed in the following way: $\frac{(\text{travel time} - \text{direct travel time})}{\text{direct travel time}}$
% fleet utilization | float | Fraction of simulation time a vehicle is not idle
rides per veh rev hours | float | The number of travellers divided by the revenue hours
rides per veh rev hours rq | float | The number of bookings divided by the revenue hours
total vkm | float | Total kilometres driven by all vehicles of the operator
occupancy | float | Average number of passengers in the vehicle
occupancy rq | float | Average number of bookings in the vehicle
% empty vkm | float | Percentage of km that vehicles drove around empty. This includes both repositioning (see next parameter) and empty trips when approaching to a booking.
% repositioning vkm | float | Percentage of vehicle km for repositioning
customer direct distance [km] | float | Sum of traveller distance of fastest route
saved distance [%] | float | This is computed in this way: $\frac{\text{customer direct distance} - \text{fleet vkm}}{\text{customer direct distance}}$
trip distance per fleet distance | float | This is computed in this way: $\frac{\text{sum of total travel distance}}{\text{total vehicle km}}$
trip distance per fleet distance (no reloc) | float | This is computed in this way: $\frac{\text{sum of total travel distance}}{\text{total vehicle km} * (1 - \\% \text{ reposition vkm})}$
avg driving velocity [km/h] | float | Average vehicle velocity
avg trip velocity [km/h] | float | This is computed in this way: $\frac{\text{total direct travel distance}}{\text{total travel times}}$ This can be useful for comparing different modes of transport
vehicle revenue hours [Fzg h] | float | Hours that the vehicles serve bookings
total toll | int | If there is a toll in a region, then this is the total toll that has been paid by the operator during the simulation
mod revenue | int | Sum of all booking fares
mod fix costs | int | Sum of fixed costs of the operator
mod var costs | int | Sum of variable costs of the operator. This is computed based on the driven distance
total CO2 emissions [t] | float | OUTDATED
total external emission costs | int | OUTDATED
parking cost | int | OUTDATED
toll | int | OUTDATED
customer in vehicle distance | float | Sum of kilometres travelled by costumers. Note that is is different to the distance that vehicles drove with a costumer in them: If two costumers shared a ride, this ride is counted double into this parameter.
shared rides [%] | float | Percentage of bookings in which one experiences a shared ride

