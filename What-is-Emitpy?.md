Emitpy is created in the context of Airport Operation Management.

Emitpy is created to generate tracks of all movements that occurs on the ground of an airport or its immediate vicinity.
It includes movement of all aircrafts, ground support equipments, and ground support vehicles such as police car, marshallers,
fire trucks, and other crew limousine or coaches.

These tracks are used by a software development that aims at asserting the operational effectiveness of the airport,
only by looking and interpreting observed movements on the ground of the airport.

The central entity of Emitpy is the airport we are supervising, the « Managed Airport ».

Once it is given a airport to manage, Emitpy generates flights arriving at the airport, flights departing from
the airport, but also all ground movements consecutive to turnaround operations and general ground operations.

Flights can be created individually, or we can supply an entire flight board with scheduled flights.

The most important aspect of those flights is that they can be "moved in time", scheduled, and reschduled at will.
If a flight is scheduled to arrive at 17:00, Emitpy will create all ADS-B messages emitted by the aircraft
to simulate an arrival at 17:00 sharp. If we later learn that the flight will arrive et 16:45, we will reschedule
and adjust all ADS-B emissions to stick to the reality of the early arrival.

What can be done with flights can be done with all simulated movements. When the track left by the refuling truck
that was schduled to arrive at 17:20 at the ramp, arrives earlier, emitpy reschedule the movement accordingly.

Emitpy generates ADS-B tracks like they would be produced by aircraft and ground vehicles.

Often, tracks of movements are collected from alternate sources such as airport ground radars or other geolocalisation
services. Emitpy can also simulate those other "vehicle position reporting" equipments.

