A Flight is a container entity that describes the Movement of an Aircraft.

A Flight contains:

1. A direction (arrival, or departure)
1. A remote Airport
1. A reference to the managed airport
1. A reference to the airspace
1. An aircraft
1. A schedule
1. An operator
1. Additional business data (code shares, etc.)

## Flight Path

A Flight path is built progressively.

First a Route is created between two airports using airways.

Second, if flight procedures are available at an airport,
1. METAR data is fetched to mainly get wind direction
1. Runway is selected for take-off/landing
1. Appropriate procedure is selected and inserted into the flight path (*)

Third, vertical navigation is added taking into account aircraft performances.

Fourth, flights are smoothed, both laterally and vertically with a potential to include optimal flight path.

Finally, taxi in or out is added at the managed airport,
using the taxiway network,
from the runway to the ramp (or the opposite.)

A departing flight runs from the off-block at the ramp at the managed airport to the end of roll at the destination airport.

An arriving flight runs from the start of roll at the origin airport to the final on-block at the ramp at the managed airport.


## Restrictions

(*) Currently, flight restrictions (both altitude and speed restrictions) are not taken into account,
whether coming from flight procedures or airspace restrictions,
except for the speed limit of 250kn under FL100 (which is not a worldwide practice).
