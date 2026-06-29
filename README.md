# Blog Website with JWT Authentication

Full-stack blog application with:

-   User registration
-   Login authentication
-   JWT protected routes
-   Create, update, delete blog posts
-   MongoDB database
-   Modern responsive UI

## Requirements

Install:

-   Node.js
-   MongoDB
-   Git

## MongoDB Installation Guide

### Option 1: MongoDB Atlas (Recommended)

1.  Create account at MongoDB Atlas.
2.  Create a free cluster.
3.  Create a database user.
4.  Add your IP address.
5.  Copy the connection string.

Example:

MONGO_URL=mongodb+srv://username:password@cluster.mongodb.net/blog

### Option 2: Local MongoDB

Install MongoDB Community Server.

Start MongoDB service:

Windows: net start MongoDB

Linux: sudo systemctl start mongod

Local connection:

MONGO_URL=mongodb://127.0.0.1:27017/blog

## Backend Setup

cd backend

npm install

Create .env:

MONGO_URL=your_database_url JWT_SECRET=your_secret_key

Run:

npm start

## Frontend Setup

cd frontend

Open index.html or run with a local server.

## Deployment

Frontend: Vercel

Backend: Render

Database: MongoDB Atlas
