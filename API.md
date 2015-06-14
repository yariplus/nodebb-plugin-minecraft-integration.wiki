Most plugin information is available via HTTP GET requests. All of the routes return JSON objects.

All routes start with "/api/minecraft-integration/", ex. `/api/minecraft-integration/server/0/pings`

### servers

Returns an array of all server objects.

### servers/:status

Returns an array of all active or inactive server objects.

### server

Returns an array of all server ids.


### server/:status

Returns an array of all active or inactive server ids.

### server/:sid

Returns a server object with an id of :sid.

### server/:sid/ping

Returns the most recent ping object for the server.

### server/:sid/pings

Returns an array of the 30 most recent ping objects for the server.

### server/:sid/pings/:pings

Returns an array of the :pings most recent ping objects for the server.
