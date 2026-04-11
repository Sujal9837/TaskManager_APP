# 📋 Task Manager (React + Spring Boot Fullstack Application)

A Kanban-style Task Manager web application that allows users to efficiently manage tasks across multiple boards using drag-and-drop functionality.

The application is built as a fullstack project with a modern React frontend and a secure Spring Boot backend.

---

## 🌐 Live Demo

Frontend is hosted at:
👉 [https://task-manager-nine-swart.vercel.app/](https://task-manager-nine-swart.vercel.app/)

---

## 🚀 Features

* 🔐 User Authentication

  * Register using email & password
  * OAuth2 login via Google
  * JWT-based secure authentication

* 📌 Board Management

  * Create and manage multiple boards
  * Add and organize columns

* 📝 Task Management

  * Create tasks with:

    * Title & description
    * Priority
    * Assigned date
    * Due date

* 🔄 Drag & Drop

  * Move tasks across columns seamlessly (Kanban style)

* 💾 Persistent Storage

  * All boards and tasks are securely stored in the database

---

## 🧰 Tech Stack

### 🎨 Frontend

* TypeScript
* React
* Redux
* Tailwind CSS
* Material UI
* Bootstrap

### ⚙️ Backend

* Java 21
* Spring Boot 3.2.2
* Spring Web (REST API)
* Spring Data & Validation
* Spring Security (OAuth2, JWT, Cookies, CORS)
* MongoDB

### 🧪 DevOps & Testing

* Docker
* Testcontainers
* JUnit & Mockito

---

## 📁 Project Structure

```
├── frontend/        # React + TypeScript application
├── backend/         # Spring Boot backend
├── docker/          # Docker setup
└── README.md
```

---

## ⚙️ Setup & Installation

### Prerequisites

* Node.js (v18+)
* Java 21
* MongoDB
* Docker (optional)

### ▶️ Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

### ▶️ Backend Setup

```bash
cd backend
./mvnw spring-boot:run
```

---

## 🐳 Run with Docker

```bash
docker-compose up --build
```

---

## 🔐 Authentication & Security

* OAuth2 (Google Login)
* JWT Authentication
* Secure Cookies
* CORS Configuration

---

## 🧪 Testing

### Backend Testing

```bash
./mvnw test
```

* Unit Testing → JUnit & Mockito
* Integration Testing → Testcontainers

---

## 📌 API Overview

| Method | Endpoint       | Description      |
| ------ | -------------- | ---------------- |
| POST   | /auth/register | Register user    |
| POST   | /auth/login    | Login user       |
| GET    | /boards        | Get all boards   |
| POST   | /boards        | Create new board |
| POST   | /tasks         | Create new task  |

---

## 🌟 Future Enhancements

* Notifications & reminders
* Real-time collaboration
* Mobile responsiveness improvements
* Activity history tracking

---

## 🤝 Contributing

Contributions are welcome! Feel free to fork the repository and submit a pull request.

---

## 📄 License

This project is licensed under the MIT License.

---

## 👨‍💻 Author

Developed with ❤️ by Your Name
