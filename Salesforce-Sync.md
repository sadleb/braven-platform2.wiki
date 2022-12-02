# Overview
The "Salesforce Sync" takes changes made in Salesforce and applies them to Canvas, Platform, Zoom, etc. It also sends information about those 
services/platforms back to Salesforce to be used in reports, dashboards, and by Campaign Monitor communications.

To turn the sync on in your development environment make sure you set `SIDEKIQ_SCHEDULER_ENABLED=true` in your `.env`, if you don't want the sync to run just set this to false. The sync is set to run every five minutes (300 seconds). You can also change how often the sync runs in your development environment by changing `SALESFORCE_SYNC_EVERY=300` in your `.env`.

Below is an overview of how the sync works.

### A recurring job runs kicking off the sync
<img width="989" alt="image" src="https://user-images.githubusercontent.com/5596986/157113104-80e9c246-190e-4d68-86ce-7973572b034f.png">

### An SIS Import Data Set is built by looping over all Participants in the Program, syncing them, and then sending it to Canvas
<img width="1356" alt="image" src="https://user-images.githubusercontent.com/5596986/157113276-b946f0c3-67a4-4291-ae3c-ac75ae78ecaa.png">

### Each Participant sync handles Zoom links, Platform users and sections, and adding the Canvas info to the SIS Import Data Set
<img width="1280" alt="image" src="https://user-images.githubusercontent.com/5596986/157113773-85edfe62-11c1-4759-86ba-85332e45f0ad.png">

