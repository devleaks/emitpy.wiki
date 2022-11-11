The Managed Airport is a container for all data necessary for airport movements,
both aircraft movements (taxi) and ground support vehicle movements.

The Managed Airport contains:

For aircraft movements:

1. Runways
1. Taxiways (network topology)
1. Ramp positions and orientations
1. Taxi holding positions
1. Runway exits

For ground support vehicle movements:

1. Service roads (network topology)
1. Parking and hangars for ground support vehicles
1. Depots, or "processing centers" for all ground services (baggage, fuel, catering...)
1. Optionnally, check points for surveillance vehicles

[Managed Airport configuration](https://github.com/devleaks/emitpy/wiki/Data-and-Data-Sources) is built from

* Existing data available either in _Open Source_ repositories, or flight simulation games,
* OpenStreetMap extracts and processing,
* Manually created files that locates necessary missing information.

The Managed Airport also contains some dynamic reference information such as local weather.

## EmitApp

The EmitApp object is a Managed Airport with all functions necessary to create flights or services
added to it. It is mainly used by the API application.
It can also be used directly from python as a Python API.
