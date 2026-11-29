# 🍽️ Gomantak Saguti – Restaurant Management System

A student project developed to manage restaurant operations using Java, Spring Boot and MySQL.

## 📌 Project Overview

Gomantak Saguti is a Restaurant Management System designed to simplify restaurant activities such as menu management, order placement, table reservations, kitchen operations and billing.

The project uses Spring Boot for backend development and MySQL for storing and managing data.

## ✨ Features

- **Food Menu:** Browse food items, categories and prices.
- **Order Management:** Place orders, view order details and track order status.
- **Table Management:** Add, update and manage restaurant tables.
- **Table Reservations:** Check table availability and book tables.
- **Kitchen Management:** Separate interfaces for Main Kitchen, Bakery and Beverages.
- **Billing:** Calculate food subtotal, booking charges, GST and total amount.
- **Payment Management:** Select Cash, UPI or Card and maintain payment status.
- **Admin Interface:** Access restaurant management features.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Java 21 | Backend programming |
| Spring Boot 4.1.1 | Backend framework |
| Spring Data JPA | Database operations |
| MySQL | Database |
| MySQL Workbench | Database management |
| HTML | Frontend structure |
| CSS | Frontend styling |
| JavaScript | Frontend functionality |
| Maven | Project build management |

## 📂 Project Structure

```text
restaurant-management/
│
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── restaurant_management/
│   │   │       ├── controller/
│   │   │       ├── service/
│   │   │       ├── repository/
│   │   │       ├── entity/
│   │   │       └── dto/
│   │   │
│   │   └── resources/
│   │       ├── static/
│   │       └── application.properties
│   │
│   └── test/
│
├── payment-upgrade.sql
├── pom.xml
├── .gitignore
└── README.md
```

## ⚙️ Installation and Setup

### 1. Requirements

- Java JDK 21
- MySQL Server
- MySQL Workbench
- Maven
- Visual Studio Code or another Java IDE

### 2. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 3. Create the Database

Open MySQL Workbench and execute:

```sql
CREATE DATABASE restaurant_db;
```

### 4. Configure Database Credentials

Update the environment variables in your terminal.

For Windows PowerShell:

```powershell
$env:DB_USERNAME="root"
$env:DB_PASSWORD="YOUR_MYSQL_PASSWORD"
```

The database configuration is maintained in `application.properties`. Do not upload actual database passwords.

### 5. Run the Application

Open the project directory containing `pom.xml` and execute:

```bash
mvn spring-boot:run
```

### 6. Open the Application

After successful startup, open:

```text
http://localhost:8080/menu.html
```

## 🔗 Backend API Modules

| API Endpoint | Description |
|---|---|
| `/api/menu` | Menu item management |
| `/api/orders` | Order management |
| `/api/tables` | Restaurant table management |
| `/api/table-reservations` | Table reservation management |

## 💳 Payment Information

The payment functionality is implemented as a demonstration for this student project. Cash, UPI and Card options are available in the interface, but no real payment gateway or bank transaction is integrated.

## 🎓 Project Purpose

This project was developed as part of my engineering learning experience to gain practical knowledge of Java, Spring Boot, database connectivity, REST APIs and frontend development.

---

**Developed as a Second-Year Engineering Student Project.**