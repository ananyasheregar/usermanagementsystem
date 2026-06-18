# User Management System with Authentication

## Project Overview

This project is a Spring Boot-based User Management System that allows users to register, log in with basic validation, retrieve their profile information, and store user data in a MySQL database.

## Features

- User Registration (Sign Up)
- User Login
- Fetch User Profile
- Store User Data in MySQL
- Password Encryption using BCrypt

## Technology Stack

- Java 17
- Spring Boot 3.5.3
- Spring Security
- Spring Data JPA (Hibernate)
- MySQL
- Maven
- HTML, CSS, JavaScript
- Git & GitHub

## Setup and Run Instructions

### Prerequisites

- Java 17
- Maven
- MySQL

### Database

Create a database:

```sql
CREATE DATABASE usermanagementsystem;
```

Configure `application.properties`:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/usermanagementsystem
spring.datasource.username=root
spring.datasource.password=your_password

spring.jpa.hibernate.ddl-auto=update
```

### Run the Project

Clone the repository:

```bash
git clone https://github.com/ananyasheregar/usermanagementsystem.git
```

Navigate to the project:

```bash
cd usermanagementsystem
```

Build the project:

```bash
mvn clean install
```

Run the application:

```bash
mvn spring-boot:run
```

The application will start on:

```
http://localhost:8080
```

## API Endpoints

### Sign Up

```
POST /api/auth/signup
```

### Login

```
POST /api/auth/login
```

### Get User Profile

```
GET /api/user/profile/{email}
```

## Assumptions

- Email address is unique for every user.
- Passwords are securely stored using BCrypt encryption.
- User profile is retrieved using the registered email.
- The project demonstrates basic authentication functionality.

## AI-Assisted Development

This project was developed with the assistance of ChatGPT. It was used to understand Spring Boot concepts, generate boilerplate code, configure Spring Security, debug Maven dependency issues, and resolve runtime errors. AI also helped improve code organization and troubleshoot Git/GitHub integration.
The main challenges encountered were configuring project dependencies correctly and setting up GitHub for version control. All generated code was manually reviewed, tested using Postman, and validated to ensure the application functioned correctly before submission.
