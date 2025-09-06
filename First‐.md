# 👶 First Steps

Welcome to TeleGuard! This guide will walk you through your first interactions with the bot after installation.

## 🎯 Initial Bot Interaction

### Starting the Bot
1. Message your bot: `/start`
2. You'll see the main menu:
```
🤖 TeleGuard - Account Manager

👤 Profile Manager
📱 Account Settings  
🛡️ OTP Settings
🔐 Sessions
🔑 2FA Settings
⚙️ Bot Settings
```

### Understanding the Interface
- **Inline Keyboards**: Click buttons to navigate
- **Menu System**: Hierarchical navigation
- **Back Button**: ⬅️ Returns to previous menu
- **Home Button**: 🏠 Returns to main menu

## 📱 Adding Your First Account

### Step 1: Access Account Settings
1. Click **📱 Account Settings**
2. Click **➕ Add Account**

### Step 2: Enter Phone Number
```
📱 Enter Phone Number

Format: +1234567890
Include country code
```

### Step 3: Enter OTP Code
```
📨 Enter OTP Code

Check your Telegram app for the code
Code expires in 5 minutes
```

### Step 4: 2FA Password (if enabled)
```
🔐 Enter 2FA Password

Your two-factor authentication password
Leave blank if 2FA is disabled
```

### Step 5: Success Confirmation
```
✅ Account Added Successfully

📱 Phone: +1234567890
👤 Name: Your Name
🆔 ID: 123456789
🛡️ OTP Protection: Disabled
```

## 🛡️ Enabling Security Features

### Enable OTP Protection
1. **🛡️ OTP Settings** → Select account
2. **🔴 Enable Protection**
3. **✅ Confirm**

### Set Up 2FA
1. **🔑 2FA Settings** → Select account
2. **🔒 Enable 2FA**
3. Enter strong password
4. Save backup codes

## ⚙️ Basic Configuration

### Bot Settings
```
⚙️ Bot Settings

🔧 Developer Mode: Disabled
📊 Statistics: View
🔔 Notifications: Enabled
🌐 Language: English
```

### Account Preferences
```
📱 Account Preferences

🛡️ Auto-Enable OTP: Yes
⚡ Online Maker: Disabled
🔔 Login Alerts: Enabled
📊 Statistics: Enabled
```

## 🎮 Learning the Menu System

### Navigation Tips
- **Single Click**: Select option
- **Long Press**: Quick actions (mobile)
- **Swipe**: Navigate back (mobile)

### Menu Structure
```
🏠 Main Menu
├── 👤 Profile Manager
│   ├── 📝 Update Name
│   ├── 📸 Update Photo
│   └── ℹ️ Update Bio
├── 📱 Account Settings
│   ├── ➕ Add Account
│   ├── 📋 List Accounts
│   └── 🗑️ Remove Account
└── 🛡️ OTP Settings
    ├── 🟢 Enable Protection
    ├── 🔴 Disable Protection
    └── 📊 View Statistics
```

## 🔧 Developer Mode (Optional)

### Enable Text Commands
1. **⚙️ Bot Settings**
2. **🔧 Developer Mode**
3. **🟢 Enable**

### Basic Commands
```bash
/start          # Main menu
/add            # Add account
/accs           # List accounts
/remove         # Remove account
/toggle         # Toggle OTP protection
/status         # Bot status
/help           # Command help
```

## 📊 Understanding Statistics

### Account Statistics
```
📊 Account: +1234567890

📈 Activity (Last 7 Days)
├── Messages: 247
├── Calls: 12
├── Groups: 3
└── Channels: 8

🛡️ Security Events
├── OTP Attacks: 0
├── Login Attempts: 2
└── 2FA Challenges: 1
```

### Bot Statistics
```
📊 Bot Statistics

👥 Total Accounts: 1
🛡️ Protected Accounts: 1
⚡ Active Automations: 0
📊 API Calls Today: 156
```

## 🔍 Testing Your Setup

### Verify Account Access
1. **📱 Account Settings** → **📋 List Accounts**
2. Should show your added account
3. Status should be **🟢 Active**

### Test OTP Protection
1. Try logging into Telegram from another device
2. Check for protection alert in bot
3. Login should be blocked if protection enabled

### Check Session Health
1. **🔐 Sessions** → Select account
2. **📱 Active Sessions**
3. Should show current sessions

## 🚨 Common First-Time Issues

### Account Not Added
```
❌ Error: Failed to add account

Solutions:
- Check phone number format (+1234567890)
- Verify OTP code is correct
- Ensure 2FA password is right
- Try again after 5 minutes
```

### OTP Protection Not Working
```
⚠️ Warning: Protection may not be active

Solutions:
- Verify account is active
- Check session health
- Re-enable protection
- Contact support if persistent
```

### Menu Not Responding
```
🔄 Menu seems frozen

Solutions:
- Send /start to refresh
- Wait 30 seconds and try again
- Restart bot if needed
- Check internet connection
```

## 🎯 Next Steps

### Explore Features
1. **Profile Management**: Update your Telegram profile
2. **Session Management**: Monitor active logins
3. **Automation**: Set up online maker
4. **Security**: Configure advanced protection

### Advanced Configuration
1. **Session Backup**: Enable GitHub backup
2. **Webhooks**: Set up external alerts
3. **API Access**: Enable programmatic access
4. **Monitoring**: Set up health checks

### Get Help
- **📚 Documentation**: Read feature guides
- **🆘 Support**: Contact support team
- **💬 Community**: Join user discussions
- **🐛 Issues**: Report bugs on GitHub

## 📋 First-Day Checklist

- [ ] ✅ Bot responds to `/start`
- [ ] ✅ Account added successfully
- [ ] ✅ OTP protection enabled
- [ ] ✅ 2FA configured (if desired)
- [ ] ✅ Profile updates work
- [ ] ✅ Session management accessible
- [ ] ✅ Statistics visible
- [ ] ✅ Menu navigation smooth
- [ ] ✅ No error messages
- [ ] ✅ Basic features tested

## 🎉 Congratulations!

You've successfully set up TeleGuard! Your Telegram accounts are now protected with advanced security features. Explore the other wiki pages to learn about advanced features and customization options.

---

**🚀 Ready to explore?** Check out the [Menu System](Menu-System) guide to master navigation, or dive into [Security Features](Security-Features) for advanced protection.