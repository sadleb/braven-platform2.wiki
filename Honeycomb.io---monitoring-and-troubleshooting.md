## Viewing Traces
*TODO*: use `trace.trace_id`

## Instrumenting Traces

### Server Side Instrumentation (Rails / Ruby / Beeline)
Their docs are pretty good, so just have a look at the examples referenced from the [README](https://github.com/bebraven/platform#honeycomb)

The auto-instrumented Rails stuff is configured in `config/initializers/honeycomb.rb`

### Client Side Instrumentation (Boomerang / Javascript / Proxy)
We're using [Boomerang](https://github.com/akamai/boomerang) to instrument our Javascript [as described in the Honeycomb docs](https://docs.honeycomb.io/getting-data-in/javascript/browser-js/). Boomerang sends "beacons" back to our server with data which we proxy to Honeycomb as "spans" for troubleshooting and analysis.

#### Usage
The main thing to know about are the [wrappers here](https://github.com/bebraven/platform/blob/staging/app/javascript/packs/honeycomb.js) that make it easy to manually add instrumentation and not have to learn the nitty, gritty of Boomerang. When instrumenting your Javascript, this should be all you need to know about. The [README](https://github.com/bebraven/platform#honeycomb) has an example.

#### Enhancements / Troubleshooting
If you need to enhance our Boomerang to Honeycomb setup, or something goes wrong, here are some things to know. There are four main components to the setup.

##### Boomerang itself
We've forked the Boomerang code, customized it for our use-case, compiled, and published it to an AWS S3 bucket. This is how they recommend you do it. See the [Braven Cheatsheet](https://github.com/bebraven/boomerang/#braven-cheatsheet) section of the README for details.

We've configured a handful of their plugins and disabled others. The most notable plugin's we use are:
1. [RT](https://developer.akamai.com/tools/boomerang/docs/BOOMR.plugins.RT.html) for measuring page-load
1. [AutoXHR](https://developer.akamai.com/tools/boomerang/docs/BOOMR.plugins.AutoXHR.html) for measuring Ajax calls that use XHR and Fetch
1. [Errors](https://developer.akamai.com/tools/boomerang/docs/BOOMR.plugins.Errors.html) for detecting and sending error information

Notably, we've disabled the `Early` plugin used to send information before the initial page-load beacon. It was conflicting with our ability to encapsulate all information about an Ajax call into the associated "beacon / span" when we start those calls before page load.

##### Loading Boomerang
If you just read through their main docs you'll come away with the impression that there are different ways to load boomerang and you just need to figure out the right one for your situation. In reality, you're going to have a bad time if you try and figure out the right loading logic yourself. Instead, we just use their [published snippet](https://developer.akamai.com/tools/boomerang/docs/tutorial-loader-snippet.html) and [modify it slightly here](https://github.com/bebraven/platform/blob/staging/app/javascript/packs/boomerang.js). I highly recommend you try and avoid messing with this.

##### Proxying Boomerang beacons to Honeycomb spans
[HoneycombJsController](https://github.com/bebraven/platform/blob/staging/app/controllers/honeycomb_js_controller.rb) has some pretty extensive comments in there, but high level:

* The original controller that rendered the page with the JS sets a serialized trace `<meta>` element in the HTML.
* Our custom built Boomerang hosted on S3 is looking for that and sends it as a field in every beacon.
* Rails middleware adds that to a `X-Honeycomb-Trace` header which Honeycomb Beeline understands.
* The proxy controller puts all the fields from the beacon into a Honeycomb span and translates some to make it easier to query / troubleshoot.
* The proxy controller drops down to the underlying `Libhoney` library and manually adjusts the span's duration, parent, and trace in order for it to show up properly in the trace of the original controller.

##### Adding manual instrumentation to Boomerang beacons
As mentioned, we have some JS wrapper classes like `HoneycombXhrSpan` to make it so that you don't need to learn the details of Boomerang, it's plugin architecture, its load and initialization process, etc. If you end up having to get into that, please try and encapsulate what you learn into one of the existing wrappers or a new one that make it easy to get the right information into the right beacon in a way that will translate to a Honeycomb span nicely.

#### Additional Resources
In addition to the basic docs linked in the overview:
* I found [this presentation](https://archive.fosdem.org/2020/schedule/event/webperf_boomerang_optimisation/attachments/slides/3750/export/events/attachments/webperf_boomerang_optimisation/slides/3750/Check_Yourself_Before_You_Wreck_Yourself.pdf) on how to make the most of Boomerang VERY useful.

