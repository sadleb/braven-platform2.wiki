## Viewing Traces
*TODO*

## Instrumenting Traces

### Server Side Instrumentation (Rails / Ruby / Beeline)
Their docs are pretty good, so just have a look at the examples referenced from the [README](https://github.com/bebraven/platform#honeycomb)

The auto-instrumented Rails stuff is configured in `config/initializers/honeycomb.rb`

### Client Side Instrumentation (Boomerang / Javascript / Proxy)
We're using [Boomerang](https://github.com/akamai/boomerang) to instrument our Javascript [as described in the Honeycomb docs](https://docs.honeycomb.io/getting-data-in/javascript/browser-js/). Boomerang sends "beacons" back to our server with data which we proxy to Honeycomb as "spans" for troubleshooting and analysis.

We've configured a handful of their plugins and disabled others. The most notable plugin's we use are:
1. [RT](https://developer.akamai.com/tools/boomerang/docs/BOOMR.plugins.RT.html) for measuring page-load
1. [AutoXHR](https://developer.akamai.com/tools/boomerang/docs/BOOMR.plugins.AutoXHR.html) for measuring Ajax calls that use XHR and Fetch
1. [Errors](https://developer.akamai.com/tools/boomerang/docs/BOOMR.plugins.Errors.html) for detecting and sending error information

Notably, we've disable the `Early` plugin used to send information before the initial page-load beacon. It was conflicting with our ability to encapsulate all information about an Ajax call into that "beacon / span"


TODO: point to honeycombjscontroller to for extensive documentation on the nuts and bolts

TODO: write up a thing about Boomerang and using the Honeycomb utility class for instrumentation.

TODO: talk about how we forked and compile and deploy Boomerang to S3 (b/c that's how it's meant to run and doesnt' work as an ES6 module).

TODO: talk about early beacons and how we disabled that plugin as well as other plugins that we may want to re-enable at some point