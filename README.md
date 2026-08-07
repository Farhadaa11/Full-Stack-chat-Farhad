# 💬 Full-Stack Real-Time Chat Application

<p align="center">
  <strong>A modern, real-time full-stack chat application built with React, Node.js, Express, MongoDB, and Socket.IO.</strong>
</p>

<p align="center">
  <a href="#-features">Features</a> •
  <a href="#-tech-stack">Tech Stack</a> •
  <a href="#-architecture">Architecture</a> •
  <a href="#-installation">Installation</a> •
  <a href="#-environment-variables">Environment Variables</a> •
  <a href="#-author">Author</a>
</p>

---

## 📖 Overview

**Full-Stack Real-Time Chat Application** is a modern messaging platform designed to provide a fast, responsive, and real-time communication experience.

The project demonstrates a complete full-stack architecture with a **React frontend**, **Node.js/Express backend**, **MongoDB database**, and **Socket.IO-based real-time communication**.

The application includes secure user authentication, real-time messaging, profile management, image uploads, persistent conversations, responsive UI, and theme customization.

This project was developed by **Farhad Alizahi** with a focus on clean architecture, reusable components, scalable backend structure, and modern web development practices.

---

## ✨ Features

### 🔐 Authentication & Security

* User registration
* Secure login
* JWT-based authentication
* Protected routes
* Authentication middleware
* Persistent authentication state
* Secure password handling

### 💬 Real-Time Messaging

* Real-time one-to-one messaging
* Instant message delivery with Socket.IO
* Persistent message history
* Conversation management
* Online user detection
* Real-time connection handling
* Automatic UI updates

### 👤 User Profiles

* User profile management
* Profile image upload
* Cloudinary integration
* User information management
* Profile picture updates

### 🎨 Modern User Interface

* Responsive design
* Mobile-friendly layout
* Modern chat interface
* Loading skeletons
* Empty-state components
* Theme customization
* Dark / light mode support
* Reusable React components

### 🖼️ Media Support

* Image uploads
* Cloudinary integration
* Image preview support
* Cloud-based media storage

### 🗄️ Database

* MongoDB integration
* Mongoose data models
* User management
* Message persistence
* Conversation history

### ⚡ Performance & UX

* Optimized API communication
* Axios-based HTTP requests
* Zustand state management
* Real-time state synchronization
* Responsive loading states
* Reusable UI components

---

## 🛠️ Tech Stack

### Frontend

* **React**
* **JavaScript**
* **Vite**
* **Tailwind CSS**
* **Zustand**
* **Axios**
* **Socket.IO Client**

### Backend

* **Node.js**
* **Express.js**
* **MongoDB**
* **Mongoose**
* **Socket.IO**
* **JWT Authentication**
* **Cloudinary**

### Development Tools

* **Git**
* **GitHub**
* **ESLint**
* **npm**
* **Vite**

---

## 🏗️ Architecture

The application follows a separated frontend/backend architecture:

```text
FullStack-Chat-App
│
├── backend
│   └── src
│       ├── controllers
│       ├── lib
│       ├── middleware
│       ├── models
│       ├── routes
│       └── seeds
│
├── frontend
│   └── src
│       ├── components
│       ├── constants
│       ├── lib
│       ├── pages
│       └── store
│
└── README.md
```

### Backend Architecture

The backend is organized into dedicated layers for maintainability:

```text
Request
   │
   ▼
Routes
   │
   ▼
Controllers
   │
   ├── Authentication
   └── Messages
   │
   ▼
Models
   │
   ▼
MongoDB
```

Real-time communication is handled separately through:

```text
Client
   │
   │ Socket.IO
   ▼
Socket Server
   │
   ▼
Connected Users
```

This separation makes the application easier to maintain, extend, and scale.

---

## 📂 Project Structure

### Backend

```text
backend/
├── src/
│   ├── controllers/
│   │   ├── auth.controller.js
│   │   └── message.controller.js
│   │
│   ├── lib/
│   │   ├── cloudinary.js
│   │   ├── db.js
│   │   ├── socket.js
│   │   └── utils.js
│   │
│   ├── middlewares/
│   │   └── auth.middleware.js
│   │
│   ├── models/
│   │   ├── message.model.js
│   │   └── user.model.js
│   │
│   ├── routes/
│   │   ├── auth.route.js
│   │   └── message.route.js
│   │
│   ├── seeds/
│   │   └── user.seed.js
│   │
│   └── index.js
│
└── package.json
```

### Frontend

```text
frontend/
├── src/
│   ├── components/
│   │   ├── skeletons/
│   │   ├── AuthImagePattern.jsx
│   │   ├── ChatContainer.jsx
│   │   ├── ChatHeader.jsx
│   │   ├── MessageInput.jsx
│   │   ├── Navbar.jsx
│   │   ├── NoChatSelected.jsx
│   │   └── Sidebar.jsx
│   │
│   ├── pages/
│   │   ├── HomePage.jsx
│   │   ├── LoginPage.jsx
│   │   ├── ProfilePage.jsx
│   │   ├── SettingsPage.jsx
│   │   └── SignUpPage.jsx
│   │
│   ├── store/
│   │   ├── useAuthStore.js
│   │   ├── useChatStore.js
│   │   └── useThemeStore.js
│   │
│   ├── lib/
│   ├── constants/
│   ├── App.jsx
│   ├── main.jsx
│   └── index.css
│
└── package.json
```

