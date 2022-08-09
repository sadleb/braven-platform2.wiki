Braven has three different sources and repositories of data: **Canvas**, **Salesforce**, and **databases**. Data is generated (primarily) through either Canvas (braven.instructure.com) or the Platform (platform.braven.org), though it can also be generated manually in Salesforce. You will often see in one of these sources, id's for records in the other sources.

Salesforce is the primary "source of truth" for our data when it comes to a user's permissions and enrollments, and a course's structure and cohorts. The `SyncFromSalesforce` task propagates data from Salesforce to Platform (and into the database).

General types of data:
* Canvas: Courses; course modules and assignments (through third-party tools)
* Salesforce: User management; programs; which programs users are assigned to
* Database: mostly metadata and secondary data

<img width="712" alt="Braven Data Flows" src="https://user-images.githubusercontent.com/10868840/183127993-fbf17305-cc02-457e-b019-494e253c3dad.png">

`platformweb` is a local, dev instance of Platform. HighnderDev is the dev instance of Salesforce that is shared by developers. There is no dev instance of Canvas; your dev data should only connect to your playground course on Canvas.