# Productiv App 📱

A full-stack productivity application that helps users manage their tasks with deadlines and push notifications. Built with React Native (Expo) frontend and Flask backend with MongoDB database.

## 🌟 Features

- **User Authentication**: Secure login and registration system with JWT tokens
- **Task Management**: Create, view, and delete tasks with deadlines
- **Push Notifications**: Get reminded when task deadlines approach
- **Cross-platform**: Works on iOS, Android, and web
- **Real-time Sync**: Tasks are synchronized across devices via backend API

## 🏗️ Architecture

### Frontend
- **Framework**: React Native with Expo
- **Language**: TypeScript
- **Storage**: AsyncStorage for local token storage
- **Notifications**: Expo Notifications
- **HTTP Client**: Axios

### Backend
- **Framework**: Flask (Python)
- **Database**: MongoDB
- **Authentication**: JWT (JSON Web Tokens)
- **Password Hashing**: bcrypt
- **CORS**: Enabled for cross-origin requests

## 🚀 Getting Started

### Prerequisites

- Node.js (v16 or higher)
- Python (v3.8 or higher)
- MongoDB instance (local or cloud)
- Expo CLI (`npm install -g @expo/cli`)

### Environment Variables

Create a `.env` file in the root directory with:

```env
# Backend Configuration
MONGO_CONNECTION_STRING=your_mongodb_connection_string
SECRET_KEY_JWT=your_jwt_secret_key
HOST=127.0.0.1

# Frontend Configuration (in frontend/.env)
API_BASE_URL=http://127.0.0.1:5000
```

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

4. **Run the server:**
   ```bash
   python run.py
   ```

The backend will be available at `http://127.0.0.1:5000`

#### Docker Setup (Alternative)

```bash
cd backend
docker build -t productiv-backend:latest .
docker run -p 5000:5000 -e MONGO_CONNECTION_STRING="your_connection_string" -e SECRET_KEY_JWT="your_secret" productiv-backend:latest
```

### Frontend Setup

1. **Navigate to frontend directory:**
   ```bash
   cd frontend
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Start the development server:**
   ```bash
   npm start
   ```

4. **Run on specific platforms:**
   ```bash
   npm run android    # Android
   npm run ios        # iOS
   npm run web        # Web browser
   ```

## 📱 Usage

1. **Register/Login**: Create a new account or login with existing credentials
   - Username: 4+ alphanumeric characters
   - Password: 6+ characters with at least one letter and one number

2. **Add Tasks**: Create tasks with specific deadlines
3. **Set Notifications**: The app will schedule push notifications for your task deadlines
4. **Manage Tasks**: View all your tasks and delete completed ones
5. **Stay Synced**: Your tasks are saved to the backend and sync across devices

## 🛠️ Development

### Project Structure

```
├── backend/
│   ├── app/
│   │   ├── blueprints/        # Flask blueprints for route organization
│   │   ├── endpoints/         # API endpoint handlers
│   │   ├── models/            # Database models
│   │   └── config.py          # Configuration settings
│   ├── requirements.txt       # Python dependencies
│   ├── run.py                # Application entry point
│   └── Dockerfile            # Container configuration
├── frontend/
│   ├── app/
│   │   ├── index.tsx         # Main application component
│   │   ├── _layout.tsx       # Layout wrapper
│   │   └── styles/           # Styling components
│   ├── assets/               # Images and static files
│   └── package.json          # Node.js dependencies
└── README.md
```

### API Endpoints

- `POST /register` - User registration
- `POST /auth/login` - User authentication
- `GET /get_tasks` - Fetch user tasks
- `POST /add_task` - Create new task
- `DELETE /delete_task` - Remove task

### Running Tests

```bash
# Frontend tests
cd frontend
npm test

# Backend tests (if available)
cd backend
python -m pytest
```

## 🔧 Technology Stack

| Component | Technology |
|-----------|------------|
| Frontend Framework | React Native + Expo |
| Language | TypeScript |
| Backend Framework | Flask (Python) |
| Database | MongoDB |
| Authentication | JWT |
| Notifications | Expo Notifications |
| HTTP Client | Axios |
| Styling | React Native StyleSheet |

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 License

This project is open source and available under the [MIT License](LICENSE).

## 👥 Authors

- **PramaYudhistira** - Initial work - [GitHub](https://github.com/PramaYudhistira)

## 🐛 Issues

Found a bug or want to request a feature? Please create an issue on the [GitHub repository](https://github.com/PramaYudhistira/Productiv_App/issues).

---

⭐ Star this repository if you find it helpful!