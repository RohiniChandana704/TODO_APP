# TODO_APP

A full-stack Todo Management Web Application that allows users to securely create, manage, update, and delete daily tasks through an interactive and responsive user interface.

## Features

* User Registration and Login Authentication
* JWT-Based Secure Authentication
* Create, Update, Delete, and Manage Tasks
* Responsive User Interface
* RESTful API Integration
* Secure Password Encryption using bcrypt
* Protected Routes and User Sessions

## Tech Stack

### Frontend

* React.js
* Vite
* Bootstrap
* React Router DOM
* Axios

### Backend

* Node.js
* Express.js

### Database

* MongoDB
* Mongoose

### Authentication

* JWT (JSON Web Token)
* bcryptjs

---

## Project Structure

```bash
TODO_APP/
│
├── backend/
│   ├── routes/
│   ├── models/
│   ├── controllers/
│   ├── middleware/
│   └── server.js
│
├── frontend/
│   ├── src/
│   ├── components/
│   ├── contexts/
│   └── main.jsx
│
└── README.md
```

---

## Installation and Setup

### Clone the Repository

```bash
git clone https://github.com/RohiniChandana704/TODO_APP.git
```

### Navigate to Project Directory

```bash
cd TODO_APP
```

---

## Backend Setup

```bash
cd backend
npm install
```

### Start Backend Server

```bash
npm start
```

---

## Frontend Setup

Open a new terminal:

```bash
cd frontend
npm install
npm run dev
```

---

## Environment Variables

Create a `.env` file inside the backend folder and add:

```env
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
PORT=5000
```

---

## API Functionalities

* User Signup
* User Login
* Add Task
* Update Task
* Delete Task
* Fetch User Tasks

---

## Future Enhancements

* Task Priority Levels
* Due Date Reminders
* Drag and Drop Task Management
* Dark Mode Support
* Real-Time Notifications

---

