# Spring Boot Guide Overview

## What is the difference between "Spring" and "Spring Boot"?

The **Java Spring Framework** is a popular, open source, enterprise-level framework for creating applications. It simplifies various programming techniques such as dependency injection, aspect-oriented programming, transaction management, and more. It is designed to be highly modular, allowing developers to choose the specific components they need for particular applications.

**Spring Boot** is an additional framework built on top of the Spring Framework. It exists to simplify the process of creating and configuring Spring applications.

## Spring Initializr
It is an online tool where you choose the "dependencies", language (*Java, Kotlin, Groovy*) and the packaging (*Jar, War*) for your "**starter Spring Boot project**". It creates a zip file containing the Maven or Gradle project configurations. 

1. Configure project at Spring Initializr website [start.spring.io/](https://start.spring.io/).
2. Download the zip file.
3. Unzip the file and import it to your IDE.

## Running the starter Project (*with 'Web Server' dependency*) 
1. Go to `src/main/java/<PACKAGES>/<....Application.java>` (*depends on package names*) and click on the **play** button. 
2. The embedded server (*Tomcat*) should spin up and serve the application.  
   `: Tomcat started on port 8080 (http) with context path '/'` (*console statement*)