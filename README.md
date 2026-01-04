# 📚 Library Book Management System

## 📌 Project Overview
The **Library Book Management System** is a full-stack web application designed to automate and simplify the management of library book records. The system allows users to perform complete **CRUD (Create, Read, Update, Delete)** operations on books while enforcing proper validation rules and business logic.

This project is developed as part of an academic task to demonstrate **full-stack development skills**, RESTful API design, database management, and frontend–backend integration.

---

## 🎯 Project Objectives
- To design a structured library management system
- To implement CRUD operations using REST APIs
- To prevent invalid operations such as negative stock values
- To restrict deletion of books with available copies
- To provide a simple and intuitive user interface
- To demonstrate MongoDB schema validation and error handling

---

## 🛠️ Technologies Used

### Backend
- **Node.js** – JavaScript runtime environment  
- **Express.js** – Web framework for RESTful APIs  
- **MongoDB** – NoSQL database  
- **Mongoose** – Object Data Modeling (ODM) library  
- **CORS** – Cross-Origin Resource Sharing  

### Frontend
- **React (Vite)** – Frontend library  
- **Axios** – HTTP client for API communication  

### Tools
- **Postman** – API testing  
- **MongoDB Compass / Shell** – Database inspection  
- **Visual Studio Code** – Development environment  
- **GitHub** – Version control  

---

## 📁 Project Structure
LIBRARY-BOOK-MANAGEMENT/
│
├── backend/
│ ├── models/
│ │ └── Book.js
│ ├── routes/
│ │ └── bookRoutes.js
│ ├── server.js
│ └── package.json
│
├── frontend/
│ ├── src/
│ │ ├── App.jsx
│ │ ├── main.jsx
│ │ └── api.js
│ ├── index.html
│ └── package.json
│
├── README.md
└── .gitignore
