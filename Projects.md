# Projects

## Project user stories as currently implemented

- A Designer authors and saves a project in [Content Editor](https://platformweb/course_contents/new)
  - **Don't** use the "Question" content types (e.g., anything that inserts a "Done" button, those were meant for modules)
  - Page Details > Advanced > Select type **Project**
  - **Save** to make visible in Canvas
  - **Save** creates a `course_content`
  - **Don't** Publish here, it won't work with Canvas Cloud (it only works with Portal)
- A Designer publishes a project in Canvas as an Assignment
  - Canvas Cloud > Course > Assignments > + Assignment
  - In the **Submission Type** drop-down select **External Tool** > **Find**, choose Braven LTI Assignment Placement
  - Select the project you created in Content Editor from the drop-down
  - **Confirm** creates a `course_content_history` (e.g., a version of the project)
  - **URL** field gets filled in with the `course_content_history#show` URL for the version of the project that was just created (e.g.,  `https://platformweb/course_contents/1/versions/32`)
  - **Save** creates the Canvas Assignment
  - **Publish** makes the Canvas Assignment visible to Fellows
- A Fellow views and works on a project in a Canvas assignment page
  - Canvas Cloud > Course > Assignments > select the assignment
  - Entries in the project fields are automatically saved in Learning Locker LRS
  - Fellow is viewing the `course_content_history#show`
  - `xapi_assignment.js` sends the `xAPI` statements to Learning Locker (look for `statement` in the network traffic in the developer console)
- A Fellow submits a project from a Canvas assignment page
  - **Submit** creates a submission in Canvas (using the LTI Advantage API's `line_item` and `LTIScore`)
  - Submission creation is handled in `project_submissions_controller#create`
- A TA views and grades a student's project submission in Canvas grades's SpeedGrader
  - Canvas Cloud > Course > Grades > SpeedGrader for the assignment
  - Shows read-only project with fields highlighted, populated with student's answers
  - Each submission is an `LTIScore` in Canvas's DB, answers are pulled from Learning Locker LRS
  - TA is viewing `course_content_history#show`, `xapi_assignment.js` disables editing, highlights, populates fields

## Project user stories not yet implemented
- A Designer creates a project in Content Editor. (TBD what that experience is like.)
- A TA views Fellow's project submissions at the granularity of submission, not input fields. (How to implement TBD.)
- A Fellow views last previous submission in Canvas. (Where to show link, how to render TBD.)

## Tech debt

Overloaded use of `course_content_histories#show`:

- Intended usage: show a published version of a project. This usage makes sense in two situations: 
  - (1) We want to go look at a particular version of a project: e.g., `platformweb/course_contents/1/versions/23`
  - (2) We want to render a preview of the project when the designer is created a Canvas Assignment
  - This should be a read-only, no-submit-button, no-fetch-previous answers view of the project
- Overloaded usage: to create and view a project submission:
  - (1) Working on the project submission as a Fellow (view: `project_submissions#new`, submit: `project_submissions#create`)
  - (2) Viewing the project submission as a TA (view: `project_submissions#show`, no permission for `new` or `submit`)
  - We don't store anything in `platformdb` for `project_submission` right now, it's all stored in Canvas and Learning Locker, so we don't need to use the `project_submission` model yet.

Clean-up:

- `project_submissions` model foreign keys:
  - project version ID (implicitly gives us the project ID)
  - user ID (Fellow who submitted the project)
  - no other data because that's in Canvas and Learning Locker
- `project_submissions_controller#index`
  - no needed yet
  - all submissions for a particular project, a particular user? 
- `project_submissions_controller#show`
  - params: project ID, project version ID, override user ID (if no override user ID, assume current user)
  - authenticate: viewer enrolled in course, is a student viewing own submission, or TA/admin viewing on behalf of a student
  - view: read-only, submit button disabled (or no submit button), highlight and populate input fields with latest submission
- `project_submissions_controller#new`
  - params: project ID, project version ID
  - authenticate: an enrolled student
  - view: edit-enabled, submit button enabled, no highlight, populate input fields with last inputs (not latest submission)
- `project_submissions_controller#create`
  - this is the endpoint we're already hitting for `Submit`
  - authenticate: an enrolled student
- update links in LTI
  - link used by Canvas Assignment (in `lti_assignment_placement_controller` send `project_submissions_controller#new`)
  - link used by Canvas SpeedGrader (in `project_submission_controller` send `project_submissions_controller#show`)
- We'll have to update the link used in the Canvas Assignment 
