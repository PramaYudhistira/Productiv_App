# Task Manager App

A full-stack task management application with user authentication, deadline tracking, and push notifications.

## 🌟 Features

- **User Authentication**: Secure registration and login system
- **Task Management**: Create, view, and delete tasks with deadlines
- **Push Notifications**: Get reminders for upcoming tasks
- **Cross-Platform**: Works on iOS, Android, and web
- **Responsive Design**: Clean and intuitive user interface

## 🏗️ Architecture

### Frontend
- **React Native** with Expo for cross-platform mobile development
- **TypeScript** for type safety
- **Axios** for HTTP requests
- **AsyncStorage** for local data persistence
- **Expo Notifications** for push notifications

### Backend
- **Flask** RESTful API
- **MongoDB** for data storage
- **JWT** authentication
- **Flask-CORS** for cross-origin requests
- **bcrypt** for password hashing

## 📦 Project Structure

```
├── backend/                 # Flask API server
│   ├── app/
│   │   ├── blueprints/     # Route blueprints
│   │   ├── endpoints/      # API endpoints
│   │   ├── models/         # Data models
│   │   ├── config.py       # Configuration settings
│   │   └── __init__.py     # Flask app factory
│   ├── Dockerfile          # Docker configuration
│   ├── docker-compose.yml  # Docker Compose setup
│   ├── requirements.txt    # Python dependencies
│   └── run.py             # Application entry point
└── frontend/               # React Native mobile app
    ├── app/               # Main app components
    ├── assets/            # Images and fonts
    ├── package.json       # Node.js dependencies
    └── tsconfig.json      # TypeScript configuration
```

## 🚀 Getting Started

### Prerequisites

- **Backend**: Python 3.8+, MongoDB
- **Frontend**: Node.js 16+, Expo CLI
- **Optional**: Docker & Docker Compose

### Environment Variables

Create a `.env` file in the backend directory with:

```env
MONGO_CONNECTION_STRING=mongodb://localhost:27017/your-db
SECRET_KEY_JWT=your-secret-key-here
HOST=0.0.0.0
```

Create a `.env` file in the frontend directory with:

```env
API_BASE_URL=http://your-backend-url:5000
```

### Backend Setup

#### Option 1: Local Development

1. **Create a virtual environment**:
   ```bash
   cd backend
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

2. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

3. **Run the application**:
   ```bash
   python run.py
   ```

The backend will be available at `http://localhost:5000`

#### Option 2: Docker

1. **Build and run with Docker Compose**:
   ```bash
   cd backend
   docker-compose up --build
   ```

2. **Or build and run manually**:
   ```bash
   docker build -t task-manager-backend .
   docker run -p 5000:5000 --env-file .env task-manager-backend
   ```

### Frontend Setup

1. **Install dependencies**:
   ```bash
   cd frontend
   npm install
   ```

2. **Start the development server**:
   ```bash
   npm start
   ```

3. **Run on specific platforms**:
   ```bash
   npm run android    # Android emulator/device
   npm run ios        # iOS simulator (macOS only)
   npm run web        # Web browser
   ```

## 🔗 API Endpoints

### Authentication
- `POST /register` - Create new user account
- `POST /auth/login` - User login

### Tasks
- `GET /get_tasks` - Retrieve user's tasks (requires auth)
- `POST /add_task` - Create a new task (requires auth)
- `DELETE /delete_task` - Delete a task (requires auth)

### Testing
- `GET /test` - Health check endpoint

## 🛡️ Security Features

- **Password Validation**: Minimum 6 characters with letters and numbers
- **JWT Authentication**: Secure token-based authentication
- **Input Sanitization**: Server-side validation and sanitization
- **CORS Protection**: Configured cross-origin resource sharing

## 📱 Mobile Features

- **Push Notifications**: Automatic reminders for task deadlines
- **Offline Storage**: Tasks cached locally using AsyncStorage
- **Cross-Platform**: Single codebase for iOS and Android
- **Date/Time Picker**: Native date and time selection
- **Responsive UI**: Adapts to different screen sizes

## 🐳 Docker Support

The backend includes full Docker support with:
- Multi-stage builds for optimization
- Environment variable configuration
- Docker Compose for easy deployment
- Production-ready container setup

## 🧪 Development

### Code Structure
- **Backend**: Modular Flask application with blueprints
- **Frontend**: Component-based React Native architecture
- **Database**: MongoDB with user-based task separation
- **Authentication**: JWT tokens with proper validation

### Running Tests
```bash
# Frontend tests
cd frontend
npm test
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🙏 Acknowledgments

- Flask community for the excellent web framework
- Expo team for simplifying React Native development
- MongoDB for the flexible document database
- All contributors who helped improve this project