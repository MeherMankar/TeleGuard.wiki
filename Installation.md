# 📦 Installation Guide

This guide will help you install and set up TeleGuard on your system.

## 🔧 Prerequisites

### System Requirements
- **Python 3.8+** (recommended: Python 3.9 or 3.10)
- **Git** for cloning the repository
- **MongoDB** (optional, for session backup)
- **GPG** (optional, for session backup encryption)

### Telegram Requirements
- **Telegram API credentials** from [my.telegram.org](https://my.telegram.org)
- **Bot token** from [@BotFather](https://t.me/BotFather)
- **Phone number** for account management

## 🚀 Installation Methods

### Method 1: Git Clone (Recommended)

```bash
# Clone the repository
git clone https://github.com/mehermankar/teleguard.git
cd teleguard

# Create virtual environment
python -m venv venv

# Activate virtual environment
# On Windows:
venv\Scripts\activate
# On Linux/macOS:
source venv/bin/activate

# Install dependencies
pip install -r config/requirements.txt
```

### Method 2: Download ZIP

1. Download the [latest release](https://github.com/mehermankar/teleguard/releases)
2. Extract the ZIP file
3. Open terminal in the extracted folder
4. Follow the virtual environment and dependency installation steps above

## ⚙️ Configuration

### 1. Environment Setup

```bash
# Copy example configuration
cp config/.env.example config/.env

# Edit configuration file
# Windows: notepad config/.env
# Linux/macOS: nano config/.env
```

### 2. Required Configuration

Edit `config/.env` with your credentials:

```bash
# Telegram API (from https://my.telegram.org)
API_ID=12345678
API_HASH=abcdef1234567890abcdef1234567890

# Bot Token (from @BotFather)
BOT_TOKEN=1234567890:ABCdefGHIjklMNOpqrsTUVwxyz

# Database
MONGO_URI=mongodb://localhost:27017/
DATABASE_URL=sqlite+aiosqlite:///bot_data.db
```

### 3. Optional Configuration

```bash
# Session Backup (recommended for production)
SESSION_BACKUP_ENABLED=true
GITHUB_REPO=git@github.com:username/sessions-backup.git
GPG_KEY_ID=your_gpg_key_id
FERNET_KEY=your_base64_fernet_key

# Security Settings
MAX_ACCOUNTS=10
RATE_LIMIT_ENABLED=true
AUDIT_LOG_RETENTION_DAYS=30
```

## 🔑 Getting API Credentials

### Telegram API Credentials

1. Visit [my.telegram.org](https://my.telegram.org)
2. Log in with your phone number
3. Go to "API Development Tools"
4. Create a new application:
   - **App title**: TeleGuard Bot
   - **Short name**: teleguard
   - **Platform**: Other
5. Copy `API_ID` and `API_HASH`

### Bot Token

1. Message [@BotFather](https://t.me/BotFather) on Telegram
2. Send `/newbot`
3. Choose a name: `TeleGuard Manager`
4. Choose a username: `your_teleguard_bot`
5. Copy the bot token

## 🗄️ Database Setup

### SQLite (Default)
No additional setup required. The bot will create `bot_data.db` automatically.

### MongoDB (Optional)
```bash
# Install MongoDB locally
# Ubuntu/Debian:
sudo apt install mongodb

# Windows: Download from mongodb.com
# macOS: brew install mongodb-community

# Start MongoDB service
sudo systemctl start mongodb

# Update MONGO_URI in .env
MONGO_URI=mongodb://localhost:27017/teleguard
```

## 🔐 Security Setup (Optional)

### Generate Fernet Key
```bash
python -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"
```

### GPG Setup for Session Backup
```bash
# Generate GPG key
gpg --full-generate-key

# List keys to get key ID
gpg --list-secret-keys --keyid-format LONG

# Export public key for GitHub
gpg --armor --export YOUR_KEY_ID
```

## ▶️ Running the Bot

### Development Mode
```bash
# Activate virtual environment
source venv/bin/activate  # Linux/macOS
# or
venv\Scripts\activate     # Windows

# Run the bot
python main.py
```

### Production Mode
```bash
# Using screen (Linux)
screen -S teleguard
python main.py
# Ctrl+A, D to detach

# Using nohup
nohup python main.py > bot.log 2>&1 &

# Using systemd (Linux)
sudo cp scripts/teleguard.service /etc/systemd/system/
sudo systemctl enable teleguard
sudo systemctl start teleguard
```

## ✅ Verification

### Test Bot Connection
1. Start the bot: `python main.py`
2. Look for: `Bot started successfully`
3. Message your bot: `/start`
4. You should see the main menu

### Test Account Addition
1. Use the menu: **Account Settings** → **Add Account**
2. Enter phone number
3. Enter OTP code
4. Account should be added successfully

## 🔧 Troubleshooting Installation

### Common Issues

**Python Version Error**
```bash
# Check Python version
python --version
# Should be 3.8 or higher

# Use specific Python version
python3.9 -m venv venv
```

**Permission Denied**
```bash
# Linux/macOS: Add execute permissions
chmod +x main.py

# Windows: Run as administrator
```

**Module Not Found**
```bash
# Ensure virtual environment is activated
pip list  # Should show installed packages

# Reinstall dependencies
pip install -r config/requirements.txt --force-reinstall
```

**Database Connection Error**
```bash
# Check MongoDB status
sudo systemctl status mongodb

# Use SQLite fallback
DATABASE_URL=sqlite+aiosqlite:///bot_data.db
```

### Log Analysis
```bash
# Check bot logs
tail -f bot.log

# Check system logs
journalctl -u teleguard -f
```

## 📁 Directory Structure

After installation, your directory should look like:

```
teleguard/
├── config/
│   ├── .env                 # Your configuration
│   ├── .env.example        # Example configuration
│   ├── requirements.txt    # Python dependencies
│   └── bot_data.db        # SQLite database
├── src/                   # Source code
├── scripts/              # Utility scripts
├── tests/               # Test files
├── wiki/               # Documentation
├── main.py            # Main entry point
└── README.md         # Project overview
```

## 🔄 Updates

### Updating TeleGuard
```bash
# Pull latest changes
git pull origin main

# Update dependencies
pip install -r config/requirements.txt --upgrade

# Run database migrations if needed
python scripts/migrations.py

# Restart the bot
```

## 🆘 Getting Help

If you encounter issues during installation:

1. Check the [Troubleshooting](Troubleshooting) guide
2. Review the [FAQ](FAQ)
3. Search [GitHub Issues](https://github.com/mehermankar/teleguard/issues)
4. Contact [Support](https://t.me/ContactXYZrobot)

---

**Next Steps**: After successful installation, proceed to the [Quick Start](Quick-Start) guide.