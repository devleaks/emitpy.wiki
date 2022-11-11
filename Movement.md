A Movement is the description of the displacement of either an aircraft or a ground support vehicle.

A Movement is a container class that contains:

* A reference to the aircraft or vehicle that moves,
* A reference to either the Flight that the aircraft serves, or the Service that the ground vehicle completes.

A Movement is a collection of ordered, timed positions in space (lat,lon,alt) or on the ground of the airport (lat,lon only).

Time in a Movement is relative to the start of the Movement (time = 0).

Some of the positions of the Movement and uniquely named and used to designate a precise moment of the movement.
They are called movement Marks. (Examples: take-off, touch-down, top-of-descend, or arrived-at-ramp, servicing.)