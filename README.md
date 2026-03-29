# Compass Cashroom Management System

A production-grade financial compliance and cash management platform designed to streamline daily cashroom operations, verification workflows, and audit trails.

The **Compass Cashroom Management System** solves the complexity of manual cash handling and multi-role verification in high-volume environments (e.g., airport concessions). It eliminates paper-based trails, reduces variance through automated validation, and ensures 100% compliance with corporate financial standards.

---

## 🌐 Sample Deployed URLs

* **Frontend (Primary):** [https://compass-complete-frontend.vercel.app/](https://compass-complete-frontend.vercel.app/)
* **Frontend (Alternate):** [https://reactapp-gilt-two.vercel.app/](https://reactapp-gilt-two.vercel.app/)
* **AI Tool:** [https://app.prompts.ai/](https://app.prompts.ai/)

---

## 🎨 Git Color Indicators (Reading Code Diffs)
When reviewing code changes (in VS Code, GitHub PRs, or terminal diffs), these colors help you understand what happened to the code:
* **🟩 Green (Added code):** These are entirely new lines of code that did not exist in the previous version.
* **🟥 Red (Deleted code):** These lines have been removed. (If you modify a line, Git usually shows it as one red line deleted and one green line added).
* **🟦 Blue (Context):** This is unchanged code surrounding your edits. It helps you see *where* in the file the change occurred without showing the whole file.
* **🟨 Yellow (Current line):** In editors like VS Code, this simply highlights where your cursor is currently resting or the line you have selected.

---

## 🏗 Architecture Overview

The system follows a modern decoupled architecture, utilizing a React-based Single Page Application (SPA) that communicates with a RESTful backend API.

### System Architecture Diagram (ASCII)


```text
      ┌──────────────────────────────────────────────────────────┐
      │                   CLIENT LAYER (React)                   │
      │  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐  │
      │  │ Operator │  │ Manager  │  │Controller│  │ Regional │  │
      │  └──────────┘  └──────────┘  └──────────┘  └──────────┘  │
      └───────┬──────────────────────────────────────────▲───────┘
              │                                          │
      ┌───────▼──────────────────────────────────────────┴───────┐
      │                   API GATEWAY / ROUTING                  │
      └───────┬──────────────────────────────────────────▲───────┘
              │                                          │
      ┌───────▼──────────────────────────────────────────┴───────┐
      │                  BUSINESS LOGIC LAYER                    │
      │  ┌────────────┐  ┌────────────┐  ┌────────────┐          │
      │  │ Auth Logic │  │ Cash Count │  │ Audit Logs │          │
      │  └────────────┘  └────────────┘  └────────────┘          │
      └───────┬──────────────────────────────────────────▲───────┘
              │                                          │
      ┌───────▼────────┐                        ┌────────┴───────┐
      │    DATABASE    │                        │ EXTERNAL APIS  │
      │ (PostgreSQL)   │                        │ (Email/SLA)    │
      └────────────────┘                        └────────────────┘

```

---

## 📂 Project Structure

```text
src/
├── api/              # API abstraction layer using Axios
│   ├── admin.ts      # Administrative configuration endpoints
│   ├── auth.ts       # Authentication and session management
│   └── submissions.ts# Cash count submission endpoints
├── assets/           # Static assets (images, SVGs)
├── components/       # Atomic UI components
├── mock/             # Mock data for offline development and testing
├── pages/            # Role-based dashboard implementations
│   ├── admin/        # System-wide configuration and user management
│   ├── controller/   # Verification logging and visit scheduling
│   ├── manager/      # Approval workflows and history
│   └── operator/     # Cash count entry (Form/Excel/Chat)
├── utils/            # Shared business logic and access control
├── App.tsx           # Main application router and state entry
└── main.tsx          # Application bootstrap

```

---

## ✨ Key Features

* **Multi-Method Cash Entry:** Operators can submit daily counts via dynamic forms, Excel bulk uploads, or an AI-assisted chat interface.
* **Verification Workflow:** Scheduled and ad-hoc verification visits (Controller/DGM) with automated variance alerts.
* **Approval Pipeline:** Multi-stage approval process with 48-hour SLA tracking and automated notifications.
* **Real-time KPI Monitoring:** Dashboards providing instant visibility into variance percentages, overdue visits, and coverage.
* **Audit Trail:** Comprehensive, immutable log tracking every config change, user creation, and submission.

---

## 🛠 Tech Stack

| Layer | Technology |
| --- | --- |
| **Frontend** | React 18 (TypeScript), Vite, CSS Modules |
| **State Management** | React Hooks (useState, useMemo, useEffect) |
| **Charts** | Recharts (Trend Analysis) |
| **API Client** | Axios (RESTful API interaction) |
| **Testing** | Playwright (E2E), Vitest (Unit) |
| **Linting** | ESLint (Strict TypeScript rules) |

---

## 🔐 Role-Based Access Control (RBAC)

The application implements strict location-scoping and permission models.

| Role | Permissions | Primary Responsibility |
| --- | --- | --- |
| **Operator** | Read/Write Submissions | Daily cashroom count entry |
| **Manager** | Approve/Reject Submissions | Reviewing operator counts for assigned units |
| **Controller** | Log Verifications | Scheduling and performing unit audits |
| **DGM** | Log Monthly Visits | Compliance and coverage checks |
| **Admin** | System Config | User management and audit log review |

---

## 🚀 Full Setup & Developer Guide

### 🧠 Backend Setup (Python - FastAPI)

**Step 1: Create Virtual Environment**
1. Open VS Code.
2. Press: `Ctrl + Shift + P`
3. Select: `Python Interpreter` → `Create Virtual Environment`

**Step 2: Activate Environment & Install Dependencies**
```bash
cd backend
.venv\Scripts\activate

# Fix execution policy (only once if needed for Windows)
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser

# Install dependencies
pip install -r requirements.txt
```

**Step 3: Run Backend Server**
```bash
python -m uvicorn app.main:app --reload
# OR
uvicorn app.main:app --reload
```
* **Swagger Docs:** `http://localhost:8000/docs` (Alternate: `http://127.0.0.1:8000/docs`)

**Testing & Migrations:**
```bash
pytest                                    # Run tests
alembic upgrade head                      # Apply DB migrations
alembic revision --autogenerate -m "msg"  # Create migration
```

### 📧 Mail Server Setup (Local Testing)

```bash
cd backend
.venv\Scripts\activate

pip install aiosmtpd
pip install alembic

python -m alembic upgrade head
python mailcatcher.py
```

### 🎨 Frontend Setup (React + Vite)

```bash
cd frontend

npm install          # Install dependencies
npm run dev          # Start dev server (auto opens browser)
npm run build        # Production build
npm run preview      # Preview production build
npm run lint         # Run ESLint
```

### 🐳 Full Stack Setup (Docker)

```bash
# Development (SQLite)
docker compose up --build

# Production (PostgreSQL)
docker compose --profile prod up --build
```

### 🗄 Database Utilities

**Clear All Tables:**
```bash
cd backend
python clean_db.py
```

**Seed Data:**
```bash
# Base data
python seed.py

# Demo data
python seed_demo.py
```

---

## 🛡️ Git Hygiene & Repository Management

### 🧼 IMPORTANT: Clean Repository (Before Git Push)

**Remove unwanted files locally:**

Remove Python cache (Windows):
```cmd
for /d /r . %d in (__pycache__) do @if exist "%d" rd /s /q "%d"
del /s *.pyc
```

Remove test results:
```cmd
rd /s /q frontend\test-results
```

### 🚫 NEVER PUSH THESE FILES (CRITICAL)

Ensure these are NOT in your git status before committing:
* ❌ `campus.pem`
* ❌ `campus_dev.pem`
* ❌ `.env`
* ❌ `*.pem`
* ❌ `*.db`
* ❌ `__pycache__`
* ❌ `*.zip`
* ❌ `test-results`

### 🧾 Git Setup (Clean & Safe)

**Initial Setup:**
```bash
git init
git add .
git status     # VERIFY FILES

git reset      # Use this if unwanted files appear in status

# After fixing .gitignore
git add .
git commit -m "Initial clean commit"
```

**Connect to Remote Repo:**
```bash
git remote remove origin
git remote add origin https://github.com/tarandeep9213/Compass-Complete-V3.git

git branch -M main
git push -u origin main --force
```

### 🔁 If Wrong Files Were Already Added

```bash
git rm -r --cached .
git add .
git commit -m "Cleaned repo with proper gitignore"
```

### 🧹 FINAL CLEAN STEP (MANDATORY)

```bash
git rm -r --cached .
git add .
git status
# 👉 Verify again before commit

# ✅ Final Commit
git commit -m "Clean repo with proper gitignore and removed unwanted files"
git status
```

---

## 🧠 Developer Notes

* Always use `.env.example`, **never** commit `.env`.
* Keep `.pem` files outside the project directory (e.g., `C:\secrets` is recommended).
* **Do NOT** commit database files (`*.db`).
* Clean the repository before every major push.
* Prefer a single root `.gitignore`.
* Keep backend and frontend concerns independent.

---

## 🟢 FINAL STATUS CHECKLIST

Before pushing, confirm:
* [ ] No secrets (`.env`, `.pem`)
* [ ] No cache files (`__pycache__`)
* [ ] No DB files (`.db`)
* [ ] No test artifacts (`test-results`)
* [ ] Clean `git status`

🎯 **You are now ready to push safely! 🚀**

---


## 🧪 Testing Infrastructure

The project utilizes a comprehensive testing strategy to ensure financial accuracy.

* **Unit Testing:** Validates mathematical utility functions for variance and currency formatting.
* **Integration Testing:** Tests data flow between the API client and frontend components.
* **End-to-End (E2E):** Full-path testing using Playwright, covering login to final approval.

---

## 🚀 Development Setup

### Getting Started

1. **Clone the Repository:**
```bash
git clone https://github.com/your-org/compass-frontend.git
cd compass-frontend

```


2. **Install Dependencies:**
```bash
npm install

```


3. **Configure Environment:**
Create a `.env` file in the root directory:
```env
VITE_API_BASE_URL=https://api.compass-cashroom.com
VITE_ENV=development

```


4. **Run Development Server:**
```bash
npm run dev

```



### Other Commands

* **Build Project:** `npm run build`
* **Lint Code:** `npm run lint`
* **Run E2E Tests:** `npx playwright test`

---

## 🛡 Security Practices

* **Token-Based Auth:** Secure session management with HTTP-only cookies/Bearer tokens.
* **Location Scoping:** Data isolation ensures users only see data belonging to their assigned locations.
* **Input Sanitization:** Strict validation for all financial entries and currency inputs.
* **Audit Logging:** All sensitive actions are logged with actor, timestamp, and entity ID.

---

## 📄 License

Distributed under the MIT License. See `LICENSE` for more information.