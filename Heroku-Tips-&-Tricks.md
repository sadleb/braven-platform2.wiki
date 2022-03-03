This is just a placeholder page for now, but we should add runbook type of stuff here to help devs manage stuff they may need to do in order to troubleshoot / fix stuff in prod

# Scheduler
This Heroku add-on can be used to run scheduled rake tasks. Tip: be CAREFUL copy/pasting commands in the web-browser. White-space non-breaking characters could be hidden in there leading to errors like `bash: rake salesforce:sync_current_and_future: command not found` Make sure the spaces don't have whitespace in there that could break a bash command.

# Heroku CLI

Install the Heroku CLI on your machine: https://devcenter.heroku.com/articles/heroku-cli

## Console

To get a Rails console on our production app, you'd normally run:

    heroku console --app=braven-platform-highlander

But since we have a weird login thing that signs you out every day, I find it easier to define an alias in my `~/.bashrc` (use `~/.zshrc` if you're on a newer Mac with ZSH) like this:

    alias prod_console='heroku whoami || (echo | heroku login) && heroku console --app=braven-platform-highlander'

Then open a prod console by running:

    prod_console


TODO: 
- Is this another way to start prod console - I have been using a different command, just want to make sure this one is an up to date alternative 