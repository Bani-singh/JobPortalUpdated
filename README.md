# 💼 Full Stack Job Portal

A full-stack Job Portal Web Application that connects recruiters and job seekers through a user-friendly platform. Recruiters can manage job opportunities, while candidates can explore available jobs and apply for suitable positions.

## 🚀 Project Overview

The Job Portal is designed to simplify the recruitment process by providing separate functionalities for recruiters and candidates. It allows recruiters to publish job openings and manage applications, while candidates can browse jobs, upload resumes and apply for opportunities.

## ✨ Key Features

### 👨‍💼 Recruiter Features
- Recruiter authentication and login.
- Create and publish job openings.
- Manage posted jobs.
- View candidate applications.
- Access uploaded candidate resumes.

### 👩‍🎓 Candidate Features
- Candidate registration and login.
- Browse available job opportunities.
- View job descriptions and details.
- Apply for jobs.
- Upload resumes.
- Manage job applications.

### 🔐 Authentication & Security
- User authentication using Clerk.
- Separate candidate and recruiter functionality.
- Protected application features.

### 📄 Resume Management
- Resume upload functionality.
- Cloudinary integration for file storage.
- Resume access for recruitment purposes.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| React.js | Frontend development |
| Tailwind CSS | UI styling |
| Node.js | Backend runtime |
| Express.js | Backend framework |
| MongoDB | Database |
| Mongoose | Database modeling |
| Clerk | Authentication |
| Cloudinary | Resume and file storage |
| Quill | Rich text editor |
| Postman | API testing |
| Git & GitHub | Version control |

## 📂 Project Structure

```text
Job-Portal/
│
├── client/
│   ├── src/
│   ├── public/
│   ├── package.json
│   └── ...
│
├── server/
│   ├── configs/
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   ├── package.json
│   └── ...
│
└── README.md
```

## ⚙️ Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/Bani-singh/JobPortalUpdated.git
```

### 2. Navigate to the Project

```bash
cd JobPortalUpdated
```

### 3. Install Frontend Dependencies

```bash
cd client
npm install
```

### 4. Install Backend Dependencies

Open another terminal:

```bash
cd server
npm install
```

### 5. Configure Environment Variables

Create `.env` files in the appropriate client and server directories.

Configure the required environment variables for:

- MongoDB connection
- Clerk authentication
- Cloudinary credentials
- Backend API configuration

Use the variable names expected by your application code. Never upload secret keys or credentials to GitHub.

### 6. Run the Application

Start the backend:

```bash
cd server
npm run server
```

Start the frontend in another terminal:

```bash
cd client
npm run dev
```

Open the local URL displayed by Vite in your browser.

## 🎯 Project Objectives

- Simplify the recruitment process.
- Connect recruiters with potential candidates.
- Provide an easy-to-use job application platform.
- Enable efficient job posting and application management.
- Implement secure authentication and resume uploads.

## 🔮 Future Enhancements

- Advanced job search and filtering.
- Application status tracking.
- Email notifications.
- Recruiter and candidate dashboards.
- Improved analytics and reporting.

## 👩‍💻 Developer

**Bani Singh**

Computer Science and Engineering  
National Institute of Technology (NIT) Manipur

- GitHub: [Bani-singh](https://github.com/Bani-singh)
- LinkedIn: [Connect with me](https://www.linkedin.com/in/bani-singh-831421366/)

---

<p align="center">
  ⭐ If you find this project interesting, consider giving it a star!
</p>

<p align="center">
  <b>Built with ❤️ using the MERN Stack</b>
</p>
