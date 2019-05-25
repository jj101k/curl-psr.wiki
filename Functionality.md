This does not attempt to support every possible Curl feature nor everything that
can be expressed in PSR-7 requests/responses. What CurlPSR does right now (report bugs if this doesn't work!):

- HEAD requests with properly retained headers
- GET requests to JSON endpoints which may or may not stream
- JSON-RPC request and response passthrough via POST
- DELETE requests
- OPTIONS requests
- PUT requests for short JSON resources