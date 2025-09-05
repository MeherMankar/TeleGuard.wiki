# ⚙️ Configuration Guide

Complete configuration reference for TeleGuard with all available settings and options.

## 📁 Configuration Files

### Primary Configuration
- **`.env`** - Main environment variables
- **`config/requirements.txt`** - Python dependencies
- **`config/bot_data.db`** - SQLite database (auto-created)

### Optional Files
- **`config/secret.key`** - Fernet encryption key
- **`config/logging.conf`** - Logging configuration
- **`config/webhooks.json`** - Webhook endpoints

## 🔧 Environment Variables

### Required Settings

#### Telegram API
```bash
# Get from https://my.telegram.org
API_ID=12345678
API_HASH=abcdef1234567890abcdef1234567890

# Get from @BotFather
BOT_TOKEN=1234567890:ABCdefGHIjklMNOpqrsTUVwxyz
```

#### Database
```bash
# SQLite (default)
DATABASE_URL=sqlite+aiosqlite:///bot_data.db

# MongoDB (optional)
MONGO_URI=mongodb://localhost:27017/teleguard
```

### Security Settings

#### Encryption
```bash
# Generate with: python -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"
FERNET_KEY=your_base64_fernet_key_here

# Session encryption
SESSION_ENCRYPTION_ENABLED=true
SESSION_KEY_ROTATION_DAYS=30
```

#### Rate Limiting
```bash
RATE_LIMIT_ENABLED=true
RATE_LIMIT_REQUESTS=10
RATE_LIMIT_WINDOW=60
RATE_LIMIT_COOLDOWN=300
```

### Bot Configuration

#### Core Settings
```bash
MAX_ACCOUNTS=10
LOG_LEVEL=INFO
DEBUG_MODE=false
DEVELOPER_MODE_ENABLED=true
```

#### Features
```bash
OTP_DESTROYER_ENABLED=true
PROFILE_MANAGEMENT_ENABLED=true
SESSION_BACKUP_ENABLED=false
AUTOMATION_ENGINE_ENABLED=true
```

## 🔐 Session Backup Configuration

### GitHub Integration
```bash
SESSION_BACKUP_ENABLED=true
GITHUB_REPO=git@github.com:username/sessions-backup.git
GITHUB_BRANCH=main
BACKUP_INTERVAL_HOURS=8
```

### GPG Encryption
```bash
GPG_KEY_ID=your_gpg_key_id
GPG_PASSPHRASE=your_gpg_passphrase
GPG_TRUST_LEVEL=ultimate
```

### Backup Settings
```bash
BACKUP_RETENTION_DAYS=30
BACKUP_COMPRESSION=true
BACKUP_VERIFICATION=true
BACKUP_WEBHOOK_URL=https://your-webhook.com/backup
```

## 📊 Logging Configuration

### Log Levels
```bash
LOG_LEVEL=INFO  # DEBUG, INFO, WARNING, ERROR, CRITICAL
LOG_FORMAT=detailed  # simple, detailed, json
LOG_FILE_ENABLED=true
LOG_FILE_PATH=logs/teleguard.log
```

### Log Rotation
```bash
LOG_MAX_SIZE=10MB
LOG_BACKUP_COUNT=5
LOG_ROTATION_WHEN=midnight
LOG_RETENTION_DAYS=30
```

### Audit Logging
```bash
AUDIT_LOG_ENABLED=true
AUDIT_LOG_RETENTION_DAYS=90
AUDIT_LOG_ENCRYPTION=true
SENSITIVE_DATA_LOGGING=false
```

## 🚨 Alert Configuration

### Notification Channels
```bash
# Telegram alerts
TELEGRAM_ALERTS=true
ALERT_CHAT_ID=your_chat_id

# Email alerts
EMAIL_ALERTS=false
SMTP_SERVER=smtp.gmail.com
SMTP_PORT=587
SMTP_USERNAME=your_email@gmail.com
SMTP_PASSWORD=your_app_password
```

### Webhook Alerts
```bash
WEBHOOK_ALERTS=true
WEBHOOK_URL=https://your-webhook.com/alerts
WEBHOOK_SECRET=your_webhook_secret
WEBHOOK_TIMEOUT=30
WEBHOOK_RETRY_COUNT=3
```

### Alert Filtering
```bash
ALERT_COOLDOWN=300
MAX_ALERTS_PER_HOUR=10
ALERT_SEVERITY_FILTER=WARNING
DUPLICATE_ALERT_SUPPRESSION=true
```

## ⚡ Performance Settings

### Resource Limits
```bash
MAX_CONCURRENT_SESSIONS=50
SESSION_POOL_SIZE=10
CONNECTION_TIMEOUT=30
REQUEST_TIMEOUT=60
```

### Caching
```bash
CACHE_ENABLED=true
CACHE_TTL=3600
CACHE_MAX_SIZE=1000
CACHE_CLEANUP_INTERVAL=300
```

### Optimization
```bash
BATCH_OPERATIONS=true
LAZY_LOADING=true
COMPRESSION_ENABLED=true
KEEP_ALIVE_INTERVAL=60
```

## 🔒 Security Hardening

### Authentication
```bash
REQUIRE_2FA=true
SESSION_TIMEOUT=86400
PASSWORD_MIN_LENGTH=12
PASSWORD_COMPLEXITY=true
```

