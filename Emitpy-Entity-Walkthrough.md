The central Emitpy entity is the « Managed Airport ».

The Managed Airport is the airport we monitor.
To realistically monitor the airport, we need two types of information for that airport:
1. Airport configuration description: Runways, taxiways, ramps, service roads, parking and storage areas and hangar,
2. Business information: Operating handlers, operating airlines, airline routes, schedules, and so on.

To create realistic flight path arriving or departing from the managed airport, we need the following data:
1. Airspace data including air routes, navigational aids, fixes, airport terminal procedures for departures and arrivals, airspace restrictions
2. Aircraft data such as performance data (speeds, sizes, weights...)

To create airport operations we yet need additional data such as
1. Aircraft turnaround routines
2. Airport capacity and equipment

Finally, to further enhance realism, we take environmental data into account:
1. METAR and local meteorological data
2. Airport "business" at time of simulation

All data is provided in structured files described in the following pages.

# Emitpy Entities

## Flight-Related Entities

1. Airspace
1. Airspaces
1. Terminal Procedures
1. Airport
1. Runways
1. Taxiways
1. Ramps
1. Aeroway Points of Interest (POI): Runway exit, taxi hold positions.
1. Aircraft
1. Flight


## Ground Support Related Entities

1. Service
1. Service Vehicle
1. Flight Service
1. Turnaround
1. Missions
1. Aircraft Service Point Profile


## Aicraft/Vehicle Movement Related Entities

1. Movement
1. Emission


## Movement Communication

1. Output: Queue and Formatting



# Data

## Aeronautical Data

1. Airways
1. Terminals (airports)
1. Terminal Procedures
1. (Airspaces)


## Managed Airport Data

1. Taxiways
1. Ramps
1. Taxi-out Holding Positions (taxi out queue)
1. Runway Exits

1. Service roads
1. Service hangar (catering, fuel, baggage belt hangar...)
1. GSE parkings (temporary or permanent)


## Airport Operation Data

1. Aircraft service tasks (on arrival, on departure), list and schedule
1. Arrival and Departure Time Tables or Flight Boards
1. (Starting Situation)

## Business Entities

1. Company
1. GSE fleet


## Environemental Data

1. METAR


# Data Sources

## Aeronautical Data

* X-Plane
* FAA (CIFP, current AIRAC cycle)
* (ARINC of current AIRAC cycle)


## Airport Configuration Data

* OpenStreetMap (Taxiways, ramps, gates, service roads)
* X-Plane
* (AIX-M)


## Manual Input

1. Airport points and areas of interest (hangars, service points...)
1. Taxiway entries (runway exits), taxi holding positions
1. Company directory
1. Airline frequencies
1. Route frequencies
1. Flightboard (arrivals, departures)



