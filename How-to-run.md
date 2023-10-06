This page will contain information on how to run this application.

# Run application locally

## Dependencies

The dependencies are

* Java 21
* Maven

## Steps

### 1. Editing the file

Open the project and go to the directory 
```
src\main\resources
```

Here, edit the file `application.properties` and edit it to either
```
spring.profiles.active=local, mysql
```
or
```
spring.profiles.active=local, mariadb
```
based on what you are using. (MySQL or MariaDB)

Then, open the file `application-local.properties` and edit the properties

```
spring.datasource.username=
spring.datasource.password= 
```

with your database username and password

### 2. Building

Now, in the base directory, run the command
```
mvn clean package -DskipTests
```

to clean build the package(Ignore the unit tests for now since there are none). 

### 3. Running

Navigate to the folder `target` and run the app using
```
java -jar REPLACE_WITH_THE_JAR_NAME
```

# Run application in the cloud
TODO