[Link to LucidChart](https://lucid.app/lucidchart/4d47928d-e7a0-43e9-883d-c6dadbc079b2/edit?invitationId=inv_0f1f5865-1a24-4d79-bf13-133594ec0f30) presentation / diagram.

[Link to Google Slides](https://docs.google.com/presentation/d/1bnX_g9FbfE6O3HNB56iYcFnLJj624c1p6aWzmblbJ58/edit#slide=id.SLIDES_API142252589_0) version

## Zoom
TODO: in addition to overview, note how we run this before the Canvas sync stuff b/c we want their Zoom links to be in SF even if their individual Canvas sync fails

## Canvas

The Canvas SIS Imports API provides a way to transfer data from your Student Information System (SIS) into Canvas like users, sections, enrollments, etc. Salesforce is essentially our SIS at the moment. So we use the SIS Imports API to get Fellows, LCs, TAs, etc provisioned properly in Canvas.

### Canvas Documentation
Before working on any of this code, make sure and have a read through these docs:

1. Basics: https://community.canvaslms.com/t5/Canvas-Basics-Guide/What-are-SIS-Imports/ta-p/47
2. SIS Imports API: https://canvas.instructure.com/doc/api/sis_imports.html
3. SIS Import Format Documentation (.csvs): https://canvas.instructure.com/doc/api/file.sis_csv.html

### Datasets and Diffing
Every time we run the sync, we send our entire data set (all users, terms, sections, enrollments and admins) for the program that is being synced to Canvas as an SIS import. The sync by default runs in diffing mode and when in diffing mode Canvas will compare the entire SIS import to the last successful SIS import and only processes changes based on the differences in the two imports. For example if we sent all of the users for a program in an SIS Import, but one user drops the course (their Salesforce Participant object's status gets set to dropped), the next sync will send an SIS Import without that user and they will be removed from Canvas.

If a previous sync fails, the next SIS Import will be sent with `diffing_remaster_data_set` set to true. This is known as "remastering" the data set (the data set is the zip file of all the CSVs we send to Canvas each time the sync runs for a program for the SIS Import), this runs as if this is the first data set that was sent in diffing mode and blows away any data from Canvas that isn't included in the SIS Import. 

### Batch Mode
By default the Salesforce sync sends SIS Imports to Canvas in diffing mode, but if you set force_canvas_update to true it will send SIS Imports in batch mode. We don't do this in the code and there is no option to run this using the manual (Sync From Salesforce tool)[https://platform.braven.org/salesforce/sync_salesforce_program] on the Platform Admin Dashboard. The only way to do this is to run the SyncSalesforceProgram service from the production console, with force_canvas_update set to true. It would look something like this:
```
program = HerokuConnect::Program.find_by(sfid: program_id)

sync_service = SyncSalesforceProgram.new(program, 900, true, false)
sync_service.run()
```
The service takes in the arguments of program, the `SALESFORCE_SYNC_MAX_DURATION` which is 900 seconds, `force_canvas_update` which we set to true and `force_zoom_update` which we set to false. 

Batch mode creates a totally new set of data and anything not here will be deleted from Canvas. When running batch mode, we have a change_threshhold set to whatever the value of `SALESFORCE_SYNC_MAX_DELETES` variable is set to - if this isn't set we default to 20, which means abort the import if more than 20% of items would be deleted from Canvas. We can change the value from 20 to whatever percentage value we think makes sense by setting `SALESFORCE_SYNC_MAX_DELETES`. This helps prevent accidental changes that might be changing/removing more things from Canvas than intended. 

### SIS IDs

TODO: talk about technical considerations of these. Scratch notes below.
We need whatever ID we choose to ALWAYS stay the same. In SF, we have to merge duplicates if one person accidentally gets two SF contacts made for them so we can't rely on SF IDs for anything that could be merged and we need to preserve the entity in Canvas if the wrong one is chosen. SIS IDs are built off of SF contact IDs (see formatting below) so if there are duplicate SF contacts for one person and we merge them and pick the wrong one it could mess up their SIS ID. Normally this is not an issue because we have a setting we always pass as true to reconcile SIS ids with email so if you do send a new SIS ID with the same email, Canvas will update the SIS ID with the correct one (there is the potential for this to mess up other objects and if this starts happening we will need to add code where there's an SIS endpoint where we can fix up SIS IDs). 

An SIS ID is a globally unique ID for a user in Canvas. All objects imported to Canvas via an SIS Import have an SIS ID. SIS IDs for users are listed on their user page in Canvas. We format user SIS IDs as `BVUserId_#{platform_user_id}_SFContactId_#{salesforce_contact_id}` for all users aside from PAFs who were transferred to Canvas from the old Portal (their SIS IDs are formatted as `Paf_Portal_#{salesforce_contact_id}`).

## Troubleshooting
### Salesforce changes aren't taking effect in Platform
<details><summary>Click to expand</summary>

Heroku Connect could be having issues. It's supposed to sync changes from Salesforce to Platform within seconds but sometimes the Streaming API gets messed up and the connection needs to be restarted [See here](https://github.com/bebraven/platform/wiki/Salesforce#troubleshooting) for tips to troubleshoot that.
</details>

### No sync errors, but things are messed up in Canvas
<details><summary>Click to expand</summary>

If the sync appears to be working, but things get messed up in Canvas and don't match what we expect, an engineer can connect to the prod console and run the following to try and "repair" it:
```
salesforce_program_id = 'theProgramId'
program = HerokuConnect::Program.find(salesforce_program_id)
SyncSalesforceProgram.new(program, 10.minutes.to_i, true).run
```
</details>

### The sync isn't running
<details><summary>Click to expand</summary>

1. Go to the [Sidekiq recurring jobs tab](https://platform.braven.org/sidekiq/recurring-jobs) and make sure it's enabled
<img width="894" alt="image" src="https://user-images.githubusercontent.com/5596986/161258103-a41d2ef7-05f0-4c88-bdf5-eeabff704b87.png">

2. Go to the [Sidekiq locks tab](https://platform.braven.org/sidekiq/locks) and delete the lock if one is being held. This can happen if the server restarted or crashed in the middle of a sync and the lock wasn't released. It will expire after `SALESFORCE_SYNC_MAX_DURATION` seconds (10 min by default) and then syncs of that Program should start again.

3. Rare: maybe someone completely disabled the recurring jobs gem? Check for if `SIDEKIQ_SCHEDULER_ENABLED` is set to false.
</details>

### Someone is not properly synced
1. Run SyncSalesforceProgramJob with force_canvas_update set to true - this is really used if Canvas goes down or somehow we get in a bad state and a lot of people are out of sync, otherwise the sync should take care of properly syncing people automatically
2. If a user isn't dropping properly you can re-enroll them, let a sync run, then drop them again and when the next sync runs they should drop properly (this shouldn't really happen, but it was an issue when we first switched over to the new sync architecture)


## Discord
The Salesforce Sync to/from Discord is handled separately by the Bot. See [Discord Bot](https://github.com/bebraven/platform/wiki/Discord-Bot) for more info.