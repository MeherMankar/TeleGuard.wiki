# ⚡ Automation Engine

TeleGuard's powerful automation engine enables scheduled tasks, automated responses, and intelligent account management.

## 🎯 Overview

The Automation Engine provides:
- **Scheduled Tasks**: Time-based automation
- **Online Maker**: Keep accounts active
- **Auto-Reply**: Automated message responses
- **Bulk Operations**: Mass account management
- **Custom Scripts**: User-defined automation

## 🔧 Core Features

### Online Maker
Keep your accounts online automatically:

```
🟢 Online Maker Configuration

📱 Account: +1234567890
🔄 Status: Enabled
⏰ Interval: 3600 seconds (1 hour)
📊 Last Update: 2 minutes ago
📈 Success Rate: 99.8%
```

#### Configuration Options
```bash
# Online maker settings
ONLINE_MAKER_ENABLED=true
ONLINE_MAKER_INTERVAL=3600
ONLINE_MAKER_RANDOMIZE=true
ONLINE_MAKER_MAX_ACCOUNTS=10
```

### Scheduled Tasks
Automate repetitive actions:

```
📅 Scheduled Tasks

🔄 Profile Sync
├── Schedule: Every 6 hours
├── Next Run: 14:30 UTC
├── Status: Active
└── Last Result: Success

📊 Statistics Export  
├── Schedule: Daily at 02:00
├── Next Run: Tomorrow 02:00
├── Status: Active
└── Last Result: Success
```

### Auto-Reply System
Automated message responses:

```
🤖 Auto-Reply Rules

📨 Rule 1: Keyword Response
├── Trigger: "hello", "hi"
├── Response: "Hello! I'm currently away."
├── Delay: 5-15 seconds
└── Status: Active

📨 Rule 2: Time-based Response
├── Trigger: Messages after 22:00
├── Response: "I'll respond tomorrow morning."
├── Delay: 1-5 minutes
└── Status: Active
```

## 🛠️ Automation Configuration

### Basic Setup
1. **📱 Account Settings** → Select account
2. **⚡ Automation** → **📅 Scheduled Tasks**
3. **➕ Add Task** → Choose task type
4. Configure schedule and parameters

### Task Types

#### Online Maker Task
```json
{
  "task_type": "online_maker",
  "config": {
    "interval": 3600,
    "randomize": true,
    "max_delay": 300
  },
  "schedule": "0 */1 * * *"
}
```

#### Profile Sync Task
```json
{
  "task_type": "profile_sync",
  "config": {
    "sync_name": true,
    "sync_photo": true,
    "sync_bio": false
  },
  "schedule": "0 */6 * * *"
}
```

#### Statistics Export Task
```json
{
  "task_type": "stats_export",
  "config": {
    "format": "json",
    "include_sensitive": false,
    "webhook_url": "https://your-webhook.com"
  },
  "schedule": "0 2 * * *"
}
```

### Advanced Scheduling

#### Cron Expression Examples
```bash
# Every hour
0 */1 * * *

# Every 6 hours
0 */6 * * *

# Daily at 2 AM
0 2 * * *

# Weekly on Sunday
0 0 * * 0

# Monthly on 1st
0 0 1 * *
```

#### Time Zone Support
```bash
# Configure timezone
AUTOMATION_TIMEZONE=UTC
AUTOMATION_DST_AWARE=true

# Per-task timezone
{
  "schedule": "0 9 * * *",
  "timezone": "America/New_York"
}
```

## 🤖 Auto-Reply System

### Message Triggers
```python
# Keyword-based triggers
triggers = {
    "keywords": ["hello", "hi", "hey"],
    "patterns": [r"\bhello\b", r"\bhi\b"],
    "exact_match": ["How are you?"],
    "contains": ["urgent", "emergency"]
}
```

### Response Templates
```python
# Response templates
responses = {
    "greeting": [
        "Hello! I'm currently away.",
        "Hi there! I'll get back to you soon.",
        "Hey! Thanks for your message."
    ],
    "urgent": [
        "I see this is urgent. I'll respond ASAP.",
        "Thanks for marking this as urgent."
    ]
}
```

### Smart Delays
```python
# Humanized response delays
delay_config = {
    "min_delay": 5,      # 5 seconds minimum
    "max_delay": 300,    # 5 minutes maximum
    "typing_speed": 50,  # Characters per minute
    "read_delay": 2      # Seconds to "read" message
}
```

## 📊 Automation Analytics

### Performance Metrics
```
📈 Automation Performance (Last 30 Days)

⚡ Online Maker
├── Total Runs: 720
├── Success Rate: 99.8%
├── Average Response: 1.2s
└── Failures: 2 (network issues)

🤖 Auto-Reply
├── Messages Processed: 156
├── Responses Sent: 89
├── Response Rate: 57%
└── Average Delay: 45s

📅 Scheduled Tasks
├── Tasks Executed: 240
├── Success Rate: 100%
├── Average Duration: 3.4s
└── Failed Tasks: 0
```

### Resource Usage
```
💾 Resource Consumption

🔄 CPU Usage: 2.1% average
💾 Memory Usage: 45MB
🌐 Network: 1.2KB/min
⚡ API Calls: 1,440/day
```

