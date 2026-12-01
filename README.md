# Play & Learn

![PHP 8](https://img.shields.io/badge/PHP-8.x-777BB4?logo=php&logoColor=white)
![MySQL 8](https://img.shields.io/badge/MySQL-8.0-4479A1?logo=mysql&logoColor=white)
![Bootstrap 5.3](https://img.shields.io/badge/Bootstrap-5.3.3-7952B3?logo=bootstrap&logoColor=white)
![jQuery 3.7.1](https://img.shields.io/badge/jQuery-3.7.1-0769AD?logo=jquery&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)

A beginner-friendly learning site where students work through programming courses one lesson at a
time, take quizzes, and play short review games, while parents follow their children's progress and
admins manage the course content.

Built as the ICS499 capstone project by Group 7 & 8. The site ships with two courses, **Python 101**
and **Java 101**, each with ten lessons, a quiz per lesson and one game per lesson.

## Table of contents

- [Features](#features)
- [Tech stack](#tech-stack)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Usage](#usage)
- [How the lesson flow works](#how-the-lesson-flow-works)
- [Project structure](#project-structure)
- [API reference](#api-reference)
- [Game data](#game-data)
- [Limitations and known issues](#limitations-and-known-issues)
- [Contributing](#contributing)
- [Team](#team)
- [License](#license)

## Features

**Students**
- Follow each course in order: lesson, then quiz, then the next lesson, then its quiz.
- Pass a quiz (60% or higher) to complete the lesson and unlock the next one.
- Revisit any finished lesson from the syllabus (Completed / In progress / Locked) and practise
  passed quizzes. Practice runs are graded but never saved, so scores and progress are not overwritten.
- Instant per-question feedback in quizzes, with explanations.
- One game per lesson: **Match the Output** or **Memory Match**.
- Dashboard and Progress page with charts, scores, time spent and messages from parents and admins.

**Parents**
- See the progress, quiz results and game scores of each linked child.
- Send encouragement messages to a linked child.

**Admins**
- Create, edit and delete lessons, quizzes, questions and answer options, and one game per lesson.
- Manage students, parents and parent-to-child links.
- Review every student's progress and send feedback.

**Under the hood**
- Quizzes are graded on the server and the correct answers are never sent to the browser.
- Lock rules are enforced by the API (HTTP 403), not just hidden in the interface.

## Tech stack

| Layer | Technology |
| --- | --- |
| Frontend | HTML, CSS, JavaScript, jQuery 3.7.1, Bootstrap 5.3.3 (loaded from a CDN) |
| Backend | PHP 8 with PDO, session-based login |
| Database | MySQL 8.0 |

## Prerequisites

- **PHP 8.0 or newer** with the `pdo_mysql` extension enabled
- **MySQL 8.0 or newer.** The database file uses the `utf8mb4_0900_ai_ci` collation, which MySQL 5.7
  and MariaDB do not support.
- **Git**
- An internet connection when browsing the site, because Bootstrap, jQuery and the fonts load from a CDN

On Windows, add the PHP and MySQL `bin` folders to your PATH (Environment Variables > User variables >
Path), then open a **new** terminal. PATH changes do not apply to windows that were already open.

Check that everything is available:

```
php -v
php -m | findstr pdo_mysql      (Windows)   or   php -m | grep pdo_mysql
mysql --version
```

## Installation

1. **Clone the repository**

   ```
   git clone <repository-url>
   cd play-learn-main
   ```

2. **Load the database.** `database/databaseFinal.sql` is a complete export that creates the
   `play_and_learn` database, every table, all course content and demo accounts:

   ```
   mysql -u root -p < database/databaseFinal.sql
   ```

   > **Warning:** the file runs `DROP TABLE IF EXISTS` on each table. Only run it on a database you
   > are happy to overwrite, such as a fresh local install.

3. **Set your database password.** Open `config/db.php` and set `DB_PASS` to your local MySQL
   password (change `DB_USER`, `DB_HOST` or `DB_NAME` too if yours differ).

   > **Never commit `config/db.php` with a real password in it.** The file in the repository must
   > keep its placeholder value. Exclude the file from your commits unless you are deliberately
   > changing it.

4. **Start the development server from the repository root:**

   ```
   php -S localhost:8000
   ```

   Keep that terminal visible. PHP fatal errors are printed there even when the browser only shows
   a blank page.

The site must be served from the repository root, because the frontend calls the API with
root-relative paths such as `/api/get_quiz.php`.

## Usage

Open `http://localhost:8000/login.php` and sign in.

| Role | Example account | Lands on |
| --- | --- | --- |
| Admin | `admin@test.com` | `/admin/index.php` |
| Student | `student@test.com`, `maria.g@test.com`, `kevin.n@test.com`, `aisha.b@test.com` | `/student/dashboard.php` |
| Parent | `parent@test.com`, `robert.g@test.com`, `diane.n@test.com`, `brian.b@test.com` | `/parent/dashboard.php` |

Passwords are not stored in the repository. Ask a teammate for them, or create your own users from
**Admin > Users**. Use the **Log out** button in the top-right corner to end a session.

### What the demo data contains

- `admin@test.com`, `student@test.com` and `parent@test.com` are the plain test accounts; the test
  student has only a few attempts.
- Maria, Kevin and Aisha are students at different stages of the courses (Maria is furthest along,
  Aisha has just started). Robert is linked to Maria, Diane to Kevin and Brian to Aisha, so each parent
  dashboard has a child to show.

### A typical walkthrough

1. **Student:** open the syllabus, read lesson 1, take its quiz and pass it, play the lesson's game,
   then continue to lesson 2.
2. **Parent:** log in and check the child's progress and charts, then send a message.
3. **Admin:** go to **Courses**, open a lesson, and edit its quiz questions or add a game. Use
   **Students** and **Family links** to manage who can see whom.

### Verifying that a quiz was saved

```sql
SELECT * FROM quiz_attempts  ORDER BY attempt_id DESC LIMIT 3;
SELECT * FROM quiz_responses ORDER BY response_id DESC LIMIT 5;
```

## How the lesson flow works

- A lesson is **complete** when the student passes every quiz in that lesson that has at least one
  question. A lesson with no playable quiz has a **Mark lesson complete** button instead.
- A lesson is **locked** until every earlier lesson in its course (by *Order*, then id) is complete.
  Set `PL_LOCK_FUTURE_LESSONS` to `false` in `includes/progress.php` to open everything.
- The pass mark is `PL_PASS_PERCENT` (60) in the same file.
- Quizzes and games in a locked lesson are locked too.
- A quiz that has already been passed is **practice**: `save_quiz_score.php` grades it and returns
  `practice: true` without writing anything.
- Admins control the order with the lesson's *Order* number. Editing a question updates its existing
  options in place, so past answers stay linked. Removing an option removes the answers that picked it.

## Project structure

```
admin/          Admin pages (lessons, quizzes, questions, games, students, users, family links)
api/            JSON endpoints (api/admin/ for admin-only actions)
assets/css/     Stylesheets
assets/js/      Frontend modules; pl-api.js is the only place that talks to the server
config/db.php   PDO connection (keep the placeholder password in commits)
database/       databaseFinal.sql: full schema, content and demo data
includes/       Shared PHP: auth, API helpers, progress rules, scoring, headers and footer
parent/         Parent dashboard
student/        Student pages (dashboard, syllabus, lesson, quiz, game, progress)
login.php       Sign-in page
logout.php      Ends the session
```

## API reference

All endpoints return JSON. Errors look like `{"ok": false, "error": "..."}` with a 4xx or 5xx status.
The user always comes from the session, never from the request.

| Endpoint | Method | Who | What it does |
| --- | --- | --- | --- |
| `/api/get_quiz.php?quiz_id=N` | GET | student | Quiz with questions and options (never `is_correct`), plus `passed`. 403 if the lesson is locked. |
| `/api/save_quiz_score.php` | POST | student | `{quizId, timeSpentSeconds, answers[]}` returns the graded result with `passed`, `practice`, `lesson_completed`, `results[]`. |
| `/api/get_game.php?lesson_id=N&type=T` | GET | student | The lesson's game. 404 if there is no game or `type` does not match; 403 if locked. |
| `/api/save_game_score.php` | POST | student | `{lesson_id, score, max_score, time_spent_seconds}`. The server checks `max_score` equals pairs x 50 and `0 <= score <= max_score`. |
| `/api/save_lesson_progress.php` | POST | student | `{lesson_id}`: completes a lesson that has no quiz. |
| `/api/get_progress.php[?student_id=N]` | GET | student / parent / admin | Totals, chart data, courses and game scores. Parents only for linked children. |
| `/api/get_feedback.php[?student_id=N]` | GET | student / parent / admin | Messages, newest first. |
| `/api/mark_feedback_read.php` | POST | student | `{message_id}`. |
| `/api/send_feedback.php` | POST | parent / admin | `{student_id, body}` (1 to 2000 characters). Parents only to their own children. |
| `/api/get_children.php` | GET | parent | Linked children with summaries. |
| `/api/admin/get_students_overview.php` | GET | admin | Every student with stats and parents. |
| `/api/admin/get_users.php?role=student\|parent` | GET | admin | Users with their links. |
| `/api/admin/create_user.php` | POST | admin | `{role, first_name, last_name, email, password}`. Hashed; 409 on a duplicate email. |
| `/api/admin/delete_user.php` | POST | admin | `{user_id}`; students and parents only. |
| `/api/admin/add_link.php`, `remove_link.php` | POST | admin | `{parent_id, student_id}`. |
| `/api/get_java_lessons.php` | GET | anyone | Java 101 lessons (legacy, unused). |

## Game data

A lesson's game lives in `lessons.game_type` and `lessons.game_data` (JSON) and is edited in
**Admin > Courses > lesson > Add game**. Match the Output pairs are `{code, output}`; Memory Match pairs
are `{a, b}`. Each game needs 2 to 12 pairs.

To add a new game type: register it in `includes/games.php`, write an engine in `assets/js/game-*.js`,
and add a label in `includes/scores.php`.

## Limitations and known issues

- **No course enrollment.** There is no student-to-course table, so every student sees every course
  through the dashboard switcher.
- **Courses are read-only in Admin.** Admins can manage lessons, quizzes, questions and games, but
  cannot create or delete whole courses.
- **No password reset or self-registration.** Accounts are created by an admin.
- **No CSRF protection** on the admin forms. Add tokens before any real deployment.
- **Deleting a lesson cascades** to its quizzes, questions and every student's scores for them. The
  confirmation dialog does not show how many records will go.
- **`database/databaseFinal.sql` is a full database export.** It contains the demo accounts' password
  hashes and sample progress, and it drops existing tables when loaded. It is meant for local
  development and demos, not production.
- **MySQL 8 only,** because of the collation used in the export.
- **Local, development-grade setup.** The database user is `root`, errors are printed to the page, and the
  PHP built-in server is not meant for production.
- **Needs internet access** for the Bootstrap and jQuery files loaded from a CDN.
- `api/get_java_lessons.php` is not used by any page and returns `success` instead of `ok`.
- Tested with scripted API and browser checks against SQLite stand-ins; run the click-through on real
  MySQL before a demo.

## Contributing

1. Create a branch for each feature (`git checkout -b feature/short-name`).
2. Open a pull request into `main`. **Never push directly to `main`.**
3. Do not include `config/db.php` in commits.
4. Keep edits small and avoid reformatting files you are not changing.
5. Do not edit the `getQuiz`, `saveQuizScore`, `getGameData` and `saveGameScore` methods in
   `assets/js/pl-api.js` without agreeing it with the team first.

If PHP is run on Windows without the `mbstring` extension, avoid `mb_*` functions and use the helpers in
`includes/text.php` instead.

## Team

| Area | Member |
| --- | --- |
| Frontend and database | Nilah Davis |
| Backend | Euodia Goffa |

## License

Released under the [MIT License](LICENSE).
