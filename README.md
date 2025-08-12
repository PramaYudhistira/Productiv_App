# 📋 TinyGen - Task Management Application

A modern, full-stack task management application built with React Native (Expo) frontend and Flask backend. TinyGen helps users organize their tasks with deadlines, push notifications, and secure user authentication.

## ✨ Features

### 🔐 Authentication
- **User Registration** - Create new accounts with username validation
- **Secure Login** - JWT-based authentication system
- **Password Security** - Bcrypt hashing for secure password storage

### 📝 Task Management
- **Add Tasks** - Create tasks with descriptive titles
- **Set Deadlines** - Attach date and time deadlines to tasks
- **Delete Tasks** - Remove completed or unnecessary tasks
- **Persistent Storage** - Tasks are stored in MongoDB database

### 📱 Mobile Experience
- **Cross-Platform** - Works on iOS, Android, and Web
- **Push Notifications** - Get reminders for upcoming task deadlines
- **Responsive Design** - Clean, modern interface that adapts to different screen sizes
- **Offline Support** - Local storage for seamless user experience

## 🏗️ Tech Stack

### Frontend
- **React Native** with Expo SDK 52
- **TypeScript** for type safety
- **Axios** for API communication
- **AsyncStorage** for local data persistence
- **Expo Notifications** for push notifications
- **React Navigation** for navigation

### Backend
- **Flask** - Python web framework
- **MongoDB** - NoSQL database with PyMongo
- **JWT** - JSON Web Tokens for authentication
- **Flask-CORS** - Cross-origin resource sharing
- **Bcrypt** - Password hashing

## 🚀 Quick Start

### Prerequisites
- Node.js (v16 or higher)
- Python (v3.8 or higher)
- MongoDB (local installation or MongoDB Atlas)
- Expo CLI (`npm install -g @expo/cli`)

### Backend Setup

1. **Navigate to backend directory**
   ```bash
   cd backend
   ```

2. **Create virtual environment** (recommended)
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Set up environment variables**
   Create a `.env` file in the backend directory:
   ```env
   MONGO_URI=mongodb://localhost:27017/
   SECRET_KEY_JWT=your_secret_key_here
   HOST=0.0.0.0
   ```

5. **Run the Flask application**
   ```bash
   python run.py
   ```
   The backend will be available at `http://localhost:5000`

### Frontend Setup

1. **Navigate to frontend directory**
   ```bash
   cd frontend
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up environment variables**
   Create a `.env` file in the frontend directory:
   ```env
   API_BASE_URL=http://localhost:5000
   ```

4. **Start the Expo development server**
   ```bash
   npm start
   ```

5. **Run on your preferred platform**
   - **iOS Simulator**: Press `i`
   - **Android Emulator**: Press `a`
   - **Web Browser**: Press `w`
   - **Physical Device**: Scan QR code with Expo Go app

## 🐳 Docker Deployment

### Build and Run Backend Container

1. **Build the Docker image**
   ```bash
   cd backend
   docker build -t tinygen-backend:latest .
   ```

2. **Run without environment variables**
   ```bash
   docker run -p 5000:5000 tinygen-backend:latest
   ```

3. **Run with environment variables**
   ```bash
   docker run -p 5000:5000 \
     -e MONGO_URI="mongodb://host.docker.internal:27017/" \
     -e SECRET_KEY_JWT="your_secret_key" \
     -e HOST="0.0.0.0" \
     tinygen-backend:latest
   ```

4. **Using Docker Compose**
   ```bash
   cd backend
   docker-compose up
   ```

## 📱 Usage

### Getting Started
1. **Register** - Create a new account with a unique username
2. **Login** - Sign in with your credentials
3. **Add Tasks** - Create tasks with deadlines
4. **Manage** - View, complete, or delete tasks as needed
5. **Notifications** - Receive reminders for upcoming deadlines

### Input Validation
- **Username**: Minimum 4 characters, alphanumeric only
- **Password**: Minimum 6 characters with at least one letter and one number
- **Deadlines**: Must be set in the future

## 🔧 API Endpoints

### Authentication
- `POST /auth/login` - User login
- `POST /register` - User registration

### Task Management
- `GET /get_tasks` - Retrieve user's tasks
- `POST /add_task` - Create a new task
- `DELETE /delete_task` - Delete a task

### Testing
- `GET /user_test` - Test endpoint for user data

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📋 Development Notes

- **VS Code Users**: Use Command Palette to select the correct Python interpreter if the editor struggles to find it
- **MongoDB**: Ensure MongoDB is running before starting the backend
- **CORS**: Already configured for cross-origin requests
- **Debugging**: Enable debug mode in Flask for development

## 📄 License

This project is part of an academic assignment for Object-Oriented Programming (PBO) coursework.

## 👥 Authors

- **PramaYudhistira** - Main Developer

---

*Built with ❤️ for efficient task management*
        