# Apply Filters to SQL Queries – Security Investigation

## Project Overview
As part of the Google Cybersecurity Professional Certificate, I used SQL queries to investigate login activity and retrieve employee information relevant to security tasks. I practised using SQL filters to identify suspicious login attempts and select employee devices that required security updates.

## Tasks Completed

### 1. Retrieve After-Hours Failed Login Attempts
- Used the `WHERE` clause with `AND` to filter login attempts.
- Identified unsuccessful login attempts that occurred after 18:00.
- Focused on login activity that could require further investigation.

```sql
SELECT *
FROM log_in_attempts
WHERE login_time > '18:00' AND success = FALSE;
```

### 2. Retrieve Login Attempts on Specific Dates
- Used the `OR` operator to retrieve login activity from 8 and 9 May 2022.
- Filtered the data using the `login_date` column.

```sql
SELECT *
FROM log_in_attempts
WHERE login_date = '2022-05-09'
   OR login_date = '2022-05-08';
```

### 3. Retrieve Login Attempts Outside Mexico
- Used `NOT` and `LIKE` to filter login attempts from countries other than Mexico.
- Used the `MEX%` pattern to account for country entries represented as `MEX` and `MEXICO`.

```sql
SELECT *
FROM log_in_attempts
WHERE NOT country LIKE 'MEX%';
```

### 4. Retrieve Employees in Marketing
- Retrieved employee information from the Marketing department in the East building.
- Used `AND` to combine department and office conditions.
- Used `LIKE` with `East%` to match offices within the East building.

```sql
SELECT *
FROM employees
WHERE department = 'Marketing'
  AND office LIKE 'East%';
```

### 5. Retrieve Employees in Finance or Sales
- Used `OR` to retrieve employees belonging to either the Finance or Sales department.

```sql
SELECT *
FROM employees
WHERE department = 'Finance'
   OR department = 'Sales';
```

### 6. Retrieve Employees Not in IT
- Used `NOT` to retrieve employees outside the Information Technology department.

```sql
SELECT *
FROM employees
WHERE NOT department = 'Information Technology';
```

## SQL Skills Practised
- `SELECT`
- `WHERE`
- `AND`
- `OR`
- `NOT`
- `LIKE`
- Wildcards (`%`)
- Filtering login records
- Retrieving employee and device information

## What I Learned
This exercise helped me practise using SQL to filter data for security-related tasks. I learned how to combine conditions using logical operators, search for patterns with `LIKE`, and retrieve specific records from different tables. These techniques can help security teams review login activity and identify relevant employee or device information.

## Disclaimer
This project was completed as part of the Google Cybersecurity Professional Certificate using a guided learning exercise and its provided dataset. It represents a learning activity rather than an independent investigation of a real organisation.
