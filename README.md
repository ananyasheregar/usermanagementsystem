# User Management System with Authentication

## Project Overview

This project is a Spring Boot-based User Management System that allows users to register, log in with basic validation, retrieve their profile information, and store user data in a MySQL database.

## Features

* User Registration (Sign Up)
* User Login
* Fetch User Profile
* Store User Data in MySQL
* Password Encryption using BCrypt

## Technology Stack

* Java 17
* Spring Boot 3.5.3
* Spring Security
* Spring Data JPA (Hibernate)
* MySQL
* Maven
* HTML, CSS, JavaScript
* Git & GitHub

---

# Setup and Run Instructions

## Prerequisites
* Netbean
* Java 17
* Maven
* MySQL

## Step 1: Create the Database

Create a MySQL database:

```sql
CREATE DATABASE usermanagementsystem;
```

Configure `src/main/resources/application.properties`:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/usermanagementsystem
spring.datasource.username=root
spring.datasource.password=your_password

spring.jpa.hibernate.ddl-auto=update
```

## Step 2: Run the Project

Clone the repository:

```bash
git clone https://github.com/ananyasheregar/usermanagementsystem.git
```

Navigate to the project folder:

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

The application starts at:

```
http://localhost:8080
```

## Step 3: Open the Application

Open the following pages in your browser:

### Signup Page

```
http://localhost:8080/signup.html
```

### Login Page

```
http://localhost:8080/login.html
```

### Profile Page

```
http://localhost:8080/profile.html
```

---

## Step 4: Test User Registration

Open:

```
http://localhost:8080/signup.html
```

Enter sample details:

* **Name:** Ananya
* **Email:** [ananya@gmail.com](mailto:ananya@gmail.com)
* **Password:** 123456

Click **Register**.

If registration is successful, the user information will be stored in the MySQL database.

---

## Step 5: Test User Login

Open:

```
http://localhost:8080/login.html
```

Enter:

* **Email:** [ananya@gmail.com](mailto:ananya@gmail.com)
* **Password:** 123456

Click **Login**.

If the login is successful:

* A **"Login Successful"** message is displayed.
* The application redirects to:

```
http://localhost:8080/profile.html
```

---

## Step 6: View User Profile

After login, the Profile page displays:

* User ID
* Name
* Email

---

# API Endpoints (Postman)

### User Registration

```
POST /api/auth/signup
```

### User Login

```
POST /api/auth/login
```

### Fetch User Profile

```
GET /api/user/profile/{email}
```

---

# Assumptions

* Each user has a unique email address.
* Passwords are securely stored using BCrypt encryption.
* User profile is retrieved using the registered email.
* The application demonstrates basic authentication functionality.
* JWT-based authentication is not implemented in this version.

---

# AI-Assisted Development

This project was developed with the assistance of **ChatGPT**. It was used to understand the Spring Boot project structure, generate boilerplate code for controllers, services, repositories, configure Spring Security, debug Maven dependency issues, resolve runtime errors, and assist with Git/GitHub integration.

One of the primary challenges encountered during development was resolving dependency conflicts and configuring the project environment correctly. ChatGPT helped identify the root causes of these issues and suggested appropriate solutions. All generated code was manually reviewed, tested using Postman and the browser interface, and validated to ensure the application functioned correctly before submission.
