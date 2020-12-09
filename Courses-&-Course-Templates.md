# OBSOLETE soon - we’re going to get rid of this concept and replacing with Launched vs Unlaunched courses

# Terminology

A **course template** contains all of the content (e.g., modules, [projects](https://github.com/bebraven/platform/wiki/Projects), etc.) for a course. It does **not** contain any enrollments or temporal information (e.g., due dates). Examples of course templates are:
- Accelerator 15 week
- Accelerator 10 week
- BravenX

A **course** is created from a template and contains a copy of the template's contents. The **contents** of a course, after it is copied from the template and configured, are **immutable**. A course, in addition to its contents, has people enrolled in it, sections that people belong to, and also information pertinent to a specific run of the course (e.g., assignment due dates, [project submissions](https://github.com/bebraven/platform/wiki/Project-Submissions), grades).

Both courses and course templates are built using **Canvas courses** in braven.instructure.com. Canvas itself does **not** distinguish between courses and course templates. 

# User stories

## Templates

- A Designer creates a new course template
- A Designer adds content to the course template
  - A Designer adds a module to it
  - A Designer adds a project to it
  - A Designer adds a {survey, etc.} to it

## Courses

- A ?? creates a new course from a pre-existing course template in Canvas
  - A ?? adds sections to a course
  - A ?? adds people to the sections
  - A ?? sets up due dates on assignments

# How it's implemented

Single-table inheritance `BaseCourse`, where `type` determines whether it is a `Course` or `CourseTemplate`.