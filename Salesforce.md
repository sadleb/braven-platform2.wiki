## Context
Salesforce is the source of truth for much of our information about a person, their role and participation with Braven, and which systems they should have access to, like Canvas or Platform Admin. We use the Salesforce information to provision folks correctly with the proper permission, in the proper courses/sections/etc.

TODO: add more helpful context

## SalesforceAPI
The `[SalesforceAPI](https://github.com/bebraven/platform/blob/highlander/lib/salesforce_api.rb)` library is how we've traditionally integrated with Salesforce. We're in the process of cutting over read access to [Heroku Connect (see below)](#Heroku Connect). However, we still want to use the `SalesforceAPI` for write access. We don't want to deal with data integrity concerns that trying to use Heroku Connect would introduce.

TODO: link to various docs on the API's it uses, like the sObject REST API and the Apex endpoints and the data query API.

## Heroku Connect
TODO