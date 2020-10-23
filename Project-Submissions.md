# Terminology

A **project submission** is viewed by a Fellow when they click on a project in the Canvas Assignments page. The submission is created when they click "Submit" on the bottom of the page. 

Project submissions are graded by TAs using Canvas's SpeedGrader.

# User stories

These user stories assume that the project has already been set up as a Canvas assignment. See [Projects user stories](https://github.com/bebraven/platform/wiki/Projects) for more details.

- A Fellow views and works on a submission in a Canvas assignment page
  - Canvas Cloud > Course > Assignments > select the assignment
  - Entries in the project fields are automatically saved in Learning Locker LRS
  - Fellow is viewing the `base_course_custom_content_version/{id}/project_submissions#new`
  - `xapi_assignment.js` sends the `xAPI` statements to Learning Locker (look for `statement` in the network traffic in the developer console)
- A Fellow creates a project submission from a Canvas assignment page
  - **Submit** creates a submission in Canvas (using the LTI Advantage API's `line_item` and `LTIScore`)
  - Submission creation is handled in `base_course_custom_content_version/{id}/project_submissions#create`
- A TA views and grades a student's project submission in Canvas grades's SpeedGrader
  - Canvas Cloud > Course > Grades > SpeedGrader for the assignment
  - Shows read-only project with fields highlighted, populated with student's answers
  - Each submission is an `LTIScore` in Canvas's DB, answers are pulled from Learning Locker LRS
  - TA is viewing `project_submissions#show`, `xapi_assignment.js` disables editing, highlights, populates fields

# User stories not yet implemented
- A Fellow can view last previous submission in Canvas. (Where to show link, how to render TBD.)

# How it's implemented

See `ProjectSubmissions`.

There are three places project submission data is stored:
1. Canvas Cloud: has a `line_item` for the project submission so it can appear in Canvas's SpeedGrader for grading purposes (`LTIAdvantageAPI::create_score`)
2. Learning Locker LRS: stores the responses in the submission (`xapi_assignment.js`)
3. `project_submissions`: keeps track of when the Fellow submitted (`created_at`) so we can query the LRS to get the Fellow's responses at the time of submission

`ProjectSubmission` is a nested resource of `BaseCourseCustomContentVersion`, where the base course is a `Course` (not a course template) and the custom content version is a `ProjectVersion`. This is because project submissions are always tied to a specific version of a project and that project must be present in a course with actual student enrollments.
