# 🌐 Authentication & Security

[![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=node.js&logoColor=white)](https://nodejs.org/)
[![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)](https://expressjs.com/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Passport.js](https://img.shields.io/badge/Passport-34E27A?style=for-the-badge&logo=passport&logoColor=white)](https://www.passportjs.org/)

A comprehensive exploration of authentication and security concepts in web development, progressing from basic password authentication to OAuth and environment variable security.

## 📋 Table of Contents
- [Projects Overview](#-projects-overview)
  - [Authentication Level 1](#-authentication-level-1)
  - [Authentication Level 2](#-authentication-level-2)
  - [Sessions and Cookies](#-sessions-and-cookies)
  - [Environment Variables](#-environment-variables)
  - [Authentication Level 3](#-authentication-level-3)
  - [Secrets Project](#-secrets-project)
- [Getting Started](#-getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
- [Project Structure](#-project-structure)
- [Key Learning Points](#-key-learning-points)

## 🚀 Projects Overview

### 🔑 Authentication Level 1
Introduction to basic authentication using plain text passwords stored in a PostgreSQL database.

### 🔒 Authentication Level 2
Implementing password hashing with bcrypt for improved security.

### 🍪 Sessions and Cookies
Understanding session management and cookie-based authentication with `express-session`.

### 🛡️ Environment Variables
Securing sensitive configuration using environment variables and `dotenv`.

### 🌐 Authentication Level 3
Implementing OAuth 2.0 authentication with Passport.js and Google OAuth strategy.

### 🤫 Secrets Project
A complete anonymous secrets sharing application combining all authentication concepts with Google OAuth integration.

## 🛠 Getting Started

### Prerequisites
- Node.js (v14 or higher)
- PostgreSQL database
- Google OAuth credentials (for Level 3 and Secrets Project)
- Code editor (VS Code, etc.)

### Installation

1. **Clone the repository**
   ```bash
   git clone <your-repository-url>
   ```

2. **Navigate to any project folder**
   ```bash
   cd "1 Authentication Lv.1"
   ```

3. **Install dependencies**
   ```bash
   npm install
   ```

4. **Set up database**
   - Create a PostgreSQL database
   - Run the SQL queries from `queries.sql` (where available)

5. **Configure environment variables** (for projects 4-6)
   - Create a `.env` file
   - Add your database credentials and OAuth secrets

6. **Start the server**
   ```bash
   node index.js
   ```

7. **Open in browser**
   - Navigate to `http://localhost:3000`

## 📁 Project Structure

```
Section 35/
├── 1 Authentication Lv.1/        # Basic password authentication
│   ├── index.js
│   ├── package.json
│   ├── queries.sql
│   ├── public/
│   ├── css/
│   └── views/
│
├── 2 Authentication Lv.2/        # Password hashing with bcrypt
│   ├── index.js
│   ├── package.json
│   ├── public/
│   ├── css/
│   └── views/
│
├── 3 Sessions and Cookies/       # Session management
│   ├── index.js
│   ├── package.json
│   ├── public/
│   ├── css/
│   └── views/
│
├── 4 Environment Variables/      # dotenv configuration
│   ├── index.js
│   ├── package.json
│   ├── .env
│   ├── public/
│   ├── css/
│   └── views/
│
├── 5 Authentication Lv.3/        # OAuth with Passport.js
│   ├── index.js
│   ├── package.json
│   ├── .env
│   ├── public/
│   ├── css/
│   └── views/
│
└── 6 Secrets Project/            # Complete OAuth application
    ├── index.js
    ├── package.json
    ├── .env
    ├── solution-queries.sql
    ├── public/
    ├── css/
    └── views/
```

## 🎯 Key Learning Points

### Authentication Concepts
- **Password Security**: Hashing passwords with bcrypt
- **Session Management**: Using express-session for persistent login state
- **Cookies**: Understanding secure cookie settings
- **OAuth 2.0**: Implementing third-party authentication with Google
- **Environment Security**: Protecting sensitive data with dotenv

### Security Best Practices
- Never store plain text passwords
- Use salt rounds for password hashing
- Secure session secrets
- Configure secure cookies for production
- Keep API keys and credentials in environment variables
- Implement proper logout functionality

### Development Skills
- Node.js and Express server setup
- EJS templating engine
- PostgreSQL database integration
- Passport.js authentication middleware
- Google OAuth 2.0 configuration
- Session and cookie management
- Environment variable configuration

## 💻 How to Use

1. **For Learning**:
   - Start with Level 1 and progress sequentially
   - Compare code between levels to see improvements
   - Study the authentication flow in each project

2. **For Reference**:
   - Level 1: Basic authentication structure
   - Level 2: Password hashing implementation
   - Level 3: Sessions and cookies setup
   - Level 4: Environment variable usage
   - Level 5: OAuth implementation
   - Secrets Project: Complete application example

3. **For Testing OAuth**:
   - Set up Google OAuth credentials at [Google Cloud Console](https://console.cloud.google.com/)
   - Configure authorized redirect URIs
   - Add credentials to `.env` file

---

<div align="center">
  Made with ❤️ and ☕ by <b>Krish</b>
</div>
