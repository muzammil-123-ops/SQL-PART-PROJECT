# SQL-PART-PROJECT
# College Management System (SQL Project)

A small relational database that manages departments, students, courses and enrollments. It demonstrates table design, data manipulation, table alteration, querying and database maintenance in MySQL.

## Database Structure

Database name: `College_Management`

| Table | Description | Key columns |
|---|---|---|
| `Departments` | Department names and locations | `dept_id` (PK), `dept_name` (unique) |
| `Students` | Student details and marks | `student_id` (PK), `dept_id` (FK) |
| `Courses` | Courses offered | `course_id` (PK), `dept_id` (FK) |
| `Enrollments` | Which student takes which course | `enrollment_id` (PK), `student_id` (FK), `course_id` (FK) |

### Relationships

```mermaid
erDiagram
    Departments ||--o{ Students : has
    Departments |o--o{ Courses : offers
    Students ||--o{ Enrollments : makes
    Courses ||--o{ Enrollments : receives
```

A student can enroll in a given course only once.

## Sample Data

The script first inserts 6 departments, 16 students, 10 courses and 21 enrollments. Later tasks add one student and delete one enrollment.

## Tasks Covered

**Part 1: Data Manipulation**
- Update a student's city and marks
- Update enrollment status
- Delete an enrollment record
- Insert a new student

**Part 2: Table Structure Modification**
- Add an `email` column with a unique constraint
- Change the data type of `age` to `TINYINT`
- Rename `location` to `campus_location`
- Create a backup of the `Students` table

**Part 3: Data Retrieval and Analysis**
- Filter and sort students by marks and gender
- Calculate average marks by department
- Join students, departments and courses
- Use single-row and multi-row subqueries

**Part 4: Database Maintenance**
- Truncate and drop the backup table

## Concepts Used

`CREATE`, `ALTER`, `DROP`, `TRUNCATE`, `INSERT`, `UPDATE`, `DELETE`, `SELECT`, constraints, joins, `GROUP BY`, `HAVING`, window functions and subqueries.

## How to Run

**Requirement:** MySQL 8.0 or later.

1. Clone or download this repository.
2. Open `SQL_PART_PROJECT.sql` in MySQL Workbench or another MySQL client.
3. Run the script from top to bottom.

**Notes**
- The script creates the database, so if `College_Management` already exists, remove or rename it first.
- If MySQL Workbench blocks an `UPDATE` because of safe update mode, turn that mode off under Edit → Preferences → SQL Editor, then reconnect.
- The script mixes `Students` and `students`. On systems where table names are case-sensitive (the Linux default), make the capitalization consistent before running it.

