# School Smart Timetable — Professional V4.0

This release is built from the uploaded School Smart Timetable V3 source and the 33 reference screenshots.

## What is included
- Existing V3 modules retained: timetable generation, class/teacher/subject management, combined and parallel classes, teacher availability, subject availability, weekly teacher workload, school settings, timetable lock/unlock, attendance, relief teachers, teaching rules, reports, printing, CSV/Excel import, JSON backup/restore.
- Five timetable views: Class-wise, Teacher-wise, Daily, Master and Summary.
- Refreshed professional responsive UI for desktop, tablet and mobile.
- Grade selector for Grades 6–13 and section selector A–J, with automatic class-name suggestion (for example 6A). Custom class names remain supported.
- Subject category tagging: Core, Basket 1, Basket 2, Basket 3 and Other.
- Installable PWA support for HTTPS hosting (such as GitHub Pages), with a lightweight offline shell.
- Existing localStorage key `schoolSmartTimetable` is retained to preserve compatible data in the same browser profile.

## Deploy to GitHub Pages
1. Extract this ZIP.
2. Upload all files from this folder to the repository root (not the enclosing folder).
3. Commit and allow GitHub Pages to deploy.
4. Open the site over HTTPS. Use **Install App** or the browser menu → Add to Home screen.

## Data and compatibility notes
- Data is stored locally in the browser. It does not automatically sync across devices.
- Export a JSON backup before clearing browser data or moving to another device.
- The existing XLSX import uses the SheetJS CDN and therefore needs internet access; CSV remains available.
- The reference screenshots show option lists and screens but do not expose the original site's server-side or scheduling algorithms. The timetable generator retained here is the algorithm from the uploaded V3 source; it is not a copy of inaccessible proprietary code.
