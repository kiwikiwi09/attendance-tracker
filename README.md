# 📊 Full Stack Attendance Tracker

A modern, full-stack web application built with **Next.js** and **MySQL** to manage attendance for students or employees. It features a secure admin dashboard, real-time statistics, and a clean interface for marking and tracking daily attendance.

## 🚀 Features

* **Admin Authentication:** Secure login system to protect data.
* **Dashboard Statistics:** View real-time counts for Total Members, Present, Absent, and Late.
* **Member Management:** Add and delete members (Students/Employees) with auto-generated avatars.
* **Smart Attendance:** Mark status (Present, Absent, Late). Updates existing records automatically if changed on the same day.
* **History Logs:**
    * **Daily Log:** Filtered view to see only today's records.
    * **Full History:** Complete searchable history of all dates.
* **Responsive Design:** Built with Tailwind CSS for mobile and desktop compatibility.

## 🛠️ Tech Stack

* **Frontend:** Next.js 14 (React), Tailwind CSS
* **Backend:** Next.js API Routes (Serverless functions)
* **Database:** MySQL (via XAMPP/phpMyAdmin)
* **State Management:** React Context API (for Authentication)
* **Database Driver:** `mysql2`

## 📂 Folder Structure

```bash
attendance-tracker/
├── src/
│   ├── app/
│   │   ├── api/                # Backend API Routes
│   │   │   ├── attendance/     # CRUD logic for attendance
│   │   │   ├── login/          # Auth verification
│   │   │   └── members/        # CRUD logic for members
│   │   ├── login/              # Login Page UI
│   │   ├── layout.js           # Global layout & Auth Provider wrapper
│   │   └── page.js             # Main Dashboard (Protected Route)
│   ├── context/
│   │   └── AuthContext.js      # Global Authentication State
│   └── lib/
│       └── db.js               # MySQL Database Connection configuration
├── public/                     # Static assets
├── .gitignore
├── package.json
└── README.md

🔐 Default Login Credentials
Username: admin

Password: admin123