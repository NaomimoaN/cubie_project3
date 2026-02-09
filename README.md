# Cubie - Educational Platform

[English](#) | [日本語](README-ja.md)

---

A comprehensive web-based educational management system with real-time chat, homework tracking, grade analytics, and student-parent-teacher collaboration features.

## 🎯 Features

- **User Roles**: Teachers, Students, Parents, and Admins
- **Real-time Chat**: Socket.IO-powered instant messaging with group chat support
- **Homework Management**: Create, assign, and track homework submissions
- **Attendance Tracking**: Digital attendance records and analytics
- **Grade Analytics**: Comprehensive student performance analytics for parents and teachers
- **AI-Powered Features**: Integration with Google Gemini API for intelligent question generation
- **File Management**: Secure file uploads and downloads via AWS S3
- **Calendar Integration**: Full calendar system for scheduling events and announcements
- **Notifications**: Real-time notification system for important updates
- **Badge System**: Achievement/badge rewards for students

## 📋 Tech Stack

### Frontend

- **Framework**: React 18+ with Vite
- **State Management**: React Context API
- **UI Components**: Material-UI (MUI)
- **Styling**: Tailwind CSS, Emotion
- **Real-time Communication**: Socket.IO client
- **Calendar**: FullCalendar v6
- **PDF Viewer**: pdfjs-dist

### Backend

- **Runtime**: Node.js
- **Framework**: Express.js
- **Database**: MongoDB with Mongoose ODM
- **Authentication**: JWT (JSON Web Tokens)
- **File Storage**: AWS S3
- **Real-time**: Socket.IO
- **AI**: Google Gemini API

### Chat Server

- **Framework**: Node.js + Express
- **Real-time**: Socket.IO
- **Database**: MongoDB

## 🚀 Getting Started

### Prerequisites

- Node.js v16+
- npm or yarn
- MongoDB Atlas account (or local MongoDB)
- AWS S3 account
- Google Cloud API key (for Gemini AI features)

### Installation

1. **Clone the repository**

```bash
git clone https://github.com/yourusername/cubie.git
cd cubie
```

2. **Install dependencies**

```bash
npm install
```

This will install dependencies for all workspaces (client, server, chat-server) due to the workspace configuration.

### Environment Setup

Create `.env` files for each service:

#### Server (.env in `/server`)

```env
# Database
MONGO_URI=mongodb+srv://username:password@cluster.mongodb.net/cubie

# Server Configuration
PORT=5001
NODE_ENV=development
CLIENT_ORIGIN_URL=http://localhost:5174

# JWT
JWT_SECRET=your_jwt_secret_key_here
JWT_COOKIE_EXPIRE_DAYS=1
JWT_TOKEN_EXPIRES_IN=1d

# Session
SESSION_SECRET=your_session_secret_key_here

# AWS S3
AWS_ACCESS_KEY_ID=your_access_key
AWS_SECRET_ACCESS_KEY=your_secret_key
AWS_REGION=ca-central-1
S3_BUCKET_NAME=your_bucket_name

# Google Gemini AI
GEMINI_API_KEY=your_gemini_api_key

# App Services
APP_SERVICES_APP_ID=your_app_id
```

#### Chat Server (.env in `/chat-server`)

```env
MONGO_URI=mongodb+srv://username:password@cluster.mongodb.net/cubie
PORT=5051
NODE_ENV=development
```

#### Client (.env in `/client`)

```env
VITE_API_BASE_URL=http://localhost:5001
VITE_CHAT_SERVER_URL=http://localhost:5051
VITE_APP_SERVICES_APP_ID=your_app_id
```

### Running the Application

#### Development Mode

```bash
npm run dev
```

This will start all three services concurrently:

- Frontend: http://localhost:5173 (or 5174 if 5173 is in use)
- Backend API: http://localhost:5001
- Chat Server: http://localhost:5051

#### Production Build

```bash
npm run build
```

## 📁 Project Structure

```
Cubie/
├── client/                 # React frontend application
│   ├── src/
│   │   ├── components/    # Reusable UI components
│   │   ├── pages/         # Page-level components
│   │   ├── services/      # API request handlers
│   │   ├── context/       # Global state management
│   │   ├── hooks/         # Custom React hooks
│   │   └── assets/        # Images, fonts, icons
│   ├── public/            # Static assets
│   └── vite.config.js     # Vite configuration
│
├── server/                # Node.js/Express backend
│   ├── controllers/       # Request handlers
│   ├── models/           # MongoDB schemas
│   ├── routes/           # API endpoints
│   ├── middleware/       # Custom middleware
│   ├── services/         # Business logic (S3, etc.)
│   ├── config/           # Database configuration
│   └── utils/            # Utility functions
│
└── chat-server/          # Real-time chat backend
    ├── controllers/      # Chat logic
    ├── models/          # Chat schemas
    ├── services/        # Socket.IO setup
    └── routes/          # Chat endpoints
```

## 🔐 Security Features

- **JWT Authentication**: Secure token-based authentication
- **CORS Protection**: Cross-Origin Resource Sharing configured
- **CSRF Protection**: Cross-Site Request Forgery tokens
- **AWS S3 Signed URLs**: Secure temporary file access links
- **Private File Storage**: S3 files with private ACL permissions
- **Password Hashing**: Secure password storage with bcrypt

## 🧪 Testing

```bash
# Run tests (when available)
npm test
```

## 📚 API Documentation

### Authentication Endpoints

- `POST /api/auth/login` - User login
- `POST /api/auth/admin/login` - Admin login
- `GET /api/auth/logout` - User logout
- `GET /api/auth/profile` - Get current user profile

### Homework Endpoints

- `POST /api/homework` - Create homework
- `GET /api/homework` - Get homework list
- `PUT /api/homework/:id` - Update homework
- `DELETE /api/homework/:id` - Delete homework

### Content Endpoints

- `POST /api/contents` - Upload content file
- `GET /api/contents` - Get content list
- `DELETE /api/contents/:id` - Delete content

### Chat Endpoints

- Real-time messaging via Socket.IO
- Group creation and management
- Message history retrieval

For detailed API documentation, refer to individual route files in the `routes/` directories.

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📝 License

ISC License

## 👥 Support

For issues and questions, please open an issue on GitHub.

## 🔄 CORS Configuration

The application is configured with CORS support. Make sure to update `CLIENT_ORIGIN_URL` in the server `.env` file to match your frontend URL:

```
CLIENT_ORIGIN_URL=http://localhost:5174
```

## ⚠️ Important Notes

### AWS S3 Setup Required

File upload/download features require AWS S3 credentials. Create a bucket and configure the credentials in the server `.env` file.

### MongoDB Connection

Ensure MongoDB Atlas (or local MongoDB) is accessible with the provided connection string in `MONGO_URI`.

### Port Availability

Make sure ports 5001, 5051, and 5173/5174 are available on your machine.

## 🐛 Troubleshooting

### CORS Error

If you get CORS errors, ensure `CLIENT_ORIGIN_URL` in server `.env` matches your frontend URL (including port number).

### Port Already in Use

If a port is already in use:

```bash
# Kill process on port 5001 (macOS/Linux)
lsof -ti:5001 | xargs kill -9
```

### MongoDB Connection Failed

- Verify your MongoDB URI is correct
- Check your IP is whitelisted in MongoDB Atlas
- Ensure the database name in URI matches your setup

---

**Made with ❤️ for educational institutions**

### Copyright and Usage

Copyright is reserved exclusively to the Cubie production team. Unauthorized copying, distribution, modification, or use of this software, in whole or in part, is not permitted without prior written consent from the Cubie production team.

Legal Consequences of Unauthorized Use: Unauthorized use, reproduction, distribution, or modification of this software may result in legal action, including but not limited to:

Civil liability for damages
Injunctive relief (cease and desist orders)
Criminal prosecution under copyright law
If you wish to use this software, please contact the Cubie production team for permission.
