# Sample Student Database

The following SQL creates a `students` table and inserts five fictional sample records. The email addresses use the reserved `example.com` domain.

```sql
CREATE TABLE students (
    student_id INTEGER PRIMARY KEY,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    email VARCHAR(100) NOT NULL UNIQUE,
    program VARCHAR(100) NOT NULL,
    enrollment_year INTEGER NOT NULL
);

INSERT INTO students (student_id, first_name, last_name, email, program, enrollment_year)
VALUES
    (1, 'Aarav', 'Shah', 'aarav.shah@example.com', 'Computer Science', 2024),
    (2, 'Maya', 'Patel', 'maya.patel@example.com', 'Information Technology', 2023),
    (3, 'Rohan', 'Mehta', 'rohan.mehta@example.com', 'Electronics Engineering', 2024),
    (4, 'Anaya', 'Desai', 'anaya.desai@example.com', 'Computer Science', 2022),
    (5, 'Ishaan', 'Joshi', 'ishaan.joshi@example.com', 'Data Science', 2025);
```
