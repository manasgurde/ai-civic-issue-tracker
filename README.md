<div align="center">
  
# 🏙️ Civic Intelligence Platform
  
**An AI-Powered Municipal Management System**
  
[![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://reactjs.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-005571?style=for-the-badge&logo=fastapi)](https://fastapi.tiangolo.com/)
[![Google Gemini](https://img.shields.io/badge/Google%20Gemini-8E75B2?style=for-the-badge&logo=google&logoColor=white)](https://aistudio.google.com/)
[![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)

<p align="center">
A modern platform bridging the gap between citizens, municipal workers, and city administrators. Report issues, track progress, and verify fixes using state-of-the-art AI.
</p>
</div>

---

## ✨ Key Features

- 👤 **Multi-Role Dashboards**: Secure, tailored views for **Citizens** (reporting), **Field Workers** (task execution), and **City Admins** (oversight & approval).
- 🧠 **AI-Powered Triage**: Uses Gemini 2.5 Flash to instantly analyze citizen complaints, categorize them, assess severity, calculate fraud probability, and route them to the correct department.
- 📸 **Visual Resolution Verification**: When a worker fixes an issue, they upload a photo. The AI automatically compares the "before" and "after" photos to verify the fix, preventing fraudulent resolutions.
- 🗺️ **Zone Health Monitoring**: Real-time analytics and predictive insights on city infrastructure health, broken down by geographic zones.
- 📱 **Fully Responsive**: Beautiful, mobile-friendly interface designed for citizens on the go and workers in the field.

---

## 🛠️ Tech Stack

### Frontend
- **Framework:** React 18 with TypeScript & Vite
- **Styling:** Custom CSS with modern UI principles (Glassmorphism, CSS variables)
- **Routing:** React Router v6

### Backend
- **Framework:** FastAPI (Python)
- **Database:** SQLite with SQLAlchemy ORM
- **Authentication:** JWT (JSON Web Tokens) & bcrypt
- **AI Integration:** Google GenAI SDK (Gemini Vision)

---

## 🚀 Getting Started

Follow these instructions to set up the project locally.

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/manasgurde/ai-civic-issue-tracker.git
cd ai-civic-issue-tracker
```

### 2️⃣ Backend Setup
Navigate to the backend directory, set up your Python environment, and start the server:

```bash
cd backend

# Create and activate virtual environment
python -m venv venv
# On Windows:
venv\Scripts\activate
# On Mac/Linux:
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Set up environment variables
cp .env.example .env
```
👉 **Important:** Open the `.env` file and add your `GEMINI_API_KEY`. Get one for free from [Google AI Studio](https://aistudio.google.com/).

```bash
# Start the FastAPI server
uvicorn main:app --reload
```
*The backend will now be running on `http://localhost:8000`*

### 3️⃣ Frontend Setup
Open a **new terminal window**, navigate to the project root, and start the React app:

```bash
# From the project root directory
npm install

# Start the Vite development server
npm run dev
```
*The frontend will now be running on `http://localhost:5173`*

---

## 🔐 Demo Access Codes

To easily test the platform's multi-role capabilities, you can register new accounts using the following default access codes:

| Role | Access Code | Features |
|------|-------------|----------|
| **Citizen** | *(None required)* | Report issues, track status, view resolved photos |
| **Field Worker** | `12345678` | View assigned tasks, upload resolution photos |
| **City Admin** | `00000000` | Assign workers, view analytics, approve AI verifications |

---

<div align="center">
  <i>Built to make cities smarter, safer, and more responsive.</i>
</div>
