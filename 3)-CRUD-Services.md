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

Payload
=======

The payload is an object containing different fields according to the method and to the DBMS type.

|           |CREATE|RETRIEVE|UPDATE|DELETE|
|-----------|------|:------:|------|------|
|**query**  |YES   |YES     |YES   |YES   |
|**filters**|NO    |<li>SQL: NO</li><li>MongoDB: YES</li><li>OrientDB: NO</li>|NO|NO|
|**sort**   |NO    |<li>SQL: NO</li><li>MongoDB: YES</li><li>OrientDB: NO</li>|NO|NO|
|**limit**  |NO    |<li>SQL: NO</li><li>MongoDB: YES</li><li>OrientDB: NO</li>|NO|NO|
|**update** |NO    |NO|<ul><li>SQL: YES</li><li>MongoDB: YES</li><li>OrientDB: YES</li></ul>|NO|