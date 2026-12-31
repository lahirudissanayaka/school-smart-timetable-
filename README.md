# School Smart Timetable

A bilingual (English/Sinhala), responsive school timetable generator that runs as a static website.

## Run locally
Open `index.html` in a modern browser.

## Publish free with GitHub Pages
1. Create a GitHub repository (for example `school-smart-timetable`).
2. Upload `index.html` to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
5. Wait for GitHub Pages to publish the site.

## Features
- Manage classes, teachers, subjects and class-subject-teacher allocations.
- Configure school days and period times.
- Generate a draft timetable while avoiding simultaneous teacher assignments.
- Manually edit or clear timetable cells.
- Print / Save as PDF and export a class timetable as CSV.
- JSON backup and restore.
- English / Sinhala interface; responsive layout.

## Important notes
- Data is stored in the browser's local storage on the device where it is entered.
- Use Backup regularly. Clearing browser data can remove locally stored information.
- The generator creates a draft and reports lessons it could not place. Review the timetable before using it officially.
- This starter version does not include multi-user login or cloud database synchronisation. Those require a backend service.
