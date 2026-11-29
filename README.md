[README (6).md](https://github.com/user-attachments/files/35572603/README.6.md)
# SkillForge – Learning Management System

SkillForge is a Java desktop Learning Management System (LMS) built with Java Swing. It provides separate workflows for students, instructors, and administrators, covering account access, course management, lessons, quizzes, learning progress, certificates, and course analytics.

## Overview

The application uses a role-based model:

- **Students** can browse approved courses, enroll, access lessons, attempt quizzes, track their progress, and view certificates.
- **Instructors** can create and manage courses and lessons, prepare quiz questions, and review course/student performance insights.
- **Administrators** can review courses and approve or reject them, as well as manage application users through the backend role model.

The project stores users and courses in JSON files using Gson. It is a desktop application, not a deployed web service.

## Features

### Account and role management

- Login interface and registration interface.
- Student, instructor, and administrator role model.
- User lookup and account management.
- Duplicate user ID and email checks during account creation.
- Password hashing using Java's SHA-256 `MessageDigest` API.
- Role-aware login result handling.

> Security note: SHA-256 is a general-purpose hash, not a password-specific password hashing algorithm. A production system should use a salted password hashing scheme such as Argon2id, bcrypt, or PBKDF2 and should never store plaintext passwords.

### Course management

- Create, modify, and delete courses.
- Associate courses with their instructor.
- Track enrolled students.
- Maintain course approval status (`Pending`, `Approved`, or `Rejected`).
- Display approved courses to students.
- Track enrolled and available courses.
- Synchronize lesson progress when course lessons change.

### Lessons and quizzes

- Create lessons with an ID, title, and content.
- Associate a quiz with a lesson.
- Create multiple-choice questions and answer choices.
- Store the correct answer choice.
- Present quiz questions through the Swing interface.
- Calculate a percentage score from submitted answers.
- Track quiz attempt counts and most recent score.

### Student progress and certificates

- Track lesson scores within each course.
- Calculate course progress based on lessons meeting the 50% completion threshold.
- Determine whether all course lessons meet the completion threshold.
- Generate a certificate after course completion.
- Prevent a second certificate for the same student/course combination.
- Store certificate details and performance information.

### Analytics

The backend calculates course and student metrics, and the application can display bar charts for:

- Student performance.
- Quiz average per lesson.
- Course completion percentage.

Charts are implemented using JFreeChart.

## Technology stack

- Java 21 (the supplied NetBeans project enables preview features).
- Java Swing for the desktop UI.
- FlatLaf for the dark look and feel.
- Gson for JSON serialization and deserialization.
- JFreeChart for analytics charts.
- Apache Ant and NetBeans project configuration.

### External libraries

The source imports the following libraries:

- Gson (`com.google.gson.*`).
- FlatLaf (`com.formdev.flatlaf.FlatDarkLaf`).
- JFreeChart (`org.jfree.chart.*`).

The uploaded project configuration contains machine-specific absolute library paths and merge-conflict text in `nbproject/project.properties`. Those settings should be cleaned up and replaced with repository-relative dependencies or a reproducible dependency-management setup before expecting a fresh clone to build without manual configuration.

## Project structure

```text
SkillForge/
├── courses.json
├── users.json
├── build.xml
├── manifest.mf
├── nbproject/
└── src/
    ├── BackEnd/
    │   ├── Admin.java
    │   ├── AnalyticsManager.java
    │   ├── Certificate.java
    │   ├── CertificateManager.java
    │   ├── Course.java
    │   ├── CourseManager.java
    │   ├── InsightChart.java
    │   ├── Instructor.java
    │   ├── Lesson.java
    │   ├── LessonsProgress.java
    │   ├── Question.java
    │   ├── Quiz.java
    │   ├── QuizAttempt.java
    │   ├── QuizManager.java
    │   ├── Student.java
    │   ├── User.java
    │   └── UserManager.java
    ├── FrontEnd/
    │   ├── AdminDashboardFrame.java
    │   ├── InstructorDashboardFrame.java
    │   ├── StudentDashboardFrame.java
    │   ├── LoginFrame.java
    │   ├── SignUpFrame.java
    │   ├── CourseForm.java
    │   ├── CourseDetails.java
    │   ├── CourseLessons.java
    │   ├── LessonForm.java
    │   ├── LessonDetails.java
    │   ├── QuizFrame.java
    │   ├── QuestionPanel.java
    │   ├── CertificatesFrame.java
    │   └── CertificateDetails.java
    └── skillforge/
        └── SkillForge.java
```

Each Swing form also has a corresponding `.form` file used by the NetBeans GUI Builder.

## Architecture

The application separates its code into two main layers:

### FrontEnd

The `FrontEnd` package contains Swing windows and panels. It includes authentication screens, role dashboards, course and lesson forms, quiz interfaces, and certificate views.

### BackEnd

The `BackEnd` package contains domain models and managers:

| Class | Responsibility |
|---|---|
| `User` | Base class for application users. |
| `Student` | Stores student enrollments, lesson progress, quiz attempts, and certificates. |
| `Instructor` | Stores courses created by an instructor. |
| `Admin` | Provides course approval and rejection operations. |
| `UserManager` | Loads, saves, registers, authenticates, and retrieves users. |
| `Course` | Represents a course and its lessons, enrollment, instructor, and approval status. |
| `CourseManager` | Handles course storage and course operations. |
| `Lesson` | Represents lesson content and its quiz. |
| `Quiz` / `Question` | Represent quizzes and multiple-choice questions. |
| `QuizManager` | Calculates quiz scores and records attempts. |
| `LessonsProgress` | Tracks scores and completion across course lessons. |
| `Certificate` | Stores certificate identity, student/course references, issue date, and performance. |
| `CertificateManager` | Checks eligibility and creates certificate records. |
| `AnalyticsManager` | Calculates course completion, student performance, and quiz averages. |
| `InsightChart` | Displays analytics using JFreeChart. |

## Requirements

- JDK 21.
- Apache NetBeans recommended.
- Gson library.
- FlatLaf library.
- JFreeChart library (and any transitive dependencies required by the selected version).
- Apache Ant if building outside NetBeans.

## Setup

1. Clone or download the repository.
2. Open the project in NetBeans.
3. Select JDK 21.
4. Resolve the external library references:
   - Gson.
   - FlatLaf.
   - JFreeChart.
5. Remove machine-specific absolute paths from `nbproject/project.properties`.
6. Remove any merge-conflict markers from that file and keep one valid set of properties.
7. Confirm that `courses.json` and `users.json` are in the working directory expected by the application.
8. Clean and build the project.

The current project properties enable Java preview features. If the source or compiler requires them, use the matching JDK 21 preview options consistently at compile and run time. Otherwise, remove the preview flags after confirming the code compiles without them.

## Run

The NetBeans project configuration identifies `FrontEnd.LoginFrame` as the main class.

In NetBeans:

1. Open the SkillForge project.
2. Configure the JDK and required libraries.
3. Set the main class to `FrontEnd.LoginFrame` if it is not already selected.
4. Run the project.

The `skillforge.SkillForge` class currently contains an empty starter `main` method; it is not the configured application entry point.

## Data storage

The project includes:

- `users.json` – user records and role-related data.
- `courses.json` – course records.

The backend uses Gson to load and save JSON. The application also writes generated certificate JSON files using the certificate ID as the filename.

Back up these files before testing operations that modify application data. Do not commit real user information or production credentials.

## Typical workflows

### Student

1. Register or sign in.
2. Browse courses that have been approved.
3. Enroll in a course.
4. Open the course lessons.
5. Read lesson content and attempt the associated quiz.
6. Review scores and course progress.
7. Generate or view a certificate when the completion requirements are met.

### Instructor

1. Sign in with an instructor account.
2. Create a course.
3. Add and manage lessons.
4. Add multiple-choice questions to lesson quizzes.
5. Review course, quiz, and student performance insights.

### Administrator

1. Sign in with an administrator account.
2. Review pending courses.
3. Approve or reject course submissions.
4. Use the available user-management backend operations.

## Completion and scoring rules

The supplied `LessonsProgress` implementation treats a lesson as completed when its recorded score is at least `50.0`. Course progress is calculated as the percentage of lessons meeting that threshold. Certificate generation checks course completion and avoids issuing another certificate for the same student/course pair.

Quiz scores are calculated as:

```text
(score of correct answers / number of questions) × 100
```

## Known limitations and setup cautions

- The NetBeans project properties supplied in the archive contain merge-conflict markers and absolute Windows paths. They must be repaired for a portable build.
- Third-party JAR dependencies are referenced by the project but are not all packaged in a clean, portable dependency layout.
- The `skillforge.SkillForge` main class is an empty template; launch through `FrontEnd.LoginFrame`.
- The backend uses JSON files rather than a database server.
- SHA-256 password hashing is not suitable as a production password-storage scheme without a dedicated password-hashing algorithm and salt.
- The supplied source should be tested for null/empty data and invalid course or user references before production use.
- The project is a desktop learning application; no web deployment or remote API is included.

## Future improvements

- Replace local JSON persistence with a relational database.
- Introduce secure password hashing (Argon2id, bcrypt, or PBKDF2).
- Add automated unit and integration tests.
- Make dependency configuration portable with Maven or Gradle.
- Add input validation and centralized exception handling.
- Add exportable PDF certificates.
- Add richer instructor reports and student progress dashboards.
- Add role-based authorization checks at the service layer.

## License

No license file is included in the supplied repository. Add a license before distributing or accepting external contributions.

## Author

Developed as a Java desktop application project. Add the maintainers' names, GitHub profiles, and contact information here.
