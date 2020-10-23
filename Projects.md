# Projects

## Terminology: Project vs. Assignment

A **project** is a Braven concept. It is an interactive form that Fellows fill out and receive a grade for. It is created by Braven designers using our custom Content Editor.

Examples of projects are:
  - Design Your Career
  - Hustle to Career
  - Capstone Challenge
  - Revised Resume

Conceptually, a project can be included in a multiple courses (and course templates). For example, "Design Your Career" is in the Accelerator 15 Week and 10 week course templates. It is a project in the SJSU Fall 2020 Fall Accelerator, Rutgers 2020 Spring Accelerator, etc., courses. 

An **assignment** is a Canvas concept. It is an **version** of a **project** that belongs to a Canvas course. It is created in Canvas using the Braven LTI Assignment Selection tool. Versions are immutable and created at the time a project is added to a Canvas assignment. It does **not** change when the project is later edited in the Content Editor. This means, for example, the SJSU Fall 2020 Accelerator course's "Design Your Career" project stays the same when we make edits for future courses. An assignment also contains the due date and points possible. 

## Project user stories as currently implemented

- A Designer authors and saves a project in [Content Editor](https://platformweb/custom_contents/new)
  - **Don't** use the "Question" content types (e.g., anything that inserts a "Done" button, those were meant for modules)
  - **Save** creates a `custom_content`
  - **Don't** Publish here, it won't work with Canvas Cloud (it only works with Portal)
  - In your Rails console, manually set the `type` to `"Project"`. This makes the project visible to the LTI assignment selection drop-down in Canvas.
- A Designer publishes a project in Canvas as an Assignment
  - Canvas Cloud > Course > Assignments > + Assignment
  - In the **Submission Type** drop-down select **External Tool** > **Find**, choose Braven LTI Assignment Placement
  - Select the project you created in Content Editor from the drop-down
  - **Confirm** creates a `base_course_custom_content_version` (e.g., a version of the project tied to the course)
  - **URL** field gets filled in with the `base_course_custom_content_version/{id}/project_submissions#new` URL (e.g., a new submission for the version of the project tied to the course)
  - **Save** creates the Canvas Assignment
  - **Publish** makes the Canvas Assignment visible to Fellows
- A Fellow views and works on a project in a Canvas assignment page
  - Canvas Cloud > Course > Assignments > select the assignment
  - Entries in the project fields are automatically saved in Learning Locker LRS
  - Fellow is viewing the `base_course_custom_content_version/{id}/project_submissions#new`
  - `xapi_assignment.js` sends the `xAPI` statements to Learning Locker (look for `statement` in the network traffic in the developer console)
- A Fellow submits a project from a Canvas assignment page
  - **Submit** creates a submission in Canvas (using the LTI Advantage API's `line_item` and `LTIScore`)
  - Submission creation is handled in `base_course_custom_content_version/{id}/project_submissions#create`
- A TA views and grades a student's project submission in Canvas grades's SpeedGrader
  - Canvas Cloud > Course > Grades > SpeedGrader for the assignment
  - Shows read-only project with fields highlighted, populated with student's answers
  - Each submission is an `LTIScore` in Canvas's DB, answers are pulled from Learning Locker LRS
  - TA is viewing `project_submissions#show`, `xapi_assignment.js` disables editing, highlights, populates fields

## Project user stories not yet implemented
- A Designer creates a project in Content Editor.
  - Components needed: https://docs.google.com/document/d/1pW91jTLVPj3IfXif0qbzoLt3gFH_A4Eg-ky5J4dGkuQ
  - Provide a way to set `type` to `"Project"` in the Content Editor UI
  - Remove the publish button **or** have it programmatically create the Canvas assignment (e.g., do the manual steps below)
- A Fellow can view last previous submission in Canvas. (Where to show link, how to render TBD.)

## How it's implemented

Data model: https://dbdiagram.io/d/5f6e41177da1ea736e2f6328

### Project contents

A **Project** is implemented using single-table inheritance. It (like a **Survey**) is a **CustomContent** and uses the `custom_contents` table. This allows the Content Editor to operate on a single data model for both projects and surveys. 

A **ProjectVersion** is also implemented using single-table inheritance. It is a **CustomContentVersion**. and uses the `custom_content_versions` table. A version is an immutable snapshot of a project.

### Join table

A **BaseCourse** represents either a **course** or **course template**. 

A **CustomContentVersion** represents a **version** of either a **project** or **survey**.

A **BaseCourseCustomContentVersion** is an entry in the `base_course_custom_content_versions` join table, which tells us which project versions/survey versions are in which courses/templates. Conceptually, this model is a Canvas assignment because it is a specific **version** of a project/survey in a specific Canvas course (which is either a Braven course or Braven course template). Because this is a many-to-many relationship, we need a join table to keep track of the mappings in order to be able to create a course by copying an existing course template with assignments set up in it. 
