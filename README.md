🚀 Project Overview

Advanced E-Commerce Web Application is a full-stack scalable platform built using Spring Boot, React, and MySQL, following enterprise-level architecture.

The project demonstrates:

Real-world backend API development
Authentication & authorization systems
Database schema design
Modern frontend integration

This project is ideal for Software Engineering, Full-Stack, and AI Internship portfolios.

🧠 Key Features

✅ JWT Authentication (extendable)
✅ Role-Based Access Control (Admin/User)
✅ Product Catalog Management
✅ Shopping Cart & Checkout System
✅ Order Management & Tracking
✅ Coupon / Discount Ready Architecture
✅ AI-Based Product Recommendation (logic-ready)
✅ Admin Dashboard Architecture
✅ REST API Layered Design

🧱 Tech Stack
Layer	Technology
Backend	Spring Boot (Java)
Frontend	React.js
Database	MySQL
Authentication	JWT
Architecture	Controller → Service → Repository
API Style	RESTful APIs
📂 Project Structure
advanced-ecommerce-app/
│
├── backend/          # Spring Boot API
├── frontend/         # React Application
├── database/         # MySQL schema
├── docs/             # Implementation & API docs
└── README.md
⚙️ Setup Instructions
1️⃣ Clone Repository
git clone https://github.com/Aryan0133/advanced-ecommerce-app.git
cd advanced-ecommerce-app
2️⃣ Database Setup (MySQL)

Open MySQL and run:

source database/schema.sql;
3️⃣ Run Backend (Spring Boot)
Open backend folder in IntelliJ / Spring Tool Suite
Configure database credentials inside:
application.properties
Run:
Application.java

Backend runs at:

http://localhost:8080
4️⃣ Run Frontend (React)
cd frontend
npm install
npm start

Frontend runs at:

http://localhost:3000
🔌 Sample API Endpoints
Method	Endpoint	Description
POST	/api/auth/register	User registration
POST	/api/auth/login	Login & JWT token
GET	/api/products	Fetch products
POST	/api/cart/add	Add to cart
POST	/api/orders/checkout	Place order
GET	/api/admin/analytics	Admin analytics
🧩 Architecture Design
Controller Layer
        ↓
Service Layer
        ↓
Repository Layer
        ↓
MySQL Database
Benefits
✅ Scalability
✅ Maintainability
✅ Clean enterprise structure
🤖 AI Recommendation Logic (Concept)

Basic recommendation system using:

Purchase history
Frequently viewed products
Category similarity

(Extendable to Machine Learning models)

🎯 Learning Outcomes
Full-Stack Development
REST API Design
Authentication Systems
Database Modeling
Scalable Architecture
Production-style Project Organization
