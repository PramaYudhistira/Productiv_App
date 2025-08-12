# 📁 Project Structure

Complete overview of the Todo List App codebase organization and architecture.

## 🏗️ Repository Overview

```
todo-list-app/
├── 📱 frontend/                 # React Native (Expo) mobile app
├── 🔧 backend/                  # Flask REST API server
├── 📚 Documentation Files
│   ├── README.md               # Main project documentation
│   ├── API.md                  # API endpoint reference
│   ├── CONTRIBUTING.md         # Contribution guidelines
│   ├── DEPLOYMENT.md           # Production deployment guide
│   └── PROJECT_STRUCTURE.md    # This file
└── 🔄 CI/CD Configuration (future)
```

## 📱 Frontend Structure

### Directory Layout

```
frontend/
├── 📋 Configuration Files
│   ├── package.json            # Dependencies & scripts
│   ├── package-lock.json       # Dependency lock file
│   ├── tsconfig.json           # TypeScript configuration
│   ├── babel.config.js         # Babel transpiler config
│   ├── app.json                # Expo app configuration
│   ├── env.d.ts                # Environment type definitions
│   ├── .env                    # Environment variables
│   └── README.md               # Frontend-specific docs
│
├── 🎨 Application Code
│   └── app/                    # Main application directory
│       ├── _layout.tsx         # Root layout component
│       ├── index.tsx           # Main app screen (auth + tasks)
│       └── styles/
│           └── styles.tsx      # Global styles (if any)
│
└── 📦 Assets
    ├── fonts/
    │   └── SpaceMono-Regular.ttf
    └── images/
        ├── adaptive-icon.png   # Android adaptive icon
        ├── favicon.png         # Web favicon
        ├── icon.png            # App icon
        ├── splash-icon.png     # Splash screen icon
        └── react-logo*.png     # React logo variants
```

### Key Components

#### `app/index.tsx` - Main Application Component
- **Authentication Flow**: Login/Register screens with validation
- **Task Management**: CRUD operations for user tasks
- **State Management**: React hooks for local state
- **API Integration**: Axios calls to backend endpoints
- **Notifications**: Push notification handling
- **Styling**: Inline StyleSheet components

**Key Features:**
- JWT token management with AsyncStorage
- Form validation with regex patterns
- Date/time picker integration
- Cross-platform compatibility (iOS/Android/Web)
- Error handling with user-friendly alerts

#### `app/_layout.tsx` - Root Layout
- App-wide configuration
- Navigation setup
- Global providers

### Dependencies Overview

**Core Framework:**
- `expo` - Development platform
- `react-native` - Mobile framework
- `react` - UI library

**Navigation & Routing:**
- `expo-router` - File-based routing
- `@react-navigation/*` - Navigation components

**State & Storage:**
- `@react-native-async-storage/async-storage` - Local storage
- `axios` - HTTP client

**UI Components:**
- `@react-native-community/datetimepicker` - Date/time selection
- `expo-notifications` - Push notifications
- `react-native-modal-datetime-picker` - Modal date picker

## 🔧 Backend Structure

### Directory Layout

```
backend/
├── 📋 Configuration Files
│   ├── requirements.txt        # Python dependencies
│   ├── run.py                  # Application entry point
│   ├── Dockerfile              # Container configuration
│   ├── docker-compose.yml      # Multi-container setup
│   └── .env                    # Environment variables
│
└── 🏗️ Application Code
    └── app/                    # Main application package
        ├── __init__.py         # App factory & initialization
        ├── config.py           # Configuration classes
        │
        ├── 🛣️ blueprints/       # Route organization
        │   ├── __init__.py
        │   ├── auth.py         # Authentication routes
        │   └── default.py      # Default/main routes
        │
        ├── 🔗 endpoints/        # API endpoint implementations
        │   ├── __init__.py
        │   ├── login.py        # Login endpoint logic
        │   ├── users.py        # User & task management
        │   └── test.py         # Test/debug endpoints
        │
        └── 📊 models/           # Data models (empty - using MongoDB)
            └── __init__.py
```

### Key Modules

#### `app/__init__.py` - Application Factory
```python
def create_app(config=DevConfig):
    app = Flask(__name__)
    # CORS configuration
    # JWT setup
    # MongoDB connection
    # Blueprint registration
    return app
```

#### `app/config.py` - Configuration Management
```python
class DevConfig:
    DEBUG = True
    MONGO_URI = os.environ.get("MONGO_CONNECTION_STRING")
    SECRET_KEY_JWT = os.environ.get("SECRET_KEY_JWT")
    HOST = os.environ.get("HOST", "127.0.0.1")
```

#### `app/blueprints/` - Route Organization
- **`auth.py`**: Authentication-related routes (`/auth/*`)
- **`default.py`**: Main application routes (`/*`)

#### `app/endpoints/` - Business Logic
- **`login.py`**: User authentication logic
- **`users.py`**: User management, task CRUD operations
- **`test.py`**: Testing and debugging endpoints

### API Architecture

