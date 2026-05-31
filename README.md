# 🚀 Backend Auth Template

A reusable Node.js + Express backend authentication starter template with JWT authentication, Google OAuth, sessions, cookies, and MongoDB integration.

This template helps quickly start full-stack projects, hackathons, SaaS apps, or authentication-based applications without rebuilding authentication from scratch every time.

---

# ✨ Features

* 🔐 User Signup & Login
* 🔑 JWT Authentication
* 🍪 Cookie & Session Handling
* 🌐 Google OAuth (Continue with Google)
* 🔒 Protected Routes Middleware
* 🗄️ MongoDB Integration
* ⚡ Express Backend Structure
* 🛡️ Password Hashing using bcrypt
* 🔄 Logout Functionality

---

# 🛠️ Tech Stack

* Node.js
* Express.js
* MongoDB
* Mongoose
* JWT
* Passport.js
* Google OAuth 2.0
* Express Session
* bcryptjs

---

# 📂 Folder Structure

```txt id="28m6eh"
Backend/
│
├── src/
│   ├── config/
│   │   ├── db.js
│   │   └── passport.js
│   │
│   ├── controllers/
│   │   └── authController.js
│   │
│   ├── middleware/
│   │   └── authMiddleware.js
│   │
│   ├── models/
│   │   └── User.js
│   │
│   ├── routes/
│   │   └── authRoutes.js
│   │
│   └── app.js
│
├── .env.example
├── .gitignore
├── package.json
├── package-lock.json
└── server.js
```

---

# ⚙️ Installation

## 1️⃣ Create Project Folder

```bash id="m0m95w"
mkdir MyProject
cd MyProject
```

---

## 2️⃣ Clone Backend Template as `backend`

```bash id="w9h26k"
git clone https://github.com/Romit-RC7/Backend-Auth_Template.git backend
```

This creates:

```txt id="cwwn3v"
MyProject/
└── backend/
```

---

## 3️⃣ Move into Backend Folder

```bash id="5v5w72"
cd backend
```

---

## 4️⃣ Install Dependencies

```bash id="mr6av7"
npm install
```

---

# 🔑 Environment Variables

Create a `.env` file in the root directory.

Example:

```env id="5f1g4n"
PORT=5000

MONGO_URI=your_mongodb_connection

JWT_SECRET=your_jwt_secret

GOOGLE_CLIENT_ID=your_google_client_id

GOOGLE_CLIENT_SECRET=your_google_client_secret
```

---

# ▶️ Run the Server

## Development Mode

```bash id="r1x21s"
npm run dev
```

## Production Mode

```bash id="s0v6f5"
npm start
```

---

# 🔐 Authentication Routes

| Method | Route                 | Description               |
| ------ | --------------------- | ------------------------- |
| POST   | `/api/auth/signup`    | Register User             |
| POST   | `/api/auth/login`     | Login User                |
| GET    | `/api/auth/logout`    | Logout User               |
| GET    | `/api/auth/dashboard` | Protected Dashboard Route |
| GET    | `/api/auth/google`    | Google OAuth Login        |

---

# 🌐 Google OAuth Setup

1. Go to Google Cloud Console
2. Create a project
3. Enable OAuth 2.0
4. Add Authorized Redirect URI
5. Copy:

   * Client ID
   * Client Secret

Add them inside `.env`

---

# 📌 Future Improvements

* Refresh Tokens
* Role-Based Authentication
* Email Verification
* Password Reset
* Docker Support
* Rate Limiting
* Swagger API Docs

---

# 🚀 Use Cases

* Full Stack Projects
* SaaS Applications
* Hackathons
* MERN Stack Starter
* Authentication Boilerplate
* Learning Backend Authentication

---

# 👨‍💻 Author

Romit Chaudhuri

GitHub:
[Romit-RC7](https://github.com/Romit-RC7?utm_source=chatgpt.com)
