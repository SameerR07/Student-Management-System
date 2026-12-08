# CampusFlow — Smart Student Management & Reminder System

A responsive browser-based project prototype built from the supplied minor-project presentation.

## Run the project
1. Extract the ZIP file.
2. Open the `Smart_Student_Management_System` folder in VS Code.
3. Start a local server (recommended): install the VS Code **Live Server** extension, right-click `index.html`, and choose **Open with Live Server**.
4. Or use Python from this folder: `python -m http.server 5500`, then visit `http://localhost:5500`.

Camera access generally requires `localhost` or HTTPS.

## Demo accounts
- Student: `STU1024` / `student123`
- Teacher: `TEACH01` / `teacher123`

## Working features
- Student and teacher demo sign-in and role-specific navigation.
- Student overview, attendance summary, reminders, assignments, timetable and progress.
- Create, edit, complete and delete tasks; filter and search tasks.
- Camera preview and camera check-in flow for attendance.
- Teacher overview, student records, attendance monitoring, progress reports.
- Add/edit/remove student records; add classes.
- Responsive layouts, hover states, transitions and toast feedback.
- Demo data persists in browser local storage.

## Important implementation note
This is a front-end academic prototype. The camera attendance flow captures a camera frame locally and records a check-in, but it does **not** perform biometric face identification or compare a face against a registered template. A production face-recognition system needs a consent-based enrollment process, a validated recognition model, secure server-side matching, access controls, audit logs and privacy/legal review. The login accounts are demo credentials, not production authentication.

## Data
The app uses sample student records and browser `localStorage`. Use Settings → Reset demo data to restore the original sample dataset.
