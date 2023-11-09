MySQL

`SHOW DATABASES;`

`CREATE DATABASE myDB;`

`USE myDB;`

`DROP DATABASE myDB;`

Read-only mode:<br/>
`ALTER DATABASE myDB READ ONLY = 1;`

Diable Read-only mode:<br/>
`ALTER DATABASE myDB READ ONLY = 0;`

Create a new table:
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

Select certain data from the table:<br/>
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

Update data in the table
```
UPDATE employees
SET hourly_pay = 10.50,
    hire_date = '2023-01-07'
WHERE employee_id = 6;
```
Update to NULL: <br/>
`UPDATE employees SET hire_date = NULL WHERE employee_id = 6;`

Update all info in the column:<br/>
`UPDATE employees SET hourly_pay = 10.25;`

Delete row:<br/>
`DELETE FROM employees WHERE employee_id = 6;`

Autocommit, commit, rollback<br/>
Default Autocomit is "ON".<br/>
Disable auto-commit (transaction will not be saved automatically):<br/>
`SET AUTOCOMMIT = OFF;`
If we don't want the last transaction, we can rollback last actions:<br/>
`DELETE FROM employees;`<br/>
`ROLLBACK;`<br/>
We should save each transaction manually with:<br/>
`DELETE FROM employees;`<br/>
`COMMIT;`<br/>

Date and time:<br/>
```
CREATE TABLE test(
    my_date DATE,
    my_time TIME,
    my_datetime DATETIME
);
INSERT INTO test
VALUES(CURRENT_DATE(), CURRENT_TIME(), NOW());
```

Data in the column is unique
```
CREATE TABLE products(
    product_id INT,
    product_name VARCHAR(25) UNIQUE,
    price DECIMAL(4, 2)
);
```
Add UNIQUE constraint in the existing table
```
ALTER TABLE products
ADD CONSTRAINT
UNIQUE(product_name);
```
```
INSERT INTO products
VALUES (1, 'hamburger', 3.99),
       (2, 'fries', 1.89),
       (3, 'soda', 1.00),
       (4, 'ice cream', 1.75),
       (5, 'fries', 1.89);
```

NOT NULL constraint
```
CREATE TABLE products(
    product_id INT,
    product_name VARCHAR(25) UNIQUE,
    price DECIMAL(4, 2) NOT NULL
);
```
Modify exist table
```
ALTER TABLE products
MODIFY price DECIMAL(4, 2) NOT NULL;
```

CHECK constraint is used to limit what values can be placed in the column
```
CREATE TABLE employees (
    employee_id INT,
    first_name VARCHAR(50),
    last_name VARCHAR(50),
    hourly_pay DECIMAL(5, 2),
    hire_date DATE,
    CONSTRAINT chk_hourly_pay CHECK(hourly_pay >= 10.00) 
);
```
```
ALTER TABLE employees
ADD CONSTRAINT chk_hourly_pay CHECK(hourly_pay >= 10.00);
```
Delete constraint
```
ALTER TABLE employees
DROP CHECK chk_hourly_pay;
```
Default constraint
```
CREATE TABLE products(
    product_id INT,
    product_name VARCHAR(25),
    price DECIMAL(4, 2) DEFAULT 0
);
```
```
ALTER TABLE products
ALTER price SET DEFAULT 0;
```
```
INSERT INTO products (product_id, product_name)
VALUES (104, "straw"),
       (105, "napkin"),
       (106, "fork");
```

The primary key applies to the column which is NOT NULL and UNIQUE
and used as indistinction. The table has only one PK.
```
CREATE TABLE transactions(
    transaction_id INT PRIMARY KEY,
    amount DECIMAL(5, 2));
```
```
ALTER TABLE transactions
ADD CONSTRAINT PRIMARY KEY(transaction_id);
```

AUTO_INCREMENT constraint, apply to the column as the key.
```
CREATE TABLE transactions (
   transaction_id INT PRIMARY KEY AUTO_INCREMENT,
   amount DECIMAL(5, 2)
);
INSERT INTO transactions (amount)
VALUES (4.99);
```
```
ALTER TABLE transactions
AUTO_INCREMENT = 1000;
```

FOREIGN KEYS as primary key from one table that can be found within a  different table. we establish a link between two tables. it is preventing from destroying the links.
```
DROP TABLE IF EXISTS customers;
CREATE TABLE customers(
    customer_id INT PRIMARY KEY AUTO_INCREMENT,
    first_name VARCHAR(50),
    last_name VARCHAR(50)
);
INSERT INTO customers (first_name, last_name)
VALUES ("Fred", "Fish"),
       ("Larry", "Lobster"),
       ("Bubble", "Bass");
DROP TABLE IF EXISTS transactions;
CREATE TABLE transactions(
    transaction_id INT PRIMARY KEY AUTO_INCREMENT,
    amount DECIMAL(5, 2),
    customer_id INT,
    FOREIGN KEY(customer_id) REFERENCES customers(customer_id)
);
INSERT INTO transactions (amount, customer_id)
VALUES (4.99, 3),
       (2.89, 2),
       (3.38, 3),
       (4.99, 1);
```
Delete Foreign keys:<br/>
`ALTER TABLE transactions DROP FOREIGN KEY transactions_ibfk_1;`

Add a name to the foreign key
```
ALTER TABLE transactions
ADD CONSTRAINT fk_customer_id
FOREIGN KEY(customer_id) REFERENCES customers(customer_id);
```

JOINS (inner, left, right)
```
INSERT INTO transactions (amount, customer_id)
VALUES (1.00, NULL);
INSERT INTO customers (first_name, last_name)
VALUES ('Poppy', 'Puff');
```
Inner Join
```
SELECT *
FROM transactions INNER JOIN customers
ON transactions.customer_id = customers.customer_id;
```
Left Join
```
SELECT *
FROM transactions LEFT JOIN customers
ON transactions.customer_id = customers.customer_id;
```
Right Join
```
SELECT *
FROM transactions RIGHT JOIN customers
ON transactions.customer_id = customers.customer_id;
```

functions:<br/>
`SELECT COUNT(amount) AS count FROM transactions;`<br/>
`SELECT MAX(amount) AS maximum FROM transactions;`<br/>
`SELECT MIN(amount) AS minimum FROM transactions;`<br/>
`SELECT AVG(amount) AS avarege FROM transactions;`<br/>
`SELECT SUM(amount) AS sumFROM transactions;`<br/>
`SELECT CONCAT(first_name, ' ', last_name) as full_name FROM employees;`<br/>


AND, OR, NOT, BETWEEN check more than one condition
```
SELECT * FROM employees
WHERE hire_date < '2023-01-05' AND job = 'cook';
SELECT * FROM employees
WHERE job = 'cook' OR job = 'cashier';
SELECT * FROM employees
WHERE NOT job = 'manager' AND NOT job = 'asst. manager';
SELECT * FROM employees
WHERE hire_date BETWEEN '2023-01-04' AND '2023-01-07';







