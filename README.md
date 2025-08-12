# 📝 Todo List App

A full-stack todo list application built with React Native (Expo) frontend and Flask backend with MongoDB database. Features user authentication, task management with deadlines, and push notifications.

## ✨ Features

- 🔐 **User Authentication**: Secure login and registration system
- 📋 **Task Management**: Add, view, and delete tasks
- ⏰ **Deadline Support**: Set deadlines for tasks with date/time picker
- 🔔 **Push Notifications**: Get reminders for upcoming tasks
- 📱 **Cross-Platform**: Works on iOS, Android, and web via Expo
- 🔒 **JWT Authentication**: Secure API endpoints with JSON Web Tokens
- 🗄️ **MongoDB Integration**: Persistent data storage

## 🏗️ Architecture

```
├── frontend/          # React Native (Expo) app
│   ├── app/          # Main application screens
│   └── assets/       # Images and fonts
└── backend/          # Flask API server
    ├── app/          # Application modules
    │   ├── blueprints/   # Route blueprints
    │   ├── endpoints/    # API endpoints
    │   └── models/       # Data models
    └── Dockerfile    # Container configuration
```

## 🚀 Quick Start

### Prerequisites

- Node.js (v16 or higher)
- Python 3.8+
- MongoDB instance
- Expo CLI (`npm install -g @expo/cli`)

### Environment Variables

Create a `.env` file in the backend directory:

```env
MONGO_CONNECTION_STRING=mongodb://localhost:27017/your-db-name
SECRET_KEY_JWT=your-secret-key-here
HOST=0.0.0.0
```

Create a `.env` file in the frontend directory:

```env
API_BASE_URL=http://localhost:5000
```

### Backend Setup

1. Navigate to the backend directory:
```bash
cd backend
```

2. Create and activate a virtual environment:
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. Install dependencies:
```bash
pip install -r requirements.txt
```

4. Run the Flask server:
```bash
python run.py
```

The backend will be available at `http://localhost:5000`

### Frontend Setup

1. Navigate to the frontend directory:
```bash
cd frontend
```

2. Install dependencies:
```bash
npm install
```

3. Start the Expo development server:
```bash
npm start
```

4. Use the Expo Go app on your phone to scan the QR code, or press `w` to open in web browser

## 🐳 Docker Deployment

### Using Docker Compose

```bash
cd backend
docker-compose up --build
```

### Manual Docker Build

1. Build the image:
```bash
docker build -t todo-app:latest .
```

2. Run the container:
```bash
docker run -p 5000:5000 \
  -e MONGO_CONNECTION_STRING=your-mongo-uri \
  -e SECRET_KEY_JWT=your-secret-key \
  -e HOST=0.0.0.0 \
  todo-app:latest
```

## 📚 API Documentation

### Authentication Endpoints

#### Register User
```http
POST /register
Content-Type: application/json

{
  "username": "johndoe",
  "password": "password123"
}
```

#### Login User
```http
POST /auth/login
Content-Type: application/json

{
  "username": "johndoe",
  "password": "password123"
}
```

### Task Endpoints (Requires Authentication)

#### Get User Tasks
```http
GET /get_tasks
Authorization: Bearer <jwt-token>
```

#### Add New Task
```http
POST /add_task
Authorization: Bearer <jwt-token>
Content-Type: application/json

{
  "task": {
    "id": "1234567890",
    "title": "Complete project",
    "deadline": "2024-01-15T10:00:00.000Z"
  }
}
```

#### Delete Task
```http
DELETE /delete_task
Authorization: Bearer <jwt-token>
Content-Type: application/json

{
  "title": "Complete project"
}
```

## 🔧 Tech Stack

### Frontend
- **React Native**: Cross-platform mobile framework
- **Expo**: Development platform and tools
- **TypeScript**: Type-safe JavaScript
- **React Navigation**: Navigation library
- **Expo Notifications**: Push notification support
- **Axios**: HTTP client for API calls
- **AsyncStorage**: Local data persistence

### Backend
- **Flask**: Python web framework
- **PyMongo**: MongoDB driver for Python
- **Flask-JWT-Extended**: JWT token management
- **Flask-CORS**: Cross-origin resource sharing
- **Flask-Bcrypt**: Password hashing
- **MongoDB**: NoSQL database

## 📱 App Screenshots

The app features a clean, intuitive interface with:
- Login/Registration screens with input validation
- Task list with deadline display
- Add task form with date/time picker
- Delete functionality with confirmation
- Responsive design for all screen sizes

## 🔒 Security Features

- **Password Hashing**: Bcrypt for secure password storage
- **JWT Tokens**: Stateless authentication
- **Input Validation**: Frontend and backend validation
- **CORS Protection**: Controlled cross-origin requests
- **Environment Variables**: Secure configuration management

## 🧪 Development

### Code Structure

- **Frontend**: Component-based architecture with TypeScript
- **Backend**: Blueprint-based Flask application
- **Database**: MongoDB with user and task collections
- **Authentication**: JWT-based stateless authentication

### Development Commands

#### Frontend
```bash
npm start          # Start Expo dev server
npm run android    # Run on Android emulator
npm run ios        # Run on iOS simulator
npm run web        # Run in web browser
npm test          # Run tests
npm run lint      # Run ESLint
```

#### Backend
```bash
python run.py                    # Start Flask development server
pip install -r requirements.txt # Install dependencies
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 👥 Team

Built with ❤️ by the development team.

---

For more information or support, please open an issue in the repository.