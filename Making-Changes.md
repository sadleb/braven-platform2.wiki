The app should automatically pick up any changes you make and live-reload in your browser. If for some reason you need
to rebuild the container (e.g. you added a `gem` dependency), you can do so in two ways - with or without the docker
cache.

**Note**: When adding a new gem to the `Gemfile`, always run the `rebuild.sh` script below!

With cache (recommended):

    ./docker-compose/scripts/rebuild.sh

Without cache (slow! usually not necessary):

    docker-compose build --force-rm --no-cache
    docker-compose up -d

In rare cases, you may need to bypass docker-compose and use docker directly to remove all volumes:

    docker-compose down -v --rmi all --remove-orphans  # deletes all container data!
    docker volume rm platform_db-platform

If you change JavaScript dependencies, you need to restart the container, so yarn runs:

    docker-compose down
    docker-compose up -d

Changing `.env` variables also requires a container restart, but you can speed it up a little by just running `docker-compose up -d` (without the `down` step), as it will auto-detect your changes. (Avoid running `docker-compose restart`, because it does not reload your `.env`.)

**Note:** there is a bug where on a Mac if you edit a file on the host machine (as opposed to inside the container)
then live reloading doesn't work. To fix this for vim, add the following to your .vimrc to make it work:

    set backupcopy=yes

