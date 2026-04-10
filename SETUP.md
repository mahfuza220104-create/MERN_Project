# Simple MERN Todo App

A simple Todo application built with MongoDB, Express, React, and Node.js.

## Prerequisites

- Node.js installed
- MongoDB running locally (mongodb://127.0.0.1:27017)

## Installation

### 1. Install Backend Dependencies
```bash
cd server
npm install
```

### 2. Install Frontend Dependencies
```bash
cd client
npm install
```

## Running the Application

### Start MongoDB
Make sure MongoDB is running locally:
```bash
mongod
```

### Start Backend Server
```bash
cd server
npm run dev  # For development with nodemon
# or
npm start   # For production
```
The server will run on `http://localhost:5000`

### Start React Frontend (in a new terminal)
```bash
cd client
npm start
```
The app will open at `http://localhost:3000`

## Features

- ✅ Add new todos
- ✅ Mark todos as complete/incomplete
- ✅ Delete todos
- ✅ Real-time sync with MongoDB

## Project Structure

```
MERN_Project/
├── server/
│   ├── models/
│   │   └── Todo.js       # Todo MongoDB schema
│   ├── server.js         # Express server & API routes
│   └── package.json
└── client/
    ├── src/
    │   ├── App.js        # Main React component
    │   ├── App.css       # Styles
    │   └── index.js
    └── package.json
```

## API Endpoints

- `GET /api/todos` - Get all todos
- `POST /api/todos` - Create a new todo
- `PATCH /api/todos/:id` - Update a todo
- `DELETE /api/todos/:id` - Delete a todo
