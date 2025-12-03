# Main Documentation

## Project specifications
- Name: imperator-server
- Main Technology: Java
- Description: The idea of "imperator-server" project is to create a web application that helps users to deploy/undeploy multiple Spring Boot applications in one server.
The challenge of this project is to avoid the use of Frameworks.

## Architecture:
The project actually consist on two different projects.

1. The first one is "imperator" that is the java application
2. The second one is "imperator-server" that is the directories structure where the lib and the projects will be deployed

Important directories in "imperator-server"
- deployed (the user microservices .jars are placed when he deploy them)
- lib (the .jar files are placed)
- bin (script to run the server)
- conf (any configuration file is placed)