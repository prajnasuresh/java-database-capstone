This Spring Boot application uses both MVC and REST controllers. Thymeleaf templates are used for the Admin and Doctor dashboards, while REST APIs serve all other modules. The application interacts with two databases—MySQL (for patient, doctor, appointment, and admin data) and MongoDB (for prescriptions). All controllers route requests through a common service layer, which in turn delegates to the appropriate repositories. MySQL uses JPA entities while MongoDB uses document models.

We have 5 different layers to design the architecture of Smart Management Clinic System
1. Interface Layer  - Uses thymeleaf templates and exposes the Controller endpoints to render the HTML page, It makes use of RestFul endpoints to communicate Http requests from the server and return the response.
2. Controller Layer - When a user interacts with the application (e.g., clicking a button or submitting a form), the request is routed to a backend controller based on the URL path and the HTTP method.

Requests for server-rendered views are handled by Thymeleaf Controllers, which return .html templates that will be filled with dynamic data and rendered in the browser.
Requests from API consumers are handled by REST Controllers, which process the input, call backend logic, and return responses in JSON format

3. Service Layer : All controllers delegate logic to the Service Layer, which acts as the heart of the backend system. This layer:

Applies business rules and validations
Coordinates workflows across multiple entities (e.g., checking doctor availability before scheduling an appointment)
Ensures a clean separation between controller logic and data access
By isolating business logic here, the application becomes more maintainable, testable, and easier to scale.

4. Repository Layer : MySQL Repositories, which use Spring Data JPA to manage structured relational data like patients, doctors, appointments, and admin records.
   MongoDB Repository, which uses Spring Data MongoDB to manage document-based records like prescriptions.
   Repositories abstract the database access logic and expose a simple, declarative interface for fetching and persisting data.

5. Database access
   Each repository interfaces directly with the underlying database engine:

MySQL stores all core entities that benefit from a normalized relational schema and constraints—such as users, roles, and appointments.
MongoDB stores flexible and nested data structures, such as prescriptions, which may vary in format and allow for rapid schema evolution.
This dual-database setup leverages the strengths of both structured and unstructured data storage approaches.

6. Once data is retrieved from the database, it is mapped into Java model classes that the application can work with. This process is known as model binding.

In the case of MySQL, data is converted into JPA entities, which represent rows in relational tables and are annotated with @Entity.
For MongoDB, data is loaded into document objects, typically annotated with @Document, which map to BSON/JSON structures in collections.
These model classes provide a consistent, object-oriented representation of the data across the application layers.

7. Application models in use
   Finally, the bound models are used in the response layer:

In MVC flows, models are passed from the controller to Thymeleaf templates, where they are rendered as dynamic HTML for the browser.
In REST flows, the same models (or transformed DTOs) are serialized into JSON and sent back to the client as part of an HTTP response.
This marks the end of the request-response cycle, delivering either a full web page or structured API data, depending on the consumer.