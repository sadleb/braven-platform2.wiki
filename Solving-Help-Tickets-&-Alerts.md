This page is to help troubleshoot Halp tickets and Alerts in that come up in Slack

##### Table of Contents  
* [Manually Giving points / full credit for surveys and forms in Canvas](#give-survey-form-points)  
* [Add PAF Portal enrollment to a Canvas user and remove their PAF Portal user](#add-paf-portal-enrollment)  
* [Looking up request IDs in Honeycomb](#request-id-lookup)

***
### Manually giving points for surveys and forms when they aren't awarded in Canvas <a name="give-survey-form-points"/>
<u>Problem</u>: Student submitted their post-accelerator survey, but did not receive credit - we could see in FormAssembly it had in fact been submitted. We have also had to do this before when someone was excused from needing to do a survey. 
<br/><u>Solution</u>:  
1. We need to mimick submitted the pre-accelerator survey without the fellow actually doing it
2. To do so, we will give the student credit with the curl command `curl -d "state=put_the_state_param_value_here" -X POST https://platform.braven.org/preaccelerator_survey_submissions` (**the URL changes based on what you are submitting for, check their curl command below in 'additional info' for submitting for forms or post-accelerator survey**)
3. Before we can run the curl command we need to get find the state parameter
4. Go to the student's course in Canvas (you can search the course at https://braven.instructure.com/accounts/1)
5. Once in the course, go to the 'People' tab, search the user you are trying to give points to and masquerade as that user
6. Go to the assignments tab and find the assignment you need to give credit for (in this case it was "TODO: Complete Pre-Accelerator Survey")
7. Click the button to launch the assignment and then open the inspector (right click, "inspect")
8. Search for the state parameter in the HTML (make sure you have "elements" selected in the inspector and search in the <head> element dropdown - it is in a meta tag with the name state ex: `<meta name="state" content="...">`)
9. Copy everything inside of the quotes after `content=`, this is the state parameter
10. In your terminal, run the curl command from step 2 with the state parameter you just found

<br/><u>Semi-automated solution</u><br/>
See `lib/developer_support.rb` `.get_canvas_submission_workflow_state` and `.submit_preaccelerator_survey`. These methods require an lti launch.

<u>Links</u>:  1) [Help ticket in Slack](https://bebraven.slack.com/archives/G01LFG5B0TB/p1673879443770909) 2) [Another help ticket in Slack](https://bebraven.slack.com/archives/C02H6RE7DB5/p1644250364090319)

Additional info:  
This example was for the pre-accelerator survey, but you would follow the same steps for granting points for the forms and post-accelerator survey assignments, but would just change the URL you're posting too.
* for the forms assignment: `curl -d "state=put_the_state_param_value_here" -X POST https://platform.braven.org/form_submissions`
* for the post-accelerator survey assignment: `curl -d "state=put_the_state_param_value_here" -X POST https://platform.braven.org/postaccelerator_survey_submissions`
***
### Add PAF Portal enrollment to a Canvas user and remove their PAF Portal user <a name="add-paf-portal-enrollment"/>
<u>Problem</u>: Prior to Fall of 2021 we used a self-built Canvas (that was called Portal, we switched over to using actual Canvas and integrating our code through our codebase we call Platform, although you will often times still here people calling it Portal, within code naming conventions we refer to it as Platform). We had MOUs (memorandums of understanding) with our University partners that legally required us to continue providing access to Portal materials to PAFs (Post-Accelerator Fellows) forever. We wanted to shut down the Portal so we didn't have to continue maintaining the code and resources that were not really being used, so we migrated all of the Portal PAFs over to Platform/Canvas. We made a new course in Canvas called "Pre-Fall 2021 Braven Accelerator PAFs" (https://braven.instructure.com/courses/409 - this course does not ever get synced since it is not tied to a real Salesforce program, it just brings in all participants in SF programs that went on prior to the Fall 2021 semester) and then created new users in the Platform database and on Canvas for all of the PAF Portal users using an SIS Import. Then added an enrollment for the new users in the course we created with another SIS Import. When using an SIS Import you give all users SIS IDs, which act as unique identifiers on Canvas- for all PAF portal users we imported, we formatted their SIS IDs as "paf_portal_{salesforce_contact_ID}" (all of our Portal PAF users and current platform users have Salesforce contacts IDs since we've been using Salesforce from the start). All of our standard Platform users (post-Fall 2021) have their Canvas SIS IDs formatted as "BVUserId_{platform user id}_SFContactId_{salesforce contact id}". There were some Portal PAF users that were already in Platform/Canvas, so when migrating them, if we found an already existed Platform user/Canvas Account, we just added the enrollment in the new course, otherwise we created the Canvas and Platform user and then enrolled them. The problem we've run into is that the majority Portal PAFs we migrated over that didn't already have a Canvas User got a new Canvas user created with the paf_portal... SIS ID. Some of these users are now having a Canvas user created for them in addition to their PAF Portal user we brought over because they may be returning to Braven as an LC or TA. We did not account for this when migrating and we don't want to have one person with two separate Canvas users, we want them to have one Canvas user that has all of their enrollments (their PAF Portal course and whatever other courses they are enrolled in). 
<br><u>Solution</u>:  
1. Open up the two Canvas users that the person has (you can find the users by logging into Canvas as an admin and searching their name here https://braven.instructure.com/accounts/1/users)
2. Open the two users and figure out which one is the new user by looking at their SIS Ids- their SIS ID is located under their "Login Information" and the new user will be the Canvas user with their SIS ID formatted as "BVUserId_{platform user id}_SFContactId_{salesforce contact id}"
> New user: 
![Screen Shot 2023-01-24 at 8 49 31 AM](https://user-images.githubusercontent.com/30561514/214356446-909b10c9-764f-49a3-953a-fe4a3a56aa2f.png)

> Old user:
![Screen Shot 2023-01-24 at 8 47 46 AM](https://user-images.githubusercontent.com/30561514/214356469-e4c02072-2993-4c4d-bcc8-5e7ab9cc034c.png)
3. Now we need to create an SIS Import to add the "Pre-Fall 2021 Braven Accelerator PAFs" enrollment to the new Canvas User we just identified
4. In Google Drive create a new Google Sheet
5. Title the sheet enrollments.csv
6. In the first row make the headers "course_id", "user_id", "role", "section_id", "status", "limit_section_privileges"
7. In the second row, for course ID put "BVCourseID_90", for user_id put the SIS ID you just found on the new Canvas user, for role put "student", for section_id put "paf_default_section1", for status put "active" and for limit_section_privileges put "TRUE" - it should look like the image below:
<img width="825" alt="Screen Shot 2023-01-17 at 1 37 08 PM" src="https://user-images.githubusercontent.com/30561514/214364352-5ba9fd78-b9dc-4df8-98b9-944e618c5f70.png">

8. Save your Google sheet as a CSV (file -> download -> comma separated values (.csv))
9. Make sure you are logged in as a Canvas admin and go to SIS imports (https://braven.instructure.com/accounts/1/sis_import)
10. Click "choose file" and select the file you just downloaded and make sure the import type dropdown is selected as "Instructure Formatted CSV..."
11. It is very important that you DO NOT CHECK OFF either of the checkboxes below the import type dropwdown or it will delete all other enrollments for the course 
![Screen Shot 2023-01-24 at 9 07 00 AM](https://user-images.githubusercontent.com/30561514/214360315-d5674547-4953-4840-9eeb-5c43e626a76d.png)
12. Then click process data
13. After the import is complete, go back to the new Canvas user, refresh the page and make sure the enrollment in the PAF Portal course is there
![Screen Shot 2023-01-24 at 9 09 17 AM](https://user-images.githubusercontent.com/30561514/214360629-738da9df-51f0-4352-a032-9960377d9131.png)
14. Go to the old user PAF Portal user in Canvas and get their Canvas user id out of the URL (https://braven.instructure.com/accounts/1/users/5307 --> canvas user ID here is 5307)
15. Delete the user from our production platform database --> open the prod console and run `User.find_by(canvas_user_id: 5307).destroy!` 
16. Delete the old user in Canvas --> looking at the old PAF Portal Canvas user page and click "Delete from Braven"
![Screen Shot 2023-01-24 at 9 16 28 AM](https://user-images.githubusercontent.com/30561514/214363476-c3c2f273-2ab4-4a56-b652-448af526513a.png)
17. On the next page click the button to confirm deleting the user

<u>Links</u>:  [Slack Ticket](https://bebraven.slack.com/archives/C01KRFYM4JG/p1673623278088269)

***
###  Looking up request IDs in Honeycomb <a name="request-id-lookup"/>
<u>Problem</u>: When users hit error messages on Platform it typically shows them an error page with a request id and the path they were hitting. We can use the request ID to look up what the error was. Sometimes when we search using the request.id nothing comes up, in which case we can try some other methods to search the error the user was having. 
<br><u>Solution</u>:  
1. Get the request.id from the help ticket and go to [Honeycomb](https://ui.honeycomb.io/braven/datasets/platform.braven.org)
2. Make sure you are searching production Honeycomb (in the top left corner, the dropdown should have "platform.braven.org" selected)
![Screen Shot 2023-01-24 at 7 06 26 AM](https://user-images.githubusercontent.com/30561514/214330465-e6f3d299-d1d2-4c21-b74a-0dd5aa7300b1.png)
3. In the WHERE box, search `request.id = your_request_id_here`, then click "Run Query"
4. If no results come back, I usually start by making sure the dropdown in the top right corner is set to the timespan I want to search - it defaults to "Last 2 hours" so I'll usually changes this to "Last 24 hours" or "Last 7 days" depending on how long ago the request was made and then search again
5.  If no results come back still, sometimes I will type out the request.id in the WHERE box instead of copying and pasting (you don't need to add the dashes, but it's OK if you do)
6. After typing out the request.id, if I still do see any results I will try searching another way
7. In the WHERE box I will try searching `app.user.email = email_of_user_with_error` and `error exists`
8. If nothing comes back for this, I try searching with just a `app.user.email = email_of_user_with_error` and set the search window to "Last 7 days"
9. If nothing comes back for that I will search the user's name in the [Platform Admin Dashboard](https://platform.braven.org/) and make sure I am using their correct email
10. Once I know I'm searching with the right email in the 'WHERE' area I will search using the email and the path (if the path was provided in the help ticket) by searching `app.user.email = email_of_user_with_error` and `request.path = request_path_given`
11. Once the results come back for any of steps 8-10, on the left hand side in Honeycomb where you can search for specific fields, I will search error and then check `error` and `error_detail` to see what the errors might have been for this user
12. If you don't have the option to check `error` or `error_detail` then this persons errors weren't coming through, sometimes this is a result of their session somehow being invalidated and the best option is for the user to log out by going to 'https://platform.braven.org/cas/logout' and then logging back in and trying to do whatever they were doing previously again
<img width="363" alt="Screen Shot 2023-01-24 at 7 42 18 AM" src="https://user-images.githubusercontent.com/30561514/214339314-f933c01f-a901-466c-bb87-aa87d7ae9584.png">

<u>Links</u>:  [Slack Ticket](https://bebraven.slack.com/archives/C01KRFYM4JG/p1674528095335899)

***
###  <a name=""/>
<u>Problem</u>: ... 
<br><u>Solution</u>:  
1. 

<u>Links</u>:  []()