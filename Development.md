# Introduction
How to build and run Jongo from sources.

## Requirements
* Internet connection
* git
* JDK 1.7
* Maven 3
* 5 minutes

## Project
Jongo is divided in four projects:
* jongo-core is the main project and all common code lives.
* jongo-jetty is the project for the Jetty embedded implementation.
* jongo-as is the project which generates a war to be deployed in any container.
* jongo-gae is the project which generates a zip to be deployed in Google Apps Engine.

## Build
1. Clone the repository:
2. Go into the jongo directory
3. Execute mvn install

## IDE

## Demo
To execute Jongo in demo mode and see what is capable of:

### Tomcat
```bash
$ cd jongo-as
$ export MAVEN_OPTS="-Denvironment=demo"
$ mvn tomcat:run
$ curl -X GET "http://localhost:8080/jongo-as/demo1/users/1"
```

### Eclipse
You can also use the `Run as Java Application` option in Eclipse to execute the `jongo.JongoJetty` class in demo mode by adding, in _run configurations_, the _VM Argument_ `-Denvironment=demo`

## Packaging
### Jongo Standalone
Go to the jongo-jetty project and execute `mvn assembly:assembly`. This will generate two files in the target directory:

* jongo-jetty-distribution-VERSION.zip
* jongo-jetty-demo-VERSION.zip

### Jongo WAR
Go to the jongo-as project and execute `mvn install`. This will generate a war file in the target directory. This war should be deployed in any container... at least it should work in Tomcat6+

### Jongo Demo
Unzip the `jongo-jetty-demo-VERSION.zip` and execute the jongo script `bash jongo.sh demo`. Now try calling the following URL from your browser: `http://localhost:8080/jongo/demo1/maker`

This should generate a demostration database in memory. Navigate to the test application in `http://localhost:8080/cidb/` to check out a SPA web application made with ExtJS.

# Developing for Unsupported Databases
If you have access to an unsupported database, you can help us out by writting support for it. This is very easy, clone the jongo project and go to the `jongo/jongo-core/src/main/java/jongo/sql/dialect` directory or package. Let's see, for example, the MSSQLDialect.java file which provides support for MS-SQL.

```java
public class MSSQLDialect extends SQLDialect {
    
    private static final Logger l = LoggerFactory.getLogger(MSSQLDialect.class);

    @Override
    public String listOfTablesStatement() {
        return "select * from information_schema.tables where Table_Type = 'BASE TABLE'";
    }
}
```

The SQLDialect class implements operation for SQL98 & SQL2008 standards. You should override any method which is special for the RDBMS.