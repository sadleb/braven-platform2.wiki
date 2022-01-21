TODO: the below is obsolete. UPDATE ME. ALso add guidance for engineers to create test accounts in their Playground and note the "gotcha" about your admin user's enrollment (aka as a Student or a TA limited to only users in their section) causing wonky things where you can't see users in the course even though they're enrolled.

# Overview
This page describes our approach for creating and managing test accounts in production for staff. Each staff member should only have a handful of test accounts allocated to them. We pay Canvas per user. Also, we don't want to litter our database with tons of obsolete test accounts like we did in the old Portal.

Note: we do not want to create test accounts in launched, live courses. They mess up our data and reports on those courses and they add noise for TAs and other folks responsible for running the course.

# Creating A New Test Account
## Create the user in Canvas
1. Login as an admin and [go to the `People` page](https://braven.instructure.com/accounts/1/users) for the `Braven` account.
1. Click `Add People` in the top-right.
1. Fill out the form:
  1. Use the convention `xTest<whatever_you_want>` for the last name.
  1. Use the convention `your_email+test<whatever_you_want>@bebraven.org` for the email and login fields (same in both).
  1. Leave the `SIS ID` field blank.
1. Click `Add User`
1. Search for the user you just added and get their `Canvas User ID` from the URL. E.g. it's `258` here https://braven.instructure.com/accounts/1/users/258

## Create the user in Platform
1. Go to the Users page on the Platform Admin dashboard.
1. Click `Add User` and enter the matching information.
  1. Make sure and use a real password that is long and full of random characters. Add it to LastPass.
  1. Make sure the `Email` and `Canvas User ID` match the above
  1. Leave the `Salesforce Contact ID` blank
1. Save

Now you have a user that you can login to Canvas with, but they won't be enrolled in any Course. See the next section for managing that.

# Managing Enrollments For A Test Account
1. Go to the Users page on the Platform Admin dashboard
1. Open the page for your test user
1. [See this Pull Request](https://github.com/bebraven/platform/pull/499) for screenshots of managing the user's Enrollments.