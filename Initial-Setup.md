First, we need to copy a couple of environment files in the app directory:

    cp .env.example .env
    cp .env.database.example .env.database

Then you'll need to add your AWS credentials and the file upload bucket to your shell enviromnment (e.g. in `~/.bash_profile`):

    export AWS_ACCESS_KEY_ID=<your_key>
    export AWS_SECRET_ACCESS_KEY=<your_secret>
    export AWS_PLATFORM_FILES_BUCKET=<the_dev_file_uploads_bucket>

*Tip: make sure you `source` the file or restart your shell*

You don't really need to change the database passwords in these files, so we're doing this mainly to conform to "best
practices" for Rails apps in general. But if you do want to pick a different database password, make sure it matches in
both files.

Now fire up and build the docker environment. This will create/launch the Rails app, as well as a PostgreSQL database
server for the app to use:

    docker-compose up -d

This will take a while the first time, because Docker has to download a Ruby image and a PostgreSQL image and set them
up. It will also install all the necessary Ruby gems and JavaScript libraries the app requires.

Now create the needed databases:

    docker-compose run platformweb bundle run rake db:create db:schema:load db:dummies

We've configured Docker to run our Rails app on port 3020, so go to http://localhost:3020 in your favorite browser. If
everything's working correctly, you should be brought to the app's homepage.

Add a `127.0.0.1   platformweb` to your `/etc/hosts` file to access the Platform app via http://platformweb:3020.

# SSL support

We have an [nginx-dev container](https://github.com/beyond-z/nginx-dev) that will allow you to access the app over SSL and without specifying the port number. Follow steps 4-5 in the nginx readme to set up the SSL certificate for the first time.

# Salesforce

## API
If you need to work on anything that hits the Salesforce API, you'll need to setup the following
environment variables in your `~/.bash_profile`.
[Here is an article](https://developer.salesforce.com/docs/atlas.en-us.api_rest.meta/api_rest/quickstart_oauth.htm) to help you through the below steps.


    export SALESFORCE_PLATFORM_CONSUMER_KEY=<the_key>
    export SALESFORCE_PLATFORM_CONSUMER_SECRET=<the_secret>
    export SALESFORCE_PLATFORM_USERNAME=<the_username>
    export SALESFORCE_PLATFORM_PASSWORD=<the_password>
    export SALESFORCE_PLATFORM_SECURITY_TOKEN=<the_security_token>

The values to use come from the Connected App in the Salesforce environment you are working against and
for the user that setup that connected app. To create them in a given Salesforce environment (prod, staging, dev)
first ask someone to create a Salesforce account for you (or get the admin account).

1. Login and go to Setup (the little gear in the top right)
2. In the Quick Find type "App Manager".
3. Under App Manager, you can create a "New Connected App" in the top right.
4. Enable OAuth settings, put in anything for the callback URL (since we don't currently use it), and give it Full Access scope.

*Tip*: If you want to get the key/secret for an existing app click on the little dropdown arrow to the right of it and choose "View".

**Important Note**: whenever you change the password for the account that created the connected app, a new security token
will be emailed to that user in an email titled "Your new Salesforce security token".

## Heroku Connect

We expose read-only access to Salesforce using [Heroku Connect](https://github.com/bebraven/platform/wiki/Salesforce#heroku-connect).
To set this up for dev:
1. Go to the [staging app in Heroku](https://dashboard.heroku.com/apps/braven-platform-staging)
2. Click on the Postgres add-on.
3. Select the "Credentials" tab.
4. Choose the read-only user and hit the "Copy" button.
5. Set the `HEROKU_CONNECT_DATABASE_URL` ENV variable to this value in your `.env`.
6. Make sure and restart your container.

To see if it's working, open the rails console and make sure `HerokuConnect::Contact.first` returns something.

# Canvas

TODO: Update Canvas docs for initial course/user setup.

<!--
## Create a course
Create a course in Canvas as your sandbox/development environment. Call it `Playground - <insert your name>`. Publish it.

## Create test users
In your Canvas course, select **People** in navigation and add test users to your course by email.

Your test user's email address will be your Braven email with a suffix identifying the user.

For example:

 - `myname+teststudent1@bebraven.org` for a student
 - `myname+testta1@bebraven.org` for a TA

After adding your test users, they need to accept their course invitations. There are a couple of ways to do this:

 - Email: check your email, click on the link to accept the invitation.
 - Canvas: go to **People**, select the user, then click **Act as User**. You will either automatically enroll, or be prompted by Canvas to join the course.

You also need to add your test user to your development database with the same email and Canvas ID.

To locate a user's Canvas ID, go to **People**, and hover over the user's name. The ID will appear in the URL.
For example: `https://braven.instructure.com/courses/48/users/78`. The user's Canvas ID is 78.

In you development directory, run `devc`, and add your test user in the Rails console.

Edit the **email** and **canvas_id** in the following to match those of your test user:

```
User.create email: 'some_email', canvas_id: canvas_id, admin: false, first_name: 'Test', last_name: 'Student', password: 'some_password', confirmed_at: DateTime.now
```
-->

## Configure Canvas API access token
We use the [Canvas API](https://canvas.instructure.com/doc/api/) to update Canvas Cloud, e.g. add assignments, sections, etc. This is implemented in our `CanvasAPI` library. In order to use this, you need to configure that following in your `.env` file:

```
CANVAS_URL=https://braven.instructure.com
CANVAS_TOKEN=<your user-generated access token>
```

To generate a Canvas access token, go to your [Canvas Account Settings](https://braven.instructure.com/profile/settings). In **Approved Integrations**, click **+ New Access Token**, fill out the form, then **Generate Token**.

Copy the token shown in the follow-up dialog and paste it into `CANVAS_TOKEN` in your `.env` file. You can always re-generate the token and update the environment variable if you lose it.

Restart your `platformweb` Docker container to pick up these changes.

At this point, you should be able to make modifications to your Canvas course using the `CanvasAPI`.

## Configure and Deploy Your Personal LTI Extension

We add functionality to our [online Portal](https://braven.instructure.com) (aka Canvas) by implementing an LTI Extension. Details of what an LTI Extension is can be [found here](https://docs.google.com/document/d/1sLFnqo8-lr556EwyIUHy_jLWOwzGEkub6nFKDWPO58Y/edit?usp=sharing). In order to work on things are added to the Portal through LTI, you'll need to do the following:

[Configure and deploy an LTI extension](https://docs.google.com/document/d/1sLFnqo8-lr556EwyIUHy_jLWOwzGEkub6nFKDWPO58Y/edit#heading=h.pce3b8uoohrj) that will only work on your computer and hit your local development environment as follows (screenshots in the link):
1. Navigate to [Admin -> Developer Keys](https://braven.instructure.com/accounts/1/developer_keys) in the Portal.
1. Click `+ Developer Key -> + LTI Key`
1. Open one of the other developer's keys in a new tab and copy all the setting's from theirs, except adjust the names to your own and in the `Public JWK URL` field, enter your own ngrok URL. E.g. `https://<insertyourname>platform.ngrok.io/public_jwk`
1. Grab the Client ID, e.g. `160050000000000012`
1. Deploy the LTI extension only to your Playground course by navigating to `Playground Course -> Settings -> Apps -> View App Configurations` OR just use the URL: `https://braven.instructure.com/courses/[YOUR_COURSE_ID]/settings/configurations
1. Click `+ App`, change the `Configuration Type` dropdown to `By Client Id`, enter yours and submit.

## Make Your Dev Env Accessible From The Internet

Set up [ngrok.io](https://dashboard.ngrok.com/) in order to expose your local dev env to the public internet as follows:

1. Ask the team for an invite to [ngrok.io](https://dashboard.ngrok.com/). Create your account, download the tool, and configure it.
1. Reserve an ngrok subdomain [here](https://dashboard.ngrok.com/endpoints/domains) - call it `<insertyourname>platform` (e.g. `brianplatform`)
1. Start an ngrok tunnel with the command: `ngrok http https://platformweb -subdomain=<insertyourname>platform`
1. Check that you can hit your local dev env from the public internet at: `https://<insertyourname>platform.ngrok.io`

I leave ngrok running at all times, but technically you only need it if you're using your local platformweb via Canvas (braven.instructure.com). Remember to re-start ngrok if you reboot your computer.

## Does It Work?

At this point, you should be able to use the [Course Management page](`https://platformweb/courses`) to add update your Canvas course.

1. **Add Course Template** to add your Canvas course, using its ID (the ID can be found in the URL when you go to your Playground course, e.g. `https://braven.instructure.com/courses/43`). **For now, you need to do this manually in your Rails console**.
1. Find your course in the list [here](`https://platformweb/courses`) and **Edit**.
1. You should be able to **Add** Waivers, Peer Reviews, Modules, Projects, and Impact Surveys in the UI.
1. Click the link on the content's title and you should see it in Canvas as an Assignment.

# Dummy Data

In dev or staging environments, we may want a few users, etc to work with. Unlike the seed data above,
this data is NOT meant for production. Therefore, it has a separate source file (db/dummies.rb) and rake task:

    rake db:dummies

This currently generates a number of users. It uses our the factories from our test suite,
which have been updated to show more variety in names and emails.
