# ⚡ Quick Start Guide

Get TeleGuard up and running in 5 minutes! This guide assumes you've already completed the [Installation](Installation).

## 🎯 Step 1: Initial Setup

### Start the Bot
```bash
# Activate virtual environment
source venv/bin/activate  # Linux/macOS
venv\Scripts\activate     # Windows

# Run TeleGuard
python main.py
```

You should see:
```
[INFO] TeleGuard Bot started successfully
[INFO] Bot username: @your_teleguard_bot
[INFO] Listening for messages...
```

### First Contact
1. Open Telegram
2. Search for your bot: `@your_teleguard_bot`
3. Send `/start`

You'll see the main menu:
```
🤖 TeleGuard - Account Manager

👤 Profile Manager
📱 Account Settings  
🛡️ OTP Settings
🔐 Sessions
🔑 2FA Settings
⚙️ Bot Settings
```

## 🎯 Step 2: Add Your First Account

### Using the Menu System
1. Click **📱 Account Settings**
2. Click **➕ Add Account**
3. Enter your phone number (with country code): `+1234567890`
4. Enter the OTP code sent to your phone
5. If 2FA is enabled, enter your password

### Using Developer Mode (Optional)
1. Go to **⚙️ Bot Settings** → **🔧 Developer Mode** → **Enable**
2. Send `/add +1234567890`
3. Follow the prompts

### Success Confirmation
You'll see:
```
✅ Account Added Successfully

📱 Phone: +1234567890
👤 Name: Your Name
🆔 ID: 123456789
🛡️ OTP Protection: Disabled
```

## 🎯 Step 3: Enable OTP Protection

### What is OTP Protection?
OTP Destroyer automatically invalidates unauthorized login codes, protecting your account from hijacking attempts.

### Enable Protection
1. Click **🛡️ OTP Settings**
2. Select your account
3. Click **🔴 Enable Protection**
4. Confirm with **✅ Yes, Enable**

You'll see:
```
🛡️ OTP Protection Enabled

Your account is now protected against unauthorized login attempts.
Any OTP codes will be automatically destroyed.
```

## 🎯 Step 4: Test Core Features

### Profile Management
1. **👤 Profile Manager** → Select account
2. **📝 Update Name**: Change display name
3. **📸 Update Photo**: Upload new profile picture
4. **ℹ️ Update Bio**: Change about section

### Session Management
1. **🔐 Sessions** → Select account
2. **📱 Active Sessions**: View all login sessions
3. **🗑️ Terminate Session**: Remove suspicious sessions

### 2FA Management
1. **🔑 2FA Settings** → Select account
2. **🔒 Enable 2FA**: Set up two-factor authentication
3. **🔄 Change Password**: Update 2FA password

## 🎯 Step 5: Configure Automation (Optional)

### Online Maker
Keep your accounts online automatically:

1. **📱 Account Settings** → Select account
2. **⚡ Automation** → **🟢 Online Maker**
3. **🔴 Enable** → Set interval (3600 seconds = 1 hour)

### Scheduled Tasks
1. **⚡ Automation** → **📅 Scheduled Tasks**
2. **➕ Add Task** → Choose task type
3. Configure schedule and parameters

## 🎯 Step 6: Security Best Practices

### Enable Session Backup
```bash
# Edit .env file
SESSION_BACKUP_ENABLED=true
GITHUB_REPO=git@github.com:username/sessions-backup.git
GPG_KEY_ID=your_gpg_key_id
```

### Set Strong 2FA
1. Use complex passwords (12+ characters)
2. Include numbers, symbols, uppercase/lowercase
3. Don't reuse passwords from other services

### Monitor Activity
1. **📊 Audit Log**: Review account activity
2. **🚨 Alerts**: Enable login notifications
3. **📱 Session Health**: Regular session checks

## 🎯 Common First-Time Tasks

### Add Multiple Accounts
```bash
# Method 1: Menu system
📱 Account Settings → ➕ Add Account

# Method 2: Developer mode
/add +1234567890
/add +0987654321
```

### Bulk Operations
```bash
# List all accounts
/accs

# Enable OTP protection for all
📱 Account Settings → 🛡️ Bulk Protection → ✅ Enable All
```

### Export Session Backup
```bash
# Manual backup
📱 Account Settings → 💾 Backup → 📤 Export All

# Automated backup (if configured)
⚙️ Bot Settings → 💾 Session Backup → 🔄 Force Backup
```

## 🎯 Menu Navigation Tips

### Keyboard Shortcuts
- **🏠 Home**: Return to main menu
- **⬅️ Back**: Go to previous menu
- **🔄 Refresh**: Update current view
- **❌ Cancel**: Cancel current operation

### Quick Actions
- **Long press** account name for quick actions
- **Double tap** to select/deselect multiple items
- **Swipe gestures** for navigation (mobile)

### Developer Commands
Enable developer mode for text commands:
```bash
/start          # Main menu
/add            # Add account
/accs           # List accounts
/remove         # Remove account
/toggle         # Toggle OTP protection
/status         # Bot status
/help           # Command help
```

## 🎯 Verification Checklist

After setup, verify these features work:

- [ ] ✅ Bot responds to `/start`
- [ ] ✅ Account added successfully
- [ ] ✅ OTP protection enabled
- [ ] ✅ Profile updates work
- [ ] ✅ Session management functional
- [ ] ✅ 2FA settings accessible
- [ ] ✅ Menu navigation smooth
- [ ] ✅ No error messages in logs

## 🆘 Quick Troubleshooting

### Bot Not Responding
```bash
# Check bot status
python main.py

# Verify token in .env
BOT_TOKEN=1234567890:ABCdef...
```

### Account Addition Fails
```bash
# Check API credentials
API_ID=12345678
API_HASH=abcdef1234567890...

# Verify phone number format
+1234567890  # ✅ Correct
1234567890   # ❌ Missing country code
```

### OTP Protection Issues
```bash
# Check account status
/accs

# Verify session health
📱 Account Settings → 🔍 Session Health
```

## 🚀 Next Steps

Now that TeleGuard is running:

1. **Explore Features**: Try all menu options
2. **Read Documentation**: Check [Features](Features) guide
3. **Configure Security**: Set up [Session Backup](Session-Backup)
4. **Join Community**: Get [Support](https://t.me/ContactXYZrobot)
5. **Contribute**: See [Development](Development) guide

---

**🎉 Congratulations!** TeleGuard is now protecting your Telegram accounts. For advanced features, check the [Menu System](Menu-System) and [Automation](Automation) guides.