---

## 🚀 Getting Started

Follow the steps below to run the project locally.

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/FullStack-Chat-App.git
cd FullStack-Chat-App
```

### 2. Install Backend Dependencies

```bash
cd backend
npm install
```

### 3. Install Frontend Dependencies

Open another terminal:

```bash
cd frontend
npm install
```

---

## 🔐 Environment Variables

Create a `.env` file inside the `backend` directory.

```env
MONGODB_URI=your_mongodb_connection_string

JWT_SECRET=your_jwt_secret

CLOUDINARY_CLOUD_NAME=your_cloudinary_cloud_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_API_SECRET=your_cloudinary_api_secret

PORT=5001
```

> Never commit your `.env` file or expose private API credentials.

---

## ▶️ Running the Application

### Start the Backend

```bash
cd backend
npm run dev
```

The backend server will run on:

```text
http://localhost:5001
```

### Start the Frontend

In another terminal:

```bash
cd frontend
npm run dev
```

The frontend will be available through the Vite development server.

---

## 🔄 Real-Time Communication

The application uses **Socket.IO** to establish real-time communication between connected clients.

The general communication flow is:

```text
User A
   │
   │ Send Message
   ▼
React Client
   │
   │ Socket.IO
   ▼
Node.js Server
   │
   ├── Validate User
   ├── Persist Message
   └── Emit Event
   │
   ▼
User B
   │
   ▼
Instant UI Update
```

This allows users to receive messages without manually refreshing the page.

---

## 🔒 Authentication Flow

Authentication is handled through protected backend routes and authentication middleware.

```text
User
 │
 ▼
Login / Register
 │
 ▼
Authentication Controller
 │
 ▼
JWT Generation
 │
 ▼
Authenticated Client
 │
 ▼
Protected API Routes
```

Protected resources require a valid authentication token before access is granted.

---

## 🗃️ Data Models

### User

The user model contains information required for authentication and profile management.

Typical fields include:

```text
User
├── name
├── email
├── password
├── profilePic
└── timestamps
```

### Message

Messages are persisted in MongoDB and associated with the sender and receiver.

```text
Message
├── senderId
├── receiverId
├── text
├── image
└── timestamps
```

---

## ☁️ Cloudinary Integration

Profile images and media assets can be stored using **Cloudinary** rather than keeping large files directly on the application server.

The flow is:

```text
React Client
     │
     ▼
Backend API
     │
     ▼
Cloudinary
     │
     ▼
Image URL
     │
     ▼
MongoDB
```

This approach keeps the application server lightweight while providing scalable cloud-based media storage.

---

## 🎨 UI & State Management

The frontend uses a component-based React architecture.

Application state is separated into dedicated stores:

```text
useAuthStore
      │
      ├── User
      └── Authentication

useChatStore
      │
      ├── Conversations
      ├── Messages
      └── Online Users

useThemeStore
      │
      └── Theme Preferences
```

This separation keeps UI components focused and makes application state easier to manage.

---

## 🧪 Future Improvements

Potential improvements for future versions include:

* [ ] Group conversations
* [ ] Message reactions
* [ ] Typing indicators
* [ ] Read receipts
* [ ] Message editing
* [ ] Message deletion
* [ ] File and document sharing
* [ ] Voice messages
* [ ] Video calling
* [ ] Push notifications
* [ ] Advanced search
* [ ] Message pagination
* [ ] Redis-based scaling
* [ ] Automated testing
* [ ] Docker containerization
* [ ] CI/CD pipeline
* [ ] Production monitoring and logging

---

## 📸 Screenshots

Add screenshots of the main application here.

Recommended screenshots:

```text
screenshots/
├── login.png
├── signup.png
├── chat.png
├── profile.png
└── settings.png
```

Example:

```markdown
![Login](./screenshots/login.png)

![Chat](./screenshots/chat.png)

![Profile](./screenshots/profile.png)
```

---

## 🧑‍💻 Development Practices

This project was developed with an emphasis on:

* Component reusability
* Separation of concerns
* Modular backend architecture
* RESTful API design
* Secure authentication
* Real-time communication
* Persistent data storage
* Responsive UI development
* Maintainable state management
* Clean and readable code

---

## 🎯 What This Project Demonstrates

This project demonstrates practical experience with:

**Frontend Engineering**

* React application architecture
* Component-driven development
* State management
* Responsive UI
* Client-side routing
* API integration

**Backend Engineering**

* Node.js
* Express.js
* REST APIs
* Middleware architecture
* Authentication
* Database integration

**Real-Time Systems**

* WebSockets
* Socket.IO
* Real-time events
* Online presence
* Client/server synchronization

**Database & Storage**

* MongoDB
* Mongoose
* Data modeling
* Cloudinary

---

## 👨‍💻 Author

### Farhad Alizahi

**Full-Stack Developer | Software Engineer**

Passionate about building modern, scalable, and production-oriented web applications with a strong focus on clean architecture, performance, and great user experiences.

---

## ⭐ Support

If you find this project useful or interesting, consider giving it a ⭐ on GitHub.

Your feedback and contributions are always welcome.

---

## 📄 License

This project is available for educational and personal development purposes.

---

<p align="center">
  Built with ❤️ by <strong>Farhad Alizahi</strong>
</p>
echo "# Full-Stack-chat-Farhad" >> 