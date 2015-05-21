Configuration
=============

The datasources made available by WDS are configured through the JSON file stored in:

```
/src/main/webapp/datasources/datasources.json
```

Each object in this file describes a datasource as per the example below:

```json
[
   {
      "id"        :   "MYDATASOURCE",
      "driver"    :   "PostgreSQL",
      "url"       :   "jdbc:postgresql://127.0.0.1:5432/my_datasource",
      "dbName"    :   "my_db",
      "username"  :   "my_username",
      "password"  :   "my_password"
      "create"    :   false,
      "retrieve"  :   true,
      "update"    :   false,
      "delete"    :   false
   }
]
```

Each object has the following properties:

|Name|Description|Example|Default|
|----|-----------|-------|-------|
|id|Unique name for the datasource. This name will be used in the REST services to access the DB.|MYDATASOURCE|n.a.|
|driver|Type of connector to be used.|<ul><li>PostgreSQL</li><li>SQLServer2000</li><li>MongoDB</li><li>OrientDB</li><ul>|
|url|JDBC string for the datasource.|jdbc:postgresql://127.0.0.1:5432/my_datasource|
|dbName|The name of the database as is in the DBMS.|my_db|
|username|Username to access the DBMS.|my_username|
|password|Password to access the DBMS.|my_password|
|create|Grant the privilege to create resources in the datasource.|true<br>false (default)|
|retrieve|Grant the privilege to retirve resources from the datasource.|true (default)<br>false|
|update|Grant the privilege to update resources in the datasource.|true<br>false (default)|
|delete|Grant the privilege to delete resources from the datasource.|true<br>false (default)|