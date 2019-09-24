**NAME**: Rupesh SaiRam

**Class ID**: 7

**Task**: Importing and Exporting MySql Tables to HDFS using sqoop.

Below command is used to start MySql service.

![](https://github.com/RupeshDoddala/BDP_module1/blob/master/ICP5/documentation/p1.PNG?raw=true)

show databases lists the databases in MySql SERVER host. Below is the list of databases where 12 rows are present in the set.

![](https://github.com/RupeshDoddala/BDP_module1/blob/master/ICP5/documentation/p2.PNG?raw=true)

Creating a particular database using create in the command with the name given as databse1

![](https://github.com/RupeshDoddala/BDP_module1/blob/master/ICP5/documentation/p3.PNG?raw=true)

This uses the named database

![](https://github.com/RupeshDoddala/BDP_module1/blob/master/ICP5/documentation/p4.PNG?raw=true)

Creating a table with table name given as employee with certain attributes along with its datatype.

![](https://github.com/RupeshDoddala/BDP_module1/blob/master/ICP5/documentation/p5.PNG?raw=true) 

Later insert the records into the table which is created as shown below.

![](https://github.com/RupeshDoddala/BDP_module1/blob/master/ICP5/documentation/p6.PNG?raw=true)

Importing table to hadoop using sqoop.

![](https://github.com/RupeshDoddala/BDP_module1/blob/master/ICP5/documentation/p7.PNG?raw=true)

![](https://github.com/RupeshDoddala/BDP_module1/blob/master/ICP5/documentation/p8.PNG?raw=true)

![](https://github.com/RupeshDoddala/BDP_module1/blob/master/ICP5/documentation/p9.PNG?raw=true)

fs implies file system includes various shell like commands which interacts with hadoop hdfs. ls implies listing where 3 records are found and listed.

![](https://github.com/RupeshDoddala/BDP_module1/blob/master/ICP5/documentation/p10.PNG?raw=true)

![](https://github.com/RupeshDoddala/BDP_module1/blob/master/ICP5/documentation/p11.PNG?raw=true)

Displaying the table employee

![](https://github.com/RupeshDoddala/BDP_module1/blob/master/ICP5/documentation/p12.PNG?raw=true)

Now we need to import to our target directory using sqoop.

![](https://github.com/RupeshDoddala/BDP_module1/blob/master/ICP5/documentation/p13.PNG?raw=true)

![](https://github.com/RupeshDoddala/BDP_module1/blob/master/ICP5/documentation/p14.PNG?raw=true)

![](https://github.com/RupeshDoddala/BDP_module1/blob/master/ICP5/documentation/p15.PNG?raw=true)

part-m is the file created where out output is visualized. Query describes just the display of that particular file output.

![](https://github.com/RupeshDoddala/BDP_module1/blob/master/ICP5/documentation/p16.PNG?raw=true)

Another table is created for exporting table from hadoop to mySQL.

![](https://github.com/RupeshDoddala/BDP_module1/blob/master/ICP5/documentation/p17.PNG?raw=true)

Below are the screenshots for the export being successfull.

![](https://github.com/RupeshDoddala/BDP_module1/blob/master/ICP5/documentation/p18.PNG?raw=true)

![](https://github.com/RupeshDoddala/BDP_module1/blob/master/ICP5/documentation/p19.PNG?raw=true)

select* displays all the records present in the table which is empl after performing export. 

![](https://github.com/RupeshDoddala/BDP_module1/blob/master/ICP5/documentation/p20.PNG?raw=true)

Task 2: This is almost similar to task 1 where a table is created and named it as employees with certain attributes along with their respective data types. Later we need to export that particular table using sqoop. 


1. hive -f tables-schemas.hql

2. hadoop fs -cat /user/hive/warehouse/employees/employees.txt

3. create table employees(name VARCHAR(120),salary FLOAT,id INT);

4. sqoop export --connect jdbc:mysql://localhost/datab2 --username root --password cloudera --table employees --export-dir /user/hive/warehouse/employees/employees.txt -m 1

5. show tables;

6. select * from employees;

**TASK 3:**

'hive' is the command used since we work from hive for this part.

![](https://github.com/RupeshDoddala/BDP_module1/blob/master/ICP5/documentation/3-1.PNG?raw=true)

describe is used to define the structure of the tables. Here table is named stocks.

![](https://github.com/RupeshDoddala/BDP_module1/blob/master/ICP5/documentation/3-2.PNG?raw=true)

Records are being loaded to the table named stocks from the path where csv file is present.

![](https://github.com/RupeshDoddala/BDP_module1/blob/master/ICP5/documentation/3-3.PNG?raw=true)

LIMIT 10 would return the first 10 rows matching the SELECT criteria.


![](https://github.com/RupeshDoddala/BDP_module1/blob/master/ICP5/documentation/3-4.PNG?raw=true)

Export statements are as below.

![](https://github.com/RupeshDoddala/BDP_module1/blob/master/ICP5/documentation/3-5.PNG?raw=true)

![](https://github.com/RupeshDoddala/BDP_module1/blob/master/ICP5/documentation/3-6.PNG?raw=true)

LIMIT 10 displays the top 10 rows from the stocks data based on the select criteria.

![](https://github.com/RupeshDoddala/BDP_module1/blob/master/ICP5/documentation/3-7.PNG?raw=true)

Computing statistics from the table stocks.

![](https://github.com/RupeshDoddala/BDP_module1/blob/master/ICP5/documentation/3-8.PNG?raw=true)

![](https://github.com/RupeshDoddala/BDP_module1/blob/master/ICP5/documentation/3-9.PNG?raw=true)

Computing Word count on the stocks data where order by is used to sort data either in ascending or descending order.

![](https://github.com/RupeshDoddala/BDP_module1/blob/master/ICP5/documentation/3-13.PNG?raw=true)

![](https://github.com/RupeshDoddala/BDP_module1/blob/master/ICP5/documentation/3-10.PNG?raw=true)

![](https://github.com/RupeshDoddala/BDP_module1/blob/master/ICP5/documentation/3-11.PNG?raw=true)

![](https://github.com/RupeshDoddala/BDP_module1/blob/master/ICP5/documentation/3-12.PNG?raw=true)

Selecting dt of value 5 from the table which we created i.e., stocks in descending order.

![](https://github.com/RupeshDoddala/BDP_module1/blob/master/ICP5/documentation/3-16.PNG?raw=true)


Here is the query output after executing where difference value is  taken and from all the difference value which are greater than certain value is to be taken.

![](https://github.com/RupeshDoddala/BDP_module1/blob/master/ICP5/documentation/3-17.PNG?raw=true)

![](https://github.com/RupeshDoddala/BDP_module1/blob/master/ICP5/documentation/3-18.PNG?raw=true)