See [this](https://github.com/guard/listen/issues/434) for more info and a link talking about other editors and
how they interact with gaurd.

# Flow for Making Changes
1. Make the changes in the code 
2. Run rubocop on any files you worked on (`docker-compose exec platformweb bundle exec rubocop -x directory/file_name` -fix any necessary changes)
3. Run eslint if you worked on any Javascript files on the files you worked on (`yarn eslint directory/filename` - fix any necessary changes)
4. Open a draft PR with a description, the Asana task linked next to `task` and any helpful screenshots in the description of PR
5. Make sure all checks are successful (you should see three green checkmarks in your PR for rubocop, eslint and the continuous integration/heroku tests near the bottom of the PR above the button to mark the PR "Ready for review")
6. Once you see the three green checkmarks, click the button to mark the PR "Ready for Review" and add all other engineers as reviewers for your PR
7. After the PR is reviewed and you have made any requested changes, click the button to "Squash and Merge"
8. In the Asana task, add a comment that says 'Link to PR: 'https://actual_pr_link'
9. If this is a user facing task:
* add another comment on the Asana task with QA instructions and choose the option to pin the comment to the top in the Asana task (we don't typically do this for any tech-debt tasks) - see below for how to add QA instructions
* In the Asana task next to projects change the dropdown next to 'Projects' from 'Current Sprint' to 'Ready to QA' and unassign the task from yourself, someone from product support will QA the task and demo it at scrum
10. If this is not a user facing task, mark the task complete (it will go straight to ready to demo - we don't demo tech debt)

# Adding QA Instructions to Asana Tasks
After you finish a task you need to add QA instructions in a comment (and pin the comment to the top) on the Asana task so someone from Product Support can test out your change to make sure it's working as expected. You want to be as detailed as possible in your instructions so people know where to look to test your code changes. When you are finished adding the QA comment, you will pin the comment to the top, unassign the task from yourself and move the task from "current sprint" to "ready to QA". Here are some sample QA instructions below:
```
QA Instructions:
1. Sign into the Braven Platform Admin Dashboard (https://platform.braven.org/) as an admin user
2. Go to the courses tab and open a test Canvas course
3. In the course, go to the people tab and masquerade as a Fellow
4. As the Fellow, go to the assignments tab and open a project
5. Leave the project open overnight
6. The next day, click submit in the proejct
7. Make sure you see a green success message
```

# Testing

You can run all tests like this:

    docker-compose exec platformweb bundle exec rspec

Or only tests in a particular directory, like our feature tests which use Selenium to click around in the browser:

    docker-compose exec platformweb bundle exec rspec spec/feature

You can also run a single spec in the same manner:
```
docker-compose exec platformweb bundle exec rspec spec/feature --example "#run"
```
Whatever the text for the test in the `it` or `context` block is what you should put in the quotes above, after `--example`.

One other way to run tests is by specifying a directory and what line in the code you want to start running the tests from:
```
docker-compose exec platformweb bundle exec rspec spec/feature:300
```
In the example above, all tests in the specified file that occur starting at line 300 and after would run.


TODO:
- Add example of running a single test
- docker-compose exec Platformweb bundle exec rspec spec/feature --example “text from context or description”

M1 Max processors aren't able to run the selenium tests as of 11/10/2022. To temporarily resolve this issue, change the platform_chrome image to `seleniarm/standalone-chromium` locally in docker-compose.yml.

JavaScript unit tests (using Jest) may not work inside your container. You can run them outside the container by first
installing the JS dependencies locally with `yarn`, then running Jest with:

    yarn test

# CI/CD Pipeline + Monitoring

TODO: write an overview of how we deploy, how we've configured CI, Highlander pipelines,
      how Heroku has metrics and logs you can view, etc.

## Continuous Integration

The platform pipeline in Heroku runs [continuous integration (CI) tests](https://dashboard.heroku.com/pipelines/0017371f-020c-434b-b666-c5b9870468ea/tests/1763) using the configuration in [app.json](https://devcenter.heroku.com/articles/heroku-ci#configuring-your-test-environment).

Most specs should run as part of the CI suite, so merging is blocked until tests pass.

However, if you have a flaky test (e.g., one that communicates with external services outside of VCR), you can [tag](https://relishapp.com/rspec/rspec-core/v/2-4/docs/command-line/tag-option) it with `ci_exclude`:

  it "flaky test", ci_exclude: true do; end

and it won't run as part of continuous integration.

## Sentry

Log into sentry via the addons list on the app in Heroku: https://dashboard.heroku.com/apps/braven-platform-highlander. This can be a quick way to check for recent exceptions, and view the associated traceback that points to the exact line of code that raised the error.

## Honeycomb

We've instrumented our server-side and client-side code to send traces and spans to [Honeycomb](https://ui.honeycomb.io/braven/datasets)
so we can troubleshoot and analyze it. While the auto-instrumentation is very useful, when writing new code you should
always ask yourself *"Is there information here that may be useful if problems arise and I need to troubleshoot?"* and
*"Am I worried this may have a performance impact?"* If the answer is yes to either, you should add some manual Honeycomb
instrumentation to your code.

[See here for more details about our Honeycomb setup](https://github.com/bebraven/platform/wiki/Honeycomb).

## Codacy - Static Code Analysis (aka linter)

We use [Codacy](https://app.codacy.com/gh/bebraven/platform/dashboard) to run static code analysis. Every time you push a branch to the repo it runs.

For some Codacy features, you may need to be invited to the Braven org on Codacy.

*Note: you can also run it locally using the `codacy-analysis-cli` but I HIGHLY recommend against it. It's really hard
to get it working properly and the branch has to be completely clean and fully committed. Just push your branch and open a
pull request. Go fix any issues as well as get a peer code review before merging the pull request.*

# Project structure

This app is built with React and Rails. Generally speaking, developers will spend the most time in the Rails code
(models, views, controllers, and libs/helpers) and React components; designers will spend the most time in the React
components (HTML/JS/JSX) and CSS.

Rails views (ERB; these load the React components and handle backend API pages):

    app/views/layouts/application.html.erb
    app/views/*.erb

Rails models (database):

    app/models/*.rb

Rails controllers (business logic):

    app/controllers/*.rb

Rails [concerns](https://www.sitepoint.com/dry-off-your-rails-code-with-activesupportconcerns/)
(mixins for models and controllers, respectively):

    app/models/concerns/*.rb
    app/controllers/concerns/*.rb

Rails routes:

    config/routes.rb

Rails (Pundit) policies:

    app/policies/*.rb

React components (JS/JSX/HTML):

    app/javascript/components/*/

React entrypoint (load and initialize JS dependencies):

    app/javascript/packs/platform.js

Stylesheets (CSS/SCSS):

    app/assets/stylesheets/*

* *See the [CSS & Javascript Wiki](https://github.com/bebraven/platform/wiki/CSS-&-Javascript) for a TON more detail*

Tests:

    spec/*


# Adding new code

<!-- We don't use generators, update this if we ever write our own.

Rails has generators that let you add new code more easily by automatically creating the scaffolding
for the particular type of thing you are adding. Rails has a bunch of default generators you can use.
For example, to create a new model you can do:

    rails generate scaffold User name:string

which will create the model, migration, routes, views, controllers, tests, etc.

However, the default ones create a lot of cruft and things we don't use. Also, we can enforce our
project structure and make it easier to get any boilerplate in that matches how we've set things up
by creating our own generators. See [here](https://guides.rubyonrails.org/generators.html) for more info.

**TODO:** We have one custom generator that let's us take a model that we've defined and add scaffolding
that matches how the data-central project was structured. See [USAGE here](lib/generators/dscaffold/USAGE)
It is out of date and we're in the early stages of designing how the Braven Platform code will be structured
and work together. Update it and add more generators that make it easy to add code properly to our codebase.

-->

## Policies

We use [Pundit](https://github.com/varvet/pundit) for authorization. Each new controller should have
a corresponding policy with a matching name. For example, `controllers/new_things_controller.rb` would
have a policy called `NewThingPolicy` in a file `policies/new_thing_policy.rb` (note pluralization).

<!--
You can generate a new policy with:

    rails g pundit:policy NewThing
-->

After creating a policy, you must explicitly call the `authorize` function in each action of the
controller, passing in the object to authorize against. Be as specific as possible. For example, in
a `show` action, you should have access to an instance of an object, so you should do:

    authorize @new_thing

Pundit will know to call `NewThingPolicy.show?`, passing in `@new_thing` as the scoped "record".
In an `index` view, you don't have access to a specific object instance, so you should scope to
the class itself:

    authorize NewThing

This will call `NewThingPolicy.index?` with the `NewThing` class as the scoped record. For more information,
check the Pundit README and API docs.

**Note**: You will never call authorize with a pluralized object, like `@list_of_things`, only ever a single object.

For an example policy for anonymous (no login) access, see `KeypairPolicy`. For an example controller
with no authorization, see `CasController`. For an example admin-only policy, see `CoursePolicy`.
For an example policy allowing any logged-in user, see `HoneycombJsPolicy`.

There is a global `after_action` callback in `ApplicationPolicy`, `verify_authorized` thats only purpose is
to serve as a reminder to call `authorize` in each controller action. If you see
`Pundit::AuthorizationNotPerformedError` while developing, it just means you haven't added an `authorize`
call to that action. See the comment in application controller for more information.

### Policy specs

You'll find some policy specs in `spec/policies` - Pundit has some helpers that make writing tests easier, and
outside that you can just use regular ruby/rspec. An important note when writing policy specs - you **must** have
an actual `user` and `section` in the database if you are adding scoped roles like `user.add_role :admin, section`.
The roles code uses polymorphic relations in the `roles` table to associate these things, and will *seem to work,
but not behave correctly* if you only have local objects. For example, this is bad:

    # BAD - don't do this!
    section = Section.new
    user = User.new
    user.add_role :student, section

You must instead use:

    # Good - do this instead!
    section = create(:section)
    user = create(:registered_user)
    user.add_role :student, section

The first code won't error, it will just let your tests pass even if they're wrong.

### Roles

We use [Rolify](https://github.com/RolifyCommunity/rolify) alongside Pundit to grant permissions based on a user's
"role". Roles are dynamic, stored in the `roles` table, so you won't find a list of valid roles anywhere in the
code. We can assign roles globally, like `user.add_role :admin`, or scoped to a specific object, like
`user.add_role :student, section`. The object relationship is polymorphic, and can point to any object that has
the `resourcify` call in its class definition. (See `app/models/section.rb` for an example.) We "resourcify"
sections rather than courses because we need to make decisions at a section level (see
`app/policies/lrs_xapi_proxy_policy.rb` for an example), and since sections are tied to a course, we don't
lose any information by doing so. It's also possible to assign roles scoped to a class, like
`user.add_role :student, Section`. See the Rolify README for more information on scopes.

# Email

In all environments other than production, we need to be careful not to email actual users. The following
environment variable ensures that

    MAILER_DELIVERY_OVERRIDE_ADDRESS=someaddress@example.com

When creating new outgoing emails, it's convenient to preview them as you work on them. See the following for
how we've [enabled previews](http://platformwe/rails/mailers/braven_devise_mailer) for the account creation
email flows:

    spec/mailers/previews/braven_devise_mailer_preview.rb

By default, local development environments will not actually send emails. You can run `docker-compose logs -f`
and look for the email body in the logs. If you need to see the actual emails, ask another developer
for the SMTP settings.

# Troubleshooting

## General

If something isn't working, you can watch the docker logs live with:

    docker-compose logs -f

Or search through them with e.g.:

    docker-compose logs | grep "ERROR_I_WANT_TO_SEE"

We also have the [web-console gem](https://github.com/rails/web-console)
in the dev env so that when you get an error page in the browser, it includes an interactive ruby console at the bottom
so that you can inspect the variables or run code. E.g. Type `instance_variables` or `local_variables` to see a list.
Or, for example you can inspect one such as the `@current_user` by writing `instance_variable_get(:@current_user)`.
By clicking on the grey links on the error page that reference a specific line of code, you can switch the console's
"context" and get access to all the local variables in that part of the code.

<!--
We also have the pry and rescue gems so that you can break and debug code. Here is an example for how to debug
a spec that is throwing an exception.

    bundle exec rescue rspec spec/a_failing_spec.rb --format documentation

See [this FANTASTIC article](https://supergood.software/a-ruby-gem-debugging-strategy/) for some general advice around
debugging and troubleshooting things if you're new to RoR development.

Of specific note, if you need to debug the code inside a gem, our gems are installed
at `vendor/bundle` inside the container. If you attach to the container you can dig down in there and add a
some logging inside the gem code. You have to restart the container for the change to be picked up and if you
make a mess of things and want to blow it away you need to remove the vendor-bundle volume using:

    docker volume rm platform_vendor-bundle

**NOTE:** pry doesn't currently work with our setup. Need to figure that out.
-->

## CKEditor

For troubleshooting ckeditor-specific issues in the content editor, append '?debug' to the URL:

    https://platformweb/course_contents/new?debug

That will attach the [CKEditor Inspector](https://ckeditor.com/docs/ckeditor5/latest/framework/guides/development-tools.html#ckeditor-5-inspector).

For more information on CKEditor check out the [CKEditor developer guide](https://docs.google.com/document/d/1gRek1zlTmf6F-s81spO8BgUy5_wLqIcIyq5xE1FpCgo/edit#heading=h.aa0olbhxduf0). If you still need more assistance you can open an issue in CKEditor Github and they can usually help.

We don't have tests set up for CKEditor, we just do manual testing. 

## Development environment

If when you're running `docker-compose up -d` and running into "file not found"/"no such file/directory" errors, it could be a `LF/CRLF` issue that will cause the scripts to execute, for example, `/bin/bash^M`.

This is caused by `autocrlf=true` in your Git configuration.

Try re-cloning your repository with the flag:

    --config core.autocrlf=input

so it uses whatever exists in the repository instead of having Git control it.

You can also add the following to your `~/.gitconfig` and `./.git/config`or:

    [core]
        autocrlf = input

# Updating dependencies

To update Ruby dependencies, run:

    bundle update

To update JavaScript dependencies, run:

    yarn upgrade-interactive --latest

CKEditor updates tend to have major breaking changes often, so be sure to test and make sure everything still works, or exclude CKEditor from the yarn update entirely. If you do upgrade CKEditor, there are detailed migration notes in each release. 

From time to time, it may be useful to check for JS packages with known vulnerabilities (most of these vulnerabilities don't affect us since we use minimal amounts of Javascript, but still good to do). To do so, run:

    yarn audit

If there is anything to fix, you should be able to upgrade them automatically with:

    npx yarn-audit-fix

Once the dependencies are updated, you will need to rebuild your container:

    ./docker-compose/scripts/rebuild.sh

You can look in the [dependabot alerts](https://github.com/bebraven/platform/security/dependabot) alerts to see any recommended upgrades. We should pay most attention to 'High' or 'Critical' Ruby upgrade recommendations.

Rails does a yearly release of a new major version around Christmas, we usually update to this after the spring semester wraps up in case it breaks anything. 

# Accessibility testing

This project includes [axe](https://www.deque.com/axe/) in development, for live, in-browser accessibility reporting
on React pages. Open your browser's console to view axe reports.