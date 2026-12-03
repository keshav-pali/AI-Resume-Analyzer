# 🚀 AI Resume Analyzer

An AI-powered career development platform that helps job seekers analyze resumes, improve ATS compatibility, identify skill gaps, prepare for technical interviews, and build personalized learning roadmaps.

## ✨ Features

### 📄 AI Resume Analysis
- Upload resumes in PDF format or paste resume text.
- AI-powered resume analysis and ATS-style scoring.
- Keyword matching and missing keyword detection.
- AI-generated resume improvement suggestions.
- Detailed feedback to improve resume quality.

### 🎯 Skill Gap Analysis
- Analyze existing skills against target job roles.
- Identify missing technical skills and knowledge gaps.
- Get AI-powered recommendations for skill improvement.

### 🧠 Interview Preparation
- AI-powered technical interview preparation.
- Generate interview questions based on relevant topics.
- Categorized interview preparation.
- Practice technical concepts and coding-related questions.

### 🗺️ Personalized Learning Roadmaps
- Generate personalized learning roadmaps.
- Break career goals into structured learning steps.
- Organize skills and learning objectives.

### 👤 Authentication & Dashboard
- Secure user authentication using JWT.
- User dashboard to manage activities.
- Save, view, and delete previous resume analyses.
- Analysis history and results management.
- Demo mode for exploring the application without login.

---

## 🏗️ Tech Stack

### Frontend
- React.js
- Vite
- Tailwind CSS
- JavaScript

### Backend
- Node.js
- Express.js
- REST APIs

### Database
- MongoDB Atlas
- Mongoose

### AI Integration
- Groq API
- Large Language Models (LLMs)
- Prompt Engineering

### Authentication & Security
- JSON Web Tokens (JWT)
- Password Hashing

---

## 📸 Screenshots

### 🚀 Landing Experience

<p align="center">
  <img src="docs/screenshots/1_landing1.png" width="45%"/>
  <img src="docs/screenshots/2_landing2.png" width="45%"/>
</p>

<p align="center">
  <img src="docs/screenshots/3_landing3.png" width="60%"/>
</p>

### 🧠 Resume Analyzer

<p align="center">
  <img src="docs/screenshots/4_analyzer.png" width="70%"/>
</p>

### 📊 Results & Insights

<p align="center">
  <img src="docs/screenshots/5_result.png" width="70%"/>
</p>

### 📌 Detailed Feedback

<p align="center">
  <img src="docs/screenshots/6_details1.png" width="45%"/>
  <img src="docs/screenshots/7_details2.png" width="45%"/>
</p>

---

## 🏗️ Project Architecture

```text
                 React Frontend (Vite)
                         |
                         v
                  Express.js API
                         |
             +-----------+-----------+
             |                       |
             v                       v
        MongoDB Atlas             Groq API
             |                       |
             v                       v
       User & Analysis        AI-Powered Processing
          Data                 & Responses
```

---

## 📂 Project Structure

```text
AI-Resume-Analyzer/
│
├── client/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── utils/
│   │   └── App.jsx
│   └── package.json
│
├── server/
│   ├── config/
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   ├── services/
│   ├── index.js
│   └── package.json
│
├── docs/
│   └── screenshots/
│
├── .gitignore
└── README.md
```

---

## ⚙️ Setup (Local)

### 1. Clone Repository

```bash
git clone https://github.com/keshav-pali/AI-Resume-Analyzer.git
cd AI-Resume-Analyzer
```

### 2. Backend Setup

```bash
cd server
npm install
```

Create a `.env` file inside the `server` directory:

```env
PORT=5000
MONGODB_URI=your_mongodb_connection
JWT_SECRET=your_secret_key
GROQ_API_KEY=your_groq_api_key
CLIENT_URL=http://localhost:5173
```

Start the backend:

```bash
npm run dev
```

### 3. Frontend Setup

Open another terminal:

```bash
cd client
npm install
```

Create a `.env` file inside the `client` directory:

```env
VITE_API_BASE_URL=http://localhost:5000
```

Start the frontend:

```bash
npm run dev
```

The application will be available at:

`http://localhost:5173`

---

## 🔐 Environment Variables

| Variable | Description |
|---|---|
| MONGODB_URI | MongoDB Atlas connection string |
| JWT_SECRET | Secret key for JWT authentication |
| GROQ_API_KEY | API key for Groq AI integration |
| CLIENT_URL | Frontend application URL |
| VITE_API_BASE_URL | Backend API base URL |

**Important:** Never commit `.env` files, API keys, database credentials, or other sensitive information to GitHub.

---

## 🧠 How It Works

```text
React Frontend
      |
      v
Express.js Backend
      |
      +------> MongoDB Atlas
      |
      +------> Groq API
                    |
                    v
             AI-Generated Results
```

- The frontend collects resume data