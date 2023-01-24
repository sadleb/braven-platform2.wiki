This page is to help troubleshoot Halp tickets and Alerts in that come up in Slack

##### Table of Contents  
* [Manually Giving points / full credit for surveys and forms in Canvas](#give-survey-form-points)  
* [Add PAF Portal enrollment to a Canvas user and remove their PAF Portal user](#add-paf-portal-enrollment)  
* [Looking up request IDs in Honeycomb](#request-id-lookup)

***
### Manually giving points for surveys and forms when they aren't awarded in Canvas <a name="give-survey-form-points"/>
<u>Problem</u>: Student submitted their post-accelerator survey, but did not receive credit - we could see in FormAssembly it had in fact been submitted. We have also had to do this before when someone was excused from needing to do a survey. 
<br><u>Solution</u>:  
1. We need to mimick submitted the pre-accelerator survey without the fellow actually doing it
2. To do so, we will give the student credit with the curl command `curl -d "state=put_the_state_param_value_here" -X POST https://platform.braven.org/preaccelerator_survey_submissions`
3. Before we can run the curl command we need to get find the state parameter
4. Go to the student's course in Canvas (you can search the course at https://braven.instructure.com/accounts/1)
5. Once in the course, go to the 'People' tab, search the user you are trying to give points to and masquerade as that user
6. Go to the assignments tab and find the assignment you need to give credit for (in this case it was "TODO: Complete Pre-Accelerator Survey")
7. Click the button to launch the assignment and then open the inspector (right click, "inspect")
8. Search for the state parameter in the HTML (make sure you have "elements" selected in the inspector and search in the <head> element dropdown - it is in a meta tag with the name state ex: `<meta name="state" content="...">`)
9. Copy everything inside of the quotes after `content=`, this is the state parameter
10. In your terminal, run the curl command from step 2 with the state parameter you just found

<u>Links</u>:  1) [Help ticket in Slack](https://bebraven.slack.com/archives/G01LFG5B0TB/p1673879443770909) 2) [Another help ticket in Slack](https://bebraven.slack.com/archives/C02H6RE7DB5/p1644250364090319)

Additional info:  
This example was for the pre-accelerator survey, but you would follow the same steps for granting points for the forms and post-accelerator survey assignments, but would just change the URL you're posting too.
* for the forms assignment: `curl -d "state=put_the_state_param_value_here" -X POST https://platform.braven.org/form_submissions`
* for the post-accelerator survey assignment: `curl -d "state=put_the_state_param_value_here" -X POST https://platform.braven.org/postaccelerator_survey_submissions`
***
### Add PAF Portal enrollment to a Canvas user and remove their PAF Portal user <a name="add-paf-portal-enrollment"/>
<u>Problem</u>: Prior to Fall of 2021 we used a self-built Canvas (that was called Portal, we switched over to using actual Canvas and integrating our code through our codebase we call Platform, although you will often times still here people calling it Portal, within code naming conventions we refer to it as Platform). We had MOUs (memorandums of understanding) with our University partners that legally required us to continue providing access to Portal materials to PAFs (Post-Accelerator Fellows) forever. We wanted to shut down the Portal so we didn't have to continue maintaining the code and resources that were not really being used, so we migrated all of the Portal PAFs over to Platform/Canvas. We made a new course in Canvas called "Pre-Fall 2021 Braven Accelerator PAFs" (https://braven.instructure.com/courses/409 - this course does not ever get synced since it is not tied to a real Salesforce program, it just brings in all participants in SF programs that went on prior to the Fall 2021 semester) and then created new users in the Platform database and on Canvas for all of the PAF Portal users using an SIS Import. Then added an enrollment for the new users in the course we created with another SIS Import. When using an SIS Import you give all users SIS IDs, which act as unique identifiers on Canvas- for all PAF portal users we imported, we formatted their SIS IDs as "paf_portal_{salesforce_contact_ID}" (all of our Portal PAF users and current platform users have Salesforce contacts IDs since we've been using Salesforce from the start). All of our standard Platform users (post-Fall 2021) have their Canvas SIS IDs formatted as "BVUserId_{platform user id}_SFContactId_{salesforce contact id}". There were some Portal PAF users that were already in Platform/Canvas, so when migrating them, if we found an already existed Platform user/Canvas Account, we just added the enrollment in the new course, otherwise we created the Canvas and Platform user and then enrolled them. The problem we've run into is that the majority Portal PAFs we migrated over that didn't already have a Canvas User got a new Canvas user created with the paf_portal... SIS ID. Some of these users are now having a Canvas user created for them in addition to their PAF Portal user we brought over because they may be returning to Braven as an LC or TA. We did not account for this when migrating and we don't want to have one person with two separate Canvas users, we want them to have one Canvas user that has all of their enrollments (their PAF Portal course and whatever other courses they are enrolled in). 
<br><u>Solution</u>:  
1. Create SIS Import in proper formatting to add the "Pre-Fall 2021 Braven Accelerator PAFs" enrollment to the new Canvas User that was created for the Portal PAF
2. 
3. upload
4. Delete the PAF Portal user in platform db and in Canvas

<u>Links</u>:  [Slack Ticket](https://bebraven.slack.com/archives/C01KRFYM4JG/p1673623278088269)

***
###  Looking up request IDs in Honeycomb <a name="request-id-lookup"/>
<u>Problem</u>: ... 
<br><u>Solution</u>:  
1. 

<u>Links</u>:  []()

***
###  <a name=""/>
<u>Problem</u>: ... 
<br><u>Solution</u>:  
1. 

<u>Links</u>:  []()