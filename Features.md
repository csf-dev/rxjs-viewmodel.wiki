# Features to write
## Caching of components
Parsed components should be cacheable in a compiled form, so that they do not need to be re-parsed.

This should be configurable because there's a trade-off between RAM and performance. Most likely is like to use a "most recently used" cache, so that infrequently-used components are evicted when the cache reaches its maximum size.

Ideally it would be based upon the client browser, but I have a feeling that this won't be possible. Probably the developer would need to set it up.

## Architecture
