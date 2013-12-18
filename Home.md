Welcome to the WDS wiki!

WDS acronym stands for Web Data Server. The purpose of this is to provide data through REST services from different sources and in different formats. WDS project is composed by two different modules:
* wds-core
* wds
The user is required to know the data model in order to be able to query the selected data source.

# WDS Core
This module contains all the base libraries that implement the business logic of WDS: constants, beans, JDBC access, data manipulation and so on.

# WDS
WDS is the web-app that exposes all the REST services needed to extract and present data from different data sources and in different formats such as JSON, XML, HTML, Excel and so forth.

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