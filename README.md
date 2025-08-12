# Task Manager App 📝

A full-stack task management application with deadline tracking and push notifications. Built with **React Native (Expo)** on the frontend and **Flask** with **MongoDB** on the backend.

## ✨ Features

- 🔐 **User Authentication** - Secure login/register with JWT tokens
- 📋 **Task Management** - Create, view, and delete tasks
- ⏰ **Deadline Tracking** - Set deadlines for tasks with date/time picker
- 🔔 **Push Notifications** - Automated reminders for upcoming deadlines
- 📱 **Cross-Platform** - Works on iOS, Android, and Web via Expo
- 🛡️ **Secure Backend** - JWT authentication with bcrypt password hashing
- 🗄️ **Database** - MongoDB for persistent data storage

## 🏗️ Architecture

```
📁 Project Root
├── 📁 frontend/          # React Native (Expo) app
│   ├── app/
│   │   ├── index.tsx     # Main app component with auth & task management
│   │   └── _layout.tsx   # App layout and navigation
│   └── package.json
└── 📁 backend/           # Flask API server
    ├── app/
    │   ├── blueprints/   # Route blueprints
    │   ├── endpoints/    # API endpoints
    │   └── models/       # Data models
    ├── requirements.txt
    └── run.py           # Application entry point
```

## 🚀 Quick Start

### Prerequisites

- **Frontend**: Node.js 18+, Expo CLI
- **Backend**: Python 3.8+, MongoDB instance
- **Mobile Testing**: Expo Go app on your device

### Backend Setup

1. **Navigate to backend directory:**
   ```bash
   cd backend
   ```

2. **Create and activate virtual environment:**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Set up environment variables:**
   Create a `.env` file or set the following:
   ```bash
   MONGO_URI=mongodb://localhost:27017/your_db
   JWT_SECRET_KEY=your_secret_key_here
   ```

5. **Start the Flask server:**
   ```bash
   python run.py
   ```
   The API will be available at `http://localhost:5000`

### Frontend Setup

1. **Navigate to frontend directory:**
   ```bash
   cd frontend
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Set up environment variables:**
   Create a `.env` file:
   ```bash
   API_BASE_URL=http://localhost:5000
   ```

4. **Start the Expo development server:**
   ```bash
   npm start
   # or
   expo start
   ```

5. **Run on device/simulator:**
   ```bash
   npm run android    # For Android
   npm run ios        # For iOS
   npm run web        # For web browser
   ```

## 🐳 Docker Deployment

### Backend Docker Setup

1. **Build the image:**
   ```bash
   cd backend
   docker build -t task-manager-api:latest .
   ```

2. **Run the container:**
   ```bash
   # Without environment variables
   docker run -p 5000:5000 task-manager-api:latest
   
   # With environment variables
   docker run -p 5000:5000 \
     -e MONGO_URI=mongodb://your_mongo_host:27017/tasks \
     -e JWT_SECRET_KEY=your_secret_key \
     task-manager-api:latest
   ```

3. **Or use docker-compose:**
   ```bash
   docker-compose up
   ```

## 🔧 API Endpoints

### Authentication
- `POST /auth/login` - User login
- `POST /register` - User registration

### Tasks (Authenticated)
- `GET /get_tasks` - Retrieve user's tasks
- `POST /add_task` - Create a new task
- `DELETE /delete_task` - Delete a task

### Testing
- `GET /hello` - Health check endpoint
- `GET /user_test` - Test user endpoint

## 🛠️ Technology Stack

### Frontend
- **React Native** - Cross-platform mobile development
- **Expo** - Development platform and toolchain
- **TypeScript** - Type-safe JavaScript
- **AsyncStorage** - Local data persistence
- **Axios** - HTTP client for API calls
- **Expo Notifications** - Push notification handling
- **React Navigation** - Navigation library

### Backend
- **Flask** - Python web framework
- **MongoDB** - NoSQL database with PyMongo
- **JWT Extended** - JSON Web Token authentication
- **Flask-CORS** - Cross-origin resource sharing
- **bcrypt** - Password hashing and security

## 📱 App Functionality

1. **Authentication Flow**
   - Users can register with email/password
   - Secure login with JWT token storage
   - Persistent authentication across app restarts

2. **Task Management**
   - Add tasks with titles and deadlines
   - View all tasks in a scrollable list
   - Delete tasks with confirmation
   - Deadline validation (no past dates)

3. **Notifications**
   - Automatic notification scheduling for task deadlines
   - Native push notifications on iOS/Android
   - Notification permission handling

## 🔒 Security Features

- JWT token-based authentication
- Password hashing with bcrypt
- CORS protection
- Input validation and sanitization
- Secure token storage with AsyncStorage

## 🧪 Development

### VS Code Setup
- The editor may struggle to find the Python interpreter
- Use Command Palette → "Python: Select Interpreter"
- Select the interpreter from your virtual environment

### Testing
```bash
# Frontend
cd frontend
npm test

# Backend - Add your test commands here
cd backend
# python -m pytest (when tests are implemented)
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

Built with ❤️ using React Native and Flask
        