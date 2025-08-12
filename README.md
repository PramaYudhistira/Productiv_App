# TinyGen - Task Management Application

A full-stack task management application built with React Native (Expo) frontend and Flask backend, featuring user authentication, task scheduling with deadlines, and push notifications.

## 🚀 Features

- **User Authentication**: Secure login and registration system with JWT tokens
- **Task Management**: Create, view, and delete tasks with deadlines
- **Push Notifications**: Scheduled reminders for task deadlines
- **Cross-Platform**: Runs on iOS, Android, and Web via Expo
- **Persistent Storage**: MongoDB database for reliable data storage
- **Secure**: Password hashing with bcrypt and CORS-enabled API

## 🛠️ Tech Stack

### Frontend
- **React Native** with **Expo** - Cross-platform mobile development
- **TypeScript** - Type-safe JavaScript
- **Expo Router** - File-based routing
- **Axios** - HTTP client for API calls
- **AsyncStorage** - Local data persistence
- **Expo Notifications** - Push notification scheduling

### Backend
- **Flask** - Python web framework
- **MongoDB** - NoSQL database with PyMongo
- **JWT** - JSON Web Token authentication
- **Flask-CORS** - Cross-Origin Resource Sharing
- **bcrypt** - Password hashing
- **Docker** - Containerization support

## 📋 Prerequisites

- **Node.js** (v16 or higher)
- **Python** (v3.8 or higher)
- **MongoDB** (local installation or cloud instance)
- **Expo CLI** (`npm install -g @expo/cli`)

## 🔧 Installation & Setup

### 1. Clone the Repository
```bash
git clone <repository-url>
cd TinyGen
```

### 2. Frontend Setup
```bash
cd frontend
npm install
```

### 3. Backend Setup

#### Option A: Local Development
```bash
cd backend
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt
```

#### Option B: Docker (Recommended)
```bash
cd backend
# Build the Docker image
docker build -t tinygen-backend:latest .

# Run with environment variables
docker run -p 5000:5000 -e MONGO_URI="your_mongo_uri" -e JWT_SECRET="your_jwt_secret" tinygen-backend:latest
```

### 4. Environment Configuration

Create a `.env` file in the backend directory:
```env
MONGO_URI=mongodb://localhost:27017/your_database
JWT_SECRET_KEY=your_super_secret_jwt_key
HOST=0.0.0.0
```

Create a `.env` file in the frontend directory:
```env
API_BASE_URL=http://localhost:5000
```

## 🚀 Running the Application

### Start the Backend
```bash
cd backend
python run.py
```
The backend will be available at `http://localhost:5000`

### Start the Frontend
```bash
cd frontend
npm start
```

Choose your platform:
- Press `i` for iOS Simulator
- Press `a` for Android Emulator  
- Press `w` for Web Browser
- Scan the QR code with Expo Go app on your mobile device

## 📱 Usage

1. **Register**: Create a new account with username and password
2. **Login**: Access your personal task dashboard
3. **Add Tasks**: Create tasks with titles and deadlines
4. **Set Notifications**: Receive reminders when tasks are due
5. **Manage Tasks**: View and delete completed tasks
6. **Logout**: Securely end your session

## 🔐 Security Features

- **Password Validation**: Enforced strong password requirements
- **Username Validation**: Alphanumeric usernames with minimum length
- **JWT Authentication**: Secure token-based session management
- **Password Hashing**: bcrypt encryption for stored passwords
- **CORS Protection**: Configured for secure cross-origin requests

## 📊 API Endpoints

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| `POST` | `/register` | User registration | No |
| `POST` | `/auth/login` | User login | No |
| `POST` | `/add_task` | Add new task | Yes |
| `GET` | `/get_tasks` | Retrieve user tasks | Yes |
| `DELETE` | `/delete_task` | Delete specific task | Yes |

## 🛠️ Development

### Project Structure
```
TinyGen/
├── frontend/                 # React Native Expo app
│   ├── app/                 # Main application code
│   ├── assets/              # Images and fonts
│   └── package.json         # Dependencies and scripts
├── backend/                 # Flask API server
│   ├── app/                 # Application modules
│   │   ├── blueprints/      # Route blueprints
│   │   ├── endpoints/       # API endpoints
│   │   └── models/          # Data models
│   ├── Dockerfile           # Container configuration
│   ├── requirements.txt     # Python dependencies
│   └── run.py              # Application entry point
└── README.md               # Project documentation
```

### Running Tests
```bash
# Frontend tests
cd frontend
npm test

# Backend tests (if available)
cd backend
python -m pytest
```

## 🐳 Docker Deployment

### Using Docker Compose
```bash
cd backend
docker-compose up --build
```

### Manual Docker Commands
```bash
# Build image
docker build -t tinygen-backend .

# Run container
docker run -p 5000:5000 --env-file .env tinygen-backend
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙋‍♂️ Support

If you encounter any issues or have questions, please [open an issue](../../issues) on GitHub.

---

Built with ❤️ using React Native and Flask