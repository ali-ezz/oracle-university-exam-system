# Oracle University Exam System

An Oracle SQL and PL/SQL team project that models course registration, exam results, academic warnings and auditing for a university.

Team project. This repository is a fork of [Ahmedbakr78/University-Exam-Management-System-Oracle](https://github.com/Ahmedbakr78/University-Exam-Management-System-Oracle).

## Data model

The eight tables created by `03_USER1_CREATE_TABLES.sql` in the `USER1` schema. The diagram is drawn from the `CREATE TABLE` statements.

```mermaid
erDiagram
    Professors |o--o{ Courses : teaches
    Courses |o--o{ Courses : "is prerequisite of"
    Students ||--o{ Register : makes
    Courses ||--o{ Register : "is taken in"
    Courses ||--o{ Exams : has
    Register ||--o{ ExamResults : receives
    Students ||--o{ Warnings : gets

    Professors {
        NUMBER id PK
        VARCHAR2 name
        VARCHAR2 department
    }
    Courses {
        NUMBER id PK
        VARCHAR2 name
        NUMBER professor_id FK
        NUMBER credit_hours "1 to 6"
        NUMBER prerequisite_course_id FK
    }
    Students {
        NUMBER id PK
        VARCHAR2 name
        VARCHAR2 academic_status "Active, Suspended, Graduated"
        NUMBER total_credits
    }
    Register {
        NUMBER id PK
        NUMBER student_id FK "unique with course_id"
        NUMBER course_id FK
    }
    Exams {
        NUMBER id PK
        NUMBER course_id FK
        DATE exam_date
        VARCHAR2 exam_type "Midterm, Final, Quiz"
    }
    ExamResults {
        NUMBER id PK
        NUMBER registration_id FK
        NUMBER score "0 to 100"
        VARCHAR2 grade
        VARCHAR2 status "Pass, Fail"
    }
    Warnings {
        NUMBER id PK
        NUMBER student_id FK
        VARCHAR2 warning_reason
        DATE warning_date
    }
    AuditTrail {
        NUMBER id PK
        VARCHAR2 table_name
        VARCHAR2 operation
        VARCHAR2 old_data
        VARCHAR2 new_data
        TIMESTAMP timestamp
    }
```

`AuditTrail` has no foreign keys. The other scripts also create `DBUserCreationLog`, `GradeUpdaters` and `BlockingSessionsLog` (in `MANAGER_ADMIN`) and `BlockingDemo` (in `USER1`).

## Features

- Creates an administrator account and two working accounts, and logs the creation of the working accounts.
- A trigger blocks registration when the prerequisite course has not been passed.
- `calculate_grade` turns a score into a letter grade (A to D pass, F fail).
- `issue_warnings_for_failures` warns students with two or more failed results.
- `suspend_students_with_warnings` suspends active students with three or more warnings.
- `calculate_gpa` computes a credit-weighted GPA.
- Triggers record registration inserts and deletes in `AuditTrail`; the suspension procedure records status changes there too.
- A trigger allows only listed users to change grades.
- Procedures print a course performance report and the exam schedule.
- `update_multiple_grades` updates a comma-separated list of exam result IDs and rolls back if one is invalid.
- A script demonstrating blocking and waiting sessions.

## Setup and run

You need an Oracle Database, SQL*Plus (or a compatible client) and access to a `SYSDBA` account.

> **Warning:** use a disposable database. Script 01 kills the sessions of, and drops, any existing `MANAGER_ADMIN`, `USER1` and `USER2` accounts with all their objects. It also grants the `DBA` role to `MANAGER_ADMIN`.

```bash
git clone https://github.com/ali-ezz/oracle-university-exam-system.git
cd oracle-university-exam-system
```

Start `sqlplus /nolog` in that folder and run the scripts in order. Replace `ORCL` with your connect identifier. SQL*Plus asks for each password.

```sql
CONNECT sys@ORCL AS SYSDBA
@01_SYS_CREATE_MANAGER.sql

CONNECT manager_admin@ORCL
@02_MANAGER_CREATE_USERS.sql

CONNECT user1@ORCL
@03_USER1_CREATE_TABLES.sql

CONNECT user2@ORCL
@04_USER2_INSERT_DATA.sql

CONNECT manager_admin@ORCL
@05_MANAGER_PLSQL_FEATURES.sql
@06_TESTING_ALL_FEATURES.sql
@07_BLOCKER_WAITING_DEMO.sql
```

To see one session actually block another, follow the two-window steps that script 07 prints.

### Demo passwords

The account passwords written in scripts 01 and 02 (repeated in comments and messages in other scripts) and in `.env.example` are classroom demo values. Change them before any real use. `.env.example` is a reference only; the SQL scripts do not read it.

## What was checked

The README and diagram were compared with the SQL source. **The scripts were not run here**, so neither the deployment nor the tests in script 06 are verified.

## Limitations

- `MANAGER_ADMIN` receives the `DBA` role and broad `ANY` privileges, which is far more than least privilege.
- Passwords are hard-coded in the scripts.
- There is no application or user interface; everything runs from a SQL client.
- Some checks in script 06, such as an unauthorised grade update, are described as manual steps.

## Project structure

```text
01_SYS_CREATE_MANAGER.sql        administrator account (run as SYSDBA)
02_MANAGER_CREATE_USERS.sql      USER1, USER2, creation log, grade updaters
03_USER1_CREATE_TABLES.sql       tables and grants
04_USER2_INSERT_DATA.sql         sample data
05_MANAGER_PLSQL_FEATURES.sql    triggers, functions, procedures
06_TESTING_ALL_FEATURES.sql      feature tests
07_BLOCKER_WAITING_DEMO.sql      blocking and waiting demo
.env.example                     connection placeholders
```

## Team

Team project. Members, from the commit history:

- [Ahmedbakr78](https://github.com/Ahmedbakr78)
- Ali Alyan ([ali-ezz](https://github.com/ali-ezz))

## License

[GNU Affero General Public License v3.0](LICENSE), the license of the parent repository.
