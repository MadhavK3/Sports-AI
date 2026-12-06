# 🏆 Sports-AI

> A friendly sports chatbot for quick conversations about football, cricket, tennis, basketball, and more.

Sports-AI is a full-stack chatbot project with a vibrant React interface and an Express/MongoDB backend. Ask about your favourite athletes or sports and get an instant response through a simple, interactive chat experience.

## ✨ Highlights

- 💬 Conversational sports chatbot interface
- ⚽ Quick responses for popular football, cricket, tennis, and basketball topics
- 🎨 Responsive UI with animated chat messages
- 🧭 Sport-focused navigation for a more engaging experience
- 🗃️ Stores user messages in MongoDB
- 🔌 REST API built with Express

## 🎓 Project background

Sports-AI was created as part of an internship project completed during the first year of **Techfest, IIT Bombay**. It was built as a hands-on exploration of full-stack development, conversational interfaces, and sports-focused user experiences.

## 🛠️ Tech stack

| Layer | Technologies |
| --- | --- |
| Frontend | React, Framer Motion, Lucide React |
| Backend | Node.js, Express |
| Database | MongoDB with Mongoose |
| Communication | REST API, Fetch/Axios |

## 📁 Project structure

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

## 🚀 Getting started

### Prerequisites

- [Node.js](https://nodejs.org/) 18 or newer
- A running MongoDB instance or MongoDB Atlas connection

### 1. Clone the repository

```bash
git clone <your-repository-url>
cd Sports-AI
```

### 2. Install backend dependencies

```bash
cd Backend
npm install
```

Start the backend:

```bash
node server.js
```

The API runs at `http://localhost:5000`.

### 3. Install and start the frontend

Open a second terminal from the project root:

```bash
cd frontend
npm install
npm start
```

The React app opens at `http://localhost:3000`.

## 🔗 API reference

### Send a chat message

`POST /api/chat/message`

Request body:

```json
{
  "message": "Tell me about Messi"
}
```

Example response:

```json
{
  "user": "Tell me about Messi",
  "bot": "Messi is the GOAT in football!"
}
```

## 🔐 Configuration and security

The backend currently contains a MongoDB connection string in `Backend/server.js`. Before sharing or deploying this project, move that value to an environment variable such as `MONGODB_URI`, rotate any exposed database credentials, and add a `.env` file to `.gitignore`.

## 🔮 Possible next steps

- Add live sports scores, fixtures, and standings
- Connect the chatbot to a dedicated AI model or sports data API
- Add authentication and conversation history
- Add image and video search for sports topics
- Add automated tests for the API and frontend

## 📄 License

This project is currently intended for educational and internship use.

---

Made with ⚽, 🏏, 🎾, and 🏀 during a first-year Techfest IIT Bombay internship project.
