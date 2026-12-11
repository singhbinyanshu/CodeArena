# CodeArena

CodeArena is a full-stack coding-practice platform where users can browse programming problems, write and run code, submit solutions against test cases, and track their submissions.

## Features

- User registration, login, logout, and cookie-based JWT authentication
- Problem listing with difficulty, topic, and solved-status filters
- In-browser code editor powered by Monaco
- Code execution and solution submission for C++, Java, and JavaScript through Judge0
- Submission history and verdict details
- AI-powered DSA doubt assistance using Google Gemini
- Admin tools to create, update, and delete problems
- Video solution uploads and metadata management through Cloudinary

## Tech stack

**Frontend:** React 19, Vite, Redux Toolkit, React Router, Monaco Editor, Tailwind CSS, DaisyUI, Axios

**Backend:** Node.js, Express 5, MongoDB with Mongoose, Redis, JWT, bcrypt

**Integrations:** Judge0 CE API (RapidAPI) for code execution, Google Gemini API for the DSA assistant, and Cloudinary for solution-video uploads.

## Project structure

```text
CodeArena/
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── store/
│   │   └── utils/
│   └── package.json
└── backend/
    ├── src/
    │   ├── config/
    │   ├── controllers/
    │   ├── middleware/
    │   ├── models/
    │   ├── routes/
    │   └── utils/
    ├── .env.example
    └── package.json
```

## Prerequisites

- Node.js (18 or newer recommended)
- MongoDB connection
- Redis connection
- API credentials for Judge0 (RapidAPI), Google Gemini, and Cloudinary

## Run locally

### 1. Configure the backend

```bash
cd backend
npm install
cp .env.example .env
```

Fill in the values in `backend/.env`.

Start the backend:

```bash
node src/index.js
```

The backend listens on port `3000` when `PORT=3000` is configured.

### 2. Start the frontend

Open a second terminal:

```bash
cd frontend
npm install
npm run dev
```

The Vite development server normally runs at `http://localhost:5173`.

## Configuration notes

- The frontend API client currently points to `http://localhost:3000`.
- The backend CORS configuration currently allows `http://localhost:5173`.
- Configure your own database, Redis instance, and API credentials before running the complete application.
- Never commit `.env` files or real API keys. Use `.env.example` as the configuration template.

## Project status

This repository contains the application source code and dependency lockfiles. Automated test coverage and production deployment configuration are not included in this project snapshot.
