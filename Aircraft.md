An Aircraft is a aircraft frame from a certain Aircraft Type.

An Aircraft Type is a model of aircraft referenced by its IATA or ICAO type code.
An Aircraft Type defines characteristics of the aircraft and is used
to create realistic flight path taking into account aircraft dimensions and performances.

# Aircraft Type

Aircraft Type is a database of modern aircraft types as supplied by ICAO.

# Aircraft Performance

The Aircraft Performance entity is an aircraft type for which performance data is available.

An Aircraft Performance entity has a base Aircraft Type but can also be used for
a list of equivalent Aircraft Types.

# Aircraft

A emitpy Flight can only be completed by an aircraft for which we do have all necessary
performance data.

An Aicraft is an air frame of with Aircraft Performance.

An Aircraft is uniquely identified by either its serial number, or its initial registration, (ideally,)
or its currently available registration.
