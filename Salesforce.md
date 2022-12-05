## Context
Salesforce is the source of truth for much of our information about a person, their role and participation with Braven, and which systems they should have access to, like Canvas or Platform Admin. We use the Salesforce information to provision folks correctly with the proper permission, in the proper courses/sections/etc.

## SalesforceAPI
The [SalesforceAPI](https://github.com/bebraven/platform/blob/main/lib/salesforce_api.rb) library is how we've traditionally integrated with Salesforce. We're in the process of cutting over read access to Salesforce data to use [Heroku Connect](#heroku-connect). However, we still want to use the `SalesforceAPI` for write access. We don't want to deal with data integrity concerns that trying to use Heroku Connect would introduce.

TODO: link to various docs on the API's it uses, like the sObject REST API and the Apex endpoints and the data query API.

### Development environment setup
Our development environment is linked to the Salesforce Development environment sandbox, to log in go to https://bebraven--highndrdev.lightning.force.com/lightning/page/home, there is no card for this in OKTA.

To setup `SalesforceAPI` access we need to create a Connected App in the [Salesforce development environment](https://bebraven--highndrdev.lightning.force.com/lightning/page/home) the code needs to connect to.
[Here is an article](https://developer.salesforce.com/docs/atlas.en-us.api_rest.meta/api_rest/quickstart_oauth.htm) to help you through the below steps.

First you need a Salesforce admin user in the Sandbox. Ask your team about getting one of these.

Then to get the values that you'll set in the `ENV` variables below do the following to create the Connected App:

1. Login and go to **Setup** (the little gear in the top right)
<img width="790" alt="image" src="https://user-images.githubusercontent.com/5596986/164248093-a2f3de52-8542-4fb1-8a79-25735e0b2e79.png">

2. In the Quick Find type "App Manager".
<img width="448" alt="image" src="https://user-images.githubusercontent.com/5596986/164248271-2ee4a6c2-a06e-40a9-9380-c4b9ba3d423c.png">

3. Under App Manager, you can create a "New Connected App" in the top right.
<img width="423" alt="image" src="https://user-images.githubusercontent.com/5596986/164248352-a8779c21-785a-4f13-adf8-e217d2e7ec15.png">

4. Enable OAuth settings, put in anything for the callback URL (since we don't currently use it), and give it Full Access scope.
<img width="822" alt="image" src="https://user-images.githubusercontent.com/5596986/164248874-30a6b10a-7ac7-42a1-ad6b-c073ab8e8a1d.png">

5. Add the following to your shell environment (e.g. in `~/.bash_profile` or `~/.zshrc`)

       export SALESFORCE_PLATFORM_CONSUMER_KEY=<the_connected_app_consumer_key>
       export SALESFORCE_PLATFORM_CONSUMER_SECRET=<the_connected_app_consumer_secret>
       export SALESFORCE_PLATFORM_USERNAME=<your_admin_username>
       export SALESFORCE_PLATFORM_PASSWORD=<your_admin_password>
       export SALESFORCE_PLATFORM_SECURITY_TOKEN=<your_admin_security_token>

*Tips*: 
1. The security token should be emailed to you. If you don't get one, follow these steps
* In [highlander salesforce development](https://bebraven--highndrdev.sandbox.lightning.force.com/), select "settings" from the profile picture menu in the upper right.
* In the left menu, select "Reset My Security Token" under "My Personal Information".
* Click "Reset My Security Token" and check your email.
2. If you want to get the key/secret for an existing app click on the little dropdown arrow to the right of it and choose "View".
3. Whenever you change the password for the account that created the Connected App, a new security token will be emailed to that user in an email titled "Your new Salesforce security token". You'll have to update the `SALESFORCE_PLATFORM_SECURITY_TOKEN`.
4. `source` or restart your shell after setting the variables

## Heroku Connect
Heroku Connect is [a Heroku add-on](https://devcenter.heroku.com/categories/heroku-connect) that lets you choose Salesforce objects and sync selected fields from them into a separate database schema in your application's database. We've configured the objects to sync to the `salesforce` schema and setup a [HerokuConnect::HerokuConnectRecord](TODO_link_me) base class that models should subclass if they need access to these tables. They have read-only access, which we also enforce by creating a read-only database user and configuring `HEROKU_CONNECT_DATABASE_URL` with it. See the comments on `HerokuConnect::HerokuConnectRecord` for more info on why and how.

### Steps for making a new Salesforce field available in Ruby
Let's imagine we're adding a _Has Grading Access?_ field to the Salesforce `Participant__c` object and we want to access that in the Ruby code.

#### Map the new field in Heroku Connect
1. Work with the data team to add the new field in both the Sandbox and Production Salesforce environments
  1. Currently we're developing using the `highndrdev` Sandbox, so we need it there.
2. Open the [staging app](https://dashboard.heroku.com/apps/braven-platform-staging) in Heroku and click on the "Heroku Connect" add-on
3. Click the "Mappings" tab
4. Choose "Participant__c"
5. Click "Edit"
6. Find the _Has Grading Access?_ field and click the checkbox.
    1. This one wouldn't need a database index, but generally make that decision and check off the "Indexed" checkbox. Make sure and do this for anything that will be used as a foreign-key or anything we query directly / frequently.
    2. Note that the field name is `Has_Grading_Access__c`
7. Click "Save" in the top-right
8. Repeat for the [production app](https://dashboard.heroku.com/apps/braven-platform-highlander) in Heroku

#### Add it to the Rails model
1. Find the corresponding model in `app/models/heroku_connect`. In this case, `app/models/heroku_connect/participant.rb`.
2. Add the new column to the `default_columns` list.
    1. The Salesforce field name will be converted to all lowercase. In this case, `has_grading_access__c`.
    2. Example:
```Ruby
    def self.default_columns
        [
          :id, :sfid, :createddate, :isdeleted,
          ...
          :has_grading_access__c
        ]
    end
```
3. Test it out. Open the rails console and this should work:
```Ruby
irb(main):001:0> HerokuConnect::Participant.find('TheirSFID').has_grading_access__c
    HerokuConnect::Participant Load (12.3ms)  SELECT "participant__c"."id", ..., "participant__c"."has_grading_access__c"
    FROM "participant__c" ORDER BY "participant__c"."sfid" ASC LIMIT $1  [["LIMIT", 1]]
=> true
```
### Troubleshooting

#### Updates from Salesforce to the local database are delayed
Sometimes the "Streaming API" mechanism gets messed up. If you notice delays in the data getting updated (like it takes 10 minutes, which is the default fallback), try this:
1. In Heroku, open the Heroku Connect add-on
2. In the "Settings" tab dropdown, choose "Manage Connection"
3. Click the "Recover" button under the "Recover from Error" section
<img width="919" alt="image" src="https://user-images.githubusercontent.com/5596986/161259388-069d989d-9001-4cd8-88cd-8c6b29a3256f.png">

#### Updates from Salesforce to the local database aren't happening
Maybe someone paused Heroku connect? On the same page as the "Recover" button above, check the "Pause" button
<img width="932" alt="image" src="https://user-images.githubusercontent.com/5596986/161259578-6592ca43-dcb8-4fc4-951a-1e105763e0d4.png">

### Motivation for using Heroku Connect
* Local database access is much faster than API calls (GET API calls can range from ~50-500ms)
* There is a daily API call limit which is a concern at scale.
* Provides normal Ruby on Rails model access that engineers in this codebase are used to.
  * In other words, removes the dependency on someone learning APEX and SOQL (Salesforce technologies).
* Allows us to more easily perform complex joins across many Salesforce objects. This is much harder to do using the API or APEX.

### Production Salesforce
If you need to view things in the real Salesforce you can log in using the "Salesforce (salesforce.team)" card in OKTA (sometimes you need higher permissions to view certain things and if that's the case, log in using the "Salesforce - Service Account" card).

### Staging Salesforce
The staging Salesforce is located here https://bebraven--staging.my.salesforce.com/. Our development environment is linked up to the [Staging App](https://dashboard.heroku.com/pipelines/0017371f-020c-434b-b666-c5b9870468ea)'s HerokuConnect and database. We aren't using the app for anything else right now, but we used to push code from development to staging and then test in staging before pushing to production. If we decide to use it again in this way we should rebase staging off of Highlander, if not we should probably rename the app "HerokuConnect Developer" or something along those lines since that's what it's used for. 

### Deleting Objects in Salesforce
In production we don't want to delete anything in Salesforce (maybe special cases with permission from someone) because this could cause errors in the sync and end up setting off a lot of alerts. In development Salesforce we also avoid deleting our test users because it can mess up the sync if you have it running locally and unless you delete them out of Canvas and platform you will orphan them and it becomes confusing. When we run a Salesforce refresh it will delete all of your test users out of development Salesforce for you, so you want to make sure to mark all of your SF participants as dropped before the refresh, mark the program as completed with an end date in the past and run the SF refresh so it doesn't mess up your local environment. If you do ever want to delete test users out of development SF, I would mark their participant dropped first and run the sync (this should remove them from Canvas), then you can delete their SF contact/candidate/participant/ta assignment (if applicable) and manually delete them out of the development platform database, then check they are no longer listed as a user (in https://platformweb/users and they are no longer listed as a person in your Canvas course under the people tab). 

### Apex Code
The Salesforce API uses a small amount of Apex coding. You should not ever need to edit these, but if you did need to you can do so by going to the Highlander development Salesforce and going to the setup area (click the settings icon, choose "Setup"). In the quick find search "Apex" and choose "Apex Classes". From there you can open the developer console with the "Developer Console" button. Then you can lookup the Apex class you need to edit. The only ones you may ever need to edit are `BZ_ProgramParticipant` and `BZ_ProgramParticipantInfoService`, which are used for participant lookups. If you did need to make changes for some reason, you would do it here, then test it and then send it to production Salesforce using a change log. 