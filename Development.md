# Introduction
How to build and run Amforeas from sources.

## Requirements
* Internet connection
* git
* JDK 11
* Maven 3
* 5 minutes

## Project
Amforeas is divided in four projects:
* amforeas-core is the main project and all common code lives.
* amforeas-jetty is the project for the Jetty embedded implementation.
* amforeas-jersey is the project for jersey 2.x stuff

## Build
1. Clone the repository:
2. Go into the amforeas directory
3. Execute mvn install

## IDE

## Demo
To execute Amforeas in demo mode and see what is capable of:

### Tomcat
```bash
$ cd amforeas-as
$ export MAVEN_OPTS="-Denvironment=demo"
$ mvn tomcat:run
$ curl -X GET "http://localhost:8080/amforeas-as/demo1/users/1"
```

### Eclipse
You can also use the `Run as Java Application` option in Eclipse to execute the `amforeas.AmforeasJetty` class in demo mode by adding, in _run configurations_, the _VM Argument_ `-Denvironment=demo`

## Packaging
### Amforeas Standalone
Go to the amforeas-jetty project and execute `mvn assembly:assembly`. This will generate two files in the target directory:

* amforeas-jetty-distribution-VERSION.zip
* amforeas-jetty-demo-VERSION.zip

### Amforeas WAR
Go to the amforeas-as project and execute `mvn install`. This will generate a war file in the target directory. This war should be deployed in any container... at least it should work in Tomcat6+

### Amforeas Demo
Unzip the `amforeas-jetty-demo-VERSION.zip` and execute the amforeas script `bash amforeas.sh demo`. Now try calling the following URL from your browser: `http://localhost:8080/amforeas/demo1/maker`

This should generate a demostration database in memory.

# Developing for Unsupported Databases
If you have access to an unsupported database, you can help us out by writting support for it. This is very easy, clone the amforeas project and go to the `amforeas/amforeas-core/src/main/java/amforeas/sql/dialect` directory or package. Let's see, for example, the MSSQLDialect.java file which provides support for MS-SQL.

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