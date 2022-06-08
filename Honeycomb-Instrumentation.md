## Querying for Spans
TODO: add tips and tricks here.

If you have a list of spans grouped by something, like the path or user, but want to dig into a single group just hover over it in the Results tab and three little dots will show up for each grouping column.

<img width="600" alt="image" src="https://user-images.githubusercontent.com/5596986/172624388-a2bb59e0-74e0-4e17-9c2a-2b6e7a608a78.png">

Click them and choose "show only events in this group"

<img width="600" alt="image" src="https://user-images.githubusercontent.com/5596986/172624460-9372442d-c86e-41ca-bb4a-ad6cc8d8c160.png">

## Viewing Traces
Once you've edited your query down to showing the spans you care about, head over to the Traces tab or the Raw Data tab and click the little icon on the left to view the trace for a given span:

<img width="115" alt="image" src="https://user-images.githubusercontent.com/5596986/172622301-0cc62004-2b46-4888-94c2-855f4b3b7101.png">

A trace shows a waterfall view of all spans in that trace so you can see the code path a request took and the details at each step of the way.

## Instrumenting Traces

### Server Side Instrumentation (Rails / Ruby / Beeline)

On the server-side we use [Honeycomb Beeline](https://docs.honeycomb.io/getting-data-in/ruby/beeline/) to instrument the Ruby code.

Here is an example of how to add a piece of interesting information to every span in the current trace:

```
Honeycomb.add_field_to_trace('interesting_thing_that_applies_to_whole_trace', 'banana')
```

And here is an example of wrapping something that may be slow in a span so you can find out for sure once it comes under load in production:

```
Honeycomb.start_span(name: 'maybe_slow_operation') do
  Honeycomb.add_field('interesting_thing', 'banana')
end
```

And here is an example of wrapping something complex with troubleshooting information
```
Honeycomb.start_span(name: 'complex_method_name') do
  Honeycomb.add_field('interesting_thing', 'banana')
  ... complexity
  Honeycomb.add_field('interesting_thing_that_will_help_understand_what_the_code_did', 'ate_bananas')
end
```

It's very important that you name your fields and spans according to the [guidance below](#Field-names).

#### Default Fields

We add some default fields to every span to make it is easier to find what you want if you know the user, course, assignment, etc that you're interested in.

Some example default fields:
- `app.user.id`
- `app.user.email`
- `app.canvas.user.id`
- `app.salesforce.contact.id`

See `application_controller.rb#add_honeycomb_and_sentry_fields` for the full list.

#### Auto-instrumentation
The auto-instrumented Rails stuff is configured in `config/initializers/honeycomb.rb`. This adds things like `process_action.action_controller` related fields

#### IDs as strings

When sending any type of ID (or any numeric value that might be larger than what fits in the float64 data type), ALWAYS convert it to a string before adding to a Honeycomb span. Example:

    Honeycomb.add_field('user.id', user.id.to_s)

If you don't convert it to a string, and the number happens to be "too big", it will be silently truncated when it shows up in Honeycomb. 

#### Field names

[Naming Honeycomb fields](https://docs.honeycomb.io/working-with-your-data/best-practices/make-data-discoverable/) in a consistent way makes discovery easier. When choosing a name for a new field. consider the following guidelines.

Note that `app.` is automatically prepended to all fields we add using the below guidance. So when querying for spans you'd query for `app.user.id` instead of `user.id`. If you need a different namespace, like it's job related or generally not "app" related, see the Beeline docs on how to use `add_field` directly on the span.

Things that represent objects in our database:

* `<snake_case class/model name>.<column name>`
  * Example: `user.id` (see also [above](#ids-as-strings))
  * Example: `user.email`
  * Example: `course.id`

Things that represent objects in the Canvas database:

* `canvas.<snake_case class/model name>.<column name>`
  * Always `canvas.user.id`, never `user.canvas_user_id`
  * Always `canvas.assignment.id`, never `course_project_version.canvas_assignment_id`

Other things we don't want to get notifications about, but might help with debugging. A lot of fields will probably fall under this category:

* `<where to look in the code>.blah`
    * Example: `rise360_module.unpublish.canvas_assignment_not_found`
    * Example: `lti_launch_cleanup.current_server_time`
    * Example: `js.app.rise360_module_versions.addRateThisModuleCSS`
        * *Note:* we have Javascript wrappers to make this easier to do from JS. See the examples in `packs/honeycomb.js` and [this PR](https://github.com/bebraven/platform/pull/649) for how to use them. More details about instrumenting JS below.

Things that represent a count of objects, or length of a list:

* `<where>.blah.count` (postfix with `.count`)
    * Example: `grade_modules.courses.count`

Exceptions we catch and log manually (note these are discrete from `error` and `error_detail` that are auto-populated when an exception bubbles through a span or reaches the root level; we can't `Honeycomb.add_field` without it resulting in an `app` prefix):

* Example: `app.error` (always `e.class.name`)
* Example: `app.error_detail` (always `e.message`)

For more context on our norms, see [the PR where Honeycomb field norms were introduced](https://github.com/bebraven/platform/pull/631), and [its associated Asana task](https://app.asana.com/0/1174274412967132/1200055379602516/f).

#### Alerts
When something happens that folks should be alerted about in Slack, use the `add_alert` or `add_support_alert` helpers in the `lib/honeycomb_braven.rb` module. See [the docs on the Module](https://github.com/bebraven/platform/blob/main/lib/honeycomb_braven.rb#L26) for details.

E.g. the following would result in a "ALERT: Something's wrong" trigger to ping the `alerts-eng-highlander` Slack channel with this information. Engineers monitor that channel.

```
Honeycomb.add_alert('blah_failed', 'Some message about what happened.')
```

The following would result in the same alert in the `alerts-platform` Slack channel. Product Support monitors that channel.
```
Honeycomb.add_support_alert('blah_failed', 'Some message about what happened.')
```

### Triggers
TODO:
- Might be helpful to mention that you can send things to Honeycomb if you need to test by starting the prod console and using the above Honeycomb.start_span and Honeycomb.add_field or span.add_field commands used above
- Might also be useful to add in that you can set up triggers to send alerts via email or slack by going to Honeycomb and selecting ‘triggers’ from the menu to add in what you want to alert on 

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