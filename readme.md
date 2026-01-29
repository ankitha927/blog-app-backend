# Blog App Backend

A simple **Blogging Platform** built with **Node.js, Express, and MongoDB**.  
Focus is on **backend development**, REST APIs, and user authentication.

---

## Features
- User registration and login (JWT authentication)
- Create, read, update, and delete blog posts
- Posts linked to the user who created them
- Optional: Add and delete comments

---

## Tech Stack
- Node.js + Express
- MongoDB with Mongoose
- JWT for authentication
- Postman or frontend to test APIs

---

## Folder Structure

blog-app/
├── server.js # Entry point
├── config/db.js # MongoDB connection
├── models/ # User, Post, Comment models
├── routes/ # authRoutes.js, postRoutes.js, commentRoutes.js
├── controllers/ # authController.js, postController.js
├── middleware/ # authMiddleware.js, errorHandler.js
└── package.json


---

## API Endpoints

**Auth**
- `POST /api/auth/register` → Register
- `POST /api/auth/login` → Login

**Posts**
- `POST /api/posts/` → Create post
- `GET /api/posts/` → Get all posts
- `GET /api/posts/:id` → Get a single post
- `PUT /api/posts/:id` → Update post
- `DELETE /api/posts/:id` → Delete post

**Comments (Optional)**
- `POST /api/posts/:id/comments` → Add comment
- `GET /api/posts/:id/comments` → List comments
- `DELETE /api/comments/:id` → Delete comment

---

## Setup & Run
1. Clone the repo
```bash
git clone https://github.com/<your-username>/blog-app-backend.git
cd blog-app-backend

2. Install dependencies

npm install

3. Create .env file

PORT=5000
MONGO_URI=your_mongo_uri
JWT_SECRET=your_jwt_secret

4. Start server

npm run dev

Server runs at http://localhost:5000