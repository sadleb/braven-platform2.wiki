## Discord Servers
Every University we partner with has a Discord server that we invite all the Fellows, Leadership Coaches and other program participants to where they can ask questions, get to know each other, etc. We automate a bunch of work for these Discord servers with a Discord bot, that does things like add people to the server, move them around between channels inside the server, and give them roles like "Fellow" or "Leadership Coach" to manage permissions. When one program ends (e.g. Fall 2021) and another begins, we delete everything out of the servers so we don't accidentally share sensitive information with people in the next program. This [Discord Guide: Tech/Product Support Document](https://docs.google.com/document/d/1F1JokLMd5yYSb4XPX5ZVP2XOX3wXxrtUr5udArsLoG4/edit#) has much more detailed information about how we use Discord and how to set up Discord for new University Partners(here is additional [Discord documentation for Regional Staff](https://docs.google.com/document/d/1KzmQR-ZIulfp_oePtxX7lcrmPRTCvzoExHkPyrshTpk/edit#heading=h.673zz2abjaz2)). 

To view our Discord servers, use the 'Service - Discord' Okta card to log in (if you don't have access to this, request access by opening and IT help ticket in Slack). If you are looking for a specific person in a Discord server, make sure you are in a channel that everyone is (like "General"), if you are clicked into a specific cohort channel, it will only show you the people in that cohort. 

## Discord Roles and Permissions
If a user in Discord doesn't have the proper roles set, you can use the configure_member command to fix that (view the [Discord Guide](https://docs.google.com/document/d/1F1JokLMd5yYSb4XPX5ZVP2XOX3wXxrtUr5udArsLoG4/edit#) for more info on how to do this). If permissions get out of sync you may see a message that says "Permissions not synced with category: Cohorts..", do not click the button "sync now" if it gives you that option. The Discord sync will take care of permissions, certain Discord servers have specific permissions that were added manually at the request of a University and we don't want to get rid of these by accident (more details about specific added permissions for universities in the [Discord Guide](https://docs.google.com/document/d/1F1JokLMd5yYSb4XPX5ZVP2XOX3wXxrtUr5udArsLoG4/edit#)). No one should touch permission overrides unless a Program asks for a specific role to be added to their Discord server. 

## Discord Channel Categories
One thing to note about the Discord categories listed on the left hand side of the Discord server ("General", "Cohorts", ect. that hold Discord channels) is that each category can hold up to 50 channels. Some Discord servers have more than 50 cohorts, which means we may need more than one "Cohorts" category for these channels. When cohort channels are created in Discord, if the "Cohorts" category has 49 cohort channels, when the 50th channel gets created it should make a new section for cohorts ("Cohorts 2") and start adding channels there. There should never be more than 49 channels in a Discord section, even though they can technically hold 50 channels because when a 50th channel is added it starts creating permissions errors when trying to assign roles/permission to users. We had one instance where a 50th channel did somehow get created (unsure if this was added by someone manually or an error in the code), but people weren't getting added to their cohort channels properly with correct permissions as a result of the 50th channel. This was solved by taking the 50th channel that somehow got created in the "cohorts" section and moving it to the "cohorts-2" section. The code was tested and seems to work as expected for making a new category when there is 49 channels in the "Cohorts" category.

In the "Learning Lab Days" channel category, we list all five days of the week even when programs don't have a learning lab every day of the week. We don't want to get rid of any of these days even if we aren't using them because it's a pain to bring them back (only staff can see all five days, Fellows don't see this). 

## Masquerading in Discord
You cannot masquerade as another person in Discord, but you can masquerade as a role to view what people with different permissions are able to see. To do this:
1. Click into the server you want to view
2. Click the dropdown arrow next to the server name

![Screen Shot 2022-11-30 at 8 10 38 AM](https://user-images.githubusercontent.com/30561514/204849867-96011ed0-6730-4954-9b93-03616283e131.png)

3. Select "server settings"

![Screen Shot 2022-11-30 at 8 11 00 AM](https://user-images.githubusercontent.com/30561514/204849908-072fc75b-2508-4e1d-af78-ed3f92665c1e.png)

4. Select "Roles"

![Screen Shot 2022-11-30 at 8 11 13 AM](https://user-images.githubusercontent.com/30561514/204849924-fef9afbf-a7b8-4951-bc59-370e808f83d8.png)

5. Select the three dots next to the role you want to view the server as and click "view server as role"

![Screen Shot 2022-11-30 at 8 11 33 AM](https://user-images.githubusercontent.com/30561514/204849957-fa681acc-fd30-40b5-be21-afa3f8884c11.png)


## Using Discord in your Development Environment
If you want to test Discord things in your development environment (like the Discord signup assignment or the Discord sync) you need to make sure your development Salesforce program has the Discord server ID field set to the test server's ID. To find the server ID, log into Discord using the 'Service - Discord' Okta card to log in (if you don't have access to this, request access by opening and IT help ticket in Slack), click the "Braven Test Server" from the list of servers and grab the ID out of the url (https://discord.com/channels/DISCORD_SERVER_ID_HERE/...). Salesforce is set up so that the Discord Server ID must be unique for each Salesforce program, so if you try to set the Discord server ID and it doesn't let you, check the test programs of your teammates and see if they already have it set on their program. You can remove it from someone else's program so that you can set it on yours, just let them know. If you don't have a Discord server ID set on your program you will see a `DiscordServerIdError` when trying to complete the Discord signup assignment. 

After adding the Discord Server ID to your program, you need to make sure you have the DiscordServer in you local database and you can check by seeing the if the 'Braven Test Server' is listed on the [Platform Admin Dashboard Discord Servers page](https://platformweb/discord_servers) in your development environment. If you don't see it there you need to add it by clicking the 'Add New Server' button. For the name you can put 'Braven Test Server' and for the 'Server ID' use the ID you copied out of the test server URL as described above. To find the webhook URL, go into the Braven test server 'server settings' on Discord, click 'integrations', click 'view webhooks', click on the only webhook there and click the button to 'copy webhook URL' and use this.

If you are testing the Discord signup process you need to log out of the Braven admin account and use your own Discord account or make one to test getting access to the server. I typically make an account with an email like elena.baurkot+xtest1@bebraven.org, this way I will get the verification email that Discord sends so I can complete the entire signup process to test things. 