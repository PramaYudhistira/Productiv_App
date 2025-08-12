# 🚀 Deployment Guide

This guide covers deploying the Todo List App to production environments.

## 📋 Table of Contents

- [Prerequisites](#prerequisites)
- [Environment Configuration](#environment-configuration)
- [Backend Deployment](#backend-deployment)
- [Frontend Deployment](#frontend-deployment)
- [Database Setup](#database-setup)
- [Security Considerations](#security-considerations)
- [Monitoring & Maintenance](#monitoring--maintenance)

## Prerequisites

Before deploying to production:

- [ ] Domain name configured
- [ ] SSL certificates ready
- [ ] MongoDB production instance
- [ ] Cloud hosting account (AWS, Digital Ocean, etc.)
- [ ] Docker installed (for containerized deployment)

## 🔧 Environment Configuration

### Production Environment Variables

#### Backend (.env)
```env
# Database
MONGO_CONNECTION_STRING=mongodb+srv://user:pass@cluster.mongodb.net/todoapp?retryWrites=true&w=majority

# Security
SECRET_KEY_JWT=your-super-secure-256-bit-secret-key-here
JWT_ACCESS_TOKEN_EXPIRES=3600

# Server
HOST=0.0.0.0
PORT=5000
FLASK_ENV=production
FLASK_DEBUG=False

# CORS
CORS_ORIGINS=https://yourdomain.com,https://api.yourdomain.com
```

#### Frontend (.env.production)
```env
API_BASE_URL=https://api.yourdomain.com
EXPO_PUBLIC_API_BASE_URL=https://api.yourdomain.com
```

## 🐳 Backend Deployment

### Option 1: Docker Deployment (Recommended)

1. **Build Production Image**
```bash
cd backend
docker build -t todo-backend:latest -f Dockerfile.prod .
```

2. **Dockerfile.prod**
```dockerfile
FROM python:3.9-slim

WORKDIR /app

# Install system dependencies
RUN apt-get update && apt-get install -y \
    gcc \
    && rm -rf /var/lib/apt/lists/*

# Install Python dependencies
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy application code
COPY . .

# Create non-root user
RUN useradd --create-home --shell /bin/bash app \
    && chown -R app:app /app
USER app

# Health check
HEALTHCHECK --interval=30s --timeout=10s --start-period=5s --retries=3 \
    CMD curl -f http://localhost:5000/health || exit 1

EXPOSE 5000

CMD ["gunicorn", "--bind", "0.0.0.0:5000", "--workers", "4", "run:app"]
```

3. **Production Requirements**
```txt
# Add to requirements.txt for production
gunicorn==20.1.0
gevent==21.12.0
```

4. **Deploy with Docker Compose**
```yaml
# docker-compose.prod.yml
version: '3.8'

services:
  backend:
    build: .
    ports:
      - "5000:5000"
    environment:
      - MONGO_CONNECTION_STRING=${MONGO_CONNECTION_STRING}
      - SECRET_KEY_JWT=${SECRET_KEY_JWT}
      - HOST=0.0.0.0
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:5000/health"]
      interval: 30s
      timeout: 10s
      retries: 3

  nginx:
    image: nginx:alpine
    ports:
      - "80:80" 
      - "443:443"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf
      - ./ssl:/etc/nginx/ssl
    depends_on:
      - backend
    restart: unless-stopped
```

### Option 2: Traditional Server Deployment

1. **Install Dependencies on Server**
```bash
# Ubuntu/Debian
sudo apt update
sudo apt install python3 python3-pip python3-venv nginx

# Create app directory
sudo mkdir -p /var/www/todo-backend
sudo chown $USER:$USER /var/www/todo-backend
cd /var/www/todo-backend

# Clone and setup
git clone https://github.com/your-repo/todo-app.git .
cd backend
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
pip install gunicorn
```

2. **Gunicorn Configuration**
```python
# gunicorn.conf.py
bind = "127.0.0.1:5000"
workers = 4
worker_class = "gevent"
worker_connections = 1000
max_requests = 1000
max_requests_jitter = 100
preload_app = True
keepalive = 5
```

3. **Systemd Service**
```ini
# /etc/systemd/system/todo-backend.service
[Unit]
Description=Todo Backend Gunicorn daemon
After=network.target

[Service]
User=www-data
Group=www-data
WorkingDirectory=/var/www/todo-backend/backend
Environment="PATH=/var/www/todo-backend/backend/venv/bin"
EnvironmentFile=/var/www/todo-backend/backend/.env
ExecStart=/var/www/todo-backend/backend/venv/bin/gunicorn -c gunicorn.conf.py run:app
ExecReload=/bin/kill -s HUP $MAINPID
Restart=always

[Install]
WantedBy=multi-user.target
```

4. **Enable and Start Service**
```bash
sudo systemctl daemon-reload
sudo systemctl enable todo-backend
sudo systemctl start todo-backend
sudo systemctl status todo-backend
```

### Nginx Configuration

```nginx
# /etc/nginx/sites-available/todo-backend
server {
    listen 80;
    server_name api.yourdomain.com;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name api.yourdomain.com;

    ssl_certificate /etc/nginx/ssl/fullchain.pem;
    ssl_certificate_key /etc/nginx/ssl/privkey.pem;

    # Security headers
    add_header X-Frame-Options DENY;
    add_header X-Content-Type-Options nosniff;
    add_header X-XSS-Protection "1; mode=block";
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;

    # Rate limiting
    limit_req_zone $binary_remote_addr zone=api:10m rate=10r/s;
    limit_req zone=api burst=20 nodelay;

    location / {
        proxy_pass http://127.0.0.1:5000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_connect_timeout 30s;
        proxy_send_timeout 30s;
        proxy_read_timeout 30s;
    }

    # Health check endpoint
    location /health {
        proxy_pass http://127.0.0.1:5000/health;
        access_log off;
    }
}
```

## 📱 Frontend Deployment

### Option 1: Expo Application Services (EAS)

1. **Install EAS CLI**
```bash
npm install -g eas-cli
eas login
```

2. **Configure EAS**
```json
// eas.json
{
  "cli": {
    "version": ">= 3.0.0"
  },
  "build": {
    "development": {
      "developmentClient": true,
      "distribution": "internal"
    },
    "preview": {
      "distribution": "internal",
      "ios": {
        "resourceClass": "m-medium"
      }
    },
    "production": {
      "ios": {
        "resourceClass": "m-medium"
      }
    }
  },
  "submit": {
    "production": {}
  }
}
```

3. **Build and Deploy**
```bash
# Build for iOS
eas build --platform ios --profile production

# Build for Android
eas build --platform android --profile production

# Submit to app stores
eas submit --platform ios
eas submit --platform android
```

### Option 2: Web Deployment

1. **Build for Web**
```bash
cd frontend
npm run build:web
```

2. **Deploy to Netlify/Vercel**
```bash
# Netlify
npm install -g netlify-cli
netlify deploy --prod --dir=dist

# Vercel
npm install -g vercel
vercel --prod
```

3. **Static Web Configuration**
```json
// app.json - Add web configuration
{
  "expo": {
    "web": {
      "bundler": "metro",
      "output": "static"
    }
  }
}
```

## 🗄️ Database Setup

### MongoDB Atlas (Recommended)

1. **Create Production Cluster**
   - Go to MongoDB Atlas
   - Create new cluster in production region
   - Configure security groups for your server IPs
   - Create database user with limited permissions

2. **Database Schema Setup**
```javascript
// MongoDB indexes for performance
db.users.createIndex({ "username": 1 }, { unique: true })
db.users.createIndex({ "tasks.id": 1 })
```

3. **Backup Configuration**
```bash
# Automated backups script
#!/bin/bash
DATE=$(date +%Y%m%d_%H%M%S)
mongodump --uri="$MONGO_CONNECTION_STRING" --out="/backup/mongo_$DATE"
find /backup -name "mongo_*" -mtime +7 -exec rm -rf {} \;
```

### Self-Hosted MongoDB

```yaml
# docker-compose.yml - Add MongoDB service
services:
  mongodb:
    image: mongo:5.0
    restart: unless-stopped
    environment:
      MONGO_INITDB_ROOT_USERNAME: admin
      MONGO_INITDB_ROOT_PASSWORD: ${MONGO_ROOT_PASSWORD}
      MONGO_INITDB_DATABASE: todoapp
    volumes:
      - mongodb_data:/data/db
      - ./mongo-init.js:/docker-entrypoint-initdb.d/mongo-init.js:ro
    ports:
      - "27017:27017"

volumes:
  mongodb_data:
```

## 🔒 Security Considerations

### Backend Security

1. **Environment Variables**
```bash
# Use strong secrets
openssl rand -base64 32  # Generate JWT secret
```

2. **Firewall Configuration**
```bash
# UFW firewall setup
sudo ufw enable
sudo ufw allow ssh
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw deny 5000/tcp  # Block direct backend access
```

3. **Security Headers**
```python
# app/__init__.py - Add security headers
from flask_talisman import Talisman

def create_app():
    app = Flask(__name__)
    
    # Security headers
    Talisman(app, force_https=True)
    
    return app
```

### Frontend Security

1. **Content Security Policy**
```html
<!-- In index.html -->
<meta http-equiv="Content-Security-Policy" 
      content="default-src 'self'; 
               script-src 'self' 'unsafe-inline'; 
               style-src 'self' 'unsafe-inline';
               img-src 'self' data: https:;">
```

2. **Environment Variable Security**
```typescript
// Only expose public environment variables
const API_URL = process.env.EXPO_PUBLIC_API_BASE_URL;
```

## 📊 Monitoring & Maintenance

### Health Checks

```python
# backend/app/endpoints/health.py
@default_bp.route('/health', methods=['GET'])
def health_check():
    try:
        # Check database connection
        mongo_client.admin.command('ping')
        return jsonify({
            "status": "healthy",
            "timestamp": datetime.utcnow().isoformat(),
            "version": "1.0.0"
        }), 200
    except Exception as e:
        return jsonify({
            "status": "unhealthy",
            "error": str(e)
        }), 503
```

### Logging Configuration

```python
# backend/app/config.py
import logging
from logging.handlers import RotatingFileHandler

class ProductionConfig:
    # ... other config
    
    @staticmethod
    def init_app(app):
        # Log to file
        file_handler = RotatingFileHandler(
            'logs/app.log', 
            maxBytes=10240000, 
            backupCount=10
        )
        file_handler.setFormatter(logging.Formatter(
            '%(asctime)s %(levelname)s: %(message)s [in %(pathname)s:%(lineno)d]'
        ))
        file_handler.setLevel(logging.INFO)
        app.logger.addHandler(file_handler)
        app.logger.setLevel(logging.INFO)
```

### Monitoring Script

```bash
#!/bin/bash
# monitoring.sh - Basic health monitoring

API_URL="https://api.yourdomain.com"
SLACK_WEBHOOK="your-slack-webhook-url"

check_health() {
    response=$(curl -s -o /dev/null -w "%{http_code}" "$API_URL/health")
    
    if [ $response -ne 200 ]; then
        curl -X POST -H 'Content-type: application/json' \
            --data "{\"text\":\"🚨 API Health Check Failed: HTTP $response\"}" \
            $SLACK_WEBHOOK
    fi
}

check_health
```

### Automated Backups

```bash
#!/bin/bash
# backup.sh - Automated database backup

DATE=$(date +%Y%m%d_%H%M%S)
BACKUP_DIR="/backups"
RETENTION_DAYS=30

# Create backup
mongodump --uri="$MONGO_CONNECTION_STRING" --out="$BACKUP_DIR/backup_$DATE"

# Compress backup
tar -czf "$BACKUP_DIR/backup_$DATE.tar.gz" -C "$BACKUP_DIR" "backup_$DATE"
rm -rf "$BACKUP_DIR/backup_$DATE"

# Clean old backups
find $BACKUP_DIR -name "backup_*.tar.gz" -mtime +$RETENTION_DAYS -delete

# Upload to cloud storage (optional)
# aws s3 cp "$BACKUP_DIR/backup_$DATE.tar.gz" s3://your-backup-bucket/
```

## 🔄 Continuous Deployment

### GitHub Actions Workflow

```yaml
# .github/workflows/deploy.yml
name: Deploy to Production

on:
  push:
    branches: [ main ]

jobs:
  deploy-backend:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v3
    
    - name: Deploy to server
      uses: appleboy/ssh-action@v0.1.5
      with:
        host: ${{ secrets.HOST }}
        username: ${{ secrets.USERNAME }}
        key: ${{ secrets.SSH_KEY }}
        script: |
          cd /var/www/todo-backend
          git pull origin main
          cd backend
          source venv/bin/activate
          pip install -r requirements.txt
          sudo systemctl restart todo-backend
          
  deploy-frontend:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v3
    
    - name: Setup Node.js
      uses: actions/setup-node@v3
      with:
        node-version: '18'
        
    - name: Build and deploy
      run: |
        cd frontend
        npm ci
        npm run build:web
        # Deploy to your hosting provider
```

## 📈 Performance Optimization

### Backend Optimizations

1. **Database Indexing**
```javascript
db.users.createIndex({ "username": 1 }, { unique: true })
db.users.createIndex({ "tasks.deadline": 1 })
```

2. **Caching with Redis**
```python
import redis
from flask_caching import Cache

cache = Cache()
redis_client = redis.Redis(host='localhost', port=6379, db=0)

@cache.memoize(timeout=300)
def get_user_tasks(username):
    return db.users.find_one({"username": username}).get("tasks", [])
```

3. **Connection Pooling**
```python
from pymongo import MongoClient

mongo_client = MongoClient(
    mongo_uri,
    maxPoolSize=50,
    minPoolSize=5,
    maxIdleTimeMS=30000,
    serverSelectionTimeoutMS=5000
)
```

### Frontend Optimizations

1. **Code Splitting**
```javascript
// Use dynamic imports
const TaskScreen = lazy(() => import('./screens/TaskScreen'));
```

2. **Image Optimization**
```javascript
// Use optimized image formats
<Image 
  source={{ uri: imageUrl }} 
  style={styles.image}
  resizeMode="cover"
  defaultSource={require('./assets/placeholder.png')}
/>
```

This deployment guide should help you successfully deploy your Todo List App to production! Remember to test thoroughly in a staging environment before deploying to production.