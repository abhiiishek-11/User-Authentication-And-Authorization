# 🔐 User Authentication and Authorization System

> 🎓 BEL Internship Project  
> A secure Django-based authentication and authorization system with user management, password recovery, and CAPTCHA verification.

## 📌 Project Overview

This project is a web-based authentication system developed using Django during an internship at Bharat Electronics Limited (BEL).

It provides secure user authentication, authorization, password management, CAPTCHA verification, and user administration features. The project demonstrates the implementation of authentication workflows commonly used in enterprise web applications.

---

## 🚀 Tech Stack

- Python
- Django
- HTML
- CSS
- SQLite
- Bootstrap

---

## ✨ Features

- 🔐 Secure User Login
- 👤 User Registration
- 🔑 Password Change
- 🔒 Authentication & Authorization
- 👨‍💼 Admin User Management
- ➕ Add Users
- ✏️ Edit Users
- ❌ Delete Users
- 🤖 CAPTCHA Verification
- 📱 Responsive User Interface

---

## 📂 Project Structure

```text
User-Authentication-And-Authorization/
│
├── authentication/
│   ├── forms.py
│   ├── models.py
│   ├── views.py
│   ├── urls.py
│   └── tokens.py
│
├── bel/
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
│
├── static/
├── templates/
├── manage.py
└── README.md
```

---

## ⚙️ Installation

### Clone the repository

```bash
git clone https://github.com/abhiiishek-11/User-Authentication-And-Authorization.git
```

### Navigate to the project

```bash
cd User-Authentication-And-Authorization
```

### Create a virtual environment

```bash
python -m venv venv
```

### Activate the environment

**Windows**

```bash
venv\Scripts\activate
```

### Install dependencies

```bash
pip install django
```

### Run migrations

```bash
python manage.py migrate
```

### Start the server

```bash
python manage.py runserver
```

Open your browser:

```
http://127.0.0.1:8000
```

---

## 📋 Modules

### User

- Login
- Change Password
- CAPTCHA Verification

### Administrator

- Add User
- Edit User
- Delete User
- Manage Users

---

## 🔮 Future Improvements

- Email Verification
- Two-Factor Authentication (2FA)
- Password Reset via Email
- Role-Based Access Control
- JWT Authentication
- Docker Deployment

---

## 👨‍💻 Author

**S Abhishek**

GitHub: https://github.com/abhiiishek-11