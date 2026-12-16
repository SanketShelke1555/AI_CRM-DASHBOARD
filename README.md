# 🚀 AI CRM Dashboard – MERN Stack + Google Gemini AI

<p align="center">
  <strong>An Intelligent Customer Relationship Management Platform Powered by Generative AI</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React.js-Frontend-blue?logo=react" />
  <img src="https://img.shields.io/badge/Node.js-Backend-green?logo=node.js" />
  <img src="https://img.shields.io/badge/Express.js-Framework-black?logo=express" />
  <img src="https://img.shields.io/badge/MongoDB-Database-green?logo=mongodb" />
  <img src="https://img.shields.io/badge/Google-Gemini%20AI-blue?logo=google" />
  <img src="https://img.shields.io/badge/Tailwind%20CSS-Styling-38B2AC?logo=tailwindcss" />
  <img src="https://img.shields.io/badge/Deployment-Live-success" />
</p>

<p align="center">
  <a href="https://ai-crm-dashboard.pages.dev/login"><strong>🌐 Live Application</strong></a>
</p>

---

## 📌 Project Overview

**AI CRM Dashboard** is a full-stack Customer Relationship Management platform developed using the MERN stack and integrated with Google Gemini AI.

The application brings essential CRM operations, including lead management, contact management, task tracking, notes, sales pipeline management, and business analytics, into one centralized platform.

By combining traditional CRM functionality with Generative AI, the platform provides intelligent sales assistance through lead analysis, AI-powered email generation, pipeline insights, and business recommendations.

The application features a modern SaaS-style interface, interactive dashboard, authentication system, REST API architecture, and independently deployed frontend and backend services.

**The application is successfully deployed and accessible online.**

🌐 **Live Application:** https://ai-crm-dashboard.pages.dev/login

---

## 🎯 Problem Statement

Sales teams and businesses often face challenges such as:

- Managing large volumes of leads and customer information.
- Prioritizing potential customers.
- Tracking customer interactions and follow-ups.
- Creating personalized sales emails.
- Monitoring sales pipeline performance.
- Identifying potential risks in sales opportunities.
- Generating meaningful business insights.

Traditional CRM systems primarily focus on storing customer information. Modern businesses need intelligent systems that can also analyze information and support better sales decisions.

## 💡 Solution

AI CRM Dashboard combines CRM management with Generative AI to simplify sales workflows.

The platform enables users to:

- Manage leads and customer contacts.
- Track sales opportunities.
- Organize tasks and customer interactions.
- Monitor sales performance.
- Generate AI-assisted sales content.
- Analyze leads and sales pipelines.
- Receive intelligent business recommendations.

---

## ✨ Key Features

### 📊 1. Interactive Analytics Dashboard

A centralized dashboard providing an overview of business and sales performance.

- Total Leads
- Active Opportunities
- Closed Deals
- Conversion Rate
- Monthly Revenue
- Sales Growth
- Lead Sources
- Pipeline Distribution
- Interactive charts and visualizations

### 👥 2. Contact Management

- Manage customer profiles.
- Organize contact information.
- Maintain customer records.
- Search and filter contacts.
- Access customer-related information.

### 🎯 3. Lead Management

- Create and manage leads.
- Track lead progression.
- Assign lead statuses.
- Organize lead sources.
- Maintain lead-specific information.
- Prioritize sales opportunities.

### 📋 4. Notes & Activity Tracking

- Maintain customer-related notes.
- Record meetings and discussions.
- Track customer interactions.
- Organize communication history.

### ✅ 5. Task & Follow-Up Management

- Create and manage tasks.
- Set follow-up dates.
- Track pending activities.
- Organize daily sales activities.
- Improve follow-up efficiency.

### 🔄 6. Sales Pipeline Management

A Kanban-style pipeline for visualizing and managing sales opportunities.

**Pipeline Stages:**

1. New Lead
2. Contacted
3. Qualified
4. Proposal Sent
5. Negotiation
6. Closed Won
7. Closed Lost

Features include:

- Visual deal tracking.
- Drag-and-drop workflow.
- Opportunity progression.
- Pipeline visibility.
- Sales performance monitoring.

---

## 🤖 Google Gemini AI – Intelligent Sales Assistant

Google Gemini AI powers the intelligent assistance capabilities of the platform.

### 🧠 AI Lead Summarization

Analyzes lead information and generates:

- Lead summaries.
- Customer profiles.
- Important highlights.
- Suggested next actions.

### 📈 AI Lead Risk Scoring

Evaluates lead information to help identify:

- Potential conversion risks.
- Customer engagement.
- Lead quality.
- Sales readiness.
- Lead prioritization opportunities.

### ✉️ AI Email Generation

Generates personalized professional sales emails, including:

- Introduction emails.
- Follow-up emails.
- Proposal emails.
- Meeting requests.
- Customer re-engagement emails.

### 📊 AI Pipeline Analysis

Provides intelligent sales pipeline insights, including:

- Opportunity analysis.
- Pipeline health assessment.
- Sales bottleneck identification.
- Revenue insights.
- Growth recommendations.

### 💡 AI Business Recommendations

Provides actionable recommendations for:

- Lead prioritization.
- Follow-up strategies.
- Pipeline optimization.
- Sales improvement.
- Revenue growth opportunities.

---

## 🎨 User Interface & Design

The application follows a modern fintech-inspired SaaS design philosophy.

**Design Highlights:**

