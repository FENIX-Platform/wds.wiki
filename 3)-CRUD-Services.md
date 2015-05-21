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
|datasource|string|string|string|string|
|query|string / {}|string / {}|string / {}|string / {}|
|collection|string|string|string|string|
|outputType|[] / {}|[] / {}|[] / {}|[] / {}|

CREATE
------

### SQL

```sql
INSERT INTO Customers (CustomerName, City, Country)
VALUES ('Cardinal', 'Stavanger', 'Norway');
```

### NoSQL