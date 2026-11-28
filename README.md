CraveDash – Food Ordering and Fulfillment System
About the Project
CraveDash is a food ordering and fulfillment system developed using Microservices Architecture. It connects customers with restaurants and provides an easy way to browse menus, place food orders, make online payments, and track orders. Restaurants can also manage their menus and update food availability in real time.
The main aim of this project is to build a secure, scalable, and reliable food ordering platform using Spring Boot Microservices.

Microservices
Eureka Server: Registers and discovers all available microservices.
API Gateway: Acts as a single entry point and routes client requests to the appropriate services.
Auth Service: Handles user authentication and generates JWT tokens.
Restaurant Service: Manages restaurant details, menus, and food availability.
Order Service: Handles order placement, processing, and tracking.
Payment Service: Manages payment transactions.

Technologies Used
Java
Spring Boot
Spring Cloud Gateway
Eureka
Spring Security and JWT
PostgreSQL
Maven
JUnit and Mockito
Git and GitHub
Postman / REST Client

Key Features
Secure APIs using JWT authentication.
Centralized request handling through API Gateway.
Service registration and discovery using Eureka.
Load balancing for handling multiple requests.
Communication between Order, Restaurant, and Payment services.
Restaurant menu management and availability updates.
Food order placement and tracking.
Unit and integration testing.

Order Workflow
The customer logs in and receives a JWT token.
The customer views available restaurants and menus.
The customer selects food items and places an order.
The Order Service checks item availability through the Restaurant Service.
The Payment Service processes the payment.
The customer can track the order status.

Project Structure

CraveDash/
├── eureka-server/
├── api-gateway/
├── auth-service/
├── restaurant-service/
├── order-service/
├── payment-service/
└── README.md

How to Run

Clone the GitHub repository.
Open the project in Spring Tool Suite or VS Code.
Configure PostgreSQL database details for each service.
Start the Eureka Server.
Start the Auth, Restaurant, Order, and Payment services.
Start the API Gateway.
Check service registration in the Eureka Dashboard.
Test the APIs using Postman or REST Client.

Testing
JUnit and Unit are used for unit testing, while integration tests are used to verify API functionality and communication between microservices.

Conclusion

CraveDash provides a modular food ordering platform where customers can easily order food and make payments. Using JWT, API Gateway, Eureka Discovery, and Load Balancing helps make the application secure, scalable, and easier to maintain.

Contributors

Nomula Pranathi
Saddala Jayasree
Mentem Bhashvika

License

This project is developed for academic purposes.
