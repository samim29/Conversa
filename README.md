# Conversa: Conversational AI Chatbot

A full-stack MERN-based ChatGPT replica built from scratch using OpenAI APIs.

## Features

- Real-time conversational AI chat interface
- Threaded chat history
- Modern, responsive UI (React + Vite)
- Node.js/Express backend with MongoDB for data persistence
- OpenAI API integration for intelligent responses

## Project Structure

```
Conversa/
│
├── Backend/
│   ├── server.js
│   ├── package.json
│   ├── .env
│   ├── models/
│   │   └── Thread.js
│   ├── routes/
│   │   └── chat.js
│   └── utils/
│       └── openai.js
│
└── Frontend/
	 ├── src/
	 │   ├── App.jsx, Chat.jsx, Sidebar.jsx, etc.
	 │   └── assets/
	 ├── public/
	 ├── index.html
	 ├── package.json
	 └── vite.config.js
```

## Getting Started

### Prerequisites

- Node.js (v18+ recommended)
- MongoDB (local or Atlas)
- OpenAI API key

### Backend Setup

1. Navigate to the Backend folder:
	```
	cd Backend
	```
2. Install dependencies:
	```
	npm install
	```
3. Create a `.env` file with:
	```
	OPENAI_API_KEY=your_openai_api_key
	MONGODB_URI=your_mongodb_connection_string
	PORT=5000
	```
4. Start the server:
	```
	npm start
	```

### Frontend Setup

1. Navigate to the Frontend folder:
	```
	cd Frontend
	```
2. Install dependencies:
	```
	npm install
	```
3. Start the development server:
	```
	npm run dev
	```
4. Open your browser at `http://localhost:5173`

## Usage

- Start both backend and frontend servers.
- Interact with the chatbot via the web UI.
- Chat history is saved and managed in threads.

## Customization

- Update OpenAI model or parameters in `Backend/utils/openai.js`.
- Modify UI components in `Frontend/src/`.

## License

This project is for educational purposes.
