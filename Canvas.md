Canvas is our Learning Management System (LMS) located at https://braven.instructure.com. It has all the course content, like Modules and Projects that Fellows go through when taking the course.

# Development Environment Setup

## Create your Canvas admin user
**TODO**: I think we should create a Salesforce Contact in production with their email and enroll them as a Teaching Assistant Participant in [this Program](https://bebraven.lightning.force.com/lightning/r/Program__c/a2Y5c000000s6BdEAI/view) which is tied to the "Course Template - Braven Accelerator" course. Then just run the sync [from here](https://platform.braven.org/salesforce/sync_salesforce_program). Then they will have an account that can login to prod through SSO. Then go give them Canvas Admin permissions [here](https://braven.instructure.com/accounts/1/settings#tab-users) using the "+Account Admins" button at the bottom like so:

<img width="345" alt="image" src="https://user-images.githubusercontent.com/5596986/176953765-857f6ce2-4a84-4ea5-94bf-88e269f46414.png">

Then continue with the rest of the instructions.

This will be the same user used for the tokens and LTI extension below.

**Note**: be careful not to enroll your admin Canvas user as a student in a course you're testing, or you may see strange permissions issues. Some testing notes from Brian: "Since I was both an admin in Canvas and a Student in the course, I could half see some stuff, like the fact that there were users in sections, but I cound't actually see them b/c my student role took precedence. This also impacted the sync and grading and stuff b/c now my CanvasAPI user also had student permissions so Canvas would return things like "resource doesn't exist" even though it did, it's just that it was preventing me from seeing them b/c of my Student permissions."

## Create a course
Create a course in Canvas [here](https://braven.instructure.com/accounts/1?) using the "+Course" button. This will be your sandbox/development environment. Call it `Playground - <insert your name>` like so (leave enrollment term blank):

<img width="200" alt="image" src="https://user-images.githubusercontent.com/5596986/176954128-b542aedb-b027-4927-b4d1-f13955c3effc.png">

Then publish it.

<img width="150" alt="image" src="https://user-images.githubusercontent.com/5596986/176954386-44408706-75ac-4dfd-81bf-47ead228889d.png">


## Configure Canvas API access token
We use the [Canvas API](https://canvas.instructure.com/doc/api/) to update Canvas Cloud, e.g. add assignments, sections, etc. This is implemented in our `CanvasAPI` library. In order to use this, you need to configure that following in your `.env` file:

```
CANVAS_URL=https://braven.instructure.com
CANVAS_TOKEN=<your user-generated access token>
```

To generate a Canvas access token, go to your [Canvas Account Settings](https://braven.instructure.com/profile/settings). In **Approved Integrations**, click **+ New Access Token**, fill out the form, then **Generate Token** like so:

<img width="300" alt="image" src="https://user-images.githubusercontent.com/5596986/176954624-8c426de5-06d4-49b4-9c9a-0e60ef899e51.png">


Copy the token shown in the follow-up dialog and paste it into `CANVAS_TOKEN` in your `.env` file. You can always re-generate the token and update the environment variable if you lose it.

Restart your `platformweb` Docker container to pick up these changes using `devrs` (assuming you [setup your aliases](https://github.com/bebraven/platform/wiki/Dev-Tips-&-Tricks#aliases)).

At this point, you should be able to make modifications to your Canvas course using the `CanvasAPI`.

## Configure and Deploy Your Personal LTI Extension

We add functionality to our [online Portal](https://braven.instructure.com) (aka Canvas) by implementing an LTI Extension. LTI is what Canvas uses to authenticate with Platform and tell us information about the current user / assignment / course ect. More Details of what an LTI Extension is can be [found here](https://docs.google.com/document/d/1sLFnqo8-lr556EwyIUHy_jLWOwzGEkub6nFKDWPO58Y/edit?usp=sharing). In order to work on things are added to the Portal through LTI, you'll need to do the following:

[Configure and deploy an LTI extension](https://docs.google.com/document/d/1sLFnqo8-lr556EwyIUHy_jLWOwzGEkub6nFKDWPO58Y/edit#heading=h.pce3b8uoohrj) that will only work on your computer and hit your local development environment as follows (screenshots in the link):
1. Navigate to [Admin -> Developer Keys](https://braven.instructure.com/accounts/1/developer_keys) in the Portal.
1. Click `+ Developer Key -> + LTI Key`
1. Open one of the other developer's keys in a new tab and copy all the setting's from theirs, except adjust the names to your own and in the `Public JWK URL` field, enter your own ngrok URL. E.g. `https://<insertyourname>platform.ngrok.io/public_jwk`
1. Grab the Client ID, e.g. `160050000000000012`
1. Deploy the LTI extension only to your Playground course by navigating to `Playground Course -> Settings -> Apps -> View App Configurations` OR just use the URL: `https://braven.instructure.com/courses/[YOUR_COURSE_ID]/settings/configurations
1. Click `+ App`, change the `Configuration Type` dropdown to `By Client Id`, enter yours and submit.

## Create test users
See https://github.com/bebraven/platform/wiki/Test-&-Demo-Accounts for how to do this

# Terminology

A **course template** contains all of the content (e.g., modules, [projects](https://github.com/bebraven/platform/wiki/Projects), etc.) for a course. It does **not** contain any enrollments or temporal information (e.g., due dates). They can be found here: https://platform.braven.org/courses

A **launched course** is created from a template and contains a copy of the template's contents. The **contents** of a course, after it is copied from the template and configured. A course, in addition to its contents, has people enrolled in it, sections that people belong to, and also information pertinent to a specific run of the course (e.g., assignment due dates, [project submissions](https://github.com/bebraven/platform/wiki/Project-Submissions), grades).

Both launched courses and course templates are built using **Canvas courses** in https://braven.instructure.com. Canvas itself does **not** distinguish between them.
