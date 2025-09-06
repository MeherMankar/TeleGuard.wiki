# 🎮 Menu System

TeleGuard features an intuitive inline keyboard menu system for easy navigation and account management.

## 🏠 Main Menu Structure

### Primary Navigation
```
🤖 TeleGuard - Account Manager

👤 Profile Manager
📱 Account Settings  
🛡️ OTP Settings
🔐 Sessions
🔑 2FA Settings
⚙️ Bot Settings
```

### Menu Hierarchy
```
🏠 Main Menu
├── 👤 Profile Manager
│   ├── 📝 Update Name
│   ├── 📸 Update Photo
│   ├── ℹ️ Update Bio
│   └── 👤 Update Username
├── 📱 Account Settings
│   ├── ➕ Add Account
│   ├── 📋 List Accounts
│   ├── 🔄 Refresh Sessions
│   └── 🗑️ Remove Account
├── 🛡️ OTP Settings
│   ├── 🟢 Enable Protection
│   ├── 🔴 Disable Protection
│   ├── 📊 View Statistics
│   └── 🔒 Set Disable Password
├── 🔐 Sessions
│   ├── 📱 Active Sessions
│   ├── 🗑️ Terminate Session
│   └── 🔍 Session Health
├── 🔑 2FA Settings
│   ├── 🔒 Enable 2FA
│   ├── 🔄 Change Password
│   ├── 🔓 Disable 2FA
│   └── 📋 Backup Codes
└── ⚙️ Bot Settings
    ├── 🔧 Developer Mode
    ├── 📊 Statistics
    ├── 🔔 Notifications
    └── 💾 Session Backup
```

## 🎯 Navigation Controls

### Standard Buttons
- **🏠 Home**: Return to main menu
- **⬅️ Back**: Go to previous menu
- **🔄 Refresh**: Update current view
- **❌ Cancel**: Cancel current operation
- **✅ Confirm**: Confirm action
- **📋 List**: Show list view
- **➕ Add**: Add new item
- **🗑️ Delete**: Remove item

### Quick Actions
- **⚡ Quick Settings**: Fast access to common settings
- **🔍 Search**: Find specific accounts or features
- **📊 Dashboard**: Overview of all accounts
- **🚨 Emergency**: Quick access to security features

## 📱 Account Selection Interface

### Account List View
```
📱 Select Account (3/10)

1️⃣ +1234567890 (John) 🛡️🟢
   └── Last seen: 2 min ago

2️⃣ +0987654321 (Jane) 🛡️🔴
   └── Last seen: 1 hour ago

3️⃣ +5555555555 (Work) 🛡️🟢
   └── Last seen: 5 min ago

🛡️ = OTP Protection | 🟢 = Active | 🔴 = Inactive

⬅️ Back | 🏠 Home | ➕ Add Account
```

### Account Details View
```
👤 Account Details: +1234567890

📱 Phone: +1234567890
👤 Name: John Doe
🆔 ID: 123456789
📅 Added: Jan 15, 2024

🛡️ Security Status
├── OTP Protection: 🟢 Enabled
├── 2FA Status: 🟢 Active
├── Session Health: 🟢 Good
└── Last Check: 2 min ago

🔧 Quick Actions
├── 🛡️ Toggle OTP
├── 📝 Edit Profile
├── 🔐 Manage Sessions
└── 📊 View Statistics

⬅️ Back | 🏠 Home | 🔄 Refresh
```

## 🔧 Interactive Features

### Multi-Select Interface
```
📋 Select Accounts for Bulk Action

☑️ +1234567890 (John)
☑️ +0987654321 (Jane)  
☐ +5555555555 (Work)

Selected: 2/3 accounts

🔧 Bulk Actions
├── 🛡️ Enable OTP Protection
├── 🔴 Disable OTP Protection
├── 📊 Export Statistics
└── 💾 Backup Sessions

✅ Apply to Selected | ❌ Cancel
```

### Confirmation Dialogs
```
⚠️ Confirm Action

Are you sure you want to enable OTP protection for:
• +1234567890 (John)
• +0987654321 (Jane)

This will protect these accounts from unauthorized login attempts.

✅ Yes, Enable | ❌ Cancel
```

### Progress Indicators
```
🔄 Processing...

Enabling OTP protection:
✅ +1234567890 (John) - Complete
🔄 +0987654321 (Jane) - In progress...

Please wait...

❌ Cancel Operation
```

## ⚙️ Settings Menus

### Bot Settings Interface
```
⚙️ Bot Settings

🔧 Developer Mode
├── Status: 🔴 Disabled
├── Description: Enable text commands
└── Toggle: 🟢 Enable

📊 Statistics
├── Show account statistics
├── Export data options
└── View: 📈 Open Dashboard

🔔 Notifications
├── Status: 🟢 Enabled
├── Alert types: All enabled
└── Configure: ⚙️ Settings

💾 Session Backup
├── Status: 🔴 Disabled
├── GitHub integration
└── Setup: 🔧 Configure

⬅️ Back | 🏠 Home
```

