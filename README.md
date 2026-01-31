# Hospital Management System (Spring Boot Backend)

This is a comprehensive backend application for a Hospital Management System, built with **Spring Boot 3**, **Spring Data JPA**, **Spring Security**, and **PostgreSQL**. It provides a robust RESTful API to manage hospital operations, including patient registration, doctor onboarding, appointment scheduling, and administrative tasks.

## 🚀 Key Features

*   **Authentication & Authorization**:
    *   Secure **JWT-based stateless authentication**.
    *   **OAuth2 Client** support (e.g., Google/Facebook login).
    *   **Role-Based Access Control (RBAC)** with dynamic permissions for Admins, Doctors, and Patients.
*   **User Management**:
    *   **Patients**: Profile management, Appointment booking.
    *   **Doctors**: Appointment viewing, Profile management.
    *   **Admins**: Doctor onboarding, Patient oversight, System-wide management.
*   **Appointment System**:
    *   Schedule new appointments (Patient -> Doctor).
    *   View appointment history.
    *   Relationship mapping between Patients, Doctors, and Appointments.
*   **API Architecture**:
    *   Follows modern **RESTful design principles**.
    *   Uses **DTOs (Data Transfer Objects)** for clean separation between API entities and Database entities.
    *   Integrated **Global Exception Handling** for consistent error responses.
    *   **Pagination & Sorting** support for list endpoints.

## 🏗️ Architecture

The project follows a standard **Layered Architecture** to separate concerns and ensure maintainability:

1.  **Controller Layer** (`com...controller`):
    *   Handles incoming HTTP requests (GET, POST, etc.).
    *   Validates input and maps DTOs.
    *   Delegates business logic to the Service layer.
    *   *Examples*: `AuthController`, `AdminController`, `PatientController`.
2.  **Service Layer** (`com...service`):
    *   Contains the core business logic.
    *   Transactional management.
    *   *Examples*: `AppointmentService`, `PatientService`, `AuthService`.
3.  **Repository Layer** (`com...repository`):
    *   Interfaces with the database using **Spring Data JPA**.
    *   Abstracts raw SQL queries into method names.
    *   *Examples*: `DoctorRepository`, `AppointmentRepository`.
4.  **Security Layer** (`com...security`):
    *   Configures the `SecurityFilterChain`.
    *   Implements `JwtAuthFilter` for token validation.
    *   Handles OAuth2 success flows.
5.  **Entities** (`com...entity`):
    *   JPA Entities mapping to PostgreSQL tables (`Patient`, `Doctor`, `Appointment`, `User`).

## 🛠️ Technology Stack

*   **Java**: 21
*   **Framework**: Spring Boot 3.5.3
*   **Database**: PostgreSQL
*   **Security**: Spring Security 6, JWT (jjwt), OAuth2
*   **Tools**: Lombok (Code reduction), ModelMapper (DTO Mapping)
*   **Build Tool**: Maven

## ⚙️ Setup & Installation

### Prerequisites
*   Java Development Kit (JDK) 21
*   Maven
*   PostgreSQL installed and running locally

### Configuration
1.  **Clone the repository**.
2.  **Configure Database**:
    Open `src/main/resources/application.properties` and update your PostgreSQL credentials:
    ```properties
    spring.datasource.url=jdbc:postgresql://localhost:5432/hospitalDB
    spring.datasource.username=YOUR_DB_USERNAME
    spring.datasource.password=YOUR_DB_PASSWORD
    ```
3.  **JWT Configuration**:
    Ensure `jwt.secretKey` is set (or use the default for development).

### Running the Application
Run the following command in the root directory:
```bash
mvn spring-boot:run
```
The application will start on **port 8080** with context path `/api/v1`.
*   Base URL: `http://localhost:8080/api/v1`

## 🧪 API Endpoints (Quick Reference)

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| **POST** | `/api/v1/auth/login` | User Login (Returns JWT) |
| **POST** | `/api/v1/patients/appointments` | Create new appointment |
| **GET** | `/api/v1/doctors/appointments` | View assigned appointments |
| **POST** | `/api/v1/admin/onBoardNewDoctor` | Admin: Onboard a new doctor |
| **GET** | `/api/v1/admin/patients` | Admin: List all patients (Paginated) |
