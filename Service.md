A Service describes the movement of a ground support vehicle that moves to perform a task.

Examples of Services are turn around services:

* A staircase vehicle closing to recently landed aircraft to allow for passsenger disambarcation
* A fuel hydrant refueling an aircraft
* A surveillance vehicle travelling between check points to control the airport integrity (or an bird control vehicle chasing birds...)

A service is a container elements that contains:

* The name of the service being performed
* The desired scheduled time of the service
* A quantity of service asked, which will be used to determined the duration of the service
* A reference to the vehicle that performs the service
* A reference to the location where the service occurs
* A reference to the position where the vehicle will go after its service.


A Service can be simple or multiple. In the later case, a single vehicle will run back and forth between the aircraft and a depot
until the quantity of service is reached. This can, for exemple, be used to control a baggage train
that carries a limited number of baggage during each trip to the baggage center.

A Service represents the movement of a vehicle:
* from a starting position (stored in the vehicle)
* to a Ramp to perform a service (with optionnal run to/from a depot)
* to a optional final position (saved in the vehicle)
(If there is no optional final position, the closest parking is selected.)

## Mission

A Mission is special Service that represents the movement of a Mission Vehicle:
* from a starting position (stored in the vehicle)
* to each check point in the list of check points to cover
* to a optional final position (saved in the vehicle)

