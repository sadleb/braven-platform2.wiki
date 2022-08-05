<img width="712" alt="Braven Data Flows" src="https://user-images.githubusercontent.com/10868840/183127993-fbf17305-cc02-457e-b019-494e253c3dad.png">

Braven has two data flows - production and development - and three sources of data: Canvas, Salesforce, and databases. In order for your data to actually work, all three data sources must be in sync.

There are two instances of Salesforce used by Braven: one for production and another for development, called Highlander. (There are actually multiple Salesforce instances, but we only need to concern ourselves with these two.)

Developers have their local databases. (What about production DB? Is that just Heroku?)

There is only one instance of Canvas; that means local developer data is rubbing shoulders with production data.