# 🎓 Digital Campus ERP System

A modern MERN Stack based academic management platform designed to automate and digitalize educational institution operations.

---

# 📌 Overview

The **Digital Campus ERP System** is a comprehensive web-based academic management solution built for colleges and universities. The platform streamlines academic and administrative processes by providing a centralized dashboard for administrators, faculty members, and students.

The system helps institutions efficiently manage student records, faculty data, attendance, subjects, examinations, notices, and academic reports through a secure and scalable digital environment.

---

# 🚀 Features

## 👨‍💼 Administrator Module

- Manage students
- Manage faculty members
- Create departments
- Manage subjects
- Publish notices
- Monitor system activities

## 👨‍🏫 Faculty Module

- Record attendance
- Create tests and assignments
- Upload student marks
- Manage profile information

## 👩‍🎓 Student Module

- View profile details
- Check attendance records
- View examination marks
- Access subject information

---

# 🛠️ Technology Stack

| Technology | Purpose |
|------------|---------|
| React.js | Frontend UI |
| Tailwind CSS | Styling |
| Node.js | Backend Runtime |
| Express.js | Backend Framework |
| MongoDB | Database |
| Redux | State Management |
| JWT Authentication | Secure Authentication |

---

# ⚙️ Installation & Setup

## 1️⃣ Clone the Repository

```bash
git clone https://github.com/yash-thakur-089/digital-erp-system

cd Digital-Campus-ERP-System
```

---

## 2️⃣ Configure Environment Variables

Create a `.env` file inside the `server` directory.

Example:

```env
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
PORT=5000
```

---

## 3️⃣ Install Dependencies

### Frontend

```bash
cd client
npm install --legacy-peer-deps
```

### Backend

```bash
cd ../server
npm install
```

---

## 4️⃣ Run the Application

### Start Backend Server

```bash
npm start
```

### Start Frontend

```bash
cd client
npm start
```

---

# 🌐 Application Access

Open the application in your browser:

```text
http://localhost:3000/login/adminlogin
```

---

# 🔐 Default Admin Credentials

| Field | Value |
|-------|-------|
| Username | ADMDUMMY |
| Password | 123 |

> ⚠️ Change the default password after first login for security purposes.

---

# 🔒 Authentication & Security

The application uses **JWT (JSON Web Token)** based authentication.

Security features include:

- Role-based access control
- Protected API routes
- Secure login sessions
- Authentication middleware

---

# 🎨 User Interface

- Responsive design using Tailwind CSS
- Interactive dashboard interface
- Dynamic React components
- Form validation support

---

# 🔮 Future Enhancements

- Mobile optimization
- Fee management system
- Library management module
- Hostel management module
- Analytics dashboard
- Notification system

---

# 📈 Project Goals

- Reduce manual paperwork
- Improve academic workflow efficiency
- Centralize institutional data
- Provide secure and scalable management solutions
