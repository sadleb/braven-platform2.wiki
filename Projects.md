# Projects

A **project** is a Braven concept. It is an interactive form that Fellows fill out and receive a grade for. It is created by Braven designers using our custom Content Editor.

Examples of projects are:
  - Design Your Career
  - Hustle to Career
  - Capstone Challenge
  - Revised Resume

Conceptually, a project can be included in a multiple courses (and course templates). For example, "Design Your Career" is in the Accelerator 15 Week and 10 week course templates. It is a project in the SJSU Fall 2020 Fall Accelerator, Rutgers 2020 Spring Accelerator, etc., courses. 

An **assignment** is a Canvas concept. It is an **version** of a **project** that belongs to a Canvas course. It is created in Canvas using the Braven LTI Assignment Selection tool. Versions are immutable and created at the time a project is added to a Canvas assignment. It does **not** change when the project is later edited in the Content Editor. This means, for example, the SJSU Fall 2020 Accelerator course's "Design Your Career" project stays the same when we make edits for future courses. 

A Designer authors and saves a project in [Content Editor](https://platform.braven.org/custom_contents/new). They publish them to Canvas from the [Course Management page](https://platform.braven.org/courses).

## How it's implemented

The information we store in `platformdb` is limited to:
- Project content (e.g., the HTML in `custom_content:body`), which is custom to Braven
- Any data necessary to create a course from a course template (e.g., `BaseCourseCustomContentVersion`, described below)

Aside from those pieces of information, Canvas is the source-of-truth for assignments. For example, due dates and points possible are stored in Canvas as part of the assignment and not in our database.

Data model: https://dbdiagram.io/d/5f6e41177da1ea736e2f6328

### Project contents

A **Project** is implemented using single-table inheritance. It (like a **Survey**) is a **CustomContent** and uses the `custom_contents` table. This allows the Content Editor to operate on a single data model for both projects and surveys. 

A **ProjectVersion** is also implemented using single-table inheritance. It is a **CustomContentVersion**. and uses the `custom_content_versions` table. A version is an immutable snapshot of a project.

### Join table

A **BaseCourse** represents either a **course** or **course template**. See [Courses & Course Templates](https://github.com/bebraven/platform/wiki/Courses-&-Course-Templates) for a more detailed explanation.

A **CustomContentVersion** represents a **version** of either a **project** or **survey**.

A **BaseCourseCustomContentVersion** is an entry in the `base_course_custom_content_versions` join table, which tells us which project versions/survey versions are in which courses/templates. Conceptually, this model is a Canvas assignment because it is a specific **version** of a project/survey in a specific Canvas course (which is either a Braven course or Braven course template). Because this is a many-to-many relationship, we need a join table to keep track of the mappings in order to be able to create a course by copying an existing course template with assignments set up in it. 

# Project Submissions
A Fellow views and works on a submission in Canvas when launching a Project. Entries in the project fields are automatically saved to a submission as they work on it. Once the **Submit** is pressed, they are available to TAs to view and grade using Canvas's SpeedGrader. The Speedgrader shows a submission as a read-only project with fields highlighted, populated with student's answers

## How it's implemented

There are three places project submission data is stored:
1. Canvas Cloud: has a `line_item` for the project submission so it can appear in Canvas's SpeedGrader for grading purposes (`LTIAdvantageAPI::create_score`)
2. Platform DB: stores the answers tied to a submission (`project_answers.js`)
3. `project_submissions`: keeps track of when the Fellow submitted (`created_at`) so we can query to get the Fellow's answers at the time of submission

`ProjectSubmission` is a nested resource of `BaseCourseCustomContentVersion`, where the base course is a `Course` and the custom content version is a `ProjectVersion`. This is because project submissions are always tied to a specific version of a project and that project must be present in a course with actual student enrollments.
