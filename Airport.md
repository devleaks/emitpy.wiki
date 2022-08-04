Airport are special, specialized entities.

In its simplest form, an Airport is a named position on Earth. It contains:
* Its position (lat, lon, alt)
* Its administrative location (city, country)
* Its timezone

If an airport has Coded Instrument Flight Procedures (CIFP), it becomes a AirportWithProcedures
and allows for better flight path creation. (In absence of CIFP, an aircraft will flight in straight line
to the location of the airport.)

Finally, Emitpy contains a single instance of a [ManagedAirport](https://github.com/devleaks/emitpy/wiki/Managed-Airport).

ManagedAirport is an abstract class. Its implementations build ManagedAirport from different data sources.