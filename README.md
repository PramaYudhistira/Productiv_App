# 📝 To-Do List Application

A full-stack task management application built with React Native (Expo) for the frontend and Flask with MongoDB for the backend. Features user authentication, task creation with deadlines, and push notifications.

## ✨ Features

- 🔐 **User Authentication**: Secure login and registration system
- ✅ **Task Management**: Create, view, and delete tasks
- ⏰ **Deadline Tracking**: Set deadlines for tasks with date/time picker
- 🔔 **Push Notifications**: Get reminded about upcoming tasks
- 📱 **Cross-Platform**: Works on iOS, Android, and Web (via Expo)
- 🌐 **RESTful API**: Clean backend architecture with JWT authentication

## 🏗️ Architecture

### Frontend (React Native + Expo)
- **Framework**: React Native with Expo Router
- **Language**: TypeScript
- **State Management**: React Hooks (useState, useEffect)
- **HTTP Client**: Axios
- **Storage**: AsyncStorage for local token storage
- **Notifications**: Expo Notifications API
- **Date Picker**: React Native Community DateTime Picker

### Backend (Flask + MongoDB)
- **Framework**: Flask (Python)
- **Database**: MongoDB with PyMongo
- **Authentication**: JWT tokens with Flask-JWT-Extended
- **Password Hashing**: Flask-Bcrypt
- **CORS**: Flask-CORS for cross-origin requests
- **Architecture**: Blueprint-based modular structure

## 🚀 Getting Started

### Prerequisites

- Node.js (v16 or higher)
- Python (v3.8 or higher)
- MongoDB (local installation or MongoDB Atlas)
- Expo CLI (`npm install -g @expo/cli`)

### Backend Setup

1. **Navigate to backend directory**:
   ```bash
   cd backend
   ```

2. **Create and activate virtual environment**:
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

4. **Set up environment variables**:
   Create a `.env` file or set the following environment variables:
   ```bash
   export MONGO_URI="mongodb://localhost:27017/"  # Your MongoDB URI
   export SECRET_KEY_JWT="your-secret-jwt-key"
   export HOST="0.0.0.0"
   ```

5. **Run the Flask application**:
   ```bash
   python run.py
   ```
   The backend will be available at `https://0.0.0.0:5000`

### Frontend Setup

1. **Navigate to frontend directory**:
   ```bash
   cd frontend
   ```

2. **Install dependencies**:
   ```bash
   npm install
   ```

3. **Set up environment variables**:
   Create a `.env` file in the frontend directory:
   ```bash
   API_BASE_URL=http://your-backend-host:5000
   ```

4. **Start the development server**:
   ```bash
   npm start
   ```

5. **Run on specific platforms**:
   ```bash
   npm run android  # Android
   npm run ios      # iOS
   npm run web      # Web browser
   ```

### Docker Setup (Backend)

1. **Build the Docker image**:
   ```bash
   cd backend
   docker build -t todo-backend:latest .
   ```

2. **Run the container**:
   ```bash
   docker run -p 5000:5000 -e MONGO_URI="your-mongo-uri" -e SECRET_KEY_JWT="your-jwt-secret" todo-backend:latest
   ```

3. **Or use docker-compose** (if docker-compose.yml is configured):
   ```bash
   docker-compose up
   ```

## 📱 Usage

### Authentication
1. **Register**: Create a new account with a username (4+ characters) and password (6+ characters with at least one letter and number)
2. **Login**: Sign in with your credentials to access your tasks

### Task Management
1. **Add Task**: Enter a task description and set a deadline
2. **View Tasks**: See all your tasks with their deadlines
3. **Delete Task**: Remove completed or unwanted tasks
4. **Notifications**: Receive push notifications at the scheduled deadline

## 🔧 API Endpoints

### Authentication
- `POST /register` - Create new user account
- `POST /auth/login` - User login

### Tasks
- `GET /get_tasks` - Fetch user's tasks (requires JWT)
- `POST /add_task` - Create new task (requires JWT)
- `DELETE /delete_task` - Delete a task (requires JWT)

## 📁 Project Structure

```
├── backend/
│   ├── app/
│   │   ├── __init__.py          # Flask app factory
│   │   ├── config.py            # Configuration settings
│   │   ├── blueprints/          # Route blueprints
│   │   │   ├── auth.py          # Authentication routes
│   │   │   └── default.py       # Task management routes
│   │   ├── endpoints/           # Endpoint handlers
│   │   └── models/              # Data models
│   ├── requirements.txt         # Python dependencies
│   ├── run.py                  # Application entry point
│   └── Dockerfile              # Docker configuration
├── frontend/
│   ├── app/
│   │   ├── index.tsx           # Main application component
│   │   ├── _layout.tsx         # Layout configuration
│   │   └── styles/             # Style definitions
│   ├── package.json            # Node.js dependencies
│   └── app.json               # Expo configuration
└── README.md                   # This file
```

## 🔒 Security Features

- **JWT Authentication**: Secure token-based authentication
- **Password Hashing**: Bcrypt for secure password storage
- **Input Validation**: Client and server-side validation
- **CORS Configuration**: Proper cross-origin resource sharing setup

## 🧪 Testing

### Frontend Testing
```bash
cd frontend
npm test
```

### Backend Testing
```bash
cd backend
# Add your test commands here
```

## 🛠️ Development

### Code Style
- **Frontend**: TypeScript with ESLint
- **Backend**: Python with PEP 8 standards

### Development Commands
```bash
# Frontend linting
npm run lint

# Reset Expo project
npm run reset-project
```

## 📄 License

This project is open source. Feel free to use, modify, and distribute as needed.

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 🐛 Troubleshooting

### Common Issues

1. **MongoDB Connection**: Ensure MongoDB is running and the URI is correct
2. **Expo Issues**: Try clearing the Expo cache: `expo start -c`
3. **Backend Port**: Make sure port 5000 is available or change the port in configuration
4. **API Connection**: Verify the `API_BASE_URL` in frontend `.env` file matches your backend URL

### VS Code Setup
- Use Command Palette to select the Python interpreter in your virtual environment
- Install recommended extensions for React Native and Python development

## 📞 Support

If you encounter any issues or have questions, please:
1. Check the troubleshooting section above
2. Review the project's issue tracker
3. Create a new issue with detailed information about the problem

---

**Built with ❤️ using React Native, Flask, and MongoDB**