## 🔧 Custom Automation Scripts

### Script Framework
```python
from teleguard.automation import AutomationTask

class CustomTask(AutomationTask):
    def __init__(self, config):
        super().__init__(config)
        self.name = "custom_task"
    
    async def execute(self, account):
        # Your custom logic here
        result = await self.perform_action(account)
        return {"success": True, "data": result}
    
    def validate_config(self, config):
        # Validate configuration
        required_fields = ["param1", "param2"]
        return all(field in config for field in required_fields)
```

### Example Custom Scripts

#### Channel Monitor
```python
class ChannelMonitor(AutomationTask):
    async def execute(self, account):
        channels = await account.get_dialogs()
        new_messages = []
        
        for channel in channels:
            if channel.is_channel:
                messages = await account.get_messages(channel, limit=10)
                new_messages.extend(messages)
        
        return {"new_messages": len(new_messages)}
```

#### Backup Creator
```python
class BackupCreator(AutomationTask):
    async def execute(self, account):
        backup_data = {
            "contacts": await account.get_contacts(),
            "dialogs": await account.get_dialogs(),
            "profile": await account.get_me()
        }
        
        await self.save_backup(backup_data)
        return {"backup_created": True}
```

## 🔒 Security & Safety

### Rate Limiting
```python
# Automation rate limits
AUTOMATION_RATE_LIMIT = {
    "online_maker": {"requests": 1, "window": 3600},
    "auto_reply": {"requests": 10, "window": 60},
    "profile_sync": {"requests": 1, "window": 21600}
}
```

### Safety Checks
```python
# Safety validation before execution
def validate_automation_safety(task, account):
    checks = [
        check_rate_limits(task, account),
        check_account_health(account),
        check_api_permissions(task),
        check_spam_prevention(task)
    ]
    return all(checks)
```

### Error Handling
```python
# Robust error handling
try:
    result = await task.execute(account)
except RateLimitError as e:
    await self.handle_rate_limit(e)
except SessionError as e:
    await self.handle_session_error(e)
except Exception as e:
    await self.handle_generic_error(e)
```

## 🎛️ Management Interface

### Automation Dashboard
```
⚡ Automation Dashboard

📊 Overview
├── Active Tasks: 12
├── Scheduled Jobs: 8
├── Running Now: 2
└── Failed Today: 0

🔄 Recent Activity
├── 14:30 - Online Maker (Success)
├── 14:25 - Profile Sync (Success)  
├── 14:20 - Auto-Reply (Success)
└── 14:15 - Stats Export (Success)

⚙️ Quick Actions
├── ⏸️ Pause All Automation
├── ▶️ Resume All Automation
├── 🔄 Force Refresh
└── 📊 View Detailed Logs
```

### Task Management
```
📅 Task Management

🔄 Online Maker
├── Status: ✅ Running
├── Next Run: 15:30 UTC
├── Edit: ⚙️ Configure
└── Actions: ⏸️ Pause | 🗑️ Delete

🤖 Auto-Reply  
├── Status: ✅ Running
├── Rules: 3 active
├── Edit: ⚙️ Configure
└── Actions: ⏸️ Pause | 🗑️ Delete
```

## 🔧 Advanced Configuration

### Conditional Automation
```python
# Conditional task execution
conditions = {
    "time_range": {"start": "09:00", "end": "17:00"},
    "day_of_week": [1, 2, 3, 4, 5],  # Monday-Friday
    "account_status": "active",
    "api_rate_limit": {"below": 80}
}
```

### Chained Tasks
```python
# Task dependencies and chains
task_chain = [
    {"task": "profile_sync", "on_success": "stats_export"},
    {"task": "stats_export", "on_success": "backup_create"},
    {"task": "backup_create", "on_failure": "alert_admin"}
]
```

### Dynamic Scheduling
```python
# Adaptive scheduling based on usage
def calculate_optimal_interval(account_activity):
    if account_activity > 100:  # High activity
        return 1800  # 30 minutes
    elif account_activity > 50:  # Medium activity
        return 3600  # 1 hour
    else:  # Low activity
        return 7200  # 2 hours
```

## 📚 Best Practices

### Performance Optimization
1. **Batch Operations**: Group similar tasks
2. **Smart Scheduling**: Avoid peak hours
3. **Resource Management**: Monitor CPU/memory usage
4. **Caching**: Cache frequently accessed data
5. **Cleanup**: Regular cleanup of old data

### Reliability
1. **Error Handling**: Comprehensive error management
2. **Retry Logic**: Automatic retry with backoff
3. **Health Checks**: Regular system health monitoring
4. **Fallback Plans**: Alternative execution paths
5. **Monitoring**: Real-time performance monitoring

### Security
1. **Permission Checks**: Validate task permissions
2. **Rate Limiting**: Respect API limits
3. **Input Validation**: Sanitize all inputs
4. **Audit Logging**: Log all automation activities
5. **Access Control**: Restrict automation access

---

**⚡ Remember**: Automation is powerful but should be used responsibly. Always test automation rules thoroughly and monitor their performance regularly.