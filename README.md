# 📋 Task Manager Application

A full-stack task management application built with **React Native (Expo)** frontend and **Flask** backend, featuring user authentication, task management with deadlines, and push notifications.

## ✨ Features

- **User Authentication**: Secure registration and login system with JWT tokens
- **Task Management**: Create, view, and delete tasks with deadlines
- **Push Notifications**: Get reminded about your tasks at the scheduled time
- **Cross-Platform**: Works on iOS, Android, and Web
- **Persistent Storage**: MongoDB database for reliable data storage
- **Responsive Design**: Clean and intuitive user interface

## 🏗️ Tech Stack

### Frontend
- **React Native** with **Expo**
- **TypeScript** for type safety
- **Axios** for API communication
- **AsyncStorage** for local token storage
- **Expo Notifications** for push notifications
- **Date/Time Picker** for deadline selection

### Backend
- **Flask** web framework
- **MongoDB** database with PyMongo
- **JWT Authentication** with Flask-JWT-Extended
- **Password Hashing** with bcrypt
- **CORS** enabled for cross-origin requests
- **Docker** support for containerization

## 📁 Project Structure

```
├── frontend/               # React Native (Expo) application
│   ├── app/               # Main application screens
│   ├── assets/            # Images, fonts, and static assets
│   └── package.json       # Frontend dependencies
├── backend/               # Flask API server
│   ├── app/               # Flask application modules
│   │   ├── blueprints/    # Route blueprints
│   │   ├── endpoints/     # API endpoint handlers
│   │   └── models/        # Database models
│   ├── requirements.txt   # Python dependencies
│   ├── Dockerfile        # Docker configuration
│   └── run.py            # Application entry point
└── README.md             # Project documentation
```

## 🚀 Getting Started

### Prerequisites

- **Node.js** (v16 or higher)
- **Python** (v3.8 or higher)
- **MongoDB** (local installation or cloud instance)
- **Expo CLI** (install with `npm install -g @expo/cli`)

### Backend Setup

1. **Navigate to the backend directory:**
   ```bash
   cd backend
   ```

2. **Create a Python virtual environment:**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install Python dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Set up environment variables:**
   Create a `.env` file or set the following variables:
   ```bash
   MONGO_URI=your_mongodb_connection_string
   JWT_SECRET_KEY=your_jwt_secret_key
   ```

5. **Run the Flask server:**
   ```bash
   python run.py
   ```
   The server will start on `http://localhost:5000`

### Frontend Setup

1. **Navigate to the frontend directory:**
   ```bash
   cd frontend
   ```

2. **Install Node.js dependencies:**
   ```bash
   npm install
   ```

3. **Configure environment variables:**
   Create a `.env` file with:
   ```bash
   API_BASE_URL=http://localhost:5000  # Or your backend URL
   ```

4. **Start the Expo development server:**
   ```bash
   npm start
   # or
   expo start
   ```

5. **Run on specific platforms:**
   ```bash
   npm run android    # Android emulator/device
   npm run ios        # iOS simulator/device
   npm run web        # Web browser
   ```

## 🐳 Docker Deployment

### Backend Docker Setup

1. **Build the Docker image:**
   ```bash
   cd backend
   docker build -t task-manager-backend:latest .
   ```

2. **Run the container:**
   ```bash
   # Without environment variables
   docker run -p 5000:5000 task-manager-backend:latest
   
   # With environment variables
   docker run -p 5000:5000 \
     -e MONGO_URI=your_mongodb_uri \
     -e JWT_SECRET_KEY=your_secret_key \
     task-manager-backend:latest
   ```

3. **Using Docker Compose:**
   ```bash
   docker-compose up -d
   ```

## 📱 Usage

1. **Registration**: Create a new account with a username and secure password
2. **Login**: Access your personal task dashboard
3. **Add Tasks**: Create tasks with titles and deadlines
4. **Set Notifications**: Get reminded about approaching deadlines
5. **Manage Tasks**: View all your tasks and delete completed ones
6. **Logout**: Securely end your session

## 🔐 API Endpoints

| Method | Endpoint | Description | Authentication |
|--------|----------|-------------|----------------|
| POST | `/register` | Create new user account | None |
| POST | `/auth/login` | User login | None |
| GET | `/get_tasks` | Fetch user tasks | JWT Required |
| POST | `/add_task` | Create new task | JWT Required |
| DELETE | `/delete_task` | Remove task | JWT Required |

## 🛠️ Development

### Code Style
- Frontend: ESLint configuration for TypeScript/React
- Backend: PEP 8 Python style guidelines

### Testing
```bash
# Frontend tests
cd frontend
npm test

# Backend tests (add test files as needed)
cd backend
python -m pytest
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🔧 Troubleshooting

### Common Issues

**Backend Issues:**
- **MongoDB Connection**: Ensure MongoDB is running and connection string is correct
- **Virtual Environment**: Make sure you're in the activated virtual environment
- **Port Conflicts**: Check if port 5000 is available

**Frontend Issues:**
- **Expo CLI**: Install globally with `npm install -g @expo/cli`
- **Environment Variables**: Ensure `.env` file is properly configured
- **Network Issues**: Check API_BASE_URL points to correct backend address

**VS Code Python Interpreter:**
- Use Command Palette (`Ctrl+Shift+P` / `Cmd+Shift+P`)
- Search "Python: Select Interpreter"
- Choose the interpreter from your virtual environment

---

<div align="center">

**Built with ❤️ by the development team**

</div>