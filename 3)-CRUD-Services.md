HTTP Methods
============

[CRUD services](http://en.wikipedia.org/wiki/Create,_read,_update_and_delete) have been implemented following the [REST paradigm](http://en.wikipedia.org/wiki/Representational_state_transfer):

|Service|HTTP Method|
|-------|-----------|
|Create|POST|
|Retrieve|GET|
|Update|PUT|
|Delete|DELETE|

Parameters
==========

Each service takes four parameters:

|Name|Description|Values|
|----|-----------|------|
|datasource|Name of the datasource.|As specified in the configuration file.|
|query|Payload that will be passed to the DB.|n.a.|
|collection|Name of the collection (NoSQL) or of the table (SQL).|n.a.|
|outputType|Defines the format of the output: array of arrays or array of objects.|object (default)<br>array|

Parameter Types
===============

The type of each parameter may change according to the required CRUD service and database type.

|   |CREATE|RETRIEVE|UPDATE|DELETE|
|---|------|--------|------|------|
|**datasource**|string|string|string|string|
|**query**|string / {}|string / {}|string / {}|string / {}|
|**collection**|string|string|string|string|
|**outputType**|[] / {}|[] / {}|[] / {}|[] / {}|

CREATE
------

### SQL

As instance it is possible to implement the following ```INSERT``` statement by passing either a ```string``` or a JSON object:

```sql
INSERT INTO Customers (CustomerName, City, Country)
VALUES ('Cardinal', 'Stavanger', 'Norway');
```

#### String

```javascript
{
   "datasource": "MYDB",
   "query": "INSERT INTO Customers (CustomerName, City, Country) VALUES ('Cardinal', 'Stavanger', 'Norway')"
}
```

There is no need to pass the ```collection``` parameter considering that it is already specified in the SQL query.

#### JSON

```javascript
{
   "datasource": "MYDB",
   "query": {
      "CustomerName": "Cardinal",
      "City": "Stavanger",
      "Country": "Norway"
   },
   "collection": "Customers"
}
```

The system will generate and execute the SQL statement.

### NoSQL

#### MongoDB

MongoDB requires a JSON object and the collection name to insert a new document in the collection.

```javascript
{
   "datasource": "MYDB",
   "query": {
      "CustomerName": "Cardinal",
      "City": "Stavanger",
      "Country": "Norway"
   },
   "collection": "Customers"
}
```

#### Orient

TBD