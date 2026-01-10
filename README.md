# QuickServe – Localized Discovery & Booking Application

## Project Overview
QuickServe is a localized service discovery and booking application that enables users to find nearby service providers, make bookings, and manage service requests.  
The application is built using a full-stack architecture with a Spring Boot backend and a React frontend.

---

## Technologies Used

### Backend
- Java (JDK 17 or above)
- Spring Boot
- Spring Security (JWT Authentication)
- MySQL
- Maven

### Frontend
- React.js
- Axios
- CSS

### Tools
- Git
- Postman
- VS Code / IntelliJ IDEA

---

## Prerequisites

Make sure the following software is installed on your system:

- Java JDK 17+
- Node.js (v18 or above)
- MySQL Server
- Maven
- Git

---

## How to Run the Project

### Step 1: Clone the Repository

git clone https://github.com/puvvuthota-kavyamrutha/QuickServe-Localized-Discovery-Booking-Application.git  
cd QuickServe-Localized-Discovery-Booking-Application

---

### Step 2: Backend Configuration and Execution

1. Create a MySQL database named `quickserve_db`.

2. Update the database configuration in `application.properties`:

spring.datasource.url=jdbc:mysql://localhost:3306/quickserve_db  
spring.datasource.username=root  
spring.datasource.password=your_password  
spring.jpa.hibernate.ddl-auto=update  

3. Run the backend server:

cd backend  
mvn clean install  
mvn spring-boot:run  

4. Backend will start at:

http://localhost:8080

---

### Step 3: Frontend Configuration and Execution

cd frontend  
npm install  
npm start  

Frontend will start at:

http://localhost:3000

---

## Admin Login (Using Postman)

### API Endpoint

POST http://localhost:8080/api/auth/login

### Request Body (JSON)

{
  "email": "admin@quickserve.com",
  "password": "admin123"
}

### Response

- JWT token will be returned
- Use this token as a Bearer Token for accessing secured admin APIs

---

## Testing

- Backend APIs tested using Postman
- Frontend tested using a web browser

---

## Features Implemented

- User Registration and Login
- Admin Authentication through Backend
- Service Provider Discovery
- Booking and Cancellation
- Role-Based Access Control

---

## Important Notes

- Backend must be running before starting the frontend
- MySQL service should be active
- Admin login is handled only through backend APIs

---

## License

This project is developed for academic and educational purposes only.
