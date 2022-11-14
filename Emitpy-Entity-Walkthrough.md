Emitpy has primarly be designed to generate ADS-B activity on the ground of an airport.
The ADS-B activity is created by both aircrafts arriving and departing
and ground support vehicles circulating on airport service roads.

## The Managed Airport

The central Emitpy entity is the « [Managed Airport](https://github.com/devleaks/emitpy/wiki/Managed-Airport) ».
It is the airport for which emitpy will generate the activity.

To realistically monitor the airport, we need two types of information:
1. Airport configuration description: Runways, taxiways, ramps, service roads, parking and storage areas and hangar,
2. Business information: Operating handlers, operating airlines, airline routes, schedules, turnaround operations, and so on.

All these entities will be described in the [Managed Airport](https://github.com/devleaks/emitpy/wiki/Managed-Airport) page.

## Airport Activity, Movements

The activity emitpy will produce consists of
1. [Aicraft movements](https://github.com/devleaks/emitpy/wiki/Flight) (flights, taxi in and out)
1. [Service vehicle movements](https://github.com/devleaks/emitpy/wiki/Service) (handling turnaround tasks)

To generate realistic movements, emitpy needs additional information.

## The Aerospace

To create flight path arriving or departing from the managed airport, we need the following data:
1. [Airspace](https://github.com/devleaks/emitpy/wiki/Airspace) data including air routes, navigational aids, fixes,
   airport terminal procedures for departures and arrivals, airspace restrictions
1. [Aircraft](https://github.com/devleaks/emitpy/wiki/Aircraft) data such as performance data (speeds, sizes, weights...)

## Operations

To create airport operations emitpy needs additional data such as
1. Aircraft [turnaround](https://github.com/devleaks/emitpy/wiki/Turnaround) routines
1. Airport [capacity and equipment](https://github.com/devleaks/emitpy/wiki/Airport-(Business)-Manager) (ramp/parking, service vehicle fleet...)

## Environment

Finally, to further enhance realism, emitpy takes environmental data into account:
1. METAR and local meteorological data
1. Airport "business" (activity) at time of simulation (realistic time tables...)

All data is provided in structured files described in the
[Data and Data Sources](https://github.com/devleaks/emitpy/wiki/Data-and-Data-Sources) page.
