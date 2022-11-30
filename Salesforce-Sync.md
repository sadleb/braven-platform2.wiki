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
TODO: document this

### Batch Mode
TODO: document this

also document `SALESFORCE_SYNC_MAX_DELETES` the setting

### SIS IDs

TODO: talk about technical considerations of these. Scratch notes below.
We need whatever ID we choose to ALWAYS stay the same. In SF, we have to merge duplicates so we can't rely on SF IDs for anything that could be merged and we need to preserve the entity in Canvas if the wrong one is chosen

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