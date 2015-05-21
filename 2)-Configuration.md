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
|driver|Type of connector to be used.|<ul><li>PostgreSQL</li><li>SQLServer2000</li><li>MongoDB</li><li>OrientDB</li><ul>|n.a.|
|url|JDBC string for the datasource.|jdbc:postgresql://127.0.0.1:5432/my_datasource|n.a.|
|dbName|The name of the database as is in the DBMS.|my_db|n.a.|
|username|Username to access the DBMS.|my_username|n.a.|
|password|Password to access the DBMS.|my_password|n.a.|
|create|Grant the privilege to create resources in the datasource.|false|false|
|retrieve|Grant the privilege to retirve resources from the datasource.|false|true|
|update|Grant the privilege to update resources in the datasource.|false|false|
|delete|Grant the privilege to delete resources from the datasource.|false|false|