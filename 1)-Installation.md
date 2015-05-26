To create the ```war``` file execute:

```
mvn clean install -Dmaven.test.skip
```

Then use your favourite application server to run it. To check whether the service is running visit the homepage, available at [http://localhost:8080/wds/](http://localhost:8080/wds/).