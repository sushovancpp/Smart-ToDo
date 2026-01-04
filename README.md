
# 📝 Smart ToDo – Full Stack Application

A full-stack Smart ToDo application built using Node.js, Express, MongoDB, and React.
The project supports secure authentication, task management, and follows industry-standard backend & frontend structure.

---

## 🚀 Project Overview

Smart ToDo allows users to:
- Register and login securely using JWT authentication
- Create, view, update, and delete personal tasks
- Store data persistently in MongoDB
- Interact with a RESTful backend API
- Use a React frontend as the user interface

---

## 🧱 Tech Stack

### Backend
- Node.js
- Express.js
- MongoDB (Mongoose)
- JSON Web Token (JWT)
- bcryptjs
- dotenv

### Frontend
- React.js
- React Scripts

### Tools
- Postman
- Git & GitHub

---

## 📂 Project Structure

smart-todo/
├── backend/
│   ├── src/
│   │   ├── config/
│   │   ├── controllers/
│   │   ├── models/
│   │   ├── routes/
│   │   ├── middlewares/
│   │   ├── app.js
│   │   └── server.js
│   ├── .env.example
│   └── package.json
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── pages/
│   │   └── index.js
│   └── package.json
│
├── .gitignore
└── README.md

---

## 🔐 Authentication Flow

1. User logs in or registers
2. Backend returns a JWT token
3. Token is sent in headers for protected routes

Authorization: Bearer <token>

---

## 🔗 API Endpoints

### Authentication
POST /auth/register  
POST /auth/login  

### Tasks (Protected)
POST /tasks  
GET /tasks  
PUT /tasks/:id  
DELETE /tasks/:id  

---

## ⚙️ Environment Variables

Create a .env file inside backend/

PORT=5000  
MONGO_URI=your_mongodb_connection_string  
JWT_SECRET=your_secret_key  

---

## ▶️ How to Run Locally

### Backend
cd backend  
npm install  
npm start  

Backend runs on http://localhost:5000

### Frontend
cd frontend  
npm install  
npm start  

Frontend runs on http://localhost:3000

---

## 🧪 API Testing
- Use Postman
- Pass JWT token in Authorization header

---

## 🎯 Learning Outcomes
- Full-stack development
- RESTful API design
- JWT authentication
- MongoDB schema modeling
- Clean architecture

---

## 👨‍💻 Author

Sushovan Masanta  
CSE Student | Full Stack Developer  
GitHub: https://github.com/sushovancpp

---

⭐ This project is final-year and resume ready.
EOF
