## Introduction
Although Amforeas, as any Java application, can run in any operating system, this guide focuses on Linux as Amforeas only provides a startup script for Linux. If anyone wants to contribute with an executable for Windows or MacOS, you're welcome.

## Dependencies
You'll need the latest Java 11 JRE or install the one with your distribution.

## Installation from Distribution
Installation is pretty simple. Just download the latest distribution ZIP file and unzip it wherever you want. That's it. Really!

## Configuration
First, open the file `${AMFOREAS_HOME}/etc/jetty.xml` and change the line:
```xml
<Set name="war">src/main/webapp/</Set>
<Set name="war">webapp/</Set>
```
Open the file `${AMFOREAS_HOME}/etc/amforeas.properties` and add the configuration for your database. You have a few examples there which you can use as model. Let's do it a for a single MySQL database:

```
amforeas.database.list=foo_schema
amforeas.foo_schema.jdbc.driver=com.mysql.jdbc.Driver
amforeas.foo_schema.jdbc.username=foo
amforeas.foo_schema.jdbc.password=pass4foo
amforeas.foo_schema.jdbc.url=jdbc:mysql://mysql-server-01:3306/foo_schema
```

Make sure the user has the right permissions.

#### Multiple databases/schemas
You can register different databases/schemas and amforeas will publish them. In this case, two different databases and schemas:

```
amforeas.database.list=foo_schema,schema2

amforeas.foo_schema.jdbc.driver=com.mysql.jdbc.Driver
amforeas.foo_schema.jdbc.username=foo
amforeas.foo_schema.jdbc.password=pass4foo
amforeas.foo_schema.jdbc.url=jdbc:mysql://mysql-server-01:3306/foo_schema

amforeas.bar_schema.jdbc.driver=com.mysql.jdbc.Driver
amforeas.bar_schema.jdbc.username=foo
amforeas.bar_schema.jdbc.password=pass4foo
amforeas.bar_schema.jdbc.url=jdbc:mysql://mysql-server-02:3306/bar_schema
```

Now, with Amforeas we can't distribute every JDBC Driver out there, so you'll need to download the latest for your RDBMS. Checkout the JDBCSupport page to find links to the supported drivers.

Once you've downloaded the driver (in this case, the mysql-connector-java-5.1.18.jar) copy it to `${AMFOREAS_HOME}/lib/`

## Start it up
Go to ${AMFOREAS_HOME} and execute the script
```
$ chmod 766 amforeas
$./amforeas start
```

## Your first request
You've configured amforeas. Now you're ready to perform your first request:

```
$curl "http://localhost:8080/amforeas/foo_schema/Book/1"
```

Or in case of multiple databases/schemas:

```
$curl "http://localhost:8080/amforeas/foo_schema/Book"
$curl "http://localhost:8080/amforeas/bar_schema/Car"
```

If you receive a bunch of JSON data representing the object Book with id 1 you're done.