# 🗓️ EduChrono - Smart Timetable Management System

**EduChrono** is a comprehensive full-stack web application designed to streamline the process of timetable generation and management for educational institutions. It provides a robust platform for HODs, Faculty, and Students to manage academic schedules, faculty loads, and room allocations efficiently.

---

## ✨ Features

-   **Multi-Role Dashboards**: Tailored experiences for HODs, Faculty, and Students.
-   **Automated Scheduling**: Uses **Google OR-Tools** to solve complex constraint-based timetable generation.
-   **Timetable Management**: Upload, generate, and view academic timetables.
-   **Load Management**: Manage Faculty Load and Teaching Load via Excel/CSV templates.
-   **Infrastructure Tracking**: Monitor Room and Lab availability and capacities.
-   **Secure Auth**: Integrated Login and Registration system for different roles.
-   **Responsive UI**: Modern, sleek dashboard built with React and Tailwind CSS.

---

## 🚀 Tech Stack

### Frontend
-   **React.js (Vite)**: Core framework.
-   **Tailwind CSS**: Modern utility-first styling.
-   **React Router**: Single-page application navigation.
-   **Lucide React**: Premium iconography.

### Backend
-   **FastAPI**: High-performance Python web framework.
-   **Google OR-Tools**: Advanced optimization for scheduling algorithms.
-   **Pandas & OpenPyXL**: Robust data processing for Excel/CSV file handling.
-   **Pydantic**: Strict data validation and settings management.
-   **Uvicorn**: Lightning-fast ASGI server.
-   **Python-Docx**: Automated document (Word) generation.

---

## 📂 Project Structure

```text
educhrono/
├── educhrono-backend/      # FastAPI Server
│   ├── app/
│   │   ├── models/         # Pydantic schemas (User, Timetable, etc.)
│   │   ├── routes/         # API endpoints (Auth, Upload, Timetable)
│   │   ├── services/       # Core logic (OR-Tools implementation)
│   │   └── utils/          # Helper functions (File parsers)
│   ├── requirements.txt    # Python dependencies
│   └── run.bat             # Quick start script for Windows
└── educhrono-frontend/     # React Application
    ├── src/
    │   ├── components/     # Reusable UI elements
    │   ├── pages/          # Dashboard (Faculty, HOD, Student) & Auth
    │   ├── services/       # Axios API integration
    │   ├── context/        # State management (Auth context)
    │   └── assets/         # Static images and icons
    ├── tailwind.config.js  # Styling configuration
    └── package.json        # Frontend dependencies
```

---

## 🛠️ Installation & Setup

### Prerequisites
-   [Python 3.8+](https://www.python.org/downloads/)
-   [Node.js & npm](https://nodejs.org/)

### 1. Backend Setup
```bash
cd educhrono-backend
# Create and activate virtual environment
python -m venv venv
# Windows:
venv\Scripts\activate
# Linux/macOS:
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Start the server
uvicorn app.main:app --reload
```
> [!TIP]
> You can also just run `run.bat` on Windows to start the backend quickly.

### 2. Frontend Setup
```bash
cd educhrono-frontend
# Install dependencies
npm install

# Run the development server
npm run dev
```

---

## 📖 Usage Guide

1.  **Login**: Access the system using your credentials or register a new account.
2.  **HOD Portal**:
    -   Go to **Dashboard Timetable**.
    -   Upload `Faculty Load`, `Teaching Load`, `Room List`, and `Lab List` using the provided templates.
    -   Click **Generate** to create the optimized timetable.
3.  **Faculty Portal**: View your personal schedule, assigned subjects, and room locations.
4.  **Student Portal**: Access the class-wise timetable and subject details.

---

## 🔌 API Reference
-   `GET /`: Health check.
-   `POST /auth/register`: User registration.
-   `POST /auth/login`: User authentication.
-   `POST /upload`: Excel/CSV file processing.
-   `GET /timetable`: Retrieve generated schedules.

---

## 🤝 Contributing
Contributions are what make the open-source community such an amazing place to learn, inspire, and create. Any contributions you make are **greatly appreciated**.

---

## 📝 License
Distributed under the MIT License. See `LICENSE` for more information.
