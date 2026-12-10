# PostgreSQL Notes
## Stored Procedure
- What:
  - It is a pre-written block of SQL or procedural code (like PL/pgSQL) saved directly in the database server to execute complex operations and manage transactions
- How:
```sql
CREATE OR REPLACE PROCEDURE procedure_name(parameter_name data_type)
LANGUAGE plpgsql
AS $$
BEGIN
    -- SQL statements and procedural logic
END;
$$;
```
- Ex:
<img width="300" height="247" alt="image" src="https://github.com/user-attachments/assets/c0e1b83a-84a1-40c8-99f2-a7b805af7711" />  

```sql
CREATE OR REPLACE PROCEDURE update_cust_name_procedure(cust_idx INTEGER, cust_nm VARCHAR(100))
LANGUAGE plpgsql
AS $$
BEGIN
UPDATE customers 
SET cust_name=cust_nm
WHERE cust_id=cust_idx;
END;
$$;

CALL update_cust_name_procedure(101, 'Raju');
```
## User Defined Function
- What:
  - A custom, reusable database routine to encapsulate specific SQL or procedural logic (PL/pgSQL),
    accept input parameters, perform operations directly inside the database, and return a single value, a table of rows, or VOID
- How:
```sql
CREATE [OR REPLACE] FUNCTION function_name(param1 TYPE, param2 TYPE)
RETURNS return_type
LANGUAGE plpgsql
AS $$
DECLARE
    -- optional local variables
BEGIN
    -- function logic
    RETURN value;
END;
$$;
```
- Ex:  
<img width="655" height="72" alt="image" src="https://github.com/user-attachments/assets/55cc120d-6d02-4ec8-a056-623a217f49ac" />

```sql
CREATE OR REPLACE FUNCTION dept_max_sal_emp1(dept_name VARCHAR(50))
RETURNS TABLE(fname VARCHAR, lname VARCHAR, email VARCHAR, dept VARCHAR, salary NUMERIC)
AS $$
BEGIN
RETURN QUERY
select e.fname, e.lname, e.email, e.dept, e.salary from employee e where e.dept=dept_name and e.salary = (select max(emp.salary) from employee emp where emp.dept=dept_name);
END;
$$ LANGUAGE plpgsql;

select * from dept_max_sal_emp1('IT');
```





