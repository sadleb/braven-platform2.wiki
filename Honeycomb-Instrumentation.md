## Viewing Traces
Just add `trace.trace_id` to your “Group By” clause when querying and you can click in this to see the trace of all related spans.

## Instrumenting Traces

### Server Side Instrumentation (Rails / Ruby / Beeline)

On the server-side we use [Honeycomb Beeline](https://docs.honeycomb.io/getting-data-in/ruby/beeline/). Here
is an example of how to add a piece of interesting information to the current trace:

#### Default Fields

We add default fields to aid with troubleshooting. It is easier to find user-specific information and issue-specific information, given user fields or a given issue, when these default fields are included in every span in the trace.

`platform/app/controllers/application_controller.rb` contains the method :add_honeycomb_and_sentry_fields.
This adds the default fields to the request.

For example:
- `app.user.id`
- `app.user.email`
- `app.canvas.user.id`
- `app.salesforce.contact.id`

```
Honeycomb.add_field_to_trace('interesting_thing', 'banana')
```

And here is an example of wrapping something that may be slow in a span so you can find out for sure once
it comes under load in production:

```
Honeycomb.start_span(name: 'maybe_slow_operation') do |span|
  Honeycomb.add_field('interesting_thing', 'banana')
end
```

The auto-instrumented Rails stuff is configured in `config/initializers/honeycomb.rb`

Remember, `Honeycomb.add_field_to_trace` automatically prepends an `app.` namespace to the field name, but `Honeycomb.add_field` does NOT! So be sure to use `app.` when you're adding app-y things to spans. The following are equivalent:

    Honeycomb.add_field_to_trace('my_field_name')
    Honeycomb.add_field('app.my_field_name')


TODO:
- Might be helpful to mention that you can send things to Honeycomb if you need to test by starting the prod console and using the above Honeycomb.start_span and Honeycomb.add_field or span.add_field commands used above
- Might also be useful to add in that you can set up triggers to send alerts via email or slack by going to Honeycomb and selecting ‘triggers’ from the menu to add in what you want to alert on 


#### IDs as strings

When sending any type of ID (or any numeric value that might be larger than what fits in the float64 data type), ALWAYS convert it to a string before adding to a Honeycomb span. Example:

    Honeycomb.add_field('user.id', user.id.to_s)

If you don't convert it to a string, and the number happens to be "too big", it will be silently truncated when it shows up in Honeycomb. 

#### Field names

[Naming Honeycomb fields](https://docs.honeycomb.io/working-with-your-data/best-practices/make-data-discoverable/) in a consistent way makes discovery easier. When choosing a name for a new field. consider the following guidelines.

Things we want to get notifications about:

* `app.alert.blah`
  * Example: `app.alert.attendance.no_events`
  * Example: `app.alert.attendance.multiple_sections`

Things that represent objects in our database:

* `app.<snake_case class/model name>.<column name>`
  * Example: `app.user.id` (see also [above](#ids-as-strings))
  * Example: `app.user.email`
  * Example: `app.course.id`

Things that represent objects in the Canvas database:

* `app.canvas.<snake_case class/model name>.<column name>`
  * Always `app.canvas.user.id`, never `app.user.canvas_user_id`
  * Always `app.canvas.assignment.id`, never `app.course_project_version.canvas_assignment_id`

Other things we don't want to get notifications about, but might help with debugging. A lot of fields will probably fall under this category:

* `app.<where to look in the code>.blah`
    * Example: `app.unpublish.canvas_assignment_not_found`
    * Example: `app.lti_launch_cleanup.current_server_time`
    * Example: `js.app.rise360_module_versions.addRateThisModuleCSS`
        * *Note:* we have Javascript wrappers to make this easier to do from JS. See the examples in `packs/honeycomb.js` and [this PR](https://github.com/bebraven/platform/pull/649) for how to use them. More details about instrumenting JS below.

Things that represent a count of objects, or length of a list:

* `app.<where>.blah.count` (postfix with `.count`)
    * Example: `app.grade_modules.courses.count`

Exceptions we catch and log manually (note these are discrete from `error` and `error_detail` at the root level; we can't `Honeycomb.add_field` without the `app` prefix):

* Example: `app.error` (always `e.class.name`)
* Example: `app.error_detail` (always `e.message`)

For more context on our norms, see [the PR where Honeycomb field norms were introduced](https://github.com/bebraven/platform/pull/631), and [its associated Asana task](https://app.asana.com/0/1174274412967132/1200055379602516/f).

### Client Side Instrumentation (Boomerang / Javascript / Proxy)

We're using [Boomerang](https://github.com/akamai/boomerang) to instrument our Javascript [as described in the Honeycomb docs](https://docs.honeycomb.io/getting-data-in/javascript/browser-js/). Boomerang sends "beacons" back to our server with data which we proxy to Honeycomb as "spans" for troubleshooting and analysis.

#### Usage

The main thing to know about are the [wrappers here](https://github.com/bebraven/platform/blob/staging/app/javascript/packs/honeycomb.js) that make it easy to manually add instrumentation and not have to learn the nitty, gritty of Boomerang. When instrumenting your Javascript, this should be all you need to know about.

Use the wrapper classes in `honeycomb.js` to add manual instrumentation. E.g.

```
const honey_span = new HoneycombXhrSpan('controller.name', 'action.name', {
    'field1.to.add': 'value1',
    'field2.to.add': 'value2'});
```

To get an overall view of the user experience on a page including the Javascript that runs, group by
`trace.trace_id` in Honeycomb and click on the trace you want to see.

#### Field names

Everything from the JS *should* be broken up into two namespaces: `js.boomerang.*` for everything from the Boomerang / autoinstrumentation code, and `js.app.*` for everything we manually add to JS Honeycomb spans (see below). Note these prefixes are added automatically, so you should never manually namespace fields when writing JS code. See the section on server-side field names above for more naming details.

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