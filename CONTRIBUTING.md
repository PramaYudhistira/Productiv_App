# 🤝 Contributing Guide

Thank you for your interest in contributing to the Todo List App! This guide will help you get started with contributing to the project.

## 📋 Table of Contents

- [Code of Conduct](#code-of-conduct)
- [Getting Started](#getting-started)
- [Development Workflow](#development-workflow)
- [Coding Standards](#coding-standards)
- [Submitting Changes](#submitting-changes)
- [Issue Guidelines](#issue-guidelines)
- [Pull Request Guidelines](#pull-request-guidelines)

## Code of Conduct

By participating in this project, you agree to abide by our Code of Conduct:

- Be respectful and inclusive
- Use welcoming and inclusive language
- Focus on what is best for the community
- Show empathy towards other community members
- Be constructive in discussions and feedback

## 🚀 Getting Started

### Prerequisites

Before contributing, ensure you have:

- Node.js (v16 or higher)
- Python 3.8+
- MongoDB (local or cloud instance)
- Git
- Expo CLI (`npm install -g @expo/cli`)

### Setting Up Your Development Environment

1. **Fork the repository**
   ```bash
   # Click the Fork button on GitHub, then clone your fork
   git clone https://github.com/your-username/todo-list-app.git
   cd todo-list-app
   ```

2. **Set up the backend**
   ```bash
   cd backend
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   pip install -r requirements.txt
   ```

3. **Set up the frontend**
   ```bash
   cd ../frontend
   npm install
   ```

4. **Configure environment variables**
   
   Backend `.env` file:
   ```env
   MONGO_CONNECTION_STRING=mongodb://localhost:27017/todo-app-dev
   SECRET_KEY_JWT=your-dev-secret-key
   HOST=127.0.0.1
   ```
   
   Frontend `.env` file:
   ```env
   API_BASE_URL=http://localhost:5000
   ```

5. **Start the development servers**
   ```bash
   # Terminal 1 - Backend
   cd backend && python run.py
   
   # Terminal 2 - Frontend  
   cd frontend && npm start
   ```

## 🔄 Development Workflow

### Branching Strategy

We use a simple branching strategy:

- `main` - Production-ready code
- `develop` - Integration branch for features
- `feature/*` - Feature branches
- `bugfix/*` - Bug fix branches
- `hotfix/*` - Critical fixes for production

### Creating a New Feature

1. **Create a feature branch**
   ```bash
   git checkout main
   git pull origin main
   git checkout -b feature/your-feature-name
   ```

2. **Make your changes**
   - Write code following our coding standards
   - Add tests for new functionality
   - Update documentation as needed

3. **Test your changes**
   ```bash
   # Backend tests
   cd backend && python -m pytest
   
   # Frontend tests  
   cd frontend && npm test
   
   # Manual testing
   # Test both backend API and frontend app
   ```

4. **Commit your changes**
   ```bash
   git add .
   git commit -m "feat: add your feature description"
   ```

5. **Push and create PR**
   ```bash
   git push origin feature/your-feature-name
   # Create Pull Request on GitHub
   ```

## 📝 Coding Standards

### Backend (Python/Flask)

- Follow PEP 8 style guide
- Use meaningful variable and function names
- Add docstrings to functions and classes
- Use type hints where appropriate
- Keep functions small and focused
- Handle errors gracefully with try/catch blocks

**Example:**
```python
from typing import Dict, Optional
from flask import jsonify

def get_user_by_username(username: str) -> Optional[Dict]:
    """
    Retrieve user by username from database.
    
    Args:
        username: The username to search for
        
    Returns:
        User dict if found, None otherwise
    """
    try:
        user = db["users"].find_one({"username": username})
        return user
    except Exception as e:
        print(f"Error fetching user: {e}")
        return None
```

### Frontend (React Native/TypeScript)

- Use TypeScript for type safety
- Follow React Native best practices
- Use functional components with hooks
- Keep components small and focused
- Use meaningful prop and state names
- Handle loading and error states

**Example:**
```typescript
interface Task {
  id: string;
  title: string;
  deadline: Date | null;
}

const TaskList: React.FC<{tasks: Task[]}> = ({ tasks }) => {
  const [loading, setLoading] = useState(false);
  
  const handleDeleteTask = async (taskId: string) => {
    try {
      setLoading(true);
      await deleteTask(taskId);
      // Handle success
    } catch (error) {
      Alert.alert("Error", "Failed to delete task");
    } finally {
      setLoading(false);
    }
  };
  
  return (
    // Component JSX
  );
};
```

### General Guidelines

- **Comments**: Write clear, concise comments explaining why, not what
- **Naming**: Use descriptive names for variables, functions, and files
- **Error Handling**: Always handle potential errors gracefully
- **Security**: Never commit secrets, validate all inputs
- **Performance**: Consider performance implications of your code

## 🧪 Testing

### Backend Testing

- Write unit tests for new functions
- Test error conditions and edge cases
- Use pytest for testing framework
- Maintain test coverage above 80%

```bash
# Run tests
cd backend
python -m pytest tests/

# Run with coverage
python -m pytest --cov=app tests/
```

### Frontend Testing

- Write unit tests for components
- Test user interactions and API calls
- Use Jest and React Native Testing Library
- Test on multiple platforms (iOS/Android/Web)

```bash
# Run tests
cd frontend
npm test

# Run tests with coverage
npm test -- --coverage
```

### Manual Testing Checklist

Before submitting a PR, manually test:

- [ ] User registration with valid/invalid data
- [ ] User login with correct/incorrect credentials
- [ ] Task creation with various inputs
- [ ] Task deletion functionality
- [ ] Date/time picker functionality
- [ ] Push notification permissions
- [ ] App works on iOS simulator
- [ ] App works on Android emulator
- [ ] App works in web browser

## 📬 Submitting Changes

### Commit Message Format

Use conventional commit format:

```
type(scope): description

[optional body]

[optional footer]
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting)
- `refactor`: Code refactoring
- `test`: Adding/updating tests
- `chore`: Maintenance tasks

**Examples:**
```
feat(auth): add password strength validation
fix(tasks): resolve duplicate task creation issue
docs(api): update endpoint documentation
test(login): add unit tests for login validation
```

### Pre-commit Checklist

Before committing, ensure:

- [ ] Code follows coding standards
- [ ] All tests pass
- [ ] No linting errors
- [ ] Documentation is updated
- [ ] Environment variables are not committed
- [ ] Sensitive information is not exposed

## 📋 Issue Guidelines

When creating issues:

### Bug Reports

Include:
- Clear description of the bug
- Steps to reproduce
- Expected vs actual behavior
- Screenshots/videos if applicable
- Environment details (OS, device, versions)
- Error messages/logs

**Template:**
```markdown
**Bug Description**
Brief description of the issue

**Steps to Reproduce**
1. Go to '...'
2. Click on '...'
3. See error

**Expected Behavior**
What should happen

**Actual Behavior**
What actually happens

**Environment**
- OS: [iOS/Android/Web]
- Device: [iPhone 12, Pixel 5, etc.]
- App Version: [v1.0.0]
```

### Feature Requests

Include:
- Clear description of the feature
- Use case and benefits
- Possible implementation approach
- Any related issues/PRs

## 🔀 Pull Request Guidelines

### Before Submitting

- [ ] Create issue for discussion (for major changes)
- [ ] Fork repo and create feature branch
- [ ] Write tests for new functionality
- [ ] Update documentation
- [ ] Test on multiple platforms
- [ ] Follow commit message format

### PR Description Template

```markdown
## Description
Brief description of changes

## Type of Change
- [ ] Bug fix
- [ ] New feature  
- [ ] Breaking change
- [ ] Documentation update

## Testing
- [ ] Unit tests pass
- [ ] Manual testing completed
- [ ] Cross-platform testing done

## Screenshots/Videos
[Add screenshots for UI changes]

## Checklist
- [ ] Code follows style guidelines
- [ ] Self-review completed
- [ ] Documentation updated
- [ ] No breaking changes (or marked as such)
```

### Review Process

1. **Automated Checks**: CI/CD runs tests and linting
2. **Code Review**: Maintainers review code quality and logic
3. **Testing**: Changes are tested on different platforms
4. **Documentation**: Ensure docs are updated appropriately
5. **Merge**: PR is merged after approval

## 🆘 Getting Help

If you need help:

- **Documentation**: Check README and API docs first
- **Issues**: Search existing issues for similar problems
- **Discussions**: Use GitHub Discussions for questions
- **Discord**: Join our community Discord (if available)

## 🎉 Recognition

Contributors will be:
- Added to the Contributors section in README
- Mentioned in release notes
- Given credit in commit messages

Thank you for contributing to make this project better! 🚀