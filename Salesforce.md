## Context
Salesforce is the source of truth for much of our information about a person, their role and participation with Braven, and which systems they should have access to, like Canvas or Platform Admin. We use the Salesforce information to provision folks correctly with the proper permission, in the proper courses/sections/etc.

TODO: add more helpful context

## SalesforceAPI
The [SalesforceAPI](https://github.com/bebraven/platform/blob/highlander/lib/salesforce_api.rb) library is how we've traditionally integrated with Salesforce. We're in the process of cutting over read access to Salesforce data to use [Heroku Connect](#heroku-connect). However, we still want to use the `SalesforceAPI` for write access. We don't want to deal with data integrity concerns that trying to use Heroku Connect would introduce.

TODO: link to various docs on the API's it uses, like the sObject REST API and the Apex endpoints and the data query API.

## Heroku Connect
Heroku Connect is [a Heroku add-on](https://devcenter.heroku.com/categories/heroku-connect) that lets you choose Salesforce objects and sync selected fields from them into a separate database schema in your application's database. We've configured the objects to sync to the `salesforce` schema and setup a [Salesforce::SalesforceRecord](TODO_link_me) base class for models that need to access these tables to subclass. They only have read-only access, which we also enforce by creating a read-only database user and configuring `HEROKU_CONNECT_DATABASE_URL` with it. See the comments on `Salesforce::SalesforceRecord` for more info.

### Steps for making a new Salesforce field available on a model subclassed from `Salesforce::SalesforceRecord`


### Motivation for using Heroku Connect
* Local database access is much faster than API calls (GET API calls can range from ~50-500ms)
* There is a daily API call limit which is a concern at scale.
* Provides normal Ruby on Rails model access that engineers in this codebase are used to.
  * In other words, removes the dependency on someone learning APEX and SOQL (Salesforce technologies).
* Allows us to more easily perform complex joins across many Salesforce objects. This is much harder to do using the API or APEX.

