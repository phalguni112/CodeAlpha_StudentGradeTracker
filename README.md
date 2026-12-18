# CodeAlpha_StudentGradeTracker
Java Spring Boot Student Grade Tracker
# CodeAlpha Student Grade Tracker

A Spring Boot + Thymeleaf + MySQL web application for managing students, subjects, examinations and marks, with automatic percentage and grade calculation.

## Features

- Dashboard with student, subject, exam and marks statistics
- Student create, read, update and delete
- Subject management
- Examination management
- Marks entry with validation (marks cannot exceed maximum marks)
- Automatic percentage and configurable grade calculation
- Student performance report
- MySQL persistence using Spring Data JPA
- Responsive Bootstrap interface

## Technology

- Java 21
- Spring Boot 3.5.7
- Maven
- Spring MVC, Thymeleaf, Spring Data JPA, Hibernate
- MySQL 8.x
- Bootstrap 5 (loaded from CDN)

## Prerequisites

1. JDK 21 (not just a JRE)
2. MySQL Server 8.x and MySQL Workbench (Workbench is optional)
3. IntelliJ IDEA Community or another Java IDE (optional)
4. Internet access on the first run so Maven can download dependencies

## Database setup

Create a MySQL database and user. Run `database/schema.sql` in MySQL Workbench, or execute:

```sql
CREATE DATABASE student_grade_tracker;
```

The application uses the following defaults:
- database: `student_grade_tracker`
- username: `root`
- password: `root`

Change these values in `src/main/resources/application.properties` to match your MySQL setup. Do not commit real passwords to a public GitHub repository.

## Run on Windows

1. Extract the ZIP.
2. Install JDK 21 and MySQL Server.
3. Edit `src/main/resources/application.properties` and set your MySQL username/password.
4. Open Command Prompt in the extracted `CodeAlpha_StudentGradeTracker` folder.
5. Check Java: `java -version`
6. Install Apache Maven, then run: `mvn spring-boot:run`.
7. Open `http://localhost:8080`.

The first run may take a few minutes while Maven downloads dependencies.

## Run in IntelliJ IDEA

1. Open IntelliJ IDEA.
2. Select **Open** and choose the extracted project folder (the folder containing `pom.xml`).
3. Allow Maven to import dependencies.
4. Set Project SDK to JDK 21.
5. Edit `application.properties` with your MySQL credentials.
6. Open `StudentGradeTrackerApplication.java` and click the green Run icon.
7. Visit `http://localhost:8080`.

## Initial setup inside the app

1. Open **Subjects** and add subjects (for example Mathematics, Science, English).
2. Open **Exams** and add an exam (for example Unit Test 1, 2026-27).
3. Open **Students** and register students.
4. Open **Marks** and enter each student's marks for an exam and subject.
5. Open **Reports** and select a student and exam to view the result.

The grade scale is stored in `grade_rules` and seeded automatically if the table is empty:
- A1: 91-100
- A2: 81-90
- B1: 71-80
- B2: 61-70
- C1: 51-60
- C2: 41-50
- D: 33-40
- E: 0-32.99

This is a demonstration grading scale. Adjust it to the grading policy required by your institution.

## Troubleshooting

- **Access denied for user**: check the username/password in `application.properties`.
- **Communications link failure**: make sure MySQL Server is running and the port is 3306.
- **Unknown database**: create `student_grade_tracker` first.
- **Port 8080 already in use**: change `server.port=8081` in `application.properties`.
- **Maven command not found**: install Apache Maven and add its `bin` folder to PATH, then reopen Command Prompt.
- **Java version error**: ensure `java -version` reports Java 21 and IntelliJ uses JDK 21.

## Project structure

```text
src/main/java/com/codealpha/studentgradetracker/
  config/          grade scale seed data
  controller/      web controllers
  entity/          JPA entities
  repository/      Spring Data repositories
  service/         business logic and calculations
src/main/resources/
  templates/       Thymeleaf pages
  static/css/      custom styling
database/          optional SQL schema
```

## Suggested GitHub repository

`CodeAlpha_StudentGradeTracker`

```bash
git init
git add .
git commit -m "Initial Student Grade Tracker project"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/CodeAlpha_StudentGradeTracker.git
git push -u origin main
```

Replace `YOUR_USERNAME` with your GitHub username.

## Important

This project is a complete learning starter, not a production school information system. Before real deployment, add authentication/authorization, audit logs, backups, CSRF/security review, role-based permissions and privacy controls.
