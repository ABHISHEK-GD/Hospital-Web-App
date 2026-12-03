# Hospital Management System

A web-based Hospital Management System developed using Java, JSP, Servlets, JDBC, and MySQL. This application helps manage patient records efficiently through a simple and user-friendly interface.

## Features

- **Add Patient:** Register new patients with their personal details.
- **View Patients:** Display all registered patient records.
- **Update Patient:** Modify existing patient information.
- **Delete Patient:** Remove patient records from the database.
- **Patient Search:** Search and retrieve patient records.
- **Patient Reports:** Generate and view patient-related reports.

## Technologies Used

| Technology | Purpose |
|---|---|
| Java | Backend programming |
| JSP | Dynamic web pages |
| Java Servlets | Request handling and application logic |
| HTML | Page structure |
| CSS | Styling and UI |
| JDBC | Database connectivity |
| MySQL | Database management |
| Apache Tomcat 9 | Web server |
| Eclipse IDE | Development environment |

## Project Structure

```text
HospitalManagementSystem/
│
├── src/
│   └── com/
│       ├── dao/
│       ├── model/
│       └── servlet/
│
├── WebContent/
│   ├── index.jsp
│   ├── patientadd.jsp
│   ├── patientupdate.jsp
│   ├── patientdelete.jsp
│   ├── patientdisplay.jsp
│   ├── reports.jsp
│   ├── report_form.jsp
│   └── report_result.jsp
│
└── README.md
```

## Database Configuration

**Database Name:** `hospital_db`

The application uses MySQL to store patient information.

1. Create a database named `hospital_db`.
2. Configure the MySQL connection details in the database connection class.
3. Create the required patient table with the following fields:

- PatientID (Primary Key, Auto Increment)
- Name
- Age
- Gender
- Contact
- Address
- DOB

## Installation and Setup

1. Clone the repository:

```bash
git clone https://github.com/your-username/HospitalManagementSystem.git
```

2. Open Eclipse IDE.
3. Import the project as an Existing Dynamic Web Project.
4. Configure the MySQL database and update the JDBC connection credentials.
5. Make sure Apache Tomcat 9 is configured in Eclipse.
6. Run the project on the Tomcat server.
7. Open the application in your browser:

```text
http://localhost:8080/HospitalManagementSystem/
```

## Project Objective

The main objective of this project is to simplify patient record management in hospitals by providing basic CRUD (Create, Read, Update, Delete) operations through a web-based application.

## Developer

**Abhishek G D**

- GitHub: https://github.com/ABHISHEK-GD
- LinkedIn: https://www.linkedin.com/in/abhishek-g-d-72917135b
