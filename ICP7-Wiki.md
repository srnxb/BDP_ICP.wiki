**Problem Statement**

1.List the empID,ename,jobtitle,and hiredate of employee from the employee table.

2.List the name,salary of the employees who are clerks.

3.List the name,job,salary of every employee joined on ‘february18,2000’.

4.List name and annual salary of all the employees.

5.Display employees’ names, salary and manager values of those employees whose 
  salary is 45000 from EMP table using SELECT statement.

**Requirements**

1.Ubuntu 

2.java jdk 1.8 version

3.Python 2.7 version

4.Cassandra

5.Virtual Box

  **Procedure**

1.Install ubuntu on virtual box.

2.Install java jdk 1.8 version.

3.Install python 2.7 version.

4.Create keyspace on the terminal.

5.Open the cqshl and run the cql commands.

**Create Keyspace**

1.create keyspace bigdata with replication={'class':'SimpleStrategy', 'replication_factor':1};

2.create table and insert records into the table.


**Task**

select employee_id,last_name,job_title,hire_date from employees;

![](https://github.com/srnxb/BDP_ICP/blob/master/ICP7/Documentation/ICP7query1.PNG)

select last_name,salary from employees where job_title = 'CLERK';

![](https://github.com/srnxb/BDP_ICP/blob/master/ICP7/Documentation/ICP7query2.PNG)

select last_name,job_title,salary from employees where hire_date = '2000-02-18';

![](https://github.com/srnxb/BDP_ICP/blob/master/ICP7/Documentation/ICP7query3.PNG)

select last_name, salary from employees;

![](https://github.com/srnxb/BDP_ICP/blob/master/ICP7/Documentation/ICP7query4.PNG)

select last_name,salary,manager_id from employees where salary = 45000;

![](https://github.com/srnxb/BDP_ICP/blob/master/ICP7/Documentation/ICP7query5.PNG)

**References:**

Cassandra documentatation : http://cassandra.apache.org/doc/latest/ 

https://docs.datastax.com/en/archived/cassandra/3.0/








