# Section 1: Architecture Summary

- The Smart Clinic Management System follows a three-tier layered architecture built as a single Spring Boot application. The Presentation layer is split into two paths:
  1. Thymeleaf templates rendered by MVC controllers for server-side pages like the admin login and dashboard shell
  2. Static HTML/CSS/JS pages that consume JSON from REST controllers for dynamic, role-specific views (doctor lists, appointment booking, prescriptions).
- The Application layer holds the business logic in a service layer that both the MVC and REST controllers delegate to, so validation, permission checks, and workflow rules live in one place regardless of which frontend path triggered them.
- Below that, a Data layer uses two persistence mechanisms side by side: Spring Data JPA against MySQL for strongly relational entities — Admin, Doctor, Patient, and Appointment — where foreign keys and referential integrity matter, and Spring Data MongoDB for the Prescription collection, whose shape (variable-length medication lists, free-text notes) doesn't fit a fixed relational schema well.
Security is enforced through Spring Security, using session-based authentication for the Thymeleaf login flow and stateless JWT validation for REST API calls, with role checks (ADMIN, DOCTOR, PATIENT) applied consistently at the controller layer.

# Section 2: Numbered flow of Data and Control

1. The user interacts with the frontend, either through a Thymeleaf-rendered page such as the login screen and admin dashboard, or through a JavaScript-based page that sends REST requests in the background.
2. The request is routed to the appropriate controller. Page-based requests go to an MVC controller, which returns an HTML view. Data requests (doctors, appointments, prescriptions) go to a REST controller, which returns JSON.
3. Before reaching the controller, the request passes through Spring Security. For MVC requests, the session is validated; for REST requests, the JWT in the request header is validated. This determines the user's identity and role, and requests without the required permissions are rejected at this stage.
4. Once authorized, the controller passes the request to the service layer, which contains the business logic, such as checking that an appointment falls within a doctor's available hours.
5. The service layer calls the relevant repository. Relational data (doctors, patients, admins, appointments) is handled through the JPA repository, which queries MySQL. Prescription data is handled through the Mongo repository, which queries MongoDB directly.
6. The data returned from the database is converted into a DTO by the service layer before being sent back, so that internal fields such as password hashes are not exposed and only the required data is included in the response.
7. The response is returned to the frontend. For MVC requests, Thymeleaf renders the data into an HTML page. For REST requests, the JSON response is used by the frontend JavaScript to update the page.

















