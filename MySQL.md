MySQL

`SHOW DATABASES;`

`CREATE DATABASE myDB;`

`USE myDB;`

`DROP DATABASE myDB;`

Read-only mode:<br/>
`ALTER DATABASE myDB READ ONLY = 1;`

Diable Read-only mode:<br/>
`ALTER DATABASE myDB READ ONLY = 0;`

Create new table:
```
CREATE TABLE employees (
    employee_id INT,
    first_name VARCHAR(50),
    last_name VARCHAR(50),
    hourly_pay DECIMAL(5, 2),
    hire_date DATE
);
```

Select the table:<br/>
`SELECT * FROM employees;`

Rename the table:<br/>
`RENAME TABLE employees TO workers;`

Delete the table:<br/>
`DROP TABLE workers;`

Change the table (add):<br/>
```
ALTER TABLE employees
ADD phone_number VARCHAR(15);
```

Change the table (change column name):<br/>
```
ALTER TABLE employees
RENAME COLUMN phone_number TO email;
```

Change the table (change column description):<br/>
```
ALTER TABLE employees
MODIFY COLUMN email VARCHAR(100);
```

Change the table (change column position):<br/>
```
ALTER TABLE employees
MODIFY email VARCHAR(100)
AFTER last_name;
```
Put the column in the first position
```
ALTER TABLE employees
MODIFY email VARCHAR(100)
FIRST;
```
Delete the column
```
ALTER TABLE employees
DROP COLUMN email;
```
Add one row with all columns to the table
```
INSERT INTO employees
VALUES (1, 'Eugene', 'Krabs', 25.50, '2023-01-02');
```
Add many rows with all columns to the table
```
INSERT INTO employees
VALUES (2, 'Squidward', 'Tentacles', 15.00, '2023-01-03'),
       (3, 'Spongebob', 'Squarepants', 12.50, '2023-01-04'),
       (4, 'Pataric', 'Star', 12.5, '2023-01-05'),
       (5, 'Sandy', 'Cheeks', 17.25, '2023-01-06');
```
Add one row with limited columns
```
INSERT INTO employees (employee_id, first_name, last_name)
VALUES (6, 'Sheldon', 'Plankton');
```
Select data<br/>
Select all data:<br/>
`SELECT * FROM employees;`

Select certain data from table:<br/>
`SELECT first_name, last_name FROM employees;`

Select data with conditions:<br/>
```
SELECT * FROM employees WHERE employee_id = 1;
SELECT * FROM employees WHERE hourly_pay >= 15;
SELECT * FROM employees WHERE hire_date <= '2023-01-03';
SELECT * FROM employees WHERE employee_id != 1;
SELECT * FROM employees WHERE hire_date IS NULL;
SELECT * FROM employees WHERE hire_date IS NOT NULL;
```

Update data table
```
UPDATE employees
SET hourly_pay = 10.50,
    hire_date = '2023-01-07'
WHERE employee_id = 6;
```
Update to NULL: <br/>
`UPDATE employees SET hire_date = NULL WHERE employee_id = 6;`



