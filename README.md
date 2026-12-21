# Employee Management System

A beginner-friendly **Employee Management System** developed using Java, Spring Boot, MySQL, Docker, Kubernetes, and Jenkins. This project demonstrates REST API development, database integration, containerization, Kubernetes deployment, and CI/CD automation.

## Project Overview

The Employee Management System is a Spring Boot REST API application that allows users to manage employee information.

It supports adding, viewing, searching, updating, and deleting employee records. Employee information is stored in a MySQL database using Spring Data JPA and Hibernate.

The application is containerized using Docker, deployed on Kubernetes using Minikube, and its build and deployment process is automated using Jenkins.

## Project Objectives

- Develop REST APIs using Spring Boot.
- Perform CRUD operations on employee records.
- Integrate MySQL database with Spring Boot.
- Use Spring Data JPA and Hibernate for database operations.
- Build and package the application using Maven.
- Containerize the application using Docker.
- Deploy the application on Kubernetes.
- Automate the build and deployment process using Jenkins CI/CD.
- Maintain project source code using Git and GitHub.

## Technologies Used

| Technology | Purpose |
|---|---|
| Java 21 | Programming language |
| Spring Boot 3.5.7 | Backend application development |
| Spring Web | REST API development |
| Spring Data JPA | Database operations |
| Hibernate | Object-relational mapping |
| MySQL 8.4 | Database |
| Maven | Build and dependency management |
| Docker | Application containerization |
| Kubernetes | Container orchestration |
| Minikube | Local Kubernetes cluster |
| Jenkins | CI/CD automation |
| Git | Version control |
| GitHub | Source code management |
| Ubuntu on WSL2 | Development environment |

## Application Features

The application provides the following CRUD operations:

| Operation | HTTP Method | API Endpoint |
|---|---|---|
| Add Employee | POST | `/employees` |
| View All Employees | GET | `/employees` |
| Search Employee by ID | GET | `/employees/{id}` |
| Update Employee | PUT | `/employees/{id}` |
| Delete Employee | DELETE | `/employees/{id}` |

## Project Architecture

```text
             User / API Client
                     |
                     v
              REST API Request
                     |
                     v
             Spring Boot Application
                     |
                     v
              EmployeeController
                     |
                     v
             EmployeeRepository
                     |
                     v
               Spring Data JPA
                     |
                     v
                 Hibernate
                     |
                     v
                MySQL Database
                employee_db
                     |
                     v
                employees Table
```

### DevOps Workflow

```text
       Source Code (GitHub)
                |
                v
             Jenkins
                |
                v
          Maven Build
                |
                v
          Docker Build
                |
                v
         Docker Image
                |
                v
        Kubernetes Deploy
                |
                v
          Minikube Cluster
                |
                v
         Employee Application
```

## Project Structure

```text
employee-management/
│
├── src/
│   └── main/
│       ├── java/
│       │   └── com/
│       │       └── employee/
│       │           └── management/
│       │               ├── EmployeeManagementApplication.java
│       │               ├── EmployeeController.java
│       │               ├── Employee.java
│       │               └── EmployeeRepository.java
│       │
│       └── resources/
│           └── application.properties
│
├── Dockerfile
├── deployment.yaml
├── service.yaml
├── Jenkinsfile
├── pom.xml
└── README.md
```

## Database Configuration

MySQL is used to store employee records permanently.

**Database name:** `employee_db`

**Table name:** `employees`

The Employee entity is mapped to the MySQL table using JPA annotations.

- `@Entity` identifies the Java class as a database entity.
- `@Table` specifies the database table name.
- `@Id` identifies the primary key.

Hibernate automatically creates or updates the table when the application starts with the following configuration:

```properties
spring.jpa.hibernate.ddl-auto=update
```

### Create Database

```sql
CREATE DATABASE employee_db;
```

### Verify Database

```sql
USE employee_db;
SHOW TABLES;
```

### Database Connection

Configure the following properties in `application.properties`:

```properties
server.port=8081

spring.datasource.url=jdbc:mysql://localhost:3306/employee_db
spring.datasource.username=${DB_USERNAME:root}
spring.datasource.password=${DB_PASSWORD:change-me}

spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

Replace the default password with your MySQL password or provide it through the `DB_PASSWORD` environment variable.

**Note:** The `localhost` database URL is for running Spring Boot directly on Ubuntu. When deploying through Docker or Kubernetes, configure the database hostname and networking appropriately. Never expose database passwords in GitHub.

## Step 1: Clone the Repository

```bash
git clone https://github.com/monika-M14/employee-management.git
```

Navigate to the project directory:

```bash
cd employee-management
```

## Step 2: Build the Application Using Maven

```bash
mvn clean package
```

This command:

- Removes the previous build directory.
- Compiles the Java source code.
- Runs configured tests.
- Packages the application into an executable JAR file.

The generated JAR file is located inside the `target` directory.

## Step 3: Run the Application

```bash
java -jar target/employee-management-1.0.0.jar
```

The application runs on port `8081`.

Test the API:

```text
http://localhost:8081/employees
```

## Step 4: Docker Containerization

The application is containerized using a Dockerfile.

### Dockerfile

```dockerfile
FROM eclipse-temurin:21-jre

