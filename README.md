# Microservices Project

This project is a **Spring Boot Microservices** setup with three services: Admin, Faculty, and Student, registered with a **Eureka Server** for service discovery. It demonstrates a basic microservices architecture with **REST APIs**, **Eureka-based discovery**, and **Docker + Jenkins-based DevOps pipeline**.

---

## **Services**

| Service   | Port  | Description                  |
|----------|-------|------------------------------|
| Eureka   | 8761  | Service registry             |
| Admin    | 2001  | Admin microservice           |
| Faculty  | 2002  | Faculty microservice         |
| Student  | 2003  | Student microservice         |

---

## **Project Structure**

Microservices/
│
├── EurekaServer/
├── AdminService/
├── FacultyService/
├── StudentService/
└── docker-compose.yml
