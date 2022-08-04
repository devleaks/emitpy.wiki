A Flight Service is a collection of Services to support a single Flight.

When Services are part of a Flight Service, they are always collectively scheduled relatively to
either the arrival time of the aircraft at the ramp (on-block time, in-time),
or the departure time of the aircraft from the ramp (off-block-time, out-time).

It is, however, always possible to reschedule an individual service afterwards.

## Flight Service Profile

Flight Services and their respective schedule may depends on numerous factors.
For sake of simplicity, we restrict the selection of appropriate Flight Service based on

1. Movement (arrival or departure)
1. Ramp type (gate or tie-down)
1. The Aircraft Type class (A to F, based on its size)

It is common practice to also base Service and Service scheduling on airlines or destinations.

## Turnaround

A Turnaround is a container element for Flight Services of two linked flights, an arrival followed by a departure.

A Turnaround contains:

1. A reference for Flight Service of an arrival flight
1. A reference for Flight Service of a departure flight
1. An optional reference to a Tow Service (no fully implemented yet)

