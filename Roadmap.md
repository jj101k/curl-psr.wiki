## Functionality which may be added in future

### Streaming PUT requests

This has obvious value for large uploads

### Multiplexed requests or HTTP/2 (SPDY)

An intended use-case for this is combining multiple resources, which would be preferable to support in parallel via `curl_multi` or similar - so whenever a packet comes in from either resource, the code gets to handle it there and then, rather than having to handle all of one then handle all of the other - possibly doubling the time.

## Functionality which is not currently intended to be added

- Early abort (client)
- Early abort (server)
- Non-PSR-7 responses
- Non-PSR-7 requests