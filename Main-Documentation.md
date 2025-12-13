# Main Documentation

This is a side-project.

The idea of the project is to build a web application that runs on local and help users to deploy/undeploy multiple Spring Boot applications and common Java .jar applications.
Perhaps in the future it could also deploy the microservices in remote servers via ssh.

The first challenges of this project are to avoid the use of Frameworks, to practice and learn fundamentals of Java, Architecture, etc...

## Project specifications
- Main Technologies: Java, Bash, SQLite, Pebble Template Engine

## Architecture:
Initially the project consist on two main projects.

1. **"imperator"**: Is the java application where runs the web server of the Admin Panel
2. **"imperator-server"** Is the directories structure where the lib and the projects will be deployed

**"imperator-server"** directories structure:
- **deployed** (the user microservices .jars are placed when he deploy them)
- **lib** (the .jar files are placed)
- **bin** (scripts to run the server)
- **conf** (any configuration file is placed)
- **logs** (application log files)