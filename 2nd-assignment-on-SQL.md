# Select all columns from the EMPLOYEES table.# 
       
     desc employees      
      
          select employee_id, first_name, last_name, email, phone_number, hire_date, job_id, salary, commission_pct, manager_id, 

<img width="757" height="297" alt="image" src="https://github.com/user-attachments/assets/71cce86b-4735-4a43-a341-361260a923e3" />
<img width="767" height="426" alt="image" src="https://github.com/user-attachments/assets/09723a59-861b-4cf5-91d5-f4d9fb8e8edd" />


# Retrieve the first and last names of all employees.

    select first_name, last_name from employees;
<img width="732" height="337" alt="image" src="https://github.com/user-attachments/assets/3d2d9db4-9449-460f-b349-fed4d49e2823" />


# Show all employees whose salary greater then 4000 or less then 14000.

      select first_name, salary from employees
      2. where salary > 4000 and salary < 14000;

<img width="592" height="312" alt="image" src="https://github.com/user-attachments/assets/8004d74b-af09-4b0b-a522-8228c6bab297" />

# List employees whose salary is greater than 5000.

   select first_name, last_name, salary from employees
    2 where salary > 5000;

<img width="452" height="812" alt="image" src="https://github.com/user-attachments/assets/12afd4b9-6eec-4163-8cb6-a000a25adfcf" />

# Find employees who work in department 90.

         select first_name, last_name, department_id from employees
         2 where department_id = 90;
<img width="672" height="207" alt="image" src="https://github.com/user-attachments/assets/000c5a56-51a2-48ff-9c19-2a24f64dca42" />

# Display employees whose job_id is 'MAN'.
  
        select first_name, last_name, job_id from employees
        2 where job_id like '%MAN%';
<img width="612" height="412" alt="image" src="https://github.com/user-attachments/assets/7af662a8-1ef4-4b5e-970e-d89dd374f2c2" />

# List employees without department .
    
       select first_name, last_name, department_id from employees
      2 where department_id is null;
<img width="802" height="197" alt="image" src="https://github.com/user-attachments/assets/967e18d0-575c-4f55-85c7-60589d7da377" />

# Show employees with a commission percentage.

            select first_name, last_name, commission_pct from employees
            2 where commission_pct is not null;

<img width="815" height="517" alt="image" src="https://github.com/user-attachments/assets/01004133-53e1-43a9-8fc1-02a6157b2b52" />

# Get employees without a manager.
       
          select first_name, last_name, manager_id from employees
          2 where manager_id is null;
<img width="810" height="525" alt="image" src="https://github.com/user-attachments/assets/44f403f3-07a5-49af-bd29-158d8bc96e42" />

# Retrieve employee names and salaries, PF 10% of salary, HRA 12% of Salary and Total Salary = Salary+HRA-PF.
    
         select first_name, last_name, salary, salary*0.10 pf, salary*0.12 hra, salary+(salary*0.12)-(salary*0.10) "total salary" from employees;

<img width="1155" height="810" alt="image" src="https://github.com/user-attachments/assets/d64d6751-06dc-4e09-8bec-10e496499dca" />

# Select the employees whose last name start with ‘L’.

      select first_name, last_name from employees
      2 where last_name like 'L%';

<img width="726" height="251" alt="image" src="https://github.com/user-attachments/assets/2a488b38-fc76-4324-89fb-07b36c9d9b14" />

# Select job IDs from employees table.
     
         select job_id from employees;

<img width="790" height="376" alt="image" src="https://github.com/user-attachments/assets/32d16ac3-3ddc-468d-816a-6d54649fd02c" />

# Find the employees in department 50.

          select first_name, last_name, department_id from employees
          2 where department_id = 50;
 
<img width="801" height="497" alt="image" src="https://github.com/user-attachments/assets/beffa1a3-639f-47b4-a4fa-4988eea259d6" />


# List employees with first names starting with 'A'.
     
         select first_name, last_name from employees
         2 where first_name like 'A%';

<img width="780" height="407" alt="image" src="https://github.com/user-attachments/assets/f6b1fed0-bcaa-4d59-8200-8fe56fece9e9" />

# Find employees whose names contain the letter 'e'.

           select first_name, last_name from employees
            2 where first_name like '%e%' and last_name like '%e%';
<img width="821" height="521" alt="image" src="https://github.com/user-attachments/assets/242f897a-b52e-4173-b85f-f8c2a61a89d7" />

# Display employees having First Name start with ‘P’ and working in department 80.

            select first_name, department_id from employees
            2 where first_name like 'P%' and department_id = 80;
<img width="777" height="217" alt="image" src="https://github.com/user-attachments/assets/2497c926-8bab-476f-979c-29f76331b7de" />


# Show the full name (first + last name) of each employee.
   
       select first_name ||' '|| last_name "Full Name" from employees;

<img width="837" height="272" alt="image" src="https://github.com/user-attachments/assets/c7836b08-66b8-43b7-97ab-dcd1fbe5de97" />

# List employees where the salary is between 3000 and 6000.

              select first_name, last_name, salary from employees
               2 where salary between 3000 and 6000;
<img width="812" height="515" alt="image" src="https://github.com/user-attachments/assets/a7fcced8-c97b-49e7-be2d-d14e18b48923" />

# Show the employee’s first name who receive a commission.

             select first_name, commission_pct from employees
              2 where commission_pct is not null;

<img width="572" height="810" alt="image" src="https://github.com/user-attachments/assets/52e70071-538f-410c-aec0-bad02cbcf0a6" />

# List employees who don’t receive a commission.

       select first_name, last_name, commission_pct from employees
       2 where commission_pct is null;
<img width="682" height="877" alt="image" src="https://github.com/user-attachments/assets/a8a813b1-19be-44a8-9090-aa238defbc88" />









