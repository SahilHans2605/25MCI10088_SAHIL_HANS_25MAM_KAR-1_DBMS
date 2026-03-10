# 25MCI10088_SAHIL_HANS_25MAM_KAR-1_DBMS

#code structure
CREATE TABLE Employees (
    emp_id INT PRIMARY KEY,
    emp_name VARCHAR(50),
    manager_id INT,
    department VARCHAR(50),
    salary INT
);
INSERT INTO Employees VALUES
(1, 'Amit', NULL, 'Management', 120000),
(2, 'Ravi', 1, 'Engineering', 80000),
(3, 'Neha', 1, 'Engineering', 82000),
(4, 'Karan', 2, 'Engineering', 60000),
(5, 'Simran', 2, 'Engineering', 62000),
(6, 'Pooja', 3, 'Engineering', 61000),
(7, 'Rahul', 3, 'Engineering', 64000),
(8, 'Arjun', 1, 'HR', 70000);
<img width="571" height="233" alt="image" src="https://github.com/user-attachments/assets/69e4f248-4e60-4e62-9a62-dfaaf202b195" />

#Q1
SELECT e1.manager_id, e1.emp_name AS employee_1, e2.emp_name AS employee_2
FROM Employees e1
JOIN Employees e2  ON e1.manager_id = e2.manager_id
WHERE e1.manager_id IS NOT NULL
AND e1.emp_id < e2.emp_id;
<img width="430" height="167" alt="image" src="https://github.com/user-attachments/assets/0b02b8b0-b5d9-4662-966f-618fdcef8acc" />


#Q2
select emp_id,emp_name,max(salary) from Employees where salary<(select max(salary) from Employees) group by emp_id order by salary desc limit 1
<img width="337" height="63" alt="image" src="https://github.com/user-attachments/assets/7cb2e76a-2b90-46da-b41a-9b74d45dbb65" />

