# Enrollment Backend Structure Analysis

## Purpose

This analysis looks at the current student enrollment backend before refactoring. The goal is to find where the code mixes database logic, service logic, validation, and runner/test logic. The code works, but it is written in one procedural file, so some functions are doing more than one job.

## Structural Issues Table

| Area / Function | Current Design Issue | Why This Can Hurt Maintainability | Future Design Direction |
|---|---|---|---|
| `DB_PATH`, `SNAPSHOT_PATH`, statuses, `CURRENT_STUDENT` | These are global values used in different parts of the file. | If paths, statuses, or student info need to change later, many functions may depend on the same global values. | Move these to a constants/config section. |
| `AVAILABLE_COURSE_KEYS` | Course key data is hardcoded in the backend file. | This is okay for practice, but it would not scale well if more courses or keys were added later. | Keep as sample/config data for now, but separate it from service logic. |
| `connect` | Opens the SQLite database connection using the global database path. | It is database logic, but it should be grouped with the other database methods. | Move to a database class. |
| `create_tables` | Creates the database tables in the same file as the student actions. | Schema setup can clutter the file if the project grows. | Move to a database class. |
| `seed_sample_data` | Inserts sample course and enrollment data. | It mixes database setup with hardcoded sample data. | Keep in the database/setup layer. |
| `get_available_course_keys` | Runs a SQL query to return available enrollment keys. | This is mostly clean, but it should be grouped with other database queries. | Move to a database class. |
| `get_course_by_key` | Looks up a course by key, but also handles some input cleanup. | It slightly mixes database lookup with service-level validation. | Split key validation/cleanup into the service layer and SQL lookup into the database layer. |
| `get_student_enrollments` | Gets active enrollments for a student. | It is mostly database logic, but “active enrollment” depends on a status rule. | Keep the SQL in the database class and let the service layer handle meaning. |
| `get_student_enrollment_history` | Gets all enrollment records for a student. | This is mostly database work, but it should be grouped with other database methods. | Move to a database class. |
| `enroll_with_key` | Validates input, checks the key, looks up the course, checks old records, inserts/updates data, and returns a result. | This is the most mixed function, so it would be hard to change or test later. | Split between database class and service class. |
| `soft_unenroll_student` | Updates a record’s status instead of deleting it. | The update is database work, but the choice to soft unenroll is a business rule. | Service should decide the rule, and database should perform the update. |
| `get_student_summary` | Counts enrollment history and creates summary information. | This interprets data instead of just retrieving it, so it belongs outside the database layer. | Move to a service class. |
| `get_all_enrollment_records` | Gets all enrollment records for the JSON snapshot. | This is database query logic and should stay with other SQL methods. | Move to a database class. |
| `export_database_snapshot` | Gets data, formats it, and writes it to JSON. | It mixes database calls, global state, and file export logic. | Keep export logic separate from database and service rules. |
| SQLite `SELECT`, `INSERT`, `UPDATE` statements | SQL statements are spread across different functions. | Scattered SQL makes the code harder to update if the database changes. | Centralize SQL in a database class. |
| `main` runner / top-level test flow | Runs setup, enrollment tests, summaries, and snapshot export. | This is useful for testing, but it should not hold the main app logic. | Keep it as a small runner that calls the database and service classes. |

## Most Important Findings

The biggest issue is that the backend mixes too many responsibilities in one file. Some functions are clearly database functions, but others combine SQL with business rules.

The highest priority function to refactor is `enroll_with_key` because it does validation, course lookup, enrollment decisions, database inserts/updates, and result handling all in one place. `soft_unenroll_student` is also important because it combines a student action with a direct SQL update.

The code should eventually be split into a database class and a service class. The database class should handle SQLite connections, tables, queries, inserts, and updates. The service class should handle enrollment rules, validation, soft unenrollment decisions, reactivating enrollments, and student summaries.

The JSON snapshot export should stay because it is part of the assignment, but the export logic should be separate from the main enrollment rules. The main runner should stay simple and only test the workflow.

## Reflection

My method map helped me see that the code is not wrong, but the structure could be cleaner. Separating database work from service rules would make the backend easier to understand, easier to test, and easier to connect to the Streamlit UI in the next session.