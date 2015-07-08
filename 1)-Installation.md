To create the ```war``` file execute:

```
mvn clean install -Dmaven.test.skip
```

Then use your favourite application server to run it. To check whether the service is running visit the homepage, available at [http://localhost:8080/wds/](http://localhost:8080/wds/).

Problems Related to the JDBC driver for Microsoft SQL Server
------------------------------------------------------------

If you experience problems in building the project with Maven due to the JDBC Driver for Microsoft SQL Server please follow these instructions:

1. Visit the [MSDN site for SQL Server](https://msdn.microsoft.com/en-us/sqlserver/aa937724) and download the latest version of the JDBC driver for your operating system.
2. Unzip the package
3. Open a command prompt and switch into the expanded directory where the jar file is located.
4. Execute the following command. Be sure to modify the jar file name and version as necessary:

```
mvn install:install-file -Dfile=sqljdbc4.jar -Dpackaging=jar -DgroupId=com.microsoft.sqlserver -DartifactId=sqljdbc4 -Dversion=4.0
```

5. You should see something similar to this:

```
[INFO] Scanning for projects...
[INFO]
[INFO] ------------------------------------------------------------------------
[INFO] Building Maven Stub Project (No POM) 1
[INFO] ------------------------------------------------------------------------
[INFO]
[INFO] --- maven-install-plugin:2.3.1:install-file (default-cli) @ standalone-pom ---
[INFO] Installing /Users/claude/installers/JDBC/sqljdbc_4.0/enu/sqljdbc4.jar to /Users/claude/.m2/repository/com/microsoft/sqlserver/sqljdbc4/4.0/sqljdbc4-4.0.jar
[INFO] Installing /var/folders/c6/q1bdtq557kv54783p1g6cbsw0000gp/T/mvninstall1874482299687761721.pom to /Users/claude/.m2/repository/com/microsoft/sqlserver/sqljdbc4/4.0/sqljdbc4-4.0.pom
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time: 1.208s
[INFO] Finished at: Tue Mar 13 14:07:31 EDT 2012
[INFO] Final Memory: 3M/81M
[INFO] ------------------------------------------------------------
```

Tutorial available at [http://claude.betancourt.us/add-microsoft-sql-jdbc-driver-to-maven/](http://claude.betancourt.us/add-microsoft-sql-jdbc-driver-to-maven/).