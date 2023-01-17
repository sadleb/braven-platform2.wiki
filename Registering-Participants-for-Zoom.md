Product Support manually enters Zoom meeting id's into Salesforce. The PlatformSync runs a ZoomSync three times a day that takes the meeting id's from Salesforce, registers participants for those meetings, and uploads the join URL's to Salesforce.

The [Regional Zoom Support Guide](https://docs.google.com/document/d/1rC1gyojctYLNgolxoSat0MYxXbh2zPXCSxoRzKHRLyM/edit#heading=h.e9ozzedx36dx) explains much of the "why" behind the Zoom sync, and how it should operate.

The [Product Support Zoom Guide](https://docs.google.com/document/d/14pjwaMAK4-G1wle8-OUBE-UWawfZGSKYXLYm_qeQ-ZU/edit#) explains other stuff, too.

  When the `RegisterParticipantsForZoom` service runs, it runs twice; once for Webinar Access ID 1 and once for Webinar Access ID 2.

  First, it will cancel a registration if there is an existing record in the database, and the meeting ID on Salesforce does not match the meeting ID in the database. The service will call to the Zoom API and set the participant’s status to “cancel” for the old meeting ID.

  Then, if there is a meeting ID on Salesforce, it will go through the registration flow. It re-sends the registration each time in case there have been updates to the participant’s name or prefix. We can safely do this since the automated sync only runs three times a day; we will only hit Zoom’s rate-limit if a force-update is ran that day. (And even if we do hit the rate-limit, the sync will almost certainly succeed at 2am the following day.)

  The service will send a registration request to Zoom with the latest Participant information. If that request causes an error, it will be logged to Honeycomb. Otherwise, the Zoom join link will be sent to Salesforce. (*I think* the join link will remain the same regardless of changes.) Then we save that registration information to the database.
	
