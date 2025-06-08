# MY SPRING BOOT PROJECT
A RESTful API built with Spring Boot for managing products with basic authentication.

## 🚀 Features
- User authentication with JWT
- CRUD operations for products
- Exception handling and logging
- H2 in-memory database (for dev)

## 🛠 Tech Stack

- Java 17
- Spring Boot
- Spring Security
- Maven
- H2
- JUnit & Mockito

## ⚙️ Setup

### Prerequisites
- Java 17+
- Maven 3.x

### Run Locally

```bash
git clone https://github.com/vgeadau/store.git
cd store
mvn spring-boot:run
```


### USER GUIDE
- (1) first start the application. The application uses default port 8080.
You can either configure a new port:
```
in application.properties:
server.port=8081
```
Or you can stop the service / kill the process that is using your 8080
```
netstat -ano | findstr :8080
tasklist /FI "PID eq 12345"
taskkill /PID 12345 /F
```

- (2) then you load "REST API for STORE.postman_collection.json" into the Postman application
- (3) then you need to "register" an user. Some things to consider here:
- (3.1) You will get a validation error if you attempt to register 2 users with same username and pseudonym
- (3.2) User "Diego" is banned - (we have an hardcoded In-Memory ban-list (for fun))
- (4) then you will need to "authenticate" with the user and pass from the registered user 
- (5) then have fun calling CRUD operations on products. With the mention here that GET API(s) are public 
also available to unauthenticated users.