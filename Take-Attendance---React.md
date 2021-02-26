
# Take Attendance example code
- See branch [`highlander-attendance-react`](https://github.com/bebraven/platform/compare/highlander...highlander-attendance-react?expand=1)
- Working prototype implemented as a `React.Component` class
  - Squash commits from beginning of branch to commit [`065b30b`](https://github.com/bebraven/platform/commit/065b30bc0b162cf74524dd5f914c2cb548473478)
- Converting from `TakeAttendanceApplication` component class to use React Hooks:
  - `useState` conversion at commit [`f31954b`](https://github.com/bebraven/platform/commit/f31954bfccbe79e512a12d2d045f63edb73d11fd)
  - `useEffect` conversion at commit [`
709b0cc`](https://github.com/bebraven/platform/commit/709b0ccd5a461a4dd133aa96976ab48a53cdde80)
- Vestigial bits
  - `Api` controllers were implemented, but not used for the final implementation of the components. I left them in as an example of how some React applications implement their data fetching with isolated JSON API endpoints.

# High-level approach to React

- Avoid writing custom CSS, use [`react-bootstrap`](https://react-bootstrap.github.io/components/alerts) components and `className=someBootstrapClass`
- Think of each LTI launch-ed feature as a stand-alone, single-page, interactive React app. Examples are:
  - Attendance
  - Projects
- This means that the ERB file just creating the component and passes in the `props` required for `fetch` requests (this will always include the LTI state for authentication):
```
<%= react_component 'SomeApplication', {
  state: @lti_launch.state,
  ...
} %>
```
- When you're on the page/in the app, the React component makes AJAX requests to get data from/update the server and manages this data in `state` so when it changes, we trigger a re-render of the component.
- Optional optimization: you do some extra work server-side in the controller to bootstrap initial data and get rid of the initial network request to render the component:
```
<%= react_component 'SomeApplication', {
  state: @lti_launch.state,
  initialValue: @initial_value,
} %>
```
- Also, think about when it doesn't make sense to convert a UI to React:
  - Modules (user interaction complexity is handled by Rise360, probably no need for additional React wrapper complexity)
  - Submission confirmation pages (no dynamic user interaction to support, probably no need for React overhead, just use ERB)


# Development

## Tools
- Install React Developer Tools Chrome extension to inspect Components
  - Enable it for Incognito mode
  - It seems like you can't inspect when in an iFrame in Canvas?

## Process

The React docs describe a development process in detail [here](https://reactjs.org/docs/thinking-in-react.html). The steps below have details for our development environment.

- Draw out UI on paper and identify logical React component
  - I doodle something on paper, draw circles, and write names, similar to this [example](https://reactjs.org/docs/thinking-in-react.html#step-1-break-the-ui-into-a-component-hierarchy)
  - But you can get as fancy as making actual mocks and generating code using tools like [Storybook](https://storybook.js.org/)
- Write skeleton code for React component hierarchy
  - `render()` in each returns something simple like `<p>MyComponentName</p>`
- For your top-level component that will be used in the ERB file:
  - Add `app/javascript/packs/my_component_name.js`
  - Add `<%= javascript_pack_tag 'my_component_name' %>` to your layout file
  - Make sure the layout file also has `<%= javascript_pack_tag 'server_rendering' %>` in it
  - If the component is not referenced in ERB, you don't need to do this.
  - Add the route/controller/view and in the view do: <%= react_component 'MyComponentName', { state: @lti_launch.state, ... } %>
- Go to Canvas and launch the view and verify that it renders.
  - You'll have to do the usual Canvas setup with developer keys and LTI placements to do this.
  - If you don't want to deal with Canvas, you can omit the LTI-related code in your controller and the access endpoint directly in your browser. Once things are working on `platformweb`, you can then port it to Canvas by adding `:set_lti_launch`, `:is_sessionless_lti_launch`, `@lti_state`, etc. back into your controller. The advantage with this approach is that you know the rendering/data fetching works and any issues from the port has to be with the LTI state and Canvas. The major disadvantage is that you might find out something that works in all-`platformweb` land doesn't work (e.g, cross-origin issues, etc.) and you might have to change your code significantly to deal with the Canvas-to-platformweb issues.
- Manually add some model data to your database, implement the JSON API to `GET` the data, add `fetch` to the component, and verify you can render static views of the data.
  - **Example**: clicking "Take Attendance" link loads the drop-down and the attendance submission form with answers in the DB for the selected course attendance event.
  - **Ignore**: user-generated events, like selecting a different course attendance event, clicking Save/Submit buttons.
  - **Implementation**: JSON API in controller, `fetch` in hook or `componentDidMount`, deserializing JSON, updating `state`
  - **Debugging**: for the `GET` request, `console.log(uri);`, load the URI in the browser to see the JSON, if there's an error I look at the server logs.
- Handle a simple user interaction, update `state`, re-fetch data if necessary, and make sure the UI updates and behaves correctly.
  - **Example**: selecting a different course attendance event in the drop-down loads a different attendance submission form.
  - **Ignore**: saving the user inputs to the server (no `POST`/`PUT` requests, "Submit" button still isn't hooked up). If I refresh the page, all the changes go away and I am back to the original server state.
  - **Implementation**: updating `state` in the `onChange()` handler for the input and doing a data fetch in an effect hook or component lifecycle callback (e.g., `componentDidUpdate()`).
  - **Debug**: In addition to `console.log()`, I find it useful to add `debugger;` breakpoints in the event handlers.
- Repeat the above two steps until all the components can fetch server-side data and handle user events.
- Handle persisting state to the server and alerting user of success/failure
  - **Example**: clicking "Save"/"Submit" writes to the DB, when you refresh the page, you see the changes persisted
  - **Implementation**: JSON API in controller, adding the event handler, serializing `this.state`, doing a `PUT`/`POST`, updating `this.state` with response success/error
  - **Debug**: for `PUT`/`POST`, `console.log()` the `uri` and `data` and use `curl` to see if it works. Looking at the Network requests in the developer console.
- Optimizations
  - Can I pass in `props` to bootstrap data from server to remove the initial network request for data?
  - Can I refactor the JSON API so the data is nicer to work with for the component?
  - Can I refactor the JSON API to reduce the number of network calls?

## Ways to shoot yourself in the foot

- Changing `routes.rb` and not updating the URL string used by `fetch`
- Forgetting to add the LTI `state` parameter to your `fetch` request URL
- Not specifying/handling JSON format in the `fetch`/Rails controller
- Not supplying `headers: { ... 'X-CSRF-Token': Rails.csrfToken(), ... }` to `fetch` for `POST`, `PUT`, etc. requests
- Infinite-looping with when updating `state` in `useEffect` (see https://dmitripavlutin.com/react-useeffect-infinite-loop/)
- Initializing `state` from `props` incorrectly so UI doesn't update as expected (especially for inputs)

## Red herrings

These are patterns commonly seen in example code and tutorials online, but don't always fit our application needs.

### Routing

- **Pattern**: top-level component be a `<Router>` and with `<Route exact path='/somePath' component={MyComponent} />` entries to go from a path to a component, see `class App` [here](https://ericlondon.com/2019/01/13/rails-5-api-react-bootstrap-crud-example.html)
- **Code smell**: your feature doesn't need to render a completely different component, just update itself (e.g., your feature only supports a subset of `CRUD`, typically read/update and we're don't need to render a totally different thing for create/after destroy)
- **Fix**: typically [conditional rendering](https://reactjs.org/docs/conditional-rendering.html) is enough for our features

### Don't initialize `state` from `props`

- **Pattern**: This is an anti-pattern that the React docs and lots of online sources [warn you against](https://reactjs.org/docs/react-component.html#constructor).
- **Code smell**: If your UI is behaving strangely because `state` is getting a weird value, this is a pretty common cause.
- **Fix**: Here's an [example](https://medium.com/@justintulk/react-anti-patterns-props-in-initial-state-28687846cc2e) where the author thinks it's okay to do this, e.g. initial value only. Also, rename `prop` to `initialProp` to make it more obvious what's going on.

### Separate `Api` namespace for JSON API used by React components

- **Pattern**: `class Api::SomethingsController < ApplicationController` is what you'll find in most example code (see [1](https://ericlondon.com/2019/01/13/rails-5-api-react-bootstrap-crud-example.html), [2](https://www.nopio.com/blog/react-rails-part-1-tutorial/)]
- **Ideal use case**: Obvious CRUD/REST interface.
- **Code smell**: Copying code from existing non-API controller.
- **Fix**: In our case, if there's an existing ERB UI implementation we're replacing with a React UI, we can rewrite/refactor the existing controller. We probably don't really need the `Api` namespace, since all the JSON API calls come internally from our React components.

### Wrapper `React.Component`s

- **Pattern**: Separate `<MyComponentContainer>` data and `<MyComponent>` presentation components (see [[1]](https://gist.github.com/chantastic/fc9e3853464dffdb1e3c) and [[2]](https://medium.com/@dan_abramov/smart-and-dumb-components-7ca2f9a7c7d0) for details)
- **Ideal use case**: When your React UI, Rails model, JSON API pretty much have a 1:1 mapping between the `<input>` elements, model attribute, and controller actions and the model itself is fairly simple.
- **Code smell**: Many levels of abstraction by way of wrapper components (for handling network requests, `<input>` fields, user-generated events) around the component that handles the actual rendering. The React docs describe this was ["wrapper hell"](https://reactjs.org/docs/hooks-intro.html#its-hard-to-reuse-stateful-logic-between-components).
- **Fix**: In practice, I find this usually means I should change my JSON API, either by moving the routes/controllers so they make sense, or by changing the JSON data inputs/outputs to make it easier for the component to (de-)serialize data. This is why React started supporting [hooks](https://reactjs.org/docs/hooks-intro.htm). 

### Controlled components for handling form inputs

- **Pattern**: Input values are tracked by component `state` (see https://reactjs.org/docs/forms.html#controlled-components)
- **Ideal use case**: Not a lot of inputs (and therefore not a lot of state), no fancy validation
- **Code smell**: a lot of callback handlers passed into the child component by the parent
- **Fix**: use [`ref`](https://reactjs.org/docs/uncontrolled-components.html), e.g. uncontrolled components, there are also libraries like [Formik](https://formik.org/), `react-form-hook`(https://react-hook-form.com/get-started) that you can investigate
