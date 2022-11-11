An Emission represent the broadcast of the positions of an aircraft or a ground vehicle during its Movement.

A Emission is a collection of ordered, timed positions where the aircraft or the g.s.e. will broadcast (emit) its position.

For exemple, typically, an aircraft will broadcast its position every 30 seconds.

A ground support equipment may broadcast its position more frequently but may not broadcast its position when
it is stoped or idle.

It also is possible to broadcast the position of moving objects more frequently (like every second)
to simulate ground radar echos as they are received and processed by supporting radars.
If the frequency of emission reaches a threshold (typically every 10 seconds), the broadcast of the position
is limited to a circular range around the center of the Managed Airport (typically 5 kilometers).

Emission position if "time relative", there is no definite absolute time of emission.
Emission of the first event always occurs at time 0.

To turn relative emission time into absolute emission time, emission need to be _scheduled_.
As explained, movement position or emission points are sometimes marked as special events.

To schedule an emission it is necessary to specify or "say":
I want that very precise marked position to occur at that very precise point in time.

Example:
* I want that aircraft touch-down occurs at 16:50.
* I want that aircraft leaves gate at 16:50.
* I want that aircraft goes through TMO (ten miles out) at 16:50.
* I want fuel service starts at 16:50.
* I want catering truck leave ramp service area at 16:50.
* ...



