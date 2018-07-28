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

<kbd>![m11](https://github.com/N-CP/github/blob/master/migration11.jpg)</kbd>

* In the target Amazon Aurora MySQL database pane, open the context (right-click) menu for the your schema, and choose Apply to database.

<kbd>![m12](https://github.com/N-CP/github/blob/master/migration12.jpg)</kbd>

* At this point, you have successfully used the AWS Schema Conversion Tool to generate a database migration assessment report, and you’ve written the selected schema in the target Amazon Aurora MySQL.

### Step3:- Migrate data from the source to the target using AWS DMS(Database Migration Service)

* Sign in to the AWS Management Console, and select AWS DMS and choose Create Migration.Choose Next to start a database migration from the console's Welcome page.

|Parameter   |	value|
|------------|-------|
|Name	|Type DMSdemo-repserver.|
|Description	|Type a brief description, such as DMS demo replication server.|
|Instance class |Choose dms.t2.medium. This instance class is large enough to migrate a small set of tables.|
|VPC	|Choose DMSDemoVPC, which is the VPC that was created by the CloudFormation stack.|
|Multi-AZ    |	Choose No.|
|Publicly accessible|	Leave this item selected.|


* choose Next.

### Step4:- Create AWS DMS source and target endpoints

* To specify source or target database endpoints using the AWS console
* Specify your connection information for the source Oracle database and the target Amazon Aurora MySQL database. 
* The following table describes the source settings.

|Parameter   |	Value  |
|------------|---------|
|Endpoint Identifier |Type Orasource (the Amazon RDS Oracle endpoint).|
|Source Engine	|Choose oracle.|
|Server name	|Provide the Oracle DB instance name. such as "do1xa4grferti8y.cqiw4tcs0mg7.us-west-2.rds.amazonaws.com".|
|Port|	Type 1521.|
|SSL mode|	Choose None.|
|Username	|Type your username|
|Password	|Provide the password for the Oracle DB instance.|
|SID|	Provide the Oracle database name.|

* The following table describes the target settings.

|Parameter| value |
|---------|-------|
|Endpoint Identifier	|Type Aurtarget (the Amazon Aurora MySQL endpoint).|
|Target Engine|	Choose aurora.|
|Servername	|Provide the Aurora MySQL DB instance name.|
|Port	|Type 3306.|
|SSL mode|	Choose None.|
|Username	|Type your username.|
|Password	|Provide the password for the Aurora MySQL DB instance.|

* The completed page should look like the following:


<kbd>![m13](https://github.com/N-CP/github/blob/master/migration13.jpg)</kbd>

* In order to disable foreign key checks during the initial data load, you must add the following commands to the target Aurora MySQL DB instance. In the Advanced section, shown following, type the following commands for Extra connection attributes: initstmt=SET FOREIGN_KEY_CHECKS=0, autocommit=1


<kbd>![m14](https://github.com/N-CP/github/blob/master/migration14.jpg)</kbd>

* Choose Next.

### Step5:- Create and run your DMS migration task

* On the Create Task page, specify the task options. The following table describes the settings.

|Parameter |	Value|
|----------|---------|
|Task name	|Type migratehrschema.|
|Task description|	Type a description for the task.|
|Source endpoint|	Shows orasource (the Amazon RDS Oracle endpoint).|
|Target endpoint|	Shows aurtarget (the Amazon Aurora MySQL endpoint).|
|Replication instance|	Shows DMSdemo-repserver (the AWS DMS replication instance created in an earlier step).|
|Migration type|	Choose the option Migrate existing data.|
|Start task on create|	Select this option.|

* The page should look like the following:

<kbd>![m15](https://github.com/N-CP/github/blob/master/migration15.jpg)</kbd>

* Under Task Settings, choose Do nothing for Target table preparation mode, because you have already created the tables through Schema Migration Tool. Because this migration doesn't contain any LOBs, you can leave the LOB settings at their defaults.
* Optionally, you can select Enable logging. If you enable logging, you will incur additional Amazon CloudWatch charges for the creation of CloudWatch logs. For this walkthrough, logs are not necessary.


<kbd>![m16](https://github.com/N-CP/github/blob/master/migration16.png)</kbd>

* Leave the Advanced settings at their default values.

* Choose Table mappings, choose Default for Mapping method, and then choose HR for Schema to migrate.

* The completed section should look like the following.

<kbd>![m17](https://github.com/N-CP/github/blob/master/migration17.jpg)</kbd>

* Choose Create task. The task will begin immediately.The Tasks section shows you the status of the migration task.

<kbd>![m18](https://github.com/N-CP/github/blob/master/migration18.png.jpg)</kbd>

### Step6:- To verify your data migration completed successfully

* On the navigation pane, choose Tasks.

* Choose your migration task (migratehrschema).

* Choose the Table statistics tab, shown following.


<kbd>![m19](https://github.com/N-CP/github/blob/master/migration19.png.jpg)</kbd>


* Now you can see your data into mysql database

* Oracle DB data


<kbd>![m20](https://github.com/N-CP/github/blob/master/migration20.png.jpg)</kbd>

* Loaded to mysql


<kbd>![m21](https://github.com/N-CP/github/blob/master/migration21.png.jpg)</kbd>







