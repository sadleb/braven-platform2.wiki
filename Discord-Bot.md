For more information on the Discord Bot (`lib/discord_bot.rb`, `bin/discord_*`), search for the "Discord Guide: Tech/Product Support" document in Braven's Google Drive.

One thing to know about the Discord Bot is that it doesn't have access to Rails or the Database so instead of using HerokuConnect to get participant/program info, we need to use the Salesforce API and we cannot use any Rails methods. 

We have a test bot that you can use to try things out, which is only available in the "Braven Test Server". To use the test bot, make sure you have the following variables set in your .env file (if you don't know the values of these ask someone on the team for them):
```
BOT_ENABLED=
SENTRY_BOT_DSN=
BOT_LOG_LEVEL=
DISCORD_BOT_TOKEN=
```

To start the test bot, run `docker-compose exec platformweb bundle exec bin/discord_bot`. After starting the bot, in the Braven Test Server on Discord, if you click into the "#bot-commands" channel, you should see "ryan's test bot" online (as shown in the image below). 

<div align="center">
  <img width="291" alt="Screen Shot 2022-11-29 at 9 12 36 PM" src="https://user-images.githubusercontent.com/30561514/204713366-85f43273-f3bc-46ad-8fd1-c157db800b98.png">
</div>

You should be able to type bot commands in the bot-commands channel and they should work with your development environment. When you type a bot command with the test bot running, you will see the bot respond twice- once for the real bot, which should fail if you are using Salesforce IDs from your dev environment, and once with the test bot. Right now the test bot commands don't actually seem to be working in the test server so we should look into this (Asana task: https://app.asana.com/0/1201131148207877/1203453859900650/f). If you want to test bot commands for one of your test programs, you need to make sure your development Salesforce program has the Discord server ID field set to the test server's ID. To find the server ID, log into Discord using the 'Service - Discord' Okta card to log in (if you don't have access to this, request access by opening and IT help ticket in Slack), click the "Braven Test Server" from the list of servers and grab the ID out of the url (https://discord.com/channels/DISCORD_SERVER_ID_HERE). Salesforce is set up so that the Discord Server ID must be unique for each Salesforce program, so if you try to set the Discord server ID and it doesn't let you, check the test programs of your teammates and see if they already have it set on their program. You can remove it from someone else's program so that you can set it on yours, just let them know. 

When running the test bot locally, it doesn’t auto-reload, so if you change the code you need to restart the Discord bot to see the changes.

DiscordBot is a continuous web socket so if it gets disconnected will show Gateway timeout errors. The only place you will see those errors is in the app logs or Papertrail. We can't do anything about this when it happens, we just have to wait for it to reconnect. 

All of our Discord servers are owned by the Braven admin account (accessed with the 'Service - Discord' Okta card). If for some reason we ever need to change the bot credentials, you would log in as admin and go to the developer area to do this. 
