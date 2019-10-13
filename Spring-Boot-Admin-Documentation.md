## Page overview

This page provides overall information about Spring Boot Admin tool

## Why Spring Boot Admin

Today, we use simple version of Eureka Dashboard to know the statistics about the micro-services that are registered under Eureka

So Engineering folks from CodeCentric developed a tool named Spring Boot Admin to know more statistics in terms of Hosted server health, JVM health etc. Basically, its a single tool allowing Support Specialists / Senior Engineers to monitor the application 24/7

## Implementation Insights
1.	Identify the server micro-service module (i.e. [hms-eureka](https://github.com/GokulanYahoo/Spring-BootAdmin/tree/master/hms-eureka))
2.	Update pom.xml with required Boot Admin Server related dependencies (de.codecentric)
3.	Add Security Configuration class to allow the admin related URL paths
4.	Update application.yml with the required properties
5.	Identify the client micro-service module (i.e. [hms-client-apis](https://github.com/GokulanYahoo/Spring-BootAdmin/tree/master/hms-client-apis))
6.	Update pom.xml with required Boot Admin Client related dependencies
7.	Update application.yml with the required properties
8.	Allow actuator URI path in Security Configuration class

## Running this code in Development Environment
Code is runnable on a standalone PC having Java 1.8, STS IDE, MySQL
1.	Checkout the repository
2.	Import the projects into STS workspace
3.	Do Maven -> Update project
4.	Do Maven build of all the micro-services modules
5.	Run each micro-service module from Boot Dashboard window
6.	Open [Boot Admin](http://localhost:8761/admin) in web browser with credentials as admin/admin

## References
1. [Codecentric Documentation](https://codecentric.github.io/spring-boot-admin/current/)
2. [Notes from Baeldung tutorial site](https://www.baeldung.com/spring-boot-admin)

## Courtesy
Banner text of the projects created using [devops.datenkollektiv.de](https://devops.datenkollektiv.de/banner.txt/index.html)

## Out of Scope
Part of test coverage, JUnit test cases will be added to this repository later in sometime

## Output Screens
### Login
![Login](https://github.com/GokulanYahoo/Spring-BootAdmin/blob/master/screenshots/1-Login.JPG)

### Admin Wallboard
![Wallboard](https://github.com/GokulanYahoo/Spring-BootAdmin/blob/master/screenshots/2-Wallboard.JPG)

### Health Info 
![Health Info](https://github.com/GokulanYahoo/Spring-BootAdmin/blob/master/screenshots/3-HealthInfoOfHotelMgmtSystem.JPG)

### Logging Info 
![Logging Info](https://github.com/GokulanYahoo/Spring-BootAdmin/blob/master/screenshots/4-ChangeLogLevelFromUI.JPG)

### Logout
![Logout](https://github.com/GokulanYahoo/Spring-BootAdmin/blob/master/screenshots/5-Logout.JPG)