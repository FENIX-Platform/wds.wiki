Welcome to the WDS wiki!

WDS acronym stands for Web Data Server. The purpose of this project is to provide data through REST services from different datasources and in different formats. WDS project is composed by two different modules:
* wds-core
* wds
The user is required to know the data model in order to be able to query the selected datasource.

# WDS Core
This module contains all the base libraries that implement the business logic of WDS: constants, beans, JDBC access, data manipulation and so on.

# WDS
WDS is a web application that exposes all the REST services needed to extract and present data from different datasources and in different formats such as JSON, XML, HTML, Excel and so forth.
## Datasources Management
The datasources made available by WDS are configured through JSON files contained in the /src/main/webapp/datasources folder. Each file in this directory is structured as a JSON array of objects as per the example below:
```json
[
    {
        "id": "MYDATASOURCE",
        "driver": "PostgreSQL",
        "url": "jdbc:postgresql://127.0.0.1:5432/my_datasource",
        "dbName": "my_db",
        "username": "my_username",
        "password": "my_password"
    }
]
```
Each object in the array must contain the following elements:
<table>
<thead>
<tr>
<th>Name</th>
<th>Description</th>
<th>Example</th>
</tr>
</thead>
<tbody>
<tr>
<td>id</td>
<td>Unique name for the datasource. This name will be used in the REST services to access the DB.</td>
<td>_MYDATASOURCE_</td>
<tr>
<tr>
<td>driver</td>
<td>Type of connector to be used.</td>
<td>_PostgreSQL_ or _SQLServer2000_</td>
<tr>
<tr>
<td>url</td>
<td>JDBC string for the datasource.</td>
<td>_jdbc:postgresql://127.0.0.1:5432/my_datasource_</td>
<tr>
<tr>
<td>dbName</td>
<td>The name of the database as is in the DBMS.</td>
<td>_my_db_</td>
<tr>
<tr>
<td>username</td>
<td>Username to access the DBMS.</td>
<td>_my_username_</td>
<tr>
<tr>
<td>password</td>
<td>Password to access the DBMS.</td>
<td>_my_password_</td>
<tr>
</tbody>
</table>