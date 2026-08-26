## Project Overview

This project is a Java-based desktop application for managing various aspects of space exploration data. It provides a graphical user interface (GUI) for interacting with a MySQL database, allowing users to perform CRUD (Create, Read, Update, Modify, and Delete) operations on entities such as Space Stations, Astronauts, Missions, Experiments, Discoveries, Resources, and Locations. The application also includes functionalities for running predefined queries and visualizing resource data.

## Technologies Used

*   Java
*   Java Swing (for GUI)
*   MySQL (database)
*   JDBC (Java Database Connectivity)
*   JFreeChart (for data visualization)

## Setup and Installation

### 1. Database Setup

*   Ensure you have MySQL installed and running on your system.
*   Create a database named `Xero` in your MySQL instance:
    ```sql
    CREATE DATABASE Xero;
    USE Xero;
    ```
*   You will need to create the necessary tables within the `Xero` database. Based on the `Main.java` file, the tables required are: `experiment`, `astronaut`, `discovery`, `resource_set`, `location`, `space_station`, `mission` and `astronauts_performs_experiments`.
    *   **Note**: The SQL script for table creation is not provided in the project files. You will need to create these tables manually or use a tool to generate the schema from the `MainInterface.java` file.
*   Update the database connection details in `MainInterface.java` (url, user, and password) to match your MySQL setup.
    ```java
    // Example:
    String url = "jdbc:mysql://localhost:3306/Xero";
    String user = "your_mysql_username";
    String password = "your_mysql_password";
    ```

### 2.  Application Setup

*   Clone the repository (if applicable): `git clone <repository_url>`
*   Navigate to the project directory: `cd Xero Space Exploratory/Xero`
*   Open the project in a Java IDE (e.g., IntelliJ IDEA, Eclipse).
*   Add the MySQL Connector/J library to your project

## Contributors

*   Muhammad Abdullah
*   Syed Muhammad Rehan
*   Taha Nafis
*   Yousaf Maaz