- Premium sky-blue theme.
- Clean and minimal interface.
- Responsive layouts.
- Interactive dashboard cards.
- Modern navigation and components.
- Smooth UI interactions.
- Professional data visualization.

**UI Technologies:**

- Tailwind CSS
- Custom shadcn-inspired component system
- Recharts
- Lucide React

---

## 🏗️ Technology Stack

### Frontend

| Technology | Purpose |
|---|---|
| React.js | User interface development |
| JavaScript ES6+ | Application logic |
| Tailwind CSS | Styling |
| React Router | Navigation and routing |
| Context API | State management |
| Recharts | Data visualization |
| Lucide React | Icons |
| Vite | Development and build tool |

### Backend

| Technology | Purpose |
|---|---|
| Node.js | Server-side runtime |
| Express.js | REST API development |
| MongoDB | NoSQL database |
| Mongoose | Database modeling |
| JWT | Authentication |
| bcrypt | Password hashing |

### Artificial Intelligence

| Technology | Purpose |
|---|---|
| Google Gemini API | AI-powered sales assistance |
| Generative AI | Lead insights and content generation |

### Development & Deployment Tools

| Tool | Purpose |
|---|---|
| Visual Studio Code | Code editor |
| Git | Version control |
| GitHub | Source code management |
| Postman | API testing |
| npm | Package management |
| Cloudflare Pages | Frontend hosting |
| Render | Backend hosting |

---

## 🔐 Authentication & Security

The application incorporates authentication and security mechanisms, including:

- User registration and login.
- Password hashing.
- JWT-based authentication.
- Protected application routes.
- Backend API authentication.
- Environment variable configuration.
- Secure API communication.

---

## 🏛️ Application Architecture

The application follows a full-stack client-server architecture.

```text
                    USER
                      |
                      v
             React.js Frontend
                      |
               Cloudflare Pages
                      |
                      v
                 REST APIs
                      |
                      v
            Node.js + Express.js
                      |
                    Render
                      |
             +--------+--------+
             |                 |
             v                 v
          MongoDB          Gemini AI
          Database         API Services
```

---

## ☁️ Deployment & Hosting

The application has been successfully deployed using cloud hosting platforms.

| Component | Platform |
|---|---|
| Frontend Hosting | Cloudflare Pages |
| Backend Hosting | Render |
| Source Code Management | GitHub |
| Database | MongoDB |
| AI Services | Google Gemini API |

### Deployment Highlights

- Built and deployed the React frontend using Cloudflare Pages.
- Deployed the Node.js and Express backend on Render.
- Configured production environment variables.
- Connected the frontend with the deployed backend API.
- Configured CORS for cross-origin communication.
- Configured production authentication and API connectivity.
- Tested the deployed application.

### 🌐 Live Application

**[AI CRM Dashboard – Open Application](https://ai-crm-dashboard.pages.dev/login)**

---

## ⚙️ Getting Started – Run Locally

Follow these instructions to run the project on your local machine.

### Prerequisites

Make sure you have installed:

- Node.js
- npm
- MongoDB
- Git

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd AI_CRM-DASHBOARD
```

### 2. Backend Setup

Navigate to the backend directory:

```bash
cd backend
npm install
```

Create a `.env` file inside the `backend` directory:

```env
PORT=8000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
CLIENT_URL=http://localhost:5173
GEMINI_API_KEY=your_gemini_api_key
```

Start the backend server:

```bash
npm run dev
```

### 3. Frontend Setup

Open another terminal from the project root directory.

Navigate to the actual frontend application directory:

```bash
cd frontend/AICRMDashboard
npm install
```

Create the frontend environment configuration if required by your project:

```env
VITE_API_URL=http://localhost:8000
```

Start the frontend:

```bash
npm run dev
```

### 4. Access the Application

Open your browser and visit:

```text
http://localhost:5173
```

---

## 📁 Project Structure

```text
AI_CRM-DASHBOARD/
│
├── frontend/
│   │
│   └── AICRMDashboard/
│       │
│       ├── public/
│       │
│       ├── src/
│       │   ├── assets/
│       │   ├── components/
│       │   ├── context/
│       │   ├── pages/
│       │   ├── layouts/
│       │   ├── services/
│       │   ├── App.jsx
│       │   └── main.jsx
│       │
│       ├── index.html
│       ├── vite.config.js
│       └── package.json
│
├── backend/
│   │
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── utils/
│   ├── server.js
│   └── package.json
│
└── README.md
```

---

## 📚 Skills & Learning Outcomes

This project demonstrates practical experience in:

- Full Stack MERN Development.
- React.js Application Architecture.
- REST API Development.
- Node.js and Express.js.
- MongoDB Database Integration.
- Authentication and Authorization.
- Google Gemini AI Integration.
- Generative AI Application Development.
- Dashboard and Data Visualization.
- Responsive SaaS UI Development.
- Git and GitHub Workflows.
- Cloud Deployment.
- Production Environment Configuration.
- CORS Configuration and API Debugging.

---

## 👨‍💻 Developer

**Sanket Atul Shelke**

Full Stack Developer | MERN Stack | React.js | Node.js | AI Integration

- **GitHub:** [SanketShelke1555](https://github.com/SanketShelke1555)
- **LinkedIn:** [Sanket Shelke](https://www.linkedin.com/in/sanket-shelke-8906a4377/)

---

<p align="center">
  ⭐ If you find this project interesting, consider giving it a star!
</p>

<p align="center">
  <strong>Built using MERN Stack integrating Google Gemini AI.</strong>
</p>
