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
