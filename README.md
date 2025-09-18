# 🍬 Sweet Shop Management System

A **full-stack Sweet Shop Management System** built using **Test-Driven Development (TDD)**.  
This project demonstrates **backend API development, database integration, frontend SPA, authentication, testing, and modern workflows (including AI-assisted development).**

---
![Dashboard](./Screenshot%202025-09-18%20175614.png)
![Sweet Details](./Screenshot%202025-09-18%20180027.png)

## ✨ Features
- 🔐 **Authentication**: User registration & login with JWT-based auth.  
- 🍭 **Sweet Management**:
  - Add, update, view, delete sweets (Admin only for delete & restock).  
  - Search sweets by **name, category, or price range**.  
- 📦 **Inventory**:
  - Purchase sweets → reduces stock.  
  - Restock sweets (Admin only).  
- 🎨 **Frontend (React)**:
  - Modern, responsive UI.  
  - Sweet dashboard with search & filtering.  
  - Purchase button (disabled if stock = 0).  
  - Admin forms for CRUD operations.  
- ✅ **Test-Driven Development**:
  - Backend & API tested with unit & integration tests.  

---

## 🛠️ Tech Stack
**Backend:** Node.js (Express) + TypeScript + MongoDB/PostgreSQL  
**Frontend:** React + Vite + Material UI  
**Auth:** JWT-based authentication  
**Testing:** Jest + Supertest (backend) | React Testing Library (frontend)  
**Deployment (Optional):** Vercel (Frontend), Render/Heroku (Backend)  

---

## ⚙️ Installation & Setup

### 1. Clone Repository
```bash
git clone <https://github.com/Akash8174/Sweet-Shop-Management-System.git>
cd sweet-shop-management-system

# Install backend dependencies
cd backend && npm install

# Install frontend dependencies
cd ../frontend && npm install

# Backend .env
echo "PORT=3000" > backend/.env

# Frontend .env
echo "VITE_API_BASE_URL=http://localhost:3000/api" > frontend/.env

#Running the App
bash
# Start backend
cd backend && npm run dev

# Start frontend (in new terminal)
cd frontend && npm run dev

# Tech Stack
Frontend	         Backend
React 18	        Node.js 18
Vite 4	          Express 5
Material-UI 5	    CORS middleware
React Router 6	  Vitest (Testing)
Axios	


#API Documentation
http
GET /api/sweets
POST /api/sweets
GET /api/sweets/search?name=&category=
PUT /api/sweets/:id
DELETE /api/sweets/:id
POST /api/sweets/:id/purchase
POST /api/sweets/:id/restock
