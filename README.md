# DemoApplication – Banking Demo Project

## Description
This project is a **Spring Boot application** demonstrating the use of **Hibernate and JPA** with **H2 in-memory database**.  
It allows creating and managing **clients** and their **bank accounts** (`Compte`) with different account types (`EPARGNE`, `COURANT`).

---

## Features
- Create clients and bank accounts
- Automatically populate sample data on startup
- Display all accounts with client association in the console
- Uses H2 in-memory database for easy testing
- Exposes account IDs via REST (if Spring Data REST is enabled)

---

## Technologies Used
- **Java 17**
- **Spring Boot 3.5.9**
- **Spring Data JPA**
- **Hibernate ORM**
- **H2 Database**
- **Maven**

---

## Getting Started

### Requirements
- Java 17+
- Maven
- IDE like IntelliJ IDEA (optional)

### Run Application

1. Clone the repository:
```bash
git clone https://github.com/yourusername/demo.git
cd demo
