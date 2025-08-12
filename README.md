# Task Manager App

A full-stack task management application with user authentication, deadline notifications, and cross-platform mobile support. Built with React Native (Expo) frontend and Flask backend with MongoDB.

## ✨ Features

- **User Authentication** - Secure login and registration system
- **Task Management** - Create, view, and delete tasks with deadlines
- **Push Notifications** - Get reminders for upcoming task deadlines
- **Cross-Platform** - Works on iOS, Android, and web browsers
- **Responsive UI** - Clean and intuitive user interface
- **Data Persistence** - Tasks are stored securely in MongoDB

## 🛠️ Tech Stack

### Frontend
- **React Native** with Expo
- **TypeScript** for type safety
- **AsyncStorage** for local data persistence
- **Axios** for API communication
- **Expo Notifications** for push notifications

### Backend
- **Flask** web framework
- **MongoDB** with PyMongo for database
- **JWT** authentication with Flask-JWT-Extended
- **Flask-CORS** for cross-origin requests
- **Flask-Bcrypt** for password hashing

## 📋 Prerequisites

Before you begin, ensure you have the following installed:
- **Node.js** (v14 or higher)
- **npm** or **yarn**
- **Python** (v3.8 or higher)
- **MongoDB** (local or cloud instance)
- **Expo CLI** (`npm install -g @expo/cli`)

## 🚀 Getting Started

### Backend Setup

1. **Navigate to the backend directory:**
   ```bash
   cd backend
   ```

2. **Create a virtual environment (recommended):**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Set up environment variables:**
   Create a `.env` file in the backend directory:
   ```env
   MONGO_CONNECTION_STRING=your_mongodb_connection_string
   SECRET_KEY_JWT=your_secret_key_for_jwt
   HOST=127.0.0.1
   ```

5. **Run the Flask application:**
   ```bash
   python run.py
   ```
   The backend will be available at `http://127.0.0.1:5000`

### Frontend Setup

1. **Navigate to the frontend directory:**
   ```bash
   cd frontend
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Set up environment variables:**
   Create a `.env` file in the frontend directory:
   ```env
   API_BASE_URL=http://127.0.0.1:5000
   ```

4. **Start the Expo development server:**
   ```bash
   npm start
   # or
   expo start
   ```

5. **Run on different platforms:**
   ```bash
   npm run android    # Run on Android
   npm run ios        # Run on iOS
   npm run web        # Run on web browser
   ```

## 🐳 Docker Setup

### Using Docker Compose (Recommended)

1. **Navigate to the backend directory:**
   ```bash
   cd backend
   ```

2. **Create a `.env` file** with your environment variables

3. **Build and run with Docker Compose:**
   ```bash
   docker-compose up --build
   ```

### Manual Docker Build

1. **Build the Docker image:**
   ```bash
   cd backend
   docker build -t task-manager-backend .
   ```

2. **Run the container:**
   ```bash
   # Without environment variables
   docker run -p 5000:5000 task-manager-backend

   # With environment variables
   docker run -p 5000:5000 -e MONGO_CONNECTION_STRING=your_connection_string -e SECRET_KEY_JWT=your_secret task-manager-backend
   ```

## 📱 Usage

1. **Register a new account** or **login** with existing credentials
2. **Add tasks** with specific deadlines using the date/time picker
3. **Receive notifications** when task deadlines approach
4. **Manage tasks** by viewing or deleting them as needed
5. **Logout** when finished

## 🔧 API Endpoints

### Authentication
- `POST /auth/login` - User login
- `POST /register` - User registration

### Tasks
- `GET /get_tasks` - Fetch user's tasks (requires authentication)
- `POST /add_task` - Add a new task (requires authentication)
- `DELETE /delete_task` - Delete a task (requires authentication)

## 📂 Project Structure

```
├── backend/
│   ├── app/
│   │   ├── blueprints/         # Flask blueprints
│   │   ├── endpoints/          # API endpoint definitions
│   │   ├── models/             # Database models
│   │   ├── __init__.py         # App factory
│   │   └── config.py           # Configuration settings
│   ├── Dockerfile
│   ├── docker-compose.yml
│   ├── requirements.txt
│   └── run.py                  # Application entry point
├── frontend/
│   ├── app/
│   │   ├── _layout.tsx         # Root layout
│   │   ├── index.tsx           # Main app component
│   │   └── styles/             # Style definitions
│   ├── assets/                 # Images and fonts
│   ├── package.json
│   └── tsconfig.json
└── README.md
```

## 🔒 Security Features

- **Password Hashing** using bcrypt
- **JWT Authentication** for secure API access
- **Input Validation** on both frontend and backend
- **CORS Protection** configured for cross-origin requests

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 License

This project is open source and available under the [MIT License](LICENSE).

## 🐛 Troubleshooting

### Common Issues

1. **VS Code can't find Python interpreter**: Use the command palette (`Ctrl+Shift+P`) and select "Python: Select Interpreter" to choose your virtual environment.

2. **MongoDB connection issues**: Ensure your MongoDB instance is running and the connection string is correct.

3. **Notification permissions**: Make sure to allow notification permissions when prompted on mobile devices.

4. **CORS errors**: Ensure the backend CORS configuration matches your frontend URL.

## 📧 Support

If you encounter any issues or have questions, please open an issue on the GitHub repository.