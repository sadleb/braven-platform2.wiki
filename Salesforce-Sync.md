TODO: add more here. This is just a starting placeholder

# Overview
The Canvas SIS Imports API provides a way to transfer data from your Student Information System (SIS) into Canvas like users, sections, enrollments, etc. Salesforce is essentially our SIS at the moment. So we use the SIS Imports API to get Fellows, LCs, TAs, etc provisioned properly in Canvas.

## Canvas Documentation
Before working on any of this code, make sure and have a read through these docs:

1. Basics: https://community.canvaslms.com/t5/Canvas-Basics-Guide/What-are-SIS-Imports/ta-p/47
2. SIS Imports API: https://canvas.instructure.com/doc/api/sis_imports.html
3. SIS Import Format Documentation (.csvs): https://canvas.instructure.com/doc/api/file.sis_csv.html

## Flow
TODO: give high level overview of how the sync works.

## Datasets and Diffing
TODO: document this

## SIS IDs

TODO: talk about technical considerations of these. Scratch notes below.
We need whatever ID we choose to ALWAYS stay the same. In SF, we have to merge duplicates so we can't rely on SF IDs for anything that could be merged and we need to preserve the entity in Canvas if the wrong one is chosen