Student API – Spring Boot + MongoDB
Project Overview
The Student API is a RESTful web service built using Spring Boot and MongoDB. It allows users to perform basic CRUD operations (Create, Read, Update, Delete) on student data using HTTP requests.
This project demonstrates backend development concepts, API design, and database integration.
🛠 Tech Stack

Java
Spring Boot
Spring Web
Spring Data MongoDB
MongoDB
Maven
Postman (for API testing)

📁 Project Structure
StudentAPI/

├── src/

│   └── main/

│       ├── java/com/example/studentapi/

│       │   ├── controller/

│       │   ├── model/

│       │   └── repository/

│       │   └── StudentApiApplication.java

│       └── resources/

│           └── application.properties

├── pom.xml

├── mvnw

└── README.md
🚀 Setup Instructions

Clone Repository
git clone https://github.com/dilasha-11/StudentAPI.git
Open Project
Open in IntelliJ IDEA, Eclipse, or VS Code
Configure MongoDB
Make sure MongoDB is running locally on mongodb://localhost:27017
Run Application
mvn spring-boot:run
Server runs on: http://localhost:8080

📡 API Endpoints
ActionMethodEndpointCreate StudentPOST/studentsGet All StudentsGET/studentsGet Student by IDGET/students/{id}Update StudentPUT/students/{id}Delete StudentDELETE/students/{id}
Request Body Example:
{ "name": "Dilasha", "age": 20, "email": "dilasha@gmail.com" }
🧪 API Testing
You can test all endpoints using Postman, Curl, or a Browser (GET requests only)
⚠️ Common Issues

Ensure MongoDB is running before starting the application
Use correct JSON format in Postman
Do not send null values for integer fields

🎯 Learning Outcomes
This project helped in understanding:

REST API development
Spring Boot architecture
MongoDB integration
CRUD operations
API testing using Postman
Git & GitHub workflow


Group Members: Dilasha Prajapati, Aayush Twayana, Ankit Sapkota and Manoj Patel
Repository Link: https://github.com/dilasha-11/StudentAPI
