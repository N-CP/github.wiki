## Migrate AWS Oracle db to AWS MySql Aurora db

Database migrations are challenging, especially for heterogeneous database migrations such as Oracle to Amazon Aurora PostgreSQL, Oracle to Amazon Aurora MySQL, or Microsoft SQL Server to MySQL. The schema structure, data types, and database code of source databases can be quite different from those of the target databases, requiring a schema and code transformation step before the data migration starts.

<kbd>![m1](https://github.com/N-CP/github/blob/master/migration1.png)</kbd>

### Step1:- Connect oracle database to AWS EC2

* Download oracle sqlplus packages as listed below

1.oracle-instantclient12.2-basic-12.2.0.1.0-1.x86_64.rpm

2.oracle-instantclient12.2-sqlplus-12.2.0.1.0-1.x86_64.rpm 

Link- http://www.oracle.com/technetwork/topics/linuxx86-64soft-092277.html

* Install above packages using following command(In root)

        $rpm -ivh oracle-instantclient12.2-basic-12.2.0.1.0-1.x86_64.rpm

        $rpm -ivh oracle-instantclient12.2-sqlplus-12.2.0.1.0-1.x86_64.rpm

* Set oracle home as following in .bash_profile(in root)

        $vi .bash_profile

* Enter the below text

        ORACLE_HOME=/usr/lib/oracle/12.2/client64
	
        PATH=$ORACLE_HOME/bin:$PATH
	
        LD_LIBRARY_PATH=$ORACLE_HOME/lib
	
        export ORACLE_HOME
	
        export LD_LIBRARY_PATH

* Run the .bash_profile using following command

        $. .bash_profile

* Now run following command to connect oracle db from EC2

        $sqlplus "user_name/password@(DESCRIPTION=(ADDRESS=(ONNECT_DATA=(SID=db_name)))"

* Now we are in prompt.We can perform query  in this sql prompt. Once you fire any query after that commit the changes as below.

        SQL>commit;

* Create schema and insert some value into oracle db

### Step2:- Convert the schema using AWS SCT(Schema Conversion Tool)

* Download and install schema conversion tool 

Link- https://docs.aws.amazon.com/SchemaConversionTool/latest/userguide/CHAP_Installing.html#CHAP_Installing.Procedure

* Download oracle jdbc driver and mysql-jdbc-driver

Links –

http://www.java2s.com/Code/Jar/o/Downloadojdbc6jar.htm

http://www.java2s.com/Code/Jar/m/Downloadmysqlconnectorjavajar.htm

* Set the driver path in AWS SCT

Goto  “Settings -> Global Setting -> Drivers

<kbd>![m2](https://github.com/N-CP/github/blob/master/migration2.jpg)</kbd>

* Convert existing database schema from source to target using AWS SCT

* Launch AWS SCT and Choose File, New Project Wizard.

<kbd>![m3](https://github.com/N-CP/github/blob/master/migration3.jpg)</kbd>


* In the wizard, provide a name for the project. Choose Oracle as the source, and choose Next.

<kbd>![m4](https://github.com/N-CP/github/blob/master/migration4.jpg)</kbd>

* Provide the Oracle database connection information. Choose Test Connection to ensure that AWS SCT can connect to the Oracle source successfully. Choose Next. 


<kbd>![m5](https://github.com/N-CP/github/blob/master/migration5.jpg)</kbd>


* Choose the schema to be migrated, and choose Next. 

<kbd>![m6](https://github.com/N-CP/github/blob/master/migration6.jpg)</kbd>


* Next you are presented with a Database Migration Assessment Report that provides insights into the migration challenges for various target database engines. This report can help you understand the challenges and choose a target database most suitable for migration. In this post, we are using Amazon Aurora MySQL as the target engine. You can download the report as needed. Choose Next. 

<kbd>![m7](https://github.com/N-CP/github/blob/master/migration7.jpg)</kbd>

* In the target section, provide the Aurora MySQL cluster information. Choose Test Connection to ensure that AWS SCT can connect to the Aurora target successfully. Choose Finish

<kbd>![m8](https://github.com/N-CP/github/blob/master/migration8.jpg)</kbd>


After the wizard finishes, you are shown the main view with two panes. The left pane is the source Oracle database, and the right is the target Amazon Aurora MySQL database. To generate a more specific and detailed assessment report, open the context (right-click) menu for the your schema in the source, and choose Create Report

<kbd>![m9](https://github.com/N-CP/github/blob/master/migration9.jpg)</kbd>

* AWS SCT is a powerful tool that converts the schema, functions, and stored procedure from the source database to the target database along with action Items.

* In the source Oracle database, open the context (right-click) menu for the your schema, and choose Convert Schema. The selected schema is created in the target Amazon Aurora MySQL database.

<kbd>![m10](https://github.com/N-CP/github/blob/master/migration10.jpg)</kbd>

* In the target Amazon Aurora MySQL database pane, open the context (right-click) menu for the your schema, and choose Apply to database.

<kbd>![m11](https://github.com/N-CP/github/blob/master/migration11.jpg)</kbd>

* At this point, you have successfully used the AWS Schema Conversion Tool to generate a database migration assessment report, and you’ve written the selected schema in the target Amazon Aurora MySQL.

