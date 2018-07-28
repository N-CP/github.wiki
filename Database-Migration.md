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

<kbd>![m1](https://github.com/N-CP/github/blob/master/migration2.png)</kbd>