### Profile Manager Interface
```
👤 Profile Manager: +1234567890

Current Profile:
├── Name: John Doe
├── Username: @johndoe
├── Bio: Software Developer
└── Photo: Set (2 days ago)

📝 Update Options
├── 📝 Change Name
├── 👤 Change Username
├── ℹ️ Update Bio
├── 📸 Upload Photo
└── 🗑️ Remove Photo

🔄 Sync Options
├── ✅ Auto-sync enabled
├── ⏰ Sync interval: 1 hour
└── 📊 Last sync: 2 min ago

⬅️ Back | 🏠 Home | 🔄 Sync Now
```

## 🎨 Menu Customization

### Theme Options
```bash
# Menu appearance settings
MENU_THEME=default          # default, dark, light, custom
MENU_EMOJI_STYLE=standard   # standard, minimal, colorful
MENU_LAYOUT=grid           # grid, list, compact
MENU_ANIMATION=enabled     # enabled, disabled
```

### Custom Button Layout
```python
# Custom menu configuration
custom_menu = {
    "main_menu": {
        "layout": "2x3",  # 2 columns, 3 rows
        "buttons": [
            {"text": "👤 Profiles", "callback": "profile_menu"},
            {"text": "🛡️ Security", "callback": "security_menu"},
            {"text": "⚡ Automation", "callback": "automation_menu"},
            {"text": "📊 Statistics", "callback": "stats_menu"},
            {"text": "⚙️ Settings", "callback": "settings_menu"},
            {"text": "🆘 Help", "callback": "help_menu"}
        ]
    }
}
```

### Accessibility Features
```bash
# Accessibility options
MENU_LARGE_TEXT=false
MENU_HIGH_CONTRAST=false
MENU_SCREEN_READER=false
MENU_KEYBOARD_NAV=true
```

## 🔍 Search & Filter

### Search Interface
```
🔍 Search Accounts

Enter search term:
┌─────────────────────────┐
│ john                    │
└─────────────────────────┘

📋 Results (2 found):
├── +1234567890 (John Doe)
└── +5551234567 (John Smith)

🔧 Filters:
├── 🛡️ OTP Protected Only
├── 🟢 Active Only
└── 📅 Added This Week

⬅️ Back | ❌ Clear Search
```

### Filter Options
```
🔧 Filter Accounts

📊 Status Filters:
├── ☑️ Active accounts
├── ☐ Inactive accounts
├── ☑️ OTP protected
└── ☐ Unprotected

📅 Date Filters:
├── ☐ Added today
├── ☑️ Added this week
├── ☐ Added this month
└── ☐ All time

🌍 Location Filters:
├── ☐ Same country only
├── ☐ Different countries
└── ☑️ All locations

✅ Apply Filters | ❌ Clear All
```

## 📱 Mobile Optimization

### Touch-Friendly Design
- **Large Buttons**: Easy to tap on mobile
- **Swipe Gestures**: Navigate with swipes
- **Long Press**: Quick actions menu
- **Haptic Feedback**: Vibration on actions

### Responsive Layout
```python
# Adaptive button sizing
def get_button_layout(screen_size):
    if screen_size == "small":
        return {"columns": 1, "button_height": 50}
    elif screen_size == "medium":
        return {"columns": 2, "button_height": 45}
    else:
        return {"columns": 3, "button_height": 40}
```

## 🎯 Developer Mode Interface

### Command Menu
```
🔧 Developer Mode: Enabled

📝 Text Commands Available:
├── /add - Add account
├── /accs - List accounts
├── /remove - Remove account
├── /toggle - Toggle OTP protection
├── /status - Bot status
└── /help - Command help

🎮 Menu Commands:
├── /menu - Show main menu
├── /refresh - Refresh interface
├── /debug - Debug information
└── /logs - View recent logs

⚙️ Developer Tools:
├── 📊 API Usage Monitor
├── 🔍 Session Inspector
├── 📋 Error Console
└── 🧪 Test Features

🔄 Toggle: 🔴 Disable Developer Mode
⬅️ Back | 🏠 Home
```

### Debug Interface
```
🐛 Debug Information

📊 System Status:
├── Bot Uptime: 2d 14h 32m
├── Memory Usage: 45MB
├── Active Sessions: 8
└── API Calls Today: 1,247

🔍 Recent Activity:
├── 14:30 - Menu navigation (Profile)
├── 14:29 - Account selection (+1234567890)
├── 14:28 - OTP protection toggle
└── 14:27 - Main menu access

⚠️ Recent Errors: None

🔄 Refresh | 📋 Export Logs
⬅️ Back | 🏠 Home
```

## 📚 Menu Best Practices

### Navigation Guidelines
1. **Consistent Layout**: Same button positions across menus
2. **Clear Labels**: Descriptive button text with emojis
3. **Logical Grouping**: Related functions grouped together
4. **Breadcrumb Navigation**: Always show current location
5. **Quick Exit**: Easy return to main menu

### User Experience
1. **Fast Response**: Instant button feedback
2. **Progress Indicators**: Show operation progress
3. **Error Handling**: Clear error messages
4. **Confirmation**: Confirm destructive actions
5. **Help Context**: Contextual help information

### Performance
1. **Efficient Rendering**: Fast menu generation
2. **Caching**: Cache menu states
3. **Minimal Updates**: Only update changed elements
4. **Batch Operations**: Group multiple actions
5. **Resource Management**: Clean up unused menus

---

**🎮 Remember**: The menu system is designed for intuitive navigation. Use the breadcrumb trail and back buttons to navigate efficiently, and enable developer mode for advanced text commands.