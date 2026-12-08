<<<<<<< HEAD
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
=======
# 🎓 Smart Student Management & Reminder System

A modern, responsive web application designed to simplify academic management for students and teachers. The system provides an organised platform to manage daily academic activities, track attendance, manage assignments, set reminders and monitor academic progress.

## ✨ Features

### 👨‍🎓 Student Dashboard
- Personalised student dashboard
- View academic activities
- Manage daily tasks and reminders
- Track attendance records
- View assignments and deadlines
- Monitor academic progress
- Camera-based attendance check-in

### 👩‍🏫 Teacher Dashboard
- View student records
- Monitor student attendance
- Track academic performance
- Manage student-related information

### 🎨 User Interface
- Modern and clean design
- Responsive layout
- Attractive colour combination
- Smooth hover effects and animations
- Easy-to-use navigation
- Interactive dashboard components

## 🛠️ Technologies Used

- HTML5
- CSS3
- JavaScript
- Browser Local Storage
- Camera Access API

## 🚀 Getting Started

Follow these steps to run the project locally.

### 1. Clone the repository

```bash
git clone YOUR_REPOSITORY_URL
```

### 2. Open the project folder

```bash
cd Smart-Student-Management-System
```

### 3. Run the application

- Open the project in Visual Studio Code.
- Install the Live Server extension.
- Right-click on `index.html`.
- Select **Open with Live Server**.

The application will open in your browser.

## 🔐 Demo Login Credentials

### Student Login

- Student ID: `STU1024`
- Password: `student123`

### Teacher Login

- Teacher ID: `TEACH01`
- Password: `teacher123`

## 📁 Project Structure

```text
Smart-Student-Management-System/
│
├── index.html
├── style.css
├── script.js
└── README.md
```

## 📸 Application Modules

1. Login and Authentication Interface
2. Student Dashboard
3. Teacher Dashboard
4. Task and Reminder Management
5. Attendance Management
6. Assignment Management
7. Academic Progress Tracking
8. Camera-Based Attendance Check-in

## 🔮 Future Enhancements

- Backend integration using Node.js and Express.js
- Database integration using MongoDB
- Secure user authentication
- Real-time push notifications
- Advanced attendance verification
- Downloadable academic reports
- Mobile application support

## 🎯 Project Objective

The main objective of this project is to provide a simple and effective academic management platform that helps students organise their daily activities, avoid missing deadlines, improve time management and monitor academic performance.

## 👨‍💻 Project Team

- Shimon
- Manpreet
- Ronit

**Project Guide:** Er. Aditya Sharma

**Institution:** IK Gujral Punjab Technical University (IKGPTU)

---

⭐ If you find this project useful, don't forget to give it a star!
>>>>>>> d115198ff4b5573439d1d9c9ec0830a40f4a69dc
