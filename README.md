# 📝 TinyGen - Task Management App

A full-stack task management application built with React Native/Expo frontend and Flask backend. Users can create accounts, manage tasks with deadlines, and receive push notifications for reminders.

![React Native](https://img.shields.io/badge/React_Native-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Expo](https://img.shields.io/badge/Expo-000020?style=for-the-badge&logo=expo&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-4EA94B?style=for-the-badge&logo=mongodb&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)

## ✨ Features

- 🔐 **User Authentication** - Secure login and registration system
- ✅ **Task Management** - Create, view, and delete tasks
- ⏰ **Deadline Setting** - Set deadlines for tasks with date/time picker
- 📱 **Push Notifications** - Get reminded about upcoming tasks
- 🎨 **Clean UI** - Intuitive and responsive user interface
- 🔄 **Real-time Updates** - Tasks sync across sessions
- 🐳 **Docker Support** - Easy deployment with Docker

## 🏗️ Project Structure

```
.
├── backend/                 # Flask API server
│   ├── app/
│   │   ├── blueprints/     # Flask blueprints (auth, default)
│   │   ├── endpoints/      # API endpoints
│   │   ├── models/         # Database models
│   │   ├── config.py       # Configuration settings
│   │   └── __init__.py     # Flask app factory
│   ├── requirements.txt    # Python dependencies
│   ├── run.py             # Application entry point
│   └── Dockerfile         # Docker configuration
├── frontend/              # React Native/Expo app
│   ├── app/
│   │   ├── index.tsx      # Main app component
│   │   ├── _layout.tsx    # App layout
│   │   └── styles/        # App styles
│   ├── assets/            # Images, fonts, and other assets
│   └── package.json       # Node.js dependencies
└── README.md
```

## 🚀 Getting Started

### Prerequisites

- Node.js (v16 or higher)
- Python 3.8+
- MongoDB instance
- Expo CLI (for mobile development)

### Environment Variables

Create the following environment variables for the backend:

```bash
MONGO_CONNECTION_STRING=your_mongodb_connection_string
SECRET_KEY_JWT=your_jwt_secret_key
HOST=127.0.0.1  # Optional, defaults to 127.0.0.1
```

For the frontend, create a `.env` file:

```bash
API_BASE_URL=http://your-backend-url:5000
```

## 🖥️ Backend Setup

### Option 1: Local Development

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

4. Set your environment variables and run the server:
   ```bash
   python run.py
   ```

The backend will be available at `http://127.0.0.1:5000`

### Option 2: Docker

1. Build the Docker image:
   ```bash
   cd backend
   docker build -t tinygen-backend:latest .
   ```

2. Run with environment variables:
   ```bash
   docker run -p 5000:5000 \
     -e MONGO_CONNECTION_STRING=your_connection_string \
     -e SECRET_KEY_JWT=your_secret_key \
     tinygen-backend:latest
   ```

## 📱 Frontend Setup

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

4. Use the Expo Go app on your phone to scan the QR code, or run on simulator:
   - **iOS**: `npm run ios`
   - **Android**: `npm run android`
   - **Web**: `npm run web`

## 🔧 API Endpoints

### Authentication
- `POST /register` - Create new user account
- `POST /auth/login` - User login

### Tasks
- `GET /get_tasks` - Retrieve user's tasks (requires authentication)
- `POST /add_task` - Create new task (requires authentication)
- `DELETE /delete_task` - Delete a task (requires authentication)

### Testing
- `GET /test` - API health check

## 🛠️ Technologies Used

### Backend
- **Flask** - Lightweight Python web framework
- **PyMongo** - MongoDB driver for Python
- **Flask-JWT-Extended** - JWT token handling
- **Flask-Bcrypt** - Password hashing
- **Flask-CORS** - Cross-origin resource sharing

### Frontend
- **React Native** - Cross-platform mobile development
- **Expo** - Development platform and tools
- **TypeScript** - Type-safe JavaScript
- **Axios** - HTTP client
- **AsyncStorage** - Local data persistence
- **Expo Notifications** - Push notification handling

## 🚀 Deployment

### Backend Deployment
The backend can be deployed using:
- **Docker** containers
- **Heroku**, **DigitalOcean**, or similar cloud platforms
- Traditional **VPS** with Python environment

### Frontend Deployment
- **Expo Application Services (EAS)** for app store deployment
- **Expo Web** for web deployment
- Build standalone apps for iOS and Android

## 🧪 Testing

Run the test suite:

```bash
# Frontend tests
cd frontend
npm test

# Backend tests (if implemented)
cd backend
python -m pytest
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👥 Authors

- **Prama Yudhistira** - *Initial work* - [PramaYudhistira](https://github.com/PramaYudhistira)

## 🙏 Acknowledgments

- React Native and Expo communities for excellent documentation
- Flask community for the robust web framework
- MongoDB for the flexible database solution

---

<div align="center">
  <strong>⭐ Star this repo if you find it helpful! ⭐</strong>
</div>