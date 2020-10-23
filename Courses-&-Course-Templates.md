# Terminology

A **course template** contains all of the content for a course. It does **not** contain any enrollments or temporal information (e.g., due dates). 

A **course** is created from a template and contains a copy of the template's contents. It also has people enrolled in it, sections that people belong to, and also information pertinent to a specific run of the course (e.g., assignment due dates, project submissions, grades).

# How it's implemented

Single-table inheritance `BaseCourse`, where `type` determines whether it is a `Course` or `CourseTemplate`.