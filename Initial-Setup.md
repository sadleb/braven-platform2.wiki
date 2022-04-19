# Prerequisites
1. Get setup in Canvas. You'll need an admin account, a dev Playground course, a dev LTI extension, and a `CANVAS_TOKEN`. [Follow the instructions here](https://github.com/bebraven/platform/wiki/Canvas#development-environment-setup).

2. Get setup in Salesforce. You'll need an admin account in the dev Sandbox and a Connected App. [Follow the instructions here](https://github.com/bebraven/platform/wiki/Salesforce)

# Getting started
1. Get the code on your machine. Assuming you'll store your code in `~/src` run the following (you can use a different directory too):

       cd ~/src
       git clone https://github.com/bebraven/platform.git
       cd platform


2. Download and install Docker. On a Mac [its here](https://docs.docker.com/desktop/mac/install/)

3. Get your general environment variables in place

       cp .env.example .env

4. Get your AWS credentials in place. Talk to your team lead to get these values and add them to your shell environment (e.g. in `~/.bash_profile` or `~/.zshrc`):

       export AWS_ACCESS_KEY_ID=<your_key>
       export AWS_SECRET_ACCESS_KEY=<your_secret>
       export AWS_PLATFORM_FILES_BUCKET=<the_dev_file_uploads_bucket>

    *Tip: make sure you `source` the file or restart your shell*

5. Make sure your SalesforceAPI credentials are in place. Follow the SalesforceAPI [Development Environment Setup] instructions (https://github.com/bebraven/platform/wiki/Salesforce#development-environment-setup) to create a Connected App where the following values come from. Add them to your shell environment (same place as the AWS vars above)

       export SALESFORCE_PLATFORM_CONSUMER_KEY=<the_key>
       export SALESFORCE_PLATFORM_CONSUMER_SECRET=<the_secret>
       export SALESFORCE_PLATFORM_USERNAME=<the_username>
       export SALESFORCE_PLATFORM_PASSWORD=<the_password>
       export SALESFORCE_PLATFORM_SECURITY_TOKEN=<the_security_token>

6. Get your Heroku Connect connection configured with a `HEROKU_CONNECT_DATABASE_URL` value. We expose read-only access to Salesforce using [Heroku Connect](https://github.com/bebraven/platform/wiki/Salesforce#heroku-connect). Follow these steps to the value:

    1. Go to the [staging app in Heroku](https://dashboard.heroku.com/apps/braven-platform-staging)
    2. Click on the Postgres add-on.
    3. Select the "Credentials" tab.
    4. Choose the read-only user and hit the "Copy" button.
    5. Set the `HEROKU_CONNECT_DATABASE_URL` ENV variable to this value in your `.env` file created above.

7. Make sure your `CANVAS_TOKEN` is in place from the [Canvas Development Environment Setup docs](https://github.com/bebraven/platform/wiki/Canvas#development-environment-setup)

8. Now fire up and build the Docker environment. This will create/launch the Rails app, as well as a PostgreSQL database server for the app to use:

       docker-compose up -d

This will take a while the first time, because Docker has to download a Ruby image and a PostgreSQL image and set them
up. It will also install all the necessary Ruby gems and JavaScript libraries the app requires.

9. Now create the needed databases:

       docker-compose run platformweb bundle run rake db:create db:schema:load db:dummies

We've configured Docker to run our Rails app on port 3020, so go to http://localhost:3020 in your favorite browser. If
everything's working correctly, you should be brought to the app's homepage.

# TODO: cleanup the docs below here to fit with first time setup

Add a `127.0.0.1   platformweb` to your `/etc/hosts` file to access the Platform app via http://platformweb:3020.

# SSL support

We have an [nginx-dev container](https://github.com/beyond-z/nginx-dev) that will allow you to access the app over SSL and without specifying the port number. Follow steps 4-5 in the nginx readme to set up the SSL certificate for the first time.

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