WORKDIR /app

COPY target/employee-management-1.0.0.jar app.jar

EXPOSE 8081

ENTRYPOINT ["java", "-jar", "app.jar"]
```

### Build Docker Image

```bash
docker build -t employee-management:v1 .
```

### Verify Docker Image

```bash
docker images
```

### Run Docker Container

```bash
docker run -d -p 8082:8081 --name employee-test employee-management:v1
```

Check the container:

```bash
docker ps
```

**Note:** The container also needs access to the MySQL database. Configure a reachable database host and credentials before testing database operations inside the container.

## Step 5: Kubernetes Deployment

Kubernetes is used to deploy and manage the application containers.

The application is deployed with two replicas.

### deployment.yaml

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: employee-app
spec:
  replicas: 2
  selector:
    matchLabels:
      app: employee
  template:
    metadata:
      labels:
        app: employee
    spec:
      containers:
        - name: employee-container
          image: employee-management:v1
          imagePullPolicy: IfNotPresent
          ports:
            - containerPort: 8081
```

### service.yaml

```yaml
apiVersion: v1
kind: Service
metadata:
  name: employee-service
spec:
  type: NodePort
  selector:
    app: employee
  ports:
    - port: 8081
      targetPort: 8081
      nodePort: 30081
```

### Apply Kubernetes Deployment

```bash
kubectl apply -f deployment.yaml
```

### Apply Kubernetes Service

```bash
kubectl apply -f service.yaml
```

### Check Kubernetes Resources

```bash
kubectl get deployments
kubectl get pods
kubectl get services
```

### Load Docker Image into Minikube

```bash
minikube image load employee-management:v1
```

### Access the Application

For local Minikube access:

```bash
kubectl port-forward service/employee-service 8085:8081
```

Open:

```text
http://localhost:8085/employees
```

Keep the port-forward terminal running while accessing the application.

**Database deployment note:** The local Ubuntu MySQL instance is separate from the Kubernetes cluster. For Kubernetes application Pods to access MySQL, the database must be reachable from the cluster, and the application configuration must use its reachable hostname. Use persistent storage for the database.

## Step 6: Jenkins CI/CD Pipeline

Jenkins is used to automate the application build, Docker image creation, and Kubernetes deployment.

### Jenkins Pipeline Stages

1. **Build:** Builds the Spring Boot application using Maven.
2. **Docker Build:** Creates the Docker image.
3. **Deploy to Kubernetes:** Applies the Kubernetes Deployment and Service configurations.

### Jenkinsfile

```groovy
pipeline {
    agent any

    stages {

        stage('Build') {
            steps {
                sh 'mvn clean package'
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build -t employee-management:v1 .'
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                sh 'kubectl apply -f deployment.yaml'
                sh 'kubectl apply -f service.yaml'
            }
        }
    }
}
```

For a local Minikube environment, the Docker image must also be made available to Minikube before deployment. The Jenkins environment requires appropriate Docker and Kubernetes permissions.

## API Testing Examples

### 1. Add Employee

**Method:** POST

**URL:**

```text
http://localhost:8081/employees
```

**JSON Request Body:**

```json
{
  "id": 1,
  "name": "Monika",
  "department": "IT",
  "salary": 50000
}
```

### 2. View All Employees

**Method:** GET

```text
http://localhost:8081/employees
```

### 3. Search Employee by ID

**Method:** GET

```text
http://localhost:8081/employees/1
```

### 4. Update Employee

**Method:** PUT

```text
http://localhost:8081/employees/1
```

**JSON Request Body:**

```json
{
  "name": "Monika",
  "department": "DevOps",
  "salary": 55000
}
```

### 5. Delete Employee

**Method:** DELETE

```text
http://localhost:8081/employees/1
```

These API examples use the local Spring Boot application. For containerized or Kubernetes deployment, use the corresponding application access URL.

## Key Learning Outcomes

Through this project, I gained practical experience in:

- Developing REST APIs using Spring Boot.
- Implementing CRUD operations.
- Connecting a Java application to MySQL.
- Understanding JPA, Hibernate, and repository-based database access.
- Building applications using Maven.
- Creating Docker images and running containers.
- Deploying applications using Kubernetes.
- Managing replicas, Deployments, and Services.
- Automating application build and deployment using Jenkins.
- Managing source code using Git and GitHub.

## Future Enhancements

- Implement proper exception handling and HTTP response codes.
- Add employee validation and duplicate ID checks.
- Implement authentication and authorization.
- Use environment variables and Kubernetes Secrets for credentials.
- Add persistent database storage and database migrations.
- Add automated unit and integration tests.
- Integrate a frontend interface for employee management.

## Author

**Monika**

Aspiring DevOps Engineer

Interested in Java, Spring Boot, AWS, Docker, Kubernetes, Jenkins, and Cloud Technologies.

## GitHub Repository

[Employee Management System – GitHub](https://github.com/monika-M14/employee-management)

