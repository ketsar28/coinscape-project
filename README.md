# 💰 COINSCAPE - Digital E-Wallet Application

![Java](https://img.shields.io/badge/Java-11-orange?style=flat&logo=java)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-2.7.16-green?style=flat&logo=spring)
![MySQL](https://img.shields.io/badge/MySQL-8.0+-blue?style=flat&logo=mysql)
![JWT](https://img.shields.io/badge/JWT-Enabled-red?style=flat&logo=json-web-tokens)
![Docker](https://img.shields.io/badge/Docker-Ready-blue?style=flat&logo=docker)

**Coinscape** is a comprehensive digital e-wallet application built with Spring Boot that enables users to manage digital transactions, top-up balances, transfer funds, and upgrade to premium accounts. The platform features a robust admin panel for transaction oversight and user management.

---

## 📋 Table of Contents

- [Features](#-features)
- [Technologies](#-technologies)
- [Architecture](#-architecture)
- [Getting Started](#-getting-started)
- [API Documentation](#-api-documentation)
- [Database Schema](#-database-schema)
- [Configuration](#-configuration)
- [Docker Deployment](#-docker-deployment)
- [Security](#-security)
- [Project Structure](#-project-structure)
- [Contributing](#-contributing)
- [Connect With Me](#-connect-with-me)
- [License](#-license)

---

## ✨ Features

### User Features
- 🔐 **User Registration & Authentication** - Secure JWT-based authentication system
- 💳 **Digital Wallet Management** - Personal balance tracking and management
- 💸 **Top-Up Functionality** - Add funds to wallet via multiple payment methods
- 🔄 **Fund Transfer** - Send money to other registered users
- ⭐ **Premium Upgrade** - Request and activate premium account status
- 📊 **Transaction History** - Complete transaction tracking with detailed records
- 👤 **Profile Management** - Update personal information and account details

### Admin Features
- 🛡️ **Admin Panel** - Comprehensive administrative dashboard
- 👥 **User Management** - Search, filter, and manage user accounts
- ✅ **Upgrade Approvals** - Review and approve premium upgrade requests
- 📈 **Profit Tracking** - Monitor transaction fees and platform earnings
- 🔍 **Advanced Search** - Filter users by name, email, phone, or balance range
- 📄 **Pagination Support** - Efficient data browsing with pagination

### Transaction Features
- 💰 **Multiple Transaction Types** - Top-up, Transfer, and Upgrade transactions
- 💳 **Payment Methods** - Bank transfer and Agent-based payments
- 📝 **Detailed Records** - Transaction amounts, charges, and payment details
- 🔎 **Transaction Search** - Filter transactions by multiple criteria
- 📊 **Transaction Reports** - Comprehensive transaction history for users

---

## 🛠 Technologies

### Backend
- **Java 11** - Core programming language
- **Spring Boot 2.7.16** - Application framework
- **Spring Data JPA** - Database persistence layer
- **Spring Security** - Authentication and authorization
- **Spring Web MVC** - RESTful API development
- **Spring Validation** - Request validation

### Database
- **MySQL 8.0+** - Relational database
- **Hibernate** - JPA implementation with MySQL8Dialect

### Security
- **JWT (JSON Web Tokens)** - Token-based authentication (JJWT 0.9.1)
- **BCrypt** - Password encryption and hashing

### Development Tools
- **Lombok** - Boilerplate code reduction
- **Spring Boot DevTools** - Hot reload during development
- **Maven** - Dependency management and build automation

### Deployment
- **Docker** - Containerization (OpenJDK 11 base image)

---

## 🏗 Architecture

Coinscape follows a **layered architecture** pattern with clear separation of concerns:

```
┌─────────────────────────────────────┐
│         Controllers Layer           │  ← REST API Endpoints
├─────────────────────────────────────┤
│          Service Layer              │  ← Business Logic
├─────────────────────────────────────┤
│        Repository Layer             │  ← Data Access
├─────────────────────────────────────┤
│         Database (MySQL)            │  ← Persistence
└─────────────────────────────────────┘
```

### Design Patterns
- **MVC Pattern** - Model-View-Controller architecture
- **Repository Pattern** - Data access abstraction
- **Service Layer Pattern** - Business logic encapsulation
- **DTO Pattern** - Data transfer objects for API contracts
- **Builder Pattern** - Object construction (via Lombok)

---

## 🚀 Getting Started

### Prerequisites
- Java JDK 11 or higher
- Maven 3.6+
- MySQL 8.0+
- Docker (optional)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/ketsar28/coinscape-project.git
   cd coinscape-project
   ```

2. **Configure Database**

   Create a MySQL database:
   ```sql
   CREATE DATABASE coinscape_db;
   ```

3. **Set Environment Variables**

   Create environment variables or update `application.properties`:
   ```bash
   export DB_HOST=localhost
   export DB_PORT=3306
   export DB_NAME=coinscape_db
   export DB_USER=your_mysql_username
   export DB_PASSWORD=your_mysql_password
   ```

4. **Import Database Schema**
   ```bash
   mysql -u your_username -p coinscape_db < database.sql
   ```

5. **Build the Application**
   ```bash
   mvn clean install
   ```

6. **Run the Application**
   ```bash
   mvn spring-boot:run
   ```

   Or run the JAR file:
   ```bash
   java -jar target/coinscape-0.0.1-SNAPSHOT.jar
   ```

7. **Access the Application**
   ```
   Base URL: http://localhost:8080
   API Base: http://localhost:8080/api/v1
   ```

---

## 📚 API Documentation

### Authentication Endpoints

#### Register User
```http
POST /api/v1/auth/register/user
Content-Type: application/json

{
  "username": "johndoe",
  "password": "securePassword123",
  "name": "John Doe",
  "email": "john@example.com",
  "phone": "081234567890"
}
```

#### Register Admin
```http
POST /api/v1/auth/register/admin
Content-Type: application/json

{
  "username": "admin01",
  "password": "adminPassword123",
  "name": "Admin User",
  "email": "admin@coinscape.com",
  "phone": "081234567890"
}
```

#### Login
```http
POST /api/v1/auth/login
Content-Type: application/json

{
  "username": "johndoe",
  "password": "securePassword123"
}

Response:
{
  "statusCode": 200,
  "message": "Login successful",
  "data": {
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "role": "ROLE_REGULAR_USER"
  }
}
```

### User Endpoints

#### Get User Profile
```http
GET /api/users/{user_id}
Authorization: Bearer {jwt_token}
```

#### Update User Profile
```http
PUT /api/users
Authorization: Bearer {jwt_token}
Content-Type: application/json

{
  "id": "user_id",
  "name": "Updated Name",
  "email": "newemail@example.com",
  "phone": "081234567890"
}
```

#### Get Transaction History
```http
GET /api/users/history/{user_id}
Authorization: Bearer {jwt_token}
```

### Transaction Endpoints

#### Create Top-Up Transaction
```http
POST /api/transactions
Authorization: Bearer {jwt_token}
Content-Type: application/json

{
  "userId": "user_id",
  "type": "TOP_UP",
  "amount": 100000,
  "paymentMethod": "BANK"
}
```

#### Create Transfer Transaction
```http
POST /api/transactions
Authorization: Bearer {jwt_token}
Content-Type: application/json

{
  "userId": "sender_id",
  "recipientId": "receiver_id",
  "type": "TRANSFER",
  "amount": 50000,
  "paymentMethod": "BANK"
}
```

#### Create Premium Upgrade Transaction
```http
POST /api/transactions/upgrade
Authorization: Bearer {jwt_token}
Content-Type: application/json

{
  "userId": "user_id",
  "paymentMethod": "BANK"
}
```

#### Get Transaction Details
```http
GET /api/transactions/{transaction_id}
Authorization: Bearer {jwt_token}
```

#### List All Transactions (with filters)
```http
GET /api/transactions?userId={id}&type={type}&page={page}&size={size}
Authorization: Bearer {jwt_token}
```

### Admin Endpoints

#### Approve Premium Upgrade
```http
POST /api/admin/upgrade
Authorization: Bearer {admin_jwt_token}
Content-Type: application/json

{
  "adminId": "admin_id",
  "upgradeRequestId": "request_id",
  "status": "ACCEPT"
}
```

#### List All Users (with search and filters)
```http
GET /api/admin/users?name={name}&email={email}&phone={phone}&minBalance={min}&maxBalance={max}&page={page}&size={size}
Authorization: Bearer {admin_jwt_token}
```

#### Get Admin Profile
```http
GET /api/admin/{admin_id}
Authorization: Bearer {admin_jwt_token}
```

#### List All Admins
```http
GET /api/admin?page={page}&size={size}
Authorization: Bearer {admin_jwt_token}
```

---

## 🗄 Database Schema

### Main Tables

#### m_user
- `id` (VARCHAR) - Primary Key
- `name` (VARCHAR) - User full name
- `email` (VARCHAR) - Email address
- `phone` (VARCHAR) - Phone number
- `balance` (DECIMAL) - Wallet balance
- `is_premium` (BOOLEAN) - Premium status
- `premium_activated_date` (DATETIME) - Premium activation date

#### m_admin
- `id` (VARCHAR) - Primary Key
- `name` (VARCHAR) - Admin full name
- `email` (VARCHAR) - Email address
- `phone` (VARCHAR) - Phone number
- `profit` (DECIMAL) - Total profit from transactions

#### m_user_credential
- `id` (VARCHAR) - Primary Key
- `username` (VARCHAR) - Login username
- `password` (VARCHAR) - Encrypted password

#### m_transaction
- `id` (VARCHAR) - Primary Key
- `user_id` (VARCHAR) - Foreign Key to m_user
- `recipient_id` (VARCHAR) - Foreign Key to m_user (for transfers)
- `type` (ENUM) - Transaction type (TOP_UP, TRANSFER, UPGRADE)
- `amount` (DECIMAL) - Transaction amount
- `transaction_date` (DATETIME) - Transaction timestamp

#### m_detail_transaction
- `id` (VARCHAR) - Primary Key
- `transaction_id` (VARCHAR) - Foreign Key to m_transaction
- `charge` (DECIMAL) - Transaction fee
- `payment_method` (ENUM) - Payment method (BANK, AGENT)

#### m_upgrade_request
- `id` (VARCHAR) - Primary Key
- `user_id` (VARCHAR) - Foreign Key to m_user
- `status` (ENUM) - Request status (PENDING, ACCEPT, REJECT)

#### m_role
- `id` (VARCHAR) - Primary Key
- `role` (ENUM) - Role name (ROLE_REGULAR_USER, ROLE_PREMIUM_USER, ROLE_ADMIN)

#### m_user_role
- `user_credential_id` (VARCHAR) - Foreign Key to m_user_credential
- `role_id` (VARCHAR) - Foreign Key to m_role

---

## ⚙ Configuration

### Application Properties

Located at `src/main/resources/application.properties`:

```properties
# Database Configuration
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver
spring.datasource.username=${DB_USER}
spring.datasource.password=${DB_PASSWORD}
spring.datasource.url=jdbc:mysql://${DB_HOST}:${DB_PORT}/${DB_NAME}

# JPA/Hibernate Configuration
spring.jpa.hibernate.ddl-auto=update
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MySQL8Dialect

# JWT Configuration
coinscape.jwt.secret=404E635266556A586E3272357538782F413F4428472B4B6250645367566B5970
coinscape.jwt.expiration=86400000  # 24 hours in milliseconds
```

### Environment Variables

Set these environment variables before running:

- `DB_HOST` - MySQL host (default: localhost)
- `DB_PORT` - MySQL port (default: 3306)
- `DB_NAME` - Database name (default: coinscape_db)
- `DB_USER` - MySQL username
- `DB_PASSWORD` - MySQL password

---

## 🐳 Docker Deployment

### Build Docker Image

```bash
# Build the Maven project first
mvn clean package

# Build Docker image
docker build -t coinscape:latest .
```

### Run with Docker

```bash
docker run -d \
  --name coinscape-app \
  -p 8080:8080 \
  -e DB_HOST=mysql-host \
  -e DB_PORT=3306 \
  -e DB_NAME=coinscape_db \
  -e DB_USER=root \
  -e DB_PASSWORD=password \
  coinscape:latest
```

### Docker Compose (Recommended)

Create a `docker-compose.yml`:

```yaml
version: '3.8'

services:
  mysql:
    image: mysql:8.0
    environment:
      MYSQL_ROOT_PASSWORD: rootpassword
      MYSQL_DATABASE: coinscape_db
    ports:
      - "3306:3306"
    volumes:
      - mysql-data:/var/lib/mysql
      - ./database.sql:/docker-entrypoint-initdb.d/init.sql

  coinscape-app:
    build: .
    ports:
      - "8080:8080"
    environment:
      DB_HOST: mysql
      DB_PORT: 3306
      DB_NAME: coinscape_db
      DB_USER: root
      DB_PASSWORD: rootpassword
    depends_on:
      - mysql

volumes:
  mysql-data:
```

Run with:
```bash
docker-compose up -d
```

---

## 🔒 Security

### Authentication Flow
1. User/Admin registers or logs in with username and password
2. Password is encrypted using BCrypt before storage
3. Upon successful login, JWT token is generated
4. Token is valid for 24 hours (configurable)
5. Token must be included in Authorization header for protected endpoints

### Authorization
- **Regular Users** - Can access user endpoints, perform transactions
- **Premium Users** - Enhanced features and benefits
- **Admins** - Full access to admin panel and user management

### Password Security
- All passwords are hashed using BCrypt
- Minimum password strength validation on registration
- Passwords never stored in plain text

### API Security
- All endpoints (except auth) require valid JWT token
- CORS configuration for cross-origin requests
- Request validation on all DTOs
- Custom error handling for security exceptions

---

## 📁 Project Structure

```
coinscape-project/
├── src/
│   ├── main/
│   │   ├── java/com/enigma/coinscape/
│   │   │   ├── CoinscapeApplication.java       # Main entry point
│   │   │   ├── controllers/                    # REST Controllers
│   │   │   │   ├── AdminController.java
│   │   │   │   ├── AuthController.java
│   │   │   │   ├── ExceptionController.java
│   │   │   │   ├── TransactionController.java
│   │   │   │   └── UserController.java
│   │   │   ├── entities/                       # JPA Entities
│   │   │   │   ├── Admin.java
│   │   │   │   ├── DetailTrans.java
│   │   │   │   ├── Role.java
│   │   │   │   ├── Transaction.java
│   │   │   │   ├── UpgradeRequest.java
│   │   │   │   ├── User.java
│   │   │   │   ├── UserCredential.java
│   │   │   │   ├── UserDetailImpl.java
│   │   │   │   └── constants/                  # Enums and Constants
│   │   │   ├── repository/                     # Data Access Layer
│   │   │   ├── security/                       # Security Configuration
│   │   │   │   ├── AuthTokenFilter.java
│   │   │   │   ├── BCriptUtils.java
│   │   │   │   ├── JwtUtils.java
│   │   │   │   └── SecurityConfiguration.java
│   │   │   ├── service/                        # Business Logic
│   │   │   │   └── impl/                       # Service Implementations
│   │   │   └── utils/                          # Utility Classes
│   │   └── resources/
│   │       └── application.properties          # Configuration
│   └── test/                                   # Unit Tests
├── database.sql                                # Database Schema
├── Dockerfile                                  # Docker Configuration
├── pom.xml                                     # Maven Dependencies
└── README.md                                   # This file
```

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to check the issues page or create a pull request.

### Development Guidelines
1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 🌐 Connect With Me

I'm always open to discussing new projects, creative ideas, or opportunities to collaborate!

<div align="center">

[![GitHub](https://img.shields.io/badge/GitHub-ketsar28-181717?style=for-the-badge&logo=github)](https://github.com/ketsar28/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Ketsar_Ali-0077B5?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/ketsarali/)
[![Instagram](https://img.shields.io/badge/Instagram-ketsar.aaw-E4405F?style=for-the-badge&logo=instagram)](https://www.instagram.com/ketsar.aaw/)
[![HuggingFace](https://img.shields.io/badge/HuggingFace-ketsar-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)](https://huggingface.co/ketsar)
[![Streamlit](https://img.shields.io/badge/Streamlit-ketsar28-FF4B4B?style=for-the-badge&logo=streamlit)](https://share.streamlit.io/user/ketsar28)
[![WhatsApp](https://img.shields.io/badge/WhatsApp-Chat-25D366?style=for-the-badge&logo=whatsapp)](https://api.whatsapp.com/send/?phone=6285155343380&text=Hello%20Ketsar!)

</div>

### 📧 Get in Touch
- **Email**: Available on LinkedIn profile
- **Portfolio**: [GitHub Profile](https://github.com/ketsar28/)
- **AI/ML Projects**: [HuggingFace](https://huggingface.co/ketsar)
- **Data Science Apps**: [Streamlit](https://share.streamlit.io/user/ketsar28)

---

## 📄 License

**Copyright © 2025 Ketsar Ali**

This project and all associated source code, documentation, and assets are the exclusive property of **Ketsar Ali**. All rights reserved.

### Terms of Use
- This software is provided for educational and portfolio demonstration purposes
- Unauthorized copying, modification, distribution, or commercial use of this software is strictly prohibited without explicit written permission from the copyright holder
- Any use of this code must include proper attribution to the original author

### Permissions
For licensing inquiries, collaboration opportunities, or permission requests, please contact me through any of the social media platforms listed above.

---

<div align="center">

**Made with ❤️ by [Ketsar Ali](https://github.com/ketsar28/)**

⭐ If you find this project helpful, please consider giving it a star!

</div>
