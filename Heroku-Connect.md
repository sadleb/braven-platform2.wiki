TODO: start adding info here

TODO: guidance around adding new mapping. They should all be set to "Uses Streaming API" so that changes in Salesforce are sent to the Platform database almost immediately

## Updates from Salesforce to the local database are delayed
Sometimes the "Streaming API" mechanism gets messed up. If you notice delays in the data getting updated (like it takes 10 minutes, which is the default fallback), try this:
1. In Heroku, open the Heroku Connect add-on
2. In the "Settings" tab dropdown, choose "Manage Connection"
3. Click the "Recover" button under the "Recover from Error" section
