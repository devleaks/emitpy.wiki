#airport #business
The Managed Airport represents the airport that Airport Opera will monitor.
Emitpy will simulate activity on the ground of that airport, and generate messages as they would be produced by vehicle on the ground.

The Managed Airport is a container entity. It is responsible for loading and sharing common structures.

It first loads and manages general reference entities used inside emitpy.
- The entire «[[Airspace]]» as used in the application,
- All airports
- Airlines, and other opeartors and handlers
- All aircraft types that can be used in the application.

It then loads entities specific to the managed airport:
- Airport flight procedures for aircraft departures and arrivals
- Runways
- Taxiways
- Ramps
- Aprons
- Service road network, including parking areas
- Points and areas of interest on the ground of the airport and around

Finally, it initialise the [[Airport Manager]], another containing entity responsible for airport resource allocation and monitoring (ramp occupancies, service vehicle use, etc.)

Once all components are loaded, emitpy is ready to create [[Flight|flights]] and [[Service|services]].