# Operator  

An operator is a reserved word or a character used primarily in an SQL statement's WHERE clause to perform an operation(s), such as comparisons and arithmetic operations. These Operators are used to specify conditions in an SQL statement and to serve as conjunctions for multiple conditions in a statement.

## Arithmetic operators
## Comparison operators
## Logical operators  

**1.  ALL -TRUE if all of the subquery values meet the condition**

Example of ALL Greater Than

First, we must select a subquery values to use in our WHERE clause.

```SQL
SELECT * FROM EMPLOYEES
WHERE SALARY < 2500;
```   
Using the above subquery values we get the following table.

![EmployeesWhereSalariesLessThan2500.png](https://github.com/jims6602/ImageForWiki/blob/main/SQLExamples/EmployeesWhereSalariesLessThan2500.png)

The range of salaries in the above table are 2400 (Landry and Gee), 2200 (Markel and Philtanker), and 2100 (Olson)

GREATER THAN (>) ALL means the value must greater than 2400 in this example. 

```SQL 
SELECT * FROM EMPLOYEES
WHERE SALARY > ALL (SELECT SALARY FROM EMPLOYEES
WHERE SALARY < 2500);
```

The resulting table the salary values are all greater than 2500.

**2. AND - TRUE if all the conditions separated by AND is TRUE**  

Example of AND

```SQL
SELECT * FROM EMPLOYEES
WHERE FIRST_NAME = 'Randall' AND JOB_ID = 'ST_CLERK';
```

**3. ANY - TRUE if any of the subquery values meet the condition**  

Example of ANY

First, we must select a subquery values to use in our WHERE clause.

```SQL
SELECT job_id FROM jobs WHERE min_salary = 4000 
```

The values of the subquery of job_id is (IT_PROG, MK_REP, HR_REP) 

```SQL
SELECT employee_id, first_name,last_name, job_id
  FROM employees
 WHERE job_id = ANY (SELECT job_id FROM jobs WHERE min_salary = 4000 );
```

The resulting table is below.

![Any](https://github.com/jims6602/ImageForWiki/blob/main/SQLExamples/AnyResultTable.png)

## Operators used to negate conditions


