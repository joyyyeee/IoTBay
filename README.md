# IoTBay – IoT Device Catalogue Module

IoTBay is a team-built online store for IoT devices, developed as a Java web application for UTS 41025 *Introduction to Software Development* (2025).

**My contribution (Jiayu Dai):** I built the **IoT Device Catalogue** module as my individual feature, covering the servlet controller, the data access layer, the JSP views and the unit tests.

## Features

- **Device catalogue:** view all devices with their name, type, unit price and stock
- **CRUD:** staff can add, edit and delete devices
- **Role-based access control:** add, update and delete requests are checked against the logged-in user's role, and non-staff users get `403 Forbidden`
- **Search:** fuzzy search by device name and type using SQL `LIKE` with prepared statements
- **Input validation:** price and quantity must be non-negative, with an error shown on the form
- **Stock adjustment:** quantity can be increased or decreased, and never drops below zero

## Tech Stack

| Area | Tools |
|---|---|
| Language | Java 21 |
| Web | Jakarta Servlet, JSP |
| Architecture | MVC with a DAO layer |
| Database | SQLite via JDBC |
| Build | Maven |
| Testing | JUnit 4 |

## My Module

| File | Role |
|---|---|
| `controller/IoTDeviceServlet.java` | Handles `/devices` requests: list, search, add, edit, delete, and role checks |
| `model/IoTDevice.java` | Device model |
| `model/dao/IoTDeviceDAO.java` | JDBC data access with prepared statements |
| `webapp/iotdeviceView.jsp`, `webapp/edit.jsp` | Catalogue and edit pages |
| `test/.../IoTDeviceDAOTest.java` | JUnit tests for adding, listing, searching and updating devices |

## Getting Started

1. Clone the repository and open it in an IDE with Maven support (e.g. IntelliJ IDEA or VS Code).
2. Update the SQLite path in `IoTDeviceDAO.java` (`URL`) to point to `database/iotdb.db` on your machine.
3. Deploy the WAR to a Jakarta EE servlet container such as Apache Tomcat 10+.
4. Run the tests with `mvn test`.

## Team

Built as a team project. The original repository is [marinankato/IoTBay](https://github.com/marinankato/IoTBay).
