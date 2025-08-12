# TinyGen Task Manager

A full-stack task management application built with Flask (Python) backend and React Native (Expo) frontend. Users can create accounts, manage personal to-do lists with deadlines, and receive push notifications for task reminders.

## 🚀 Features

- **User Authentication**: Secure registration and login with JWT tokens
- **Task Management**: Create, view, and delete tasks with deadlines
- **Push Notifications**: Automatic reminders for task deadlines
- **Cross-Platform**: React Native app works on iOS, Android, and web
- **Secure Backend**: MongoDB database with bcrypt password hashing
- **RESTful API**: Clean API endpoints for all operations

## 🏗️ Architecture

### Backend (Flask)
- **Framework**: Flask with Blueprint organization
- **Database**: MongoDB with PyMongo
- **Authentication**: JWT tokens with Flask-JWT-Extended
- **Security**: bcrypt password hashing, CORS enabled
- **API Structure**: RESTful endpoints with proper error handling

### Frontend (React Native + Expo)
- **Framework**: Expo/React Native with TypeScript
- **Navigation**: Expo Router
- **State Management**: React hooks and AsyncStorage
- **Notifications**: Expo Notifications API
- **UI**: Native components with custom styling

## 📋 Prerequisites

### Backend Requirements
- Python 3.7+
- MongoDB instance (local or cloud)
- Virtual environment (recommended)

### Frontend Requirements
- Node.js 16+
- npm or yarn
- Expo CLI
- iOS Simulator or Android Emulator (for mobile testing)

## 🔧 Installation & Setup

### Backend Setup

1. **Clone and navigate to backend directory**
   ```bash
   git clone <repository-url>
   cd backend
   ```

2. **Create and activate virtual environment**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Set environment variables**
   Create a `.env` file or set environment variables:
   ```bash
   export MONGO_CONNECTION_STRING="your_mongodb_connection_string"
   export SECRET_KEY_JWT="your_jwt_secret_key"
   export HOST="127.0.0.1"  # Optional, defaults to 127.0.0.1
   ```

5. **Run the application**
   ```bash
   python run.py
   ```
   The backend will be available at `http://127.0.0.1:5000`

### Frontend Setup

1. **Navigate to frontend directory**
   ```bash
   cd frontend
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Configure environment variables**
   Create a `.env` file in the frontend directory:
   ```bash
   API_BASE_URL=http://127.0.0.1:5000
   ```

4. **Run the application**
   ```bash
   npm start
   ```

5. **Choose platform**
   - Press `w` for web
   - Press `i` for iOS simulator
   - Press `a` for Android emulator
   - Scan QR code with Expo Go app for physical device testing

## 🐳 Docker Setup

### Backend Docker

1. **Build the Docker image**
   ```bash
   cd backend
   docker build -t task-manager-backend:latest .
   ```

2. **Run with environment variables**
   ```bash
   docker run -p 5000:5000 \
     -e MONGO_CONNECTION_STRING="your_mongodb_connection_string" \
     -e SECRET_KEY_JWT="your_jwt_secret_key" \
     -e HOST="0.0.0.0" \
     task-manager-backend:latest
   ```

3. **Or use docker-compose**
   ```bash
   docker-compose up
   ```

## 📱 API Endpoints

### Authentication
- `POST /register` - Create new user account
- `POST /auth/login` - User login (returns JWT token)

### Tasks (Requires Authentication)
- `GET /get_tasks` - Retrieve user's tasks
- `POST /add_task` - Create new task
- `DELETE /delete_task` - Delete existing task

### Testing
- `GET /user_test` - Test endpoint for development

## 🔐 Authentication Flow

1. User registers with username/password
2. Password is hashed with bcrypt before storage
3. User logs in to receive JWT token
4. Token is stored in AsyncStorage (mobile) for persistence
5. All task operations require valid JWT in Authorization header

## 📊 Data Models

### User
```json
{
  "username": "string",
  "password": "hashed_string",
  "tasks": [Task]
}
```

### Task
```json
{
  "id": "string",
  "title": "string",
  "deadline": "ISO_date_string"
}
```

## 🔒 Security Features

- **Password Security**: bcrypt hashing with salt
- **JWT Authentication**: Secure token-based authentication
- **Input Validation**: Client and server-side validation
- **CORS Protection**: Configured for cross-origin requests
- **Environment Variables**: Sensitive data stored in environment variables

## 🧪 Testing

### Backend Testing
```bash
cd backend
python -m pytest  # If tests are available
```

### Frontend Testing
```bash
cd frontend
npm test
```

## 📝 Development Notes

### Backend Structure
- `app/` - Main application package
- `app/blueprints/` - Flask blueprints for route organization
- `app/endpoints/` - API endpoint definitions
- `app/models/` - Data models (if using ORM)
- `app/config.py` - Configuration settings
- `run.py` - Application entry point

### Frontend Structure
- `app/` - Main app screens and components
- `assets/` - Static assets (images, fonts)
- `app/_layout.tsx` - Root layout component
- `app/index.tsx` - Main application component

## 🚀 Deployment Considerations

1. **Environment Variables**: Ensure all required environment variables are set
2. **Database**: Use MongoDB Atlas or similar cloud database for production
3. **SSL/TLS**: Enable HTTPS in production
4. **CORS**: Configure CORS settings for production domains
5. **App Distribution**: Use Expo EAS Build for app store deployment

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🆘 Troubleshooting

### Common Issues

1. **MongoDB Connection**: Ensure MongoDB is running and connection string is correct
2. **JWT Errors**: Verify SECRET_KEY_JWT environment variable is set
3. **CORS Issues**: Check backend CORS configuration for frontend domain
4. **Expo Issues**: Clear cache with `expo start -c` if experiencing metro bundler issues
5. **Network Errors**: Ensure backend is running and API_BASE_URL is correct in frontend

### Development Tips

- Use Postman or similar tool to test API endpoints
- Check browser console for frontend errors
- Monitor backend logs for server-side issues
- Use Expo DevTools for React Native debugging

## 📞 Support

For support, please open an issue in the GitHub repository or contact the development team.