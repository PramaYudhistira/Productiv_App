# 🔥 TodoList - Full-Stack Task Management App

<div align="center">

![React Native](https://img.shields.io/badge/React%20Native-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Expo](https://img.shields.io/badge/expo-1C1E24?style=for-the-badge&logo=expo&logoColor=#D04A37)
![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-4EA94B?style=for-the-badge&logo=mongodb&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)

</div>

A modern, full-stack todo list application built with React Native (Expo) frontend and Flask backend. Features user authentication, task management with deadlines, and push notifications to keep you on track! ⚡

## ✨ Features

### 🎯 Core Features
- **User Authentication**: Secure registration and login with JWT tokens
- **Task Management**: Create, view, and delete tasks with ease
- **Deadline Tracking**: Set deadlines for your tasks with date/time picker
- **Push Notifications**: Get reminded when your tasks are due
- **Cross-Platform**: Works on iOS, Android, and Web
- **Real-time Sync**: Tasks are synced across all your devices

### 🛡️ Security Features
- **Password Validation**: Enforces strong passwords (6+ chars, letters + numbers)
- **Username Validation**: Alphanumeric usernames with 4+ characters
- **JWT Authentication**: Secure token-based authentication
- **Password Hashing**: Bcrypt encryption for password security
- **CORS Protection**: Properly configured cross-origin resource sharing

### 🎨 User Experience
- **Beautiful UI**: Modern, clean design with intuitive navigation
- **Form Validation**: Real-time input validation with helpful error messages
- **Loading States**: Smooth loading indicators throughout the app
- **Responsive Design**: Optimized for all screen sizes
- **Empty States**: Helpful messages when you have no tasks

## 🏗️ Tech Stack

### Frontend (React Native + Expo)
```
📱 React Native 0.76.6 - Mobile app framework
🚀 Expo ~52.0.27 - Development platform
📅 React Native DateTime Picker - Date/time selection
🔔 Expo Notifications - Push notifications
📡 Axios - HTTP client for API calls
💾 AsyncStorage - Local data persistence
🎨 React Native Gesture Handler - Smooth gestures
```

### Backend (Flask + Python)
```
🐍 Flask - Web framework
🔐 Flask-JWT-Extended - JWT authentication
🗃️ PyMongo - MongoDB integration
🔒 Flask-Bcrypt - Password hashing
🌐 Flask-CORS - Cross-origin requests
🐳 Docker - Containerization
```

### Database
```
🍃 MongoDB - NoSQL document database
```

## 🚀 Quick Start

### Prerequisites
- Node.js (18+)
- Python (3.12+)
- MongoDB instance
- Expo CLI
- Docker (optional)

### 🎯 Frontend Setup

```bash
# Navigate to frontend directory
cd frontend

# Install dependencies
npm install

# Start the Expo development server
npm start

# Run on specific platforms
npm run android   # Android
npm run ios       # iOS
npm run web       # Web browser
```

### 🔧 Backend Setup

#### Option 1: Local Development
```bash
# Navigate to backend directory
cd backend

# Create virtual environment
python -m venv venv

# Activate virtual environment
# On Windows:
venv\Scripts\activate
# On macOS/Linux:
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Set environment variables
export MONGO_CONNECTION_STRING="your_mongodb_connection_string"
export SECRET_KEY_JWT="your_super_secret_jwt_key"
export HOST="0.0.0.0"  # or 127.0.0.1 for local only

# Run the application
python run.py
```

#### Option 2: Docker Deployment
```bash
# Navigate to backend directory
cd backend

# Build Docker image
docker build -t todolist-backend:latest .

# Run container
docker run -p 5000:5000 \
  -e MONGO_CONNECTION_STRING="your_mongodb_connection_string" \
  -e SECRET_KEY_JWT="your_super_secret_jwt_key" \
  -e HOST="0.0.0.0" \
  todolist-backend:latest
```

### 🔗 Environment Configuration

Create a `.env` file in the frontend directory:
```env
API_BASE_URL=http://your-backend-url:5000
```

## 📱 API Endpoints

### Authentication
```http
POST /auth/login          # User login
POST /register            # User registration
```

### Tasks
```http
GET  /get_tasks          # Get all user tasks
POST /add_task           # Create new task
DELETE /delete_task      # Delete task by title
```

### Health Check
```http
GET /user_test           # Test endpoint
```

## 🗄️ Database Schema

### Users Collection
```javascript
{
  "_id": ObjectId,
  "username": String,     // Unique, alphanumeric, 4+ chars
  "password": String,     // Bcrypt hashed
  "tasks": [             // Array of task objects
    {
      "id": String,      // Timestamp-based ID
      "title": String,   // Task description
      "deadline": Date   // Task deadline
    }
  ]
}
```

## 🔐 Security Best Practices

- **JWT Tokens**: Secure, stateless authentication
- **Password Hashing**: Bcrypt with salt for password security
- **Input Validation**: Client and server-side validation
- **CORS Configuration**: Properly configured for security
- **Environment Variables**: Sensitive data stored securely

## 📋 Usage Examples

### Adding a Task
1. Open the app and log in
2. Enter your task in the text input
3. Tap "Set Deadline" to choose date/time
4. Tap "Add Task" to save
5. Get notified when the deadline approaches!

### Managing Tasks
- **View**: All tasks display with titles and deadlines
- **Delete**: Tap the red "Delete" button on any task
- **Notifications**: Automatic reminders for upcoming deadlines

## 🚀 Deployment

### Frontend (Expo)
```bash
# Build for production
expo build:android
expo build:ios
expo build:web

# Or use EAS Build
eas build --platform all
```

### Backend (Production)
```bash
# Use production-ready WSGI server
pip install gunicorn

# Run with Gunicorn
gunicorn -w 4 -b 0.0.0.0:5000 run:app
```

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 🐛 Troubleshooting

### Common Issues

**Frontend not connecting to backend:**
- Check API_BASE_URL in your .env file
- Ensure backend is running on correct port
- Verify CORS configuration

**Authentication errors:**
- Check JWT secret key configuration
- Verify MongoDB connection
- Check token storage in AsyncStorage

**Notification not working:**
- Grant notification permissions
- Check if date is in the future
- Verify Expo notification setup

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👨‍💻 Authors

Built with ❤️ by the development team.

---

<div align="center">

**Star ⭐ this repo if you find it helpful!**

[Report Bug](../../issues) · [Request Feature](../../issues) · [Documentation](../../wiki)

</div>