# Prerequisites
1. [Follow the instructions here](https://github.com/bebraven/platform/wiki/Canvas#development-environment-setup) to get setup in Canvas with an admin account, a dev Playground course, a dev LTI extension, and a `CANVAS_TOKEN`. 

2. [Follow the instructions here](https://github.com/bebraven/platform/wiki/Salesforce) to get setup in Salesforce with an admin account in the dev Sandbox and a Connected App with it's associated `ENV` variables.

Further notes may be [in this doc](https://docs.google.com/document/d/1Qg4yc5zdGtQ1tOGD0OjpbVrl1fJfx-TQLLfZYRM7GzI/edit#heading=h.v39jgrib2g0n). We should integrate anything useful from that document here.

# Get the app running
1. Get the code on your machine. Assuming you'll store your code in `~/src` run the following (you can use a different directory too):

       cd ~/src
       git clone https://github.com/bebraven/platform.git
       cd platform


2. Download and install Docker. On a Mac [its here](https://docs.docker.com/desktop/mac/install/)

3. Get your general environment variables in place

       cp .env.example .env

4. Get your AWS credentials in place. Talk to your team to get these values and add them to your shell environment (e.g. in `~/.bash_profile` or `~/.zshrc`):

       export AWS_ACCESS_KEY_ID=<your_key>
       export AWS_SECRET_ACCESS_KEY=<your_secret>
       export AWS_PLATFORM_FILES_BUCKET=<the_dev_file_uploads_bucket>

    *Tip: make sure you `source` the file or restart your shell*
**TODO:** Is AWS_PLATFORM_FILES_BUCKET always `platform-dev-file-uploads` in development? Can this be moved to the .env sample, or is export required for scripts that do not use our .env?- Peter

5. Make sure your SalesforceAPI credentials are in place from the [SalesforceAPI Development Environment Setup instructions](https://github.com/bebraven/platform/wiki/Salesforce#development-environment-setup). They should be set in your shell, just like the AWS values above.

6. Get your [Heroku Connect](https://github.com/bebraven/platform/wiki/Salesforce#heroku-connect) configured with a `HEROKU_CONNECT_DATABASE_URL` value. This is for read-only access to Salesforce. Follow these steps to get the value:

    1. Go to the [staging app in Heroku](https://dashboard.heroku.com/apps/braven-platform-staging)
    2. Click on the Postgres add-on.
    3. Select the "Credentials" tab.
    4. Choose the read-only user and hit the "Copy" button.
    5. Set the `HEROKU_CONNECT_DATABASE_URL` ENV variable to this value in your `.env` file created above.

7. Make sure your `CANVAS_TOKEN` is in place from the [Canvas Development Environment Setup docs](https://github.com/bebraven/platform/wiki/Canvas#development-environment-setup)

8. Make the `platformweb` domain name work on your local machine so that http://platformweb:3020 will work instead of http://localhost:3020. Do this by adding a `127.0.0.1   platformweb` to your `/etc/hosts` file.

    *Tip: you need to edit `/etc/hosts` with root access. E.g. `sudo vim /etc/hosts` or `sudo nano /etc/hosts` to edit it.*

9. Now fire up and build the Docker environment. This will create/launch the Rails app, as well as a PostgreSQL database server for the app to use:

       docker-compose up -d

    *This will take a while the first time, because Docker has to download a Ruby image and a PostgreSQL image and set them
up. It will also install all the necessary Ruby gems and JavaScript libraries the app requires.*

10. Now create the needed databases:

        docker-compose run platformweb bundle run rake db:create db:schema:load db:dummies

11. We've configured Docker to run our Rails app on port 3020, so go to http://platformweb:3020 in your favorite browser. If
everything's working correctly, you should be brought to the app's homepage.

# Make the app work from Canvas

1. To launch platform pages from Canvas, the app needs to be accessible over SSL from the external internet.

3. Make it work over SSL with no port using our `nginx` container by following the [README](https://github.com/bebraven/nginx-dev) to get the container running locally.

4. After the above step, you should be able to hit https://platformweb and not get an error.

5. Make your development environment available from the internet and not just your local machine.

    1. Set up [ngrok.io](https://dashboard.ngrok.com/) to expose it to the public internet as follows:
    2. Ask the team for an invite to [ngrok.io](https://dashboard.ngrok.com/). Create your account, download the tool, and configure it.
    3. Reserve an ngrok subdomain [here](https://dashboard.ngrok.com/endpoints/domains) - call it `<insertyourname>platform` (e.g. `brianplatform`)
    4. Start an ngrok tunnel with the command: `ngrok http https://platformweb -subdomain=<insertyourname>platform`
    5. Check that you can hit your local dev env from the public internet at: `https://<insertyourname>platform.ngrok.io`

    *Tip: I leave `ngrok` running at all times. Remember to re-start `ngrok` if you reboot your computer.*

# Does It Work?

# TODO: update these instructions

At this point, you should be able to use the [Course Management page](`https://platformweb/courses`) to add update your Canvas course.

1. **Add Course Template** to add your Canvas course, using its ID (the ID can be found in the URL when you go to your Playground course, e.g. `https://braven.instructure.com/courses/43`). **For now, you need to do this manually in your Rails console**.
1. Find your course in the list [here](`https://platformweb/courses`) and **Edit**.
1. You should be able to **Add** Waivers, Peer Reviews, Modules, Projects, and Impact Surveys in the UI.
1. Click the link on the content's title and you should see it in Canvas as an Assignment.