### Network Security
```bash
ALLOWED_IPS=192.168.1.0/24,10.0.0.0/8
BLOCKED_COUNTRIES=CN,RU,KP
SSL_VERIFICATION=true
PROXY_ENABLED=false
```

### Data Protection
```bash
DATA_ENCRYPTION_AT_REST=true
SECURE_DELETE=true
MEMORY_PROTECTION=true
ANTI_DEBUGGING=false
```

## 🌐 Proxy Configuration

### HTTP Proxy
```bash
PROXY_ENABLED=true
PROXY_TYPE=http
PROXY_HOST=127.0.0.1
PROXY_PORT=8080
PROXY_USERNAME=username
PROXY_PASSWORD=password
```

### SOCKS Proxy
```bash
PROXY_TYPE=socks5
PROXY_HOST=127.0.0.1
PROXY_PORT=1080
PROXY_DNS=true
```

### Tor Integration
```bash
TOR_ENABLED=false
TOR_CONTROL_PORT=9051
TOR_SOCKS_PORT=9050
TOR_PASSWORD=your_tor_password
```

## 📱 Mobile Configuration

### Push Notifications
```bash
PUSH_NOTIFICATIONS=true
FCM_SERVER_KEY=your_fcm_server_key
APNS_CERTIFICATE_PATH=/path/to/apns.pem
PUSH_SOUND=default
```

### Mobile Optimization
```bash
MOBILE_FRIENDLY_MENUS=true
TOUCH_GESTURES=true
OFFLINE_MODE=true
SYNC_INTERVAL=300
```

## 🔧 Advanced Configuration

### API Customization
```bash
API_RATE_LIMIT_OVERRIDE=false
CUSTOM_API_ENDPOINTS=false
API_VERSION=latest
BETA_FEATURES=false
```

### Experimental Features
```bash
ML_DETECTION=false
BLOCKCHAIN_BACKUP=false
QUANTUM_ENCRYPTION=false
AI_ASSISTANT=false
```

### Development Settings
```bash
DEV_MODE=false
HOT_RELOAD=false
PROFILING_ENABLED=false
MEMORY_DEBUGGING=false
```

## 📋 Configuration Templates

### Production Template
```bash
# Production-ready configuration
LOG_LEVEL=WARNING
DEBUG_MODE=false
SESSION_BACKUP_ENABLED=true
RATE_LIMIT_ENABLED=true
AUDIT_LOG_ENABLED=true
SSL_VERIFICATION=true
```

### Development Template
```bash
# Development configuration
LOG_LEVEL=DEBUG
DEBUG_MODE=true
SESSION_BACKUP_ENABLED=false
RATE_LIMIT_ENABLED=false
DEV_MODE=true
HOT_RELOAD=true
```

### High-Security Template
```bash
# Maximum security configuration
REQUIRE_2FA=true
SESSION_TIMEOUT=3600
DATA_ENCRYPTION_AT_REST=true
AUDIT_LOG_RETENTION_DAYS=365
ALLOWED_IPS=192.168.1.100/32
```

## ✅ Configuration Validation

### Validation Script
```bash
# Run configuration validator
python scripts/validate_config.py

# Check specific sections
python scripts/validate_config.py --section security
python scripts/validate_config.py --section database
```

### Common Validation Errors
```bash
# Missing required variables
ERROR: API_ID is required but not set
ERROR: BOT_TOKEN format is invalid

# Invalid values
WARNING: MAX_ACCOUNTS exceeds recommended limit (10)
WARNING: LOG_LEVEL should be one of: DEBUG, INFO, WARNING, ERROR
```

## 🔄 Configuration Management

### Environment-Specific Configs
```bash
# Use different configs per environment
cp config/.env.production config/.env  # Production
cp config/.env.development config/.env  # Development
cp config/.env.testing config/.env     # Testing
```

### Configuration Backup
```bash
# Backup current configuration
cp config/.env config/.env.backup.$(date +%Y%m%d)

# Restore from backup
cp config/.env.backup.20240115 config/.env
```

### Hot Reload
```bash
# Reload configuration without restart (if supported)
kill -HUP $(pgrep -f "python main.py")

# Or use the API endpoint
curl -X POST http://localhost:8080/api/reload-config
```

## 🆘 Troubleshooting Configuration

### Common Issues

#### Invalid API Credentials
```bash
# Verify credentials
python -c "
import os
from telethon import TelegramClient
client = TelegramClient('test', os.getenv('API_ID'), os.getenv('API_HASH'))
print('Credentials valid' if client else 'Invalid credentials')
"
```

#### Database Connection
```bash
# Test database connection
python -c "
import os
from sqlalchemy import create_engine
engine = create_engine(os.getenv('DATABASE_URL'))
print('Database connection successful')
"
```

#### Encryption Key Issues
```bash
# Generate new Fernet key
python -c "
from cryptography.fernet import Fernet
print(f'FERNET_KEY={Fernet.generate_key().decode()}')
"
```

### Configuration Debugging
```bash
# Enable debug logging
LOG_LEVEL=DEBUG

# Check configuration loading
python -c "
from src.config import Config
config = Config()
print('Configuration loaded successfully')
print(f'API_ID: {config.API_ID}')
print(f'Database: {config.DATABASE_URL}')
"
```

---

**⚙️ Remember**: Always backup your configuration before making changes, and validate settings before deploying to production.