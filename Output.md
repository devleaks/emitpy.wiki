Emitpy output is controlled by two entities.

## Formatter

In the course of flight path or ground movement construction, emitpy builds a collection of GeoJSON Feature Points
that contain numerous properties: flight or service information, aircraft or vehicle data, etc.

Amateur ADS-B software often relies on dump1090 to decode ADS-B messages and present them in a human redable form.
However, the amount of information provided is limited by the ADS-B message content.

To provide the simulation of ADS-B message Emitpy provides Formatter to create the content of ADS-B messages
based on all GeoJSON Feature Point properties.

Emitpy provides a default formatter FormatterRaw that just produces the entire GeoJSON Feature Point as created.
It also provide FormatterFlat that flattens the same Feature Point and all its properties in a simpler (name, value)
JSON structure.

The Formatter allows to change the format, the content of the messages Emitpy produces.

When a message is ready, it is published into a Queue


## Queue

A queue is a time ordered list of message.
The time is represented by Unix timestamp float numbers.

A Queue has two important data associated with it:
* The Queue start time
* The Queue speed

The Queue time is the time at which the queue will publish its items in the list.
It can be in the past or the future.

If no Queue time is supplied, the Queue uses the current time.

The Queue (time) Speed is the speed of play of the queue, the speed at which the time flies.
Queue speed is limited to values between 0.1 (ten times slower, a second lasts 10 seconds)
and 60 (sixty times faster, 1 minute last 1 second.)


## Broadcaster

A broadcaster reads queue elements and publishes them into a Redis Publish/Subscribe queue
respecting the Queue time and speed.

When a Queue's Broadcaster starts or restarts, the Queue starts at the start time of the Queue
and time runs at the speed of the queue.

This process terminates Emitpy main task.


### Hypercaster

Emitpy can have more than one output queue.

Emitpy has a internal, private queue called wire where it
publishes structured messages of general interest.

The Hypercaster is the managing process that overlook all queues.
The Hypercaster creates, starts, stops, restarts, adjusts time and speed, and deletes queues.
It also gracefully stops queues on application termination.
