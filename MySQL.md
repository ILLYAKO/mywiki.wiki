MySQL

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
)
```

Select the table:<br/>
`SELECT * FROM employees;`

Rename the table:<br/>
`RENAME TABLE employees TO workers;`

Delete the table:<br/>
`DROP TABLE yemployees;`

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
https://youtu.be/5OdVJbNCSso?si=XQ2G6UcJ80l6yG9j 21:34