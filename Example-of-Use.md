Here is a complete example of use of the Emitpy application.

We assume the initial data load has been performed for the Managed Airport and the Airspace.

We start the web server application and access Emitpy through the REST API.

For testing purposes, we create a new queue with no start time and a speed of 1.
Use the `raw` formatter to be able to see all data available on output.
The queue will use the current time.

Since output will be published on a Redis queue, we can conveniently use the redis-cli
application to monitor what the queue produces.

In a terminal window, issue the following command to see the Redis queue ouput:

```
% redis-cli subscribe emitpy:test
```

1. Create a new flight
2. Schedule the new flight