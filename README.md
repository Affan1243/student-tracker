# Student Tracker

Manage course rosters, class attendance, and assignment scores in one web app. Student Tracker uses **Node.js**, **Express**, **EJS**, and **MySQL** to connect classroom workflows to a relational database.

[Quick start](#quick-start) · [Screenshots](#screenshots) · [Database design](#database-design)

![Student Tracker dashboard with shortcuts for students, attendance, assignments, and courses](docs/screenshots/dashboard.png)

## Screenshots

These screenshots show the running app with fictional students and courses. Select an image to view it at full size.

| Student roster | Course enrollment |
| --- | --- |
| ![Student roster showing enrollment dates and attendance totals](docs/screenshots/students.png) | ![Course enrollment form and roster for Relational Database Design](docs/screenshots/enrollment.png) |
| Add student profiles and review attendance totals. | Create courses and enroll students in a course roster. |
| **Attendance** | **Assignment scores** |
| ![Class attendance form with saved statuses and notes](docs/screenshots/attendance.png) | ![Assignment grading form with scores and feedback for enrolled students](docs/screenshots/assignments.png) |
| Mark students present, absent, late, or excused. | Enter grades and feedback for an assignment. |

## Quick start

Install [Node.js 22.9 or later](https://nodejs.org/) with npm and start a [MySQL 8 server](https://dev.mysql.com/downloads/mysql/). The workflow shown above was tested on MySQL 8.4.

### 1. Open the project

```sh
git clone https://github.com/Affan1243/student-tracker.git
cd student-tracker
npm ci
```

In VS Code, choose **File → Open Folder** and open the `student-tracker` folder containing `server.js`, `package.json`, and `a.sql`.

### 2. Create the database

From the project folder, connect to MySQL with an account that can create the database, tables, trigger, and procedure. Use your setup account in place of `root` if needed.

```sh
mysql --user=root --password
```

At the MySQL prompt, run `source a.sql;` and then `exit`. In MySQL Workbench, open and execute the entire `a.sql` script. Either approach creates the `student_tracker_db` database with empty tables.

### 3. Configure and start the app

Copy `.env.example` to `.env`. In PowerShell, run:

```powershell
Copy-Item .env.example .env
```

Set `DB_USER` and `DB_PASSWORD` to your MySQL credentials. Update `DB_HOST` and `DB_PORT` if MySQL uses a different address. Keep credentials in `.env`. The app account needs to read, insert, and update records and execute the student summary procedure.

```sh
npm start
```

Open [http://localhost:3000](http://localhost:3000). If the dashboard opens but a data page returns a connection error, check that MySQL is running, `a.sql` finished importing, and `.env` matches the connection.

## Try it with sample data

1. Add a fictional student on **Students**.
2. Create a course on **Courses**, then choose **Enroll Students** for that course.
3. Create a session on **Attendance** and choose **Mark Attendance** to save a status and optional notes.
4. Create an assignment on **Assignments** and choose **Submit Scores** to record a grade and feedback.
5. Open `/student-summary/1` to see the student's courses, attendance counts, and assignment scores as JSON. Replace `1` with the numeric **ID** from the Students table.

Use fictional records for local demos. Anyone who can reach the app can view and submit records.

## Database design

The `enrollments` table links students and courses. Attendance records link an enrollment to a class session, and submissions link a student to an assignment. Unique constraints prevent duplicate enrollments, attendance records, and submissions for the same pair of records.

- `update_student_attendance_summary` increments the student-level present or absent total when an attendance record is inserted.
- `GetStudentCourseSummary` calculates per-course attendance counts and returns assignment scores for the requested student.

## Project structure

| Path | Purpose |
| --- | --- |
| `server.js` | Express routes, form handling, and MySQL queries |
| `a.sql` | Tables, relationships, attendance trigger, and student summary procedure |
| `views/` | EJS templates for the dashboard and management pages |
| `public/style.css` | Shared styles |
| `.env.example` | Local configuration template |
| `docs/screenshots/` | Screenshots of the running app with demo data |
