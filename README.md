# 📋 Task Manager App

A full-stack task management application built with React Native (Expo) frontend and Flask backend, featuring user authentication, task management with deadlines, and push notifications.

## ✨ Features

### 🔐 Authentication
- User registration and login system
- JWT-based authentication with secure password hashing (bcrypt)
- Input validation for usernames and passwords

### 📱 Task Management
- Create, view, and delete tasks
- Set deadlines for tasks with date/time picker
- Push notifications for task reminders
- Real-time task synchronization across sessions

### 🎨 User Experience  
- Clean, modern React Native UI
- Cross-platform support (iOS, Android, Web)
- Secure local storage for authentication tokens
- Form validation and error handling

## 🏗️ Architecture

### Frontend (React Native/Expo)
- **Framework**: React Native with Expo SDK 52
- **Navigation**: Expo Router
- **State Management**: React Hooks (useState, useEffect)
- **Storage**: AsyncStorage for token persistence
- **HTTP Client**: Axios for API communication
- **Notifications**: Expo Notifications
- **UI Components**: React Native built-in components with custom styling

### Backend (Flask)
- **Framework**: Flask with modular blueprint architecture
- **Database**: MongoDB with PyMongo
- **Authentication**: JWT tokens with Flask-JWT-Extended
- **Password Security**: bcrypt for password hashing
- **CORS**: Flask-CORS for cross-origin requests

## 🚀 Getting Started

### Prerequisites
- Node.js (v16+ recommended)
- Python 3.8+
- MongoDB instance
- Expo CLI (`npm install -g @expo/cli`)

### 📱 Frontend Setup

1. Navigate to the frontend directory:
   ```bash
   cd frontend
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Create a `.env` file in the frontend directory:
   ```env
   API_BASE_URL=http://your-backend-url:5000
   ```

4. Start the development server:
   ```bash
   npm start
   # or
   npx expo start
   ```

5. Run on specific platforms:
   ```bash
   npm run android    # Android
   npm run ios        # iOS  
   npm run web        # Web
   ```

### 🔧 Backend Setup

#### Local Development

1. Navigate to the backend directory:
   ```bash
   cd backend
   ```

2. Create a virtual environment:
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

4. Set environment variables:
   ```bash
   export MONGO_CONNECTION_STRING="your-mongodb-connection-string"
   export SECRET_KEY_JWT="your-secret-key"
   export HOST="127.0.0.1"  # Optional, defaults to 127.0.0.1
   ```

5. Run the application:
   ```bash
   python run.py
   ```

The backend will be available at `http://127.0.0.1:5000`

#### Docker Deployment

1. Build the Docker image:
   ```bash
   cd backend
   docker build -t taskmanager-backend:latest .
   ```

2. Run with environment variables:
   ```bash
   docker run -p 5000:5000 \
     -e MONGO_CONNECTION_STRING="your-mongodb-connection-string" \
     -e SECRET_KEY_JWT="your-secret-key" \
     -e HOST="0.0.0.0" \
     taskmanager-backend:latest
   ```

3. Or use docker-compose:
   ```bash
   docker-compose up
   ```

## 📡 API Endpoints

### Authentication
- `POST /register` - Register a new user
- `POST /auth/login` - User login

### Tasks (JWT Required)
- `GET /get_tasks` - Retrieve user's tasks
- `POST /add_task` - Create a new task
- `DELETE /delete_task` - Delete a specific task

### Testing
- `GET /user_test` - Get test user data

## 📊 Database Schema

### Users Collection
```json
{
  "_id": "ObjectId",
  "username": "string",
  "password": "string (hashed)",
  "tasks": [
    {
      "id": "string",
      "title": "string", 
      "deadline": "Date"
    }
  ]
}
```

## 🛠️ Technology Stack

### Frontend
- React Native 0.76.6
- Expo SDK 52
- TypeScript
- AsyncStorage
- Axios
- Expo Notifications
- React Navigation

### Backend
- Python 3.x
- Flask
- MongoDB
- PyMongo
- Flask-JWT-Extended
- bcrypt
- Flask-CORS

### DevOps
- Docker
- Docker Compose

## 🔒 Security Features

- Password hashing with bcrypt and salt
- JWT token-based authentication
- Input validation and sanitization
- CORS configuration for secure cross-origin requests
- Secure token storage on mobile devices

## 📝 Development Notes

### Frontend Validation
- Username: Minimum 4 characters, alphanumeric only
- Password: Minimum 6 characters, must contain at least one letter and one number
- Task deadlines cannot be set in the past

### Backend Configuration
- Uses Flask's blueprint architecture for modular code organization
- MongoDB connection with environment variable configuration
- JWT secret key configuration for token security
- Configurable host binding for different deployment environments

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🐛 Known Issues

- The backend configuration references `DevConfig` which might need to be adjusted for production environments
- JWT token validation might need enhanced error handling for expired tokens
- Consider implementing refresh token functionality for improved security

## 🚀 Future Enhancements

- Task categories and labels
- Task priority levels
- Due date notifications with multiple reminder options
- Task sharing and collaboration features
- Data export functionality
- Dark mode support
- Offline mode with data synchronization