## Viewing Traces
*TODO*

## Instrumenting Traces

### Server Side Instrumentation (Rails / Ruby / Beeline)
There docs are pretty good, so just have a look at the examples referenced from the [README](https://github.com/bebraven/platform#honeycomb)

The auto-instrumented Rails stuff is configured in `config/initializers/honeycomb.rb`

### Client Side Instrumentation (Boomerang / Javascript / Proxy)
We've instrumented our Javascript to measure the page load experience as well as to monitor for
other things like errors and Ajax calls (that use XHR and Fetch) using [Boomerang](https://github.com/akamai/boomerang).
Boomerang sends "beacons" back to our server with this data which we proxy to Honeycomb as "spans" for troubleshooting and analysis.

TODO: point to honeycombjscontroller to for extensive documentation on the nuts and bolts

TODO: write up a thing about Boomerang and using the Honeycomb utility class for instrumentation.

TODO: talk about how we forked and compile and deploy Boomerang to S3 (b/c that's how it's meant to run and doesnt' work as an ES6 module).

TODO: talk about early beacons and how we disabled that plugin as well as other plugins that we may want to re-enable at some point