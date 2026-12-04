# Pet Adoption Platform

## 1. Project Overview

The **Pet Adoption Platform** is a Java-based web application designed to make the pet adoption process easier and more organized. It connects people who want to adopt pets with shelters that list pets for adoption.

Users can create accounts, log in, explore available pets, and submit adoption applications. Shelters can manage their pet listings, while administrators can manage users, pet listings, and adoption applications.

The main objective of this project is to provide a simple and user-friendly platform that makes pet discovery and adoption management more convenient.

## 2. Technologies Used

| Technology | Purpose |
|---|---|
| Java | Backend development and application logic |
| HTML | Webpage structure |
| CSS | Website styling and responsive design |
| JDBC | Connecting Java with MySQL |
| MySQL | Storing user, pet, and application data |
| MySQL Connector/J | Enabling Java-MySQL connectivity |
| Visual Studio Code | Development environment |

## 3. System Requirements

Before running the project, make sure the following software is installed:

- JDK (Java Development Kit)
- MySQL Server
- MySQL Workbench
- Visual Studio Code or another Java IDE
- MySQL Connector/J library

## 4. Main Features

### User Features
- User registration and login
- Browse available pets
- Search for pets
- View pet details
- Submit adoption applications
- Track adoption application status

### Shelter Features
- Shelter account registration and login
- Add new pet listings
- Submit pet details for admin review
- Manage shelter pet listings

### Admin Features
- Manage registered users
- Review pet listings
- Manage adoption applications
- Approve or reject applications

## 5. Project Structure

The project is organized into backend, frontend, and database components.

- **Main.java:** Handles the Java application and server operations.
- **DBConnection.java:** Manages the connection between Java and MySQL.
- **website/:** Contains the HTML pages and CSS used for the user interface.
- **database/:** Contains the SQL script required to create the database and tables.
- **README.md:** Provides project information and setup instructions.

## 6. Database Setup

1. Open MySQL Workbench.
2. Connect to your MySQL Server.
3. Open the SQL script available in the `database` folder.
4. Execute the script to create the required database and tables.
5. Verify that the database and tables have been created successfully.

## 7. How to Run the Project

1. Clone or download this repository from GitHub.
2. Open the project folder in Visual Studio Code.
3. Make sure the JDK and MySQL Server are installed.
4. Import and execute the SQL script from the `database` folder.
5. Configure the database name, username, and password in `DBConnection.java`.
6. Make sure the MySQL Connector/J library is added to the project.
7. Compile and run `Main.java` using the project's configured Java classpath.
8. Check the terminal for the server startup message.
9. Open the local URL printed in the terminal, for example `http://localhost:8080`.

## 8. Team Members and Responsibilities

The project is developed collaboratively by the following team members:

| Team Member | Responsibilities |
|---|---|
| Sant Kumar | Backend development, Java application logic, JDBC connectivity, and overall project integration |
| Anurag Kumar | Frontend development, HTML page structure, CSS styling, and user interface design |
| Sachin Raj | Database design, MySQL table management, SQL queries, and database testing |
| Ayush Kumar | Adoption application workflow, admin-side functionality, feature testing, and project documentation |

## 9. Future Improvements

The project can be enhanced further by introducing:
- Advanced pet filtering options(Searching for the pet)
- Improved application tracking
- Additional security features(like age limit , phone no , email must have @ ) etc.
- A more detailed shelter management dashboard

## 10. Conclusion

The Pet Adoption Platform demonstrates how Java, JDBC, HTML, CSS, and MySQL can be integrated to develop a web-based application. It provides separate functionality for users, shelters, and administrators while organizing the pet listing and adoption application process in one platform.
