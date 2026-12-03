# Capstone E-Commerce Project

This is a full-stack e-commerce web application built with a decoupled architecture.

## Tech Stack
* **Frontend:** React, HTML, CSS, Tailwind CSS
* **Backend:** Django, Django REST Framework (DRF), JWT Authentication
* **Database:** PostgreSQL 
---

## Prerequisites
Before running the project, make sure you have the following installed on your machine:
* [Git](https://git-scm.com/)
* [Python 3.x](https://www.python.org/)
* [Node.js & npm](https://nodejs.org/)

---

## Step-by-Step Installation Guide

### 1. Clone the Repository
Open your terminal or PowerShell and clone the project:
```bash
git clone "<repository-link>"
cd "<project-folder-name>"
```

---

### 2. Backend Setup (Django)
Follow these steps using **Windows PowerShell** (or your terminal) to set up and run the backend server.

#### Step 2.1: Navigate to the Backend Folder
```bash
cd backend
```

#### Step 2.2: Create a Virtual Environment
Create an isolated Python virtual environment inside the `backend` folder:
```bash
py -m venv env
```
*(On macOS/Linux, use `python3 -m venv env`)*

#### Step 2.3: Activate the Virtual Environment
Activate the environment in Windows PowerShell:
```bash
env\Scripts\activate
```
*(On macOS/Linux, use `source env/bin/activate`)*

> **Note:** Once activated successfully, you will see `(env)` at the beginning of your terminal prompt.

#### Step 2.4: Install Required Packages & Dependencies
Install all required packages from `requirements.txt`:
```bash
pip install -r requirements.txt
```

If any core module (such as Django, DRF, CORS Headers, or SimpleJWT) is missing, install them manually:
```bash
pip install django djangorestframework django-cors-headers djangorestframework-simplejwt
```

#### Step 2.5: Apply Database Migrations
Ensure your local database (`db.sqlite3`) has all required tables for the e-commerce store:
```bash
py manage.py makemigrations
py manage.py migrate
```

#### Step 2.6: Admin Account (Superuser)
A superuser account is already included in the local `db.sqlite3` database to manage products, categories, orders, and users:
* **Username:** `admin`
* **Password:** `admin`

If you want to create a new admin account, run:
```bash
py manage.py createsuperuser
```

#### Step 2.7: Run the Backend Server
Start the Django development server:
```bash
py manage.py runserver
```
Keep this terminal running. The backend will be live at `http://127.0.0.1:8000/`.


#### Notes:
 - If any project run in previously in the same 8000 port stop its immediately because its settings up only this port so
 - Stop the previous backend project
```bash
Stop-Process -Id (Get-NetTCPConnection -LocalPort 8000).OwningProcess -Force
```
---

### 3. Frontend Setup (React)
Open a **new terminal window** (keep the backend server running in the first one).

#### Step 3.1: Navigate to the Frontend Folder
```bash
cd frontend
```

#### Step 3.2: Install Dependencies
```bash
npm install
```

#### Step 3.3: Start the Frontend Server
```bash
npm run dev
```

---

### 4. View the Project in Your Browser
Once both servers are running, open your browser and visit:
* **Frontend Application:** [http://localhost:5173/](http://localhost:5173/)
* **Backend Server / API:** [http://127.0.0.1:8000/](http://127.0.0.1:8000/)
* **Admin Dashboard:** [http://127.0.0.1:8000/admin/](http://127.0.0.1:8000/admin/) *(Log in with the superuser credentials above)*

---

## Contributors
1. **Md. Nazmul Ali Biswas** (`nazmulalibiswas`)
   * Fullstack Engineer & Tech Enthusiast
   * Contact: nazmulalibiswas.dev@gmail.com
2. **Md. Torikul Islam**
   * Data Engineer & Tech Enthusiast
   * Contact: dataengineertorikulislam@gmail.com
