
<div align="center">

# 🏥 Healthcare Tourism Management System

🌐 [English](README.md) | [Türkçe](README.tr.md)

### Patient Management · Healthcare Administration · Web Development

![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

**A web-based healthcare tourism management application for organizing patient records, medical services, financial transactions, and patient feedback.**

🌐 **Documentation:** [English](README.md) | [Türkçe](README.tr.md)

🎥 **[Watch the Project Demo](https://youtu.be/qHOyQQmfemw)**

</div>

---

## 🔍 Project Overview

Healthcare tourism involves coordinating services for patients traveling internationally to receive medical care.

Managing patient information, appointments, finances, and feedback can be challenging when these activities are handled separately.

This project explores a centralized web application for healthcare tourism administration.

It was developed using **PHP, MySQL, HTML, CSS, JavaScript, and Bootstrap**.

The application supports patient records, service scheduling, payment tracking, and feedback management through a web interface.

---

## ✨ Key Features

### 🔐 1. User Authentication

- User registration and login
- Password hashing with PHP's `password_hash()`
- Password verification with `password_verify()`
- Session-based authentication
- Access control for authenticated pages

### 👤 2. Patient Management

- Register new patients
- View patient records
- Update existing information
- Delete patient records
- Store patient contact and country information

### 🩺 3. Medical Service Management

- Add medical services
- Assign services to patients
- Schedule service dates
- View and update service details
- Remove service records

### 💳 4. Financial Management

- Record financial transactions
- Track payment amounts
- Monitor payment status
- Update financial information

### ⭐ 5. Patient Feedback

- Record patient feedback
- Manage feedback comments
- Store ratings
- Update existing feedback

---

## 🖥️ Application Preview

### Dashboard

![Healthcare Dashboard](anaSayfa.PNG)

### Patient Management

![Patient Management](hastaListeleme.PNG)

### Medical Service Management

![Medical Services](hizmetListeleme.PNG)

### Financial Management

![Financial Management](odemeKaydi.PNG)

### Feedback Management

![Feedback](yorumEkleme.PNG)

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| PHP | Backend development |
| MySQL | Relational database |
| HTML5 | Page structure |
| CSS3 | Styling |
| Bootstrap 5 | Responsive interface |
| JavaScript | Interactive functionality |
| PDO | Database access |
| PHP Sessions | User authentication state |

---

## 🏗️ Application Architecture

The application follows a PHP-based client-server architecture.

```text
               USER
                 |
                 v
          WEB INTERFACE
        HTML / CSS / JS
                 |
                 v
         PHP APPLICATION
                 |
       +---------+---------+
       |         |         |
       v         v         v
   Patients   Services   Finances
       |         |         |
       +---------+---------+
                 |
                 v
            MYSQL
           DATABASE
```

PHP handles application logic and database interactions.

MySQL stores the application's relational data.

---

## 🗄️ Database Design

The database is defined in `veritabani.sql`.

It contains five main tables:

| Table | Purpose |
|---|---|
| `users` | User accounts and authentication |
| `patients` | Patient records |
| `services` | Medical service records |
| `finances` | Payment information |
| `feedbacks` | Patient feedback and ratings |

Foreign-key relationships connect patient-related services, finances, and feedback to patient records.

---

## 📁 Project Structure

```text
SaglikTurizmiYonetimSistemi/
├── index.php
├── login.php
├── register.php
├── logout.php
├── dashboard.php
│
├── add_patient.php
├── list_patients.php
├── edit_patient.php
├── delete_patient.php
│
├── add_service.php
├── list_services.php
├── edit_service.php
├── delete_service.php
│
├── finance.php
├── edit_finance.php
│
├── feedback.php
├── edit_feedback.php
│
├── inc/
│   ├── db.php
│   ├── header.php
│   └── footer.php
│
├── css/
├── js/
├── veritabani.sql
└── README.md
```

---

## 🚀 Installation

### Requirements

- PHP 8.x
- MySQL
- Apache or another PHP-compatible web server
- XAMPP or a similar local development environment

### Step 1: Clone the Repository

```bash
git clone https://github.com/Rima2002/SaglikTurizmiYonetimSistemi.git
```

### Step 2: Set Up the Local Server

For XAMPP, place the repository inside the `htdocs` directory.

Start Apache and MySQL.

### Step 3: Create the Database

Open phpMyAdmin and create a database named:

```sql
CREATE DATABASE crm_saglik;
```

Import the repository's `veritabani.sql` file into this database.

### Step 4: Configure the Connection

Update the local database settings in:

```text
inc/db.php
```

Use credentials appropriate for your local development environment.

Do not commit real database passwords or production credentials to a public repository.

### Step 5: Run the Application

Open the application in your browser using its directory name, for example:

```text
http://localhost/SaglikTurizmiYonetimSistemi/
```

Register a test user account and explore the application.

---

## 🔒 Security Considerations

The project implements password hashing, prepared SQL statements in reviewed authentication and patient-creation workflows, and PHP session-based authentication.

However, it is an **educational software project**, not a production-ready system for storing real medical records.

Before real-world deployment, further work would be needed on authentication security, access controls, CSRF protection, input validation, sensitive-data protection, and security testing.

**Use fictional patient information when testing or demonstrating the application.**

---

## 🎯 Project Motivation

My interest in healthcare technology motivated me to explore how software systems can support administrative workflows in medical services.

Through this project, I gained practical experience in:

- Designing relational database structures
- Building PHP-based web applications
- Managing user sessions
- Implementing CRUD operations
- Connecting frontend interfaces to backend functionality
- Structuring an application around healthcare-related workflows

The project strengthened my software engineering skills and provided experience with a healthcare-focused application domain.

---

## 🔭 Future Improvements

Potential extensions include:

- Stronger authentication and authorization
- Improved protection of sensitive patient information
- Appointment scheduling enhancements
- Reporting dashboards
- Automated testing
- REST API integration
- More comprehensive deployment documentation

---

<div align="center">

### 👩‍💻 Developed by Rima Farah Eleuch

Computer Engineering Student  
Bursa Technical University, Türkiye

[![GitHub](https://img.shields.io/badge/GitHub-Rima2002-0B4F82?style=for-the-badge&logo=github)](https://github.com/Rima2002)

</div>
