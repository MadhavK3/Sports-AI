# Sports-AI: Conversational Sports Chatbot 🏆

![Internship](https://img.shields.io/badge/Internship-Techfest%20IIT%20Bombay-blue)
![React](https://img.shields.io/badge/React-Frontend-61DAFB?logo=react&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-18%2B-339933?logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express-REST%20API-000000?logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose-47A248?logo=mongodb&logoColor=white)

## Overview 🔭

**Sports-AI** is a full-stack chatbot project featuring a vibrant **React** interface and an **Express/MongoDB** backend. Ask about your favourite athletes or sports and get an instant response through a simple, interactive chat experience.

Created by **Madhav Khobare** during a first-year internship at **Techfest, IIT Bombay**, this project was built as a hands-on exploration of full-stack development, conversational interfaces, and sports-focused user experiences.

> "A friendly sports chatbot for quick conversations about football, cricket, tennis, basketball, and more."

---

## ✨ Key Features

### 💬 Conversational Sports Chatbot
- Simple, interactive chat experience designed for quick and engaging sports conversations.

### ⚽ Multi-Sport Quick Responses
- Instant responses covering popular **football**, **cricket**, **tennis**, and **basketball** topics and athletes.

### 🎨 Responsive & Animated UI
- Vibrant **React** interface enhanced with smooth, animated chat message transitions via **Framer Motion**.

### 🧭 Sport-Focused Navigation
- Dedicated sport-themed navigation for a more immersive and intuitive user experience.

### 🗃️ MongoDB Message Persistence
- Stores user chat messages in **MongoDB** using **Mongoose** schemas.

### 🔌 Express REST API
- Clean backend REST API built with **Node.js** and **Express** to handle chat requests and database operations.

---

## 🛠️ Tech Stack

| Layer | Technologies |
| --- | --- |
| **Frontend** | React, Framer Motion, Lucide React |
| **Backend** | Node.js, Express |
| **Database** | MongoDB with Mongoose |
| **Communication** | REST API, Fetch / Axios |

---

## 📁 Project Structure

```text
Sports-AI/
├── Backend/
│   ├── models/        # MongoDB schemas
│   ├── routes/        # Chat API routes
│   ├── server.js      # Express server entry point
│   └── package.json
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── services/
│   │   └── App.js
│   └── package.json
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (`v18` or newer)
- A running **MongoDB** instance or **MongoDB Atlas** connection

### 1. Clone the Repository

```bash
git clone <your-repository-url>
cd Sports-AI
```

### 2. Install & Start the Backend

```bash
cd Backend
npm install
node server.js
```

The API runs at `http://localhost:5000`.

### 3. Install & Start the Frontend

Open a second terminal from the project root:

```bash
cd frontend
npm install
npm start
```

The React app opens at `http://localhost:3000`.

---

## 🔗 API Reference

### Send a Chat Message

`POST /api/chat/message`

**Request Body:**

```json
{
  "message": "Tell me about Messi"
}
```

**Example Response:**

```json
{
  "user": "Tell me about Messi",
  "bot": "Messi is the GOAT in football!"
}
```

---

## 🔐 Configuration & Security

The backend currently contains a MongoDB connection string in `Backend/server.js`. Before sharing or deploying this project:
1. Move the connection string into an environment variable such as `MONGODB_URI`.
2. Rotate any exposed database credentials.
3. Add your `.env` file to `.gitignore`.

---

## 🔮 Possible Next Steps

- Add live sports scores, fixtures, and standings.
- Connect the chatbot to a dedicated AI model or sports data API.
- Add user authentication and persistent conversation history.
- Add image and video search for sports topics.
- Add automated tests for the API and frontend.

---

## 👤 Owner & Background

- **Owner:** **Madhav Khobare** ([GitHub](https://github.com/MadhavK3))
- **Program:** First-Year Internship Project — **Techfest, IIT Bombay**

---

## 📄 License

This project is intended for educational and internship use.

---

Made with ⚽, 🏏, 🎾, and 🏀 during a first-year **Techfest, IIT Bombay** internship project.
