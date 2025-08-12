# Productiv App 📝

A full-stack productivity application that helps users manage their tasks with deadlines and notifications. Built with React Native (Expo) for the frontend and Flask with MongoDB for the backend.

## ✨ Features

- **User Authentication**: Secure registration and login system with JWT tokens
- **Task Management**: Create, view, and delete tasks with deadlines
- **Push Notifications**: Get reminded about upcoming tasks
- **Cross-Platform**: Works on iOS, Android, and web via Expo
- **Real-time Sync**: Tasks are synchronized across devices

## 🏗️ Architecture

```
├── backend/           # Flask API server
│   ├── app/
│   │   ├── blueprints/    # Route blueprints
│   │   ├── endpoints/     # API endpoints
│   │   ├── models/        # Data models
│   │   └── config.py      # Configuration
│   ├── requirements.txt   # Python dependencies
│   ├── run.py            # Application entry point
│   └── Dockerfile        # Docker configuration
└── frontend/          # React Native (Expo) app
    ├── app/              # App screens and components
    ├── assets/           # Images and fonts
    └── package.json      # Node.js dependencies
```

## 🚀 Getting Started

### Prerequisites

- **Backend**: Python 3.8+, MongoDB
- **Frontend**: Node.js 16+, npm/yarn, Expo CLI
- **Environment Variables**: See configuration section below

### Backend Setup

1. **Navigate to backend directory**
   ```bash
   cd backend
   ```

2. **Create virtual environment (recommended)**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Set environment variables**
   ```bash
   export MONGO_CONNECTION_STRING="your_mongodb_connection_string"
   export SECRET_KEY_JWT="your_secret_key"
   export HOST="127.0.0.1"  # Optional, defaults to 127.0.0.1
   ```

5. **Run the server**
   ```bash
   python run.py
   ```

The backend will be available at `https://127.0.0.1:5000`

#### Using Docker

Alternatively, you can run the backend using Docker:

```bash
# Build the image
docker build -t productiv-backend:latest .

# Run without environment variables (not recommended for production)
docker run -p 5000:5000 productiv-backend:latest

# Run with environment variables
docker run -p 5000:5000 \
  -e MONGO_CONNECTION_STRING="your_mongodb_connection_string" \
  -e SECRET_KEY_JWT="your_secret_key" \
  -e HOST="0.0.0.0" \
  productiv-backend:latest
```

### Frontend Setup

1. **Navigate to frontend directory**
   ```bash
   cd frontend
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Configure environment**
   Create a `.env` file in the frontend directory:
   ```env
   API_BASE_URL=https://127.0.0.1:5000
   ```

4. **Start the development server**
   ```bash
   npm start
   ```

5. **Run on specific platforms**
   ```bash
   npm run android    # Android
   npm run ios        # iOS
   npm run web        # Web browser
   ```

## 🔧 Configuration

### Backend Environment Variables

| Variable | Description | Required | Default |
|----------|-------------|----------|---------|
| `MONGO_CONNECTION_STRING` | MongoDB connection string | Yes | - |
| `SECRET_KEY_JWT` | JWT secret key for token signing | Yes | - |
| `HOST` | Server host address | No | `127.0.0.1` |

### Frontend Environment Variables

| Variable | Description | Required | Default |
|----------|-------------|----------|---------|
| `API_BASE_URL` | Backend API base URL | Yes | - |

## 📱 Usage

1. **Register**: Create a new account with a unique username and password
   - Username: Minimum 4 characters, alphanumeric only
   - Password: Minimum 6 characters with at least one letter and one number

2. **Login**: Sign in with your credentials

3. **Add Tasks**: Create new tasks with titles and deadlines
   - Tasks cannot have past deadlines
   - Notifications are automatically scheduled for deadlines

4. **Manage Tasks**: View all your tasks and delete completed ones

5. **Notifications**: Enable push notifications to get reminders about upcoming deadlines

## 🛠️ API Endpoints

### Authentication
- `POST /auth/login` - User login
- `POST /register` - User registration

### Tasks (Requires Authentication)
- `GET /get_tasks` - Retrieve user's tasks
- `POST /add_task` - Create a new task
- `DELETE /delete_task` - Delete a task

### Testing
- `GET /user_test` - Test endpoint for user data

## 🧪 Testing

### Backend
```bash
cd backend
python -m pytest  # If tests are available
```

### Frontend
```bash
cd frontend
npm test
```

## 📦 Dependencies

### Backend
- **Flask**: Web framework
- **PyMongo**: MongoDB driver
- **Flask-BCrypt**: Password hashing
- **Flask-JWT-Extended**: JWT token management
- **Flask-CORS**: Cross-origin resource sharing

### Frontend
- **Expo**: Development platform
- **React Native**: Mobile framework
- **Axios**: HTTP client
- **AsyncStorage**: Local data persistence
- **Expo Notifications**: Push notifications
- **React Navigation**: Navigation library

## 🔒 Security Features

- Password hashing using bcrypt
- JWT-based authentication
- Input validation and sanitization
- CORS configuration for API security

## 🚧 Development Notes

- Backend runs on port 5000 by default
- Frontend uses Expo development server
- MongoDB is required for data persistence
- Push notifications require proper device permissions

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🐛 Troubleshooting

### Common Issues

1. **Backend not starting**: Check if MongoDB is running and environment variables are set
2. **Frontend can't connect**: Verify `API_BASE_URL` in `.env` file matches backend URL
3. **Notifications not working**: Ensure device permissions are granted for notifications
4. **JWT errors**: Check if `SECRET_KEY_JWT` is properly configured

### Getting Help

If you encounter any issues:
1. Check the console logs for error messages
2. Verify all dependencies are installed correctly
3. Ensure environment variables are properly configured
4. Check if all required services (MongoDB) are running