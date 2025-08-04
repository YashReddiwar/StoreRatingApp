# 🏪 Store Ratings System

A **full-stack web application** designed to streamline store reviews and rating management. Users can rate stores, owners can monitor feedback, and admins maintain control over users and stores.

---

## 🚀 Tech Stack

| Frontend        | Backend              | Database     |
| --------------- | -------------------- | ------------ |
| React.js (Vite) | Node.js + Express.js | PostgreSQL   |
| Tailwind CSS    | JWT Authentication   | pg (Pooling) |

---

## 🔐 Authentication & Authorization

* Role-based login/signup (Admin, Store Owner, User)
* JWT-powered protected routes
* Dynamic dashboard redirection based on role

---

## 📊 Key Features

### 👤 Admin Panel

* View total Users, Stores & Ratings
* Add new users (with role assignment)
* Add stores and assign to store owners
* Filter users and stores by criteria

### 🏪 Store Owner Panel

* View all ratings and feedback for owned stores
* See average rating of each store
* Update personal password

### 🙋 User Panel

* Browse all stores
* Submit and update ratings (1–5 stars)
* Search stores by name or address
* Manage personal password

---

## 📁 Project Structure

### 🌐 Frontend

```
frontend/
︿ src/
    ├── assets/
    ├── components/
    │   ├── auth/
    │   │   ├── LoginForm.jsx
    │   │   └── SignupForm.jsx
    │   └── Header.jsx, Footer.jsx
    ├── context/
    │   └── AuthContext.jsx
    ├── pages/
    │   ├── Admin/ (Dashboard.jsx, AddUser.jsx, AddStore.jsx)
    │   ├── StoreOwner/ (Dashboard.jsx, RatingsReceived.jsx)
    │   ├── User/ (StoreList.jsx, UpdatePassword.jsx)
    │   └── Auth/ (Login.jsx, Signup.jsx)
    ├── routes/
    │   └── PrivateRoute.jsx
    ├── api/
    │   └── api.js
    └── App.jsx, main.jsx
```

### 🖥️ Backend

```
backend/
︿ src/
    ├── controllers/
    │   ├── auth.controller.js
    │   ├── admin.controller.js
    │   └── ratings.controller.js
    ├── db/
    │   └── db.js
    ├── middlewares/
    │   └── auth.middleware.js
    ├── routes/
    │   ├── auth.routes.js
    │   ├── admin.routes.js
    │   ├── ratings.routes.js
    │   └── user.routes.js
    └── App.js, server.js
```

---

## ⚙️ Getting Started

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/yourusername/store-ratings.git
cd store-ratings
```

### 2️⃣ Backend Setup

```bash
cd backend
npm install
# Create and configure your .env file
npm start
```

### 3️⃣ Frontend Setup

```bash
cd ../frontend
npm install
npm run dev
```

---

## 🔑 Environment Variables

Create a `.env` file in your `backend/` directory:

```
DATABASE_URL=postgresql://user:password@localhost:5432/storeratings
JWT_SECRET=your_super_secret_key
PORT=5000
```

---

## 📡 Core API Endpoints

| Method | Endpoint                  | Access     | Description                          |
| ------ | ------------------------- | ---------- | ------------------------------------ |
| POST   | /api/auth/login           | Public     | User login                           |
| POST   | /api/auth/signup          | Public     | User/store owner signup              |
| POST   | /api/admin/add-store      | Admin      | Add a new store                      |
| POST   | /api/admin/add-user       | Admin      | Add a new user                       |
| PATCH  | /api/user/update-password | User/Owner | Change account password              |
| GET    | /api/stores               | All Roles  | Get list of all stores               |
| POST   | /api/user/ratings         | User       | Submit a store rating                |
| PATCH  | /api/user/ratings         | User       | Update an existing rating            |
| GET    | /api/user/ratings/my      | User       | View ratings submitted by user       |
| GET    | /api/ratings/\:store\_id  | Owner/User | Get all ratings for a specific store |

---
 

---

## 🤝 Contributing

Pull requests, bug reports, and feature suggestions are welcome!
Fork the repo, make changes, and open a PR 🚀

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).

---

## 📝 Notes

* Add `proxy` field in `frontend/package.json` to forward API requests during development.
* Configure proper CORS settings in the backend (`cors` middleware) for production use.
* Replace all placeholders with actual deployed URLs before deployment.
