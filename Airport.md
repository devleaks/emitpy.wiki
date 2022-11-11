Airport are special, specialized entities.

# Airport

In its simplest form, an Airport is a named position on Earth. It contains:
* Its position (lat, lon, alt)
* Its administrative location (city, country)
* Its timezone

# Airport With Procedure

If an airport has Coded Instrument Flight Procedures (CIFP), it becomes a AirportWithProcedures
and allows for better flight path creation. (In absence of CIFP, an aircraft will flight in straight line
to the location of the airport.)

# (Managed) Airport Base

Emitpy contains a single instance of a [ManagedAirport](https://github.com/devleaks/emitpy/wiki/Managed-Airport).

A Mananged Airport is a Airport With Procedure further completed with numerous additional
local data such as taxiway network or ramp positions to name a few.

The AirportBase entity is an abstract (class) container for a Managed Airport.

Its implementations build ManagedAirport from different data sources.

# Managed Airport

A Managed Airport is an AirportBase for which we asssemble necessary data from sources.

Emitpy has used and designed the following Managed Airport:

1. XPAirport, built from data found in X-Plane flight simulation software.
1. OSMAirport, built from OpenStreetMap data (service roads, taxiways, runways...).
1. GeoJSONAirprot, built from custom assembled and made GeoJSON FeatureCollections for all necessary entities.

If a emit user has a data available in another form, he or she need to design a new Manage Airport implementation
based on the AirportBase class.
