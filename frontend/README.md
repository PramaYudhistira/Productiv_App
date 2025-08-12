# 📱 Todo List Frontend

A React Native mobile app built with Expo for managing tasks with deadlines and push notifications.

## 🚀 Features

- **Cross-Platform**: Runs on iOS, Android, and Web
- **User Authentication**: Login and registration with validation
- **Task Management**: Create, view, and delete tasks
- **Deadline Setting**: DateTime picker for task deadlines
- **Push Notifications**: Reminders for upcoming tasks
- **Secure Storage**: JWT tokens stored locally
- **Responsive UI**: Clean, modern interface

## 🛠️ Tech Stack

- **React Native**: Cross-platform mobile framework
- **Expo**: Development platform and tools  
- **TypeScript**: Type-safe JavaScript
- **React Navigation**: Navigation management
- **Expo Notifications**: Push notification support
- **AsyncStorage**: Local data persistence
- **Axios**: HTTP client for API communication
- **Expo Router**: File-based routing system

## 📋 Prerequisites

Before running the app, ensure you have:

- Node.js (v16 or higher)
- Expo CLI: `npm install -g @expo/cli`
- Expo Go app on your mobile device (for testing)

## ⚙️ Environment Setup

Create a `.env` file in the frontend root directory:

```env
API_BASE_URL=http://localhost:5000
```

> **Note**: Replace `localhost` with your backend server IP if testing on a physical device.

## 🚀 Getting Started

1. **Install dependencies**
   ```bash
   npm install
   ```

2. **Start the development server**
   ```bash
   npm start
   ```

3. **Run on different platforms**
   ```bash
   npm run android    # Android emulator
   npm run ios        # iOS simulator  
   npm run web        # Web browser
   ```

4. **Testing on device**
   - Install Expo Go from App Store/Play Store
   - Scan the QR code from the development server
   - Or press `w` to open in web browser

## 📁 Project Structure

```
app/
├── _layout.tsx      # Root layout component
├── index.tsx        # Main app screen with auth & tasks
└── styles/
    └── styles.tsx   # Global styles

assets/
├── fonts/           # Custom fonts
└── images/          # App icons and images
```

## 🔧 Key Components

### Main App (`index.tsx`)
- Authentication flow (login/register)
- Task management interface
- Notification permission handling
- JWT token management

### Features Implemented
- **Input validation** with regex patterns
- **Date/time picker** for task deadlines  
- **AsyncStorage** for token persistence
- **Push notifications** for task reminders
- **Error handling** with user-friendly alerts

## 📱 App Screens

1. **Authentication Screen**
   - Login with username/password
   - Registration for new users
   - Input validation and error handling

2. **Task Management Screen**
   - View all user tasks
   - Add new tasks with deadlines
   - Delete tasks with confirmation
   - Logout functionality

## 🔔 Notifications

The app requests notification permissions on startup and schedules reminders for tasks with deadlines. Users are notified when:
- Task deadlines are approaching
- Permission is denied (with instructions to enable)

## 🎨 Styling

The app uses a modern, clean design with:
- Consistent color scheme (`#007BFF` primary, `#FF4D4D` danger)
- Responsive layouts that work on all screen sizes
- Shadow effects and rounded corners for modern UI
- Accessible typography and contrast

## 🧪 Development Commands

```bash
npm start          # Start Expo dev server
npm run android    # Run on Android emulator
npm run ios        # Run on iOS simulator  
npm run web        # Run in web browser
npm test          # Run Jest tests
npm run lint      # Run ESLint
```

## 🐛 Troubleshooting

**Common Issues:**

1. **Metro bundler issues**: Clear cache with `npx expo start --clear`
2. **Network errors**: Ensure backend is running and API_BASE_URL is correct
3. **Notification not working**: Check device notification permissions
4. **Login fails**: Verify backend JWT configuration matches frontend

## 🔗 API Integration

The app communicates with the Flask backend via these endpoints:

- `POST /register` - User registration
- `POST /auth/login` - User authentication  
- `GET /get_tasks` - Fetch user tasks
- `POST /add_task` - Create new task
- `DELETE /delete_task` - Remove task

All task endpoints require JWT authentication via Bearer token.

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/new-feature`)
3. Commit changes (`git commit -m 'Add new feature'`)
4. Push to branch (`git push origin feature/new-feature`)
5. Open a Pull Request

## 📄 License

This project is part of the Todo List App and follows the main repository's license.

---

For more information about Expo development, visit the [Expo documentation](https://docs.expo.dev/).