**Authentication Flow:**
1. User registration → Password hashing → MongoDB storage
2. User login → Password verification → JWT token generation
3. Protected routes → JWT validation → Request processing

**Task Management Flow:**
1. JWT token validation
2. User identification from token
3. Database operations (MongoDB)
4. Response formatting

### Dependencies Overview

**Core Framework:**
- `flask` - Web framework
- `pymongo` - MongoDB driver
- `flask-jwt-extended` - JWT token management
- `flask-cors` - Cross-origin resource sharing
- `flask-bcrypt` - Password hashing

## 🗄️ Database Schema

### MongoDB Collections

#### Users Collection
```javascript
{
  _id: ObjectId("..."),
  username: "johndoe",           // Unique username
  password: "$2b$12$...",         // Bcrypt hashed password
  tasks: [                       // Embedded task documents
    {
      id: "1234567890",          // Client-generated ID
      title: "Complete project", // Task description
      deadline: ISODate("...")   // Task deadline
    }
  ]
}
```

**Indexes:**
- `username` (unique) - Fast user lookup
- `tasks.id` - Task identification within user docs

## 🔄 Data Flow

### Authentication Flow
```
Frontend                Backend                 Database
   │                      │                       │
   ├── Register/Login ────►│                       │
   │                      ├── Validate Input      │
   │                      ├── Hash Password ──────►│
   │                      │                       ├── Store User
   │                      │◄──────────────────────┤
   │                      ├── Generate JWT        │
   │◄─── JWT Token ───────┤                       │
   │                      │                       │
```

### Task Management Flow
```
Frontend                Backend                 Database
   │                      │                       │
   ├── API Call + JWT ────►│                       │
   │                      ├── Validate JWT        │
   │                      ├── Extract Username    │
   │                      ├── Process Request ────►│
   │                      │                       ├── CRUD Operation
   │                      │◄──────────────────────┤
   │◄─── Response ────────┤                       │
   │                      │                       │
```

## 🧪 Testing Strategy

### Frontend Testing
```
frontend/tests/
├── components/         # Component unit tests
├── integration/        # API integration tests
├── e2e/               # End-to-end tests
└── __mocks__/         # Mock implementations
```

### Backend Testing
```
backend/tests/
├── unit/              # Unit tests for functions
├── integration/       # API endpoint tests
├── fixtures/          # Test data
└── conftest.py        # Pytest configuration
```

## 🔐 Security Architecture

### Authentication Security
- **Password Hashing**: Bcrypt with salt
- **JWT Tokens**: HS256 algorithm with secret key
- **Token Storage**: Secure AsyncStorage on device
- **Input Validation**: Frontend and backend validation

### API Security
- **CORS Configuration**: Controlled origin access
- **JWT Middleware**: Protected route validation
- **Input Sanitization**: MongoDB injection prevention
- **Error Handling**: No sensitive data in error responses

## 🚀 Deployment Architecture

### Development Environment
```
Developer Machine
├── Frontend (Expo Dev Server)
├── Backend (Flask Dev Server)
└── MongoDB (Local instance)
```

### Production Environment
```
Cloud Infrastructure
├── Frontend (App Stores + Web CDN)
├── Backend (Docker + Load Balancer)
├── Database (MongoDB Atlas)
└── Monitoring (Logs + Health Checks)
```

## 📊 Performance Considerations

### Frontend Performance
- **Bundle Size**: Code splitting and tree shaking
- **Image Optimization**: Compressed assets
- **Caching**: AsyncStorage for offline support
- **Network**: Request debouncing and retry logic

### Backend Performance
- **Database**: Indexed queries and connection pooling
- **Caching**: Redis for frequent queries (future)
- **Concurrency**: Gunicorn with multiple workers
- **Resource Limits**: Memory and CPU monitoring

## 🔧 Development Workflow

### Local Development Setup
1. **Environment Preparation**: Install dependencies
2. **Database Setup**: MongoDB local instance
3. **Configuration**: Environment variables
4. **Service Startup**: Backend → Frontend
5. **Testing**: Manual and automated testing

### Code Organization Principles
- **Separation of Concerns**: Clear module responsibilities
- **DRY (Don't Repeat Yourself)**: Reusable components
- **Error Handling**: Comprehensive error management
- **Documentation**: Inline comments and type hints
- **Version Control**: Feature branches and PR reviews

## 📈 Future Enhancements

### Potential Improvements
- **Real-time Updates**: WebSocket integration
- **Offline Support**: Service workers and caching
- **Advanced Notifications**: Rich push notifications
- **User Profiles**: Avatar and preferences
- **Task Categories**: Organization and filtering
- **Collaboration**: Shared tasks and teams
- **Analytics**: Usage tracking and insights

### Architecture Scaling
- **Microservices**: Service decomposition
- **API Gateway**: Centralized request handling
- **Message Queue**: Asynchronous processing
- **CDN**: Global content delivery
- **Monitoring**: APM and logging solutions

This project structure provides a solid foundation for a scalable, maintainable todo list application with clear separation of concerns and modern development practices.