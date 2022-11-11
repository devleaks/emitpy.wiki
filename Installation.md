## Pre-Requisite

Emitpy needs a working instance of a Redis-Stack.
The instance must be configured to use Redis-JSON (Redis Geospatial is now natively available in Redis).

### Python environment

First prepare a python environment for the application.

Mamba or Conda are our preferred environment manager but anything would do.

Sofware was developed using Python 3.10.

Git clone emitpy.

In your environment, install all required packages.

Get a copy of all necessary data, install them in a directory of your choice.
The data directory will be read-only.

Make another directory for airport operational databases (aodb) where emitpy will create and store temporary files.
The adobe directory must be read-write.

Adjust the file src/emitpy/parameters.py to adjust _DIR variables to point at the above directory
and your X-Plane software directory.

You also need to adjust the Redis database access parameters.
(Emitpy uses the official redis python package.)

## Initial Data Load

Start your redis-stack instance. Stack must include at least redis-json and redis-geo modules.

Change to directory src/emitpy. In that directory, there is a loadapp.py script file.
Start it. The file will load most data in a Redis database.
It will also dump the large Airspace structure to disk in a Python pickle dump file.

This operation must be performed once, or when new data is being used.

## Emitpy API

Change to directory src. In that directory, there is a api.py Uvicorn script file.

You can either play the file or start uvicorn.

```
% uvicorn api:app
```

This will start the emitpy server, make its API accessible, and start
all required queues.

## Redis-commander

You can install redis-commander and use it to explore the redis-stack databases.
Emitpy uses database 0 to 3.

## Emitpy Viewer

In directory src/web/emitview, there is a node.js based node-red application to vizualize emitpy output.
Note.js need to be installed on your computer.

```
% yarn install
% yarn run node-red -s settings.js
```

