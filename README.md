# Student Tracker

Student Tracker is a web app for recording student attendance and assignment scores by course. It uses Node.js, Express, EJS, and MySQL.

| Area | What you can do |
| --- | --- |
| Students | Add student profiles and view the student roster. |
| Courses | Create courses, enroll students, and view each course roster. |
| Attendance | Create class sessions and record Present, Absent, Late, or Excused for enrolled students. |
| Assignments | Create assignments with due dates and maximum scores, then enter scores and feedback. |
| Student summaries | Get course enrollments, attendance counts, and assignment scores as JSON. |

## Run locally

**Prerequisites** · [Node.js](https://nodejs.org/) 22.9 or later, npm, and a running [MySQL](https://dev.mysql.com/downloads/mysql/) 8.x server.

### 1. Open the project and install dependencies

In VS Code, choose **File → Open Folder** and select the repository folder containing `package.json`, `server.js`, and `a.sql`. Open **Terminal → New Terminal** and run:

```sh
npm ci
```

### 2. Initialize the database

From the project folder, start the MySQL client with an account allowed to create the database, tables, trigger, and stored procedure. Replace `root` if you use a different setup account.

```sh
mysql --user=root --password
```

At the MySQL prompt, run:

```sql
source a.sql;
exit
```

You can also open and run the entire `a.sql` script in MySQL Workbench. The script creates the `student_tracker_db` database and its tables. Add demo records through the app after setup.

### 3. Configure and start the app

Copy `.env.example` to `.env`. In PowerShell, run:

```powershell
Copy-Item .env.example .env
```

Set `DB_USER` and `DB_PASSWORD` in `.env` to your local MySQL credentials. Keep the password in quotes if it contains `#` or spaces. Update `DB_HOST` and `DB_PORT` if your server uses a different address. The app account needs to read, insert, and update records and execute the summary procedure.

```sh
npm start
```

Open [http://localhost:3000](http://localhost:3000). If the dashboard loads but a data page returns a database connection error, check that MySQL is running, the schema was imported, and `.env` matches your MySQL connection.

## Try the workflow

1. Add a fictional student on **Students**.
2. Create a course on **Courses**, then use **Enroll Student** to add the student to it.
3. Create a class session on **Attendance**, then mark the student's attendance.
4. Create an assignment on **Assignments**, then use **Submit Scores** to add a score and feedback.
5. Visit `/student-summary/1` for the JSON summary. Replace `1` with the numeric ID from the Students table.

Run the demo locally with fictional data. Anyone who can reach the app can view and submit records.

## Project layout

| Path | Purpose |
| --- | --- |
| `server.js` | Express routes, database queries, and form handling. |
| `a.sql` | MySQL schema, attendance insert trigger, and `GetStudentCourseSummary` procedure. |
| `views/` | EJS templates for the dashboard and management pages. |
| `public/style.css` | Shared stylesheet. |
| `.env.example` | Template for local database and server settings. |
