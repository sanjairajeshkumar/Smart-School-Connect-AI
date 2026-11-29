# 🏫 Smart School Connect

A simple, full-stack school communication and task management platform that connects **Super Administrators**, **Teachers**, **Parents**, and **Students** in one unified system.

---

## 📖 Table of Contents
- [About the Project](#-about-the-project)
- [User Roles & Features](#-user-roles--features)
- [Project Folder Structure](#-project-folder-structure)
- [Tech Stack](#-tech-stack)
- [How It Works](#-how-it-works)
- [Getting Started (Beginner Guide)](#-getting-started-beginner-guide)
- [Default Login Credentials](#-default-login-credentials)

---

## 💡 About the Project

**Smart School Connect** is designed to simplify daily school communication and academic tasks:
- **Super Administrators** set up classes, timetables, and invite members via email.
- **Teachers** take daily attendance, assign homework, review submitted homework photos, and grade student work with feedback.
- **Parents** monitor their child's attendance, check grades, organize homework into focus batches, and message teachers.
- **Students** check their class timetable, view homework, submit assignments with photos and notes, and ask questions to the built-in AI homework assistant.

---

## 👥 User Roles & Features

### 🛡️ 1. Super Administrator (School Admin)
- **Manage Classes**: Create grades, sections, and room numbers (e.g., Grade 10 - Section A).
- **Weekly Timetable**: Add daily schedule periods with subject name, timing, and assigned teacher.
- **Member Invitations**: Send onboarding email invitations for:
  - **Teachers**: Assign them to specific classes.
  - **Students**: Assign them to their grade and section.
  - **Parents**: Securely link them directly to their enrolled child.
- **School Directory & Moderation**: View all registered users with real-time search, filter by role, and remove members with the **Kick Out** action.
- **School Attendance Overview**: Check daily attendance statistics across all classes.
- **Broadcast Announcements**: Post school-wide notices visible to teachers and parents.

### 👨‍🏫 2. Teacher
- **Classroom Dashboard**: View active classes, enrolled students, and pending homework reviews.
- **Daily Attendance**: Mark students as `Present`, `Late`, or `Absent`, or use the **Mark All Present** button to quickly complete roll-call.
- **Homework Management**: Create assignments with subject, title, instructions, due date, and max score.
- **Grading Studio**: Review turned-in student homework photos in full resolution, read student notes and study time, and assign scores with personalized feedback.
- **Parent Messaging**: Two-way messaging with parents.
- **AI Message Assistant**: Quickly draft polite, professional parent updates with tone options (Encouraging, Clear & Direct, Urgent Reminder, Celebratory).

### 👨‍👩‍👧 3. Parent
- **Child Switcher**: Easily switch between enrolled children if multiple children attend the school.
- **Attendance & Grades**: View real-time attendance rates and recent graded homework.
- **Task Batching**: Group homework into focus batches (e.g., "Batch 1: Weekday Tasks", "Batch 2: Weekend Projects") to keep study manageable.
- **Teacher Chat**: Send direct messages to teachers regarding questions or updates.
- **School AI Helper**: Ask questions about upcoming tests, tasks, and schedules.

### 🎓 4. Student
- **My School Day**: View today's class timetable (time, subject, teacher, room) and attendance rate.
- **My Assignments**: View pending and completed homework tasks with priority badges and due dates.
- **Homework Submission**:
  - Upload photos of handwritten homework or worksheets.
  - Add optional notes and record study time spent.
  - Click **Turn In Work** to notify the teacher immediately.
- **Ask School AI**: An interactive AI assistant to help answer questions about homework and subjects.

---

## 📁 Project Folder Structure

The project is organized into two main parts: `backend` (the API server) and `frontend` (the web interface).

```
Smart School Connect/
├── backend/                   # Node.js + Express API server
│   ├── src/
│   │   ├── config/            # Database (db.js) and environment configuration
│   │   ├── controllers/       # Handles incoming API requests (auth, tasks, classes, etc.)
│   │   ├── middleware/        # Authentication checks and error handling
│   │   ├── models/            # MongoDB data schemas (User, Class, Task, Attendance, etc.)
│   │   ├── repositories/      # Database queries
│   │   ├── routes/            # API route definitions (/api/auth, /api/tasks, etc.)
│   │   ├── services/          # Business logic, email sending, AI, and WebSockets
│   │   ├── utils/             # Database seed script for default admin and demo data
│   │   ├── app.js             # Express app setup and middleware configuration
│   │   └── server.js          # Starts the HTTP and WebSocket server
│   ├── .env.example           # Example environment variables
│   └── package.json           # Backend dependencies and scripts
│
├── frontend/                  # React + Vite web application
│   ├── src/
│   │   ├── components/        # Reusable UI parts (Navbar, Sidebar, Modals, Chat cards)
│   │   ├── context/           # User login session state (AuthContext.jsx)
│   │   ├── layouts/           # Common dashboard layout wrapper
│   │   ├── pages/             # Main screen pages for each user role
│   │   │   ├── LoginPage.jsx             # Sign in, email OTP verification, forgot password
│   │   │   ├── OnboardingPage.jsx        # Set password from invitation email link
│   │   │   ├── SchoolAdminDashboard.jsx  # Super Admin portal
│   │   │   ├── TeacherDashboard.jsx      # Teacher classroom & grading
│   │   │   ├── ParentDashboard.jsx       # Parent portal & task batching
│   │   │   ├── StudentDashboard.jsx      # Student timetable & homework
│   │   │   ├── HomeworkTasksPage.jsx     # Full assignments page
│   │   │   ├── MessagesPage.jsx          # Parent-teacher messaging
│   │   │   └── AIAssistantPage.jsx       # Ask School AI chat page
│   │   ├── services/          # API helpers (Axios) and WebSocket connector
│   │   ├── App.jsx            # Main app router
│   │   └── main.jsx           # React app entry point
│   ├── index.html             # HTML page template
│   ├── tailwind.config.js     # Tailwind CSS styles configuration
│   ├── vite.config.js         # Vite development server configuration
│   └── package.json           # Frontend dependencies and scripts
│
├── package.json               # Root scripts to run both frontend and backend together
└── README.md                  # Project documentation
```

---

## 🛠️ Tech Stack

- **Frontend**:
  - **React 18**: Component-based user interface.
  - **Vite**: Fast development server and bundler.
  - **Tailwind CSS**: Clean, responsive styling.
  - **Lucide React**: User interface icons.
  - **Socket.io Client**: Real-time updates for attendance and grades.
  - **Axios**: HTTP requests to backend endpoints.

- **Backend**:
  - **Node.js & Express**: REST API server.
  - **MongoDB & Mongoose**: Document database for users, classes, tasks, and attendance.
  - **Socket.io**: Real-time event broadcasts.
  - **Nodemailer**: Automated emails for invitations and alerts.
  - **JSON Web Tokens (JWT) & Bcrypt**: Secure token authentication and password hashing.
  - **Embedded MongoDB Memory Server**: Starts an in-memory database automatically if no external MongoDB URI is provided, so the app runs out of the box with zero database setup.

---

## 🔄 How It Works

1. **School Setup**: The **Super Admin** logs in with the default credentials, creates academic classes, and sets up timetables.
2. **Member Onboarding**: The admin sends email invitations to teachers, students, and parents.
3. **Account Activation**: Each invited user clicks the invitation link received in their email and sets their own password.
4. **Daily School Workflow**:
   - The teacher takes morning attendance (parents of absent students receive email alerts).
   - The teacher creates assignments.
   - The student logs in, views their homework, and uploads photos of their work.
   - The teacher reviews the photos and assigns a score and feedback.
   - Both the student and parent see the graded result in real time.

---

## 🚀 Getting Started (Beginner Guide)

Follow these simple steps to run the project on your local computer.

### 1. Prerequisites
- Install [Node.js](https://nodejs.org/) (Version 18 or higher).

### 2. Download or Clone the Repository
```bash
git clone https://github.com/sanjairajeshkumar/Smart-School-Connect-AI.git
cd Smart-School-Connect-AI
```

### 3. Install All Dependencies
Run this single command from the root folder to install packages for both backend and frontend:
```bash
npm run install:all
```

### 4. Environment Setup (Optional)
The backend comes with safe defaults and an **embedded in-memory MongoDB**, so it works right away out of the box with zero configuration!

If you want to use custom settings (like MongoDB Atlas, your own email SMTP, or AI API keys):
1. Navigate to the `backend` folder.
2. Copy `.env.example` to `.env`:
   ```bash
   cp backend/.env.example backend/.env
   ```
3. Open `backend/.env` and enter your keys (optional).

### 5. Start the Application

You can start the backend and frontend in two separate terminal windows:

- **Terminal 1 (Backend API on port 5000):**
  ```bash
  npm run backend
  ```
  *(Or `cd backend && npm run dev`)*

- **Terminal 2 (Frontend on port 5173):**
  ```bash
  npm run frontend
  ```
  *(Or `cd frontend && npm run dev`)*

Once both are running, open your browser and go to:
👉 **`http://localhost:5173`**

---

## 🔑 Default Login Credentials

The database automatically seeds a default Super Administrator account when it starts:

| Role | Email / Username | Password | Notes |
| :--- | :--- | :--- | :--- |
| **Super Administrator** | `admin` | `admin123` | Full access to manage classes, invite teachers, students & parents. |

> 💡 **Tip for Testing**: Once logged in as Super Admin, go to **Invites & Directory**, click **+ Invite Member**, and send invitations to yourself or test emails to experience the Teacher, Student, and Parent views!
