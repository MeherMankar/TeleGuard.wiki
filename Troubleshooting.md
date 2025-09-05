# 🆘 Troubleshooting Guide

Comprehensive troubleshooting guide for common TeleGuard issues and their solutions.

## 🚨 Common Issues

### Bot Not Starting

#### Symptom: Bot fails to start
```bash
ERROR: Bot failed to initialize
```

**Solutions:**
1. **Check API Credentials**
   ```bash
   # Verify .env file
   cat config/.env | grep -E "(API_ID|API_HASH|BOT_TOKEN)"
   
   # Test credentials
   python -c "
   import os
   from telethon import TelegramClient
   client = TelegramClient('test', os.getenv('API_ID'), os.getenv('API_HASH'))
   print('✅ Credentials valid')
   "
   ```

2. **Check Dependencies**
   ```bash
   # Reinstall requirements
   pip install -r config/requirements.txt --force-reinstall
   
   # Check Python version
   python --version  # Should be 3.8+
   ```

3. **Database Issues**
   ```bash
   # Check database file
   ls -la config/bot_data.db
   
   # Reset database
   rm config/bot_data.db
   python main.py  # Will recreate
   ```

### Account Addition Failures

#### Symptom: Cannot add Telegram accounts
```bash
ERROR: Failed to add account +1234567890
```

**Solutions:**
1. **Phone Number Format**
   ```bash
   # Correct formats
   +1234567890      # ✅ International format
   +44 7700 900123  # ✅ With spaces
   
   # Incorrect formats  
   1234567890       # ❌ Missing country code
   123-456-7890     # ❌ Invalid format
   ```

2. **Rate Limiting**
   ```bash
   # Check rate limit status
   ERROR: A wait of 86400 seconds is required
   
   # Solution: Wait or use different number
   # Check logs for exact wait time
   tail -f logs/teleguard.log | grep "rate"
   ```

3. **2FA Issues**
   ```bash
   # If 2FA password required
   ERROR: Two-factor authentication password required
   
   # Solution: Provide correct 2FA password
   # Reset 2FA if forgotten (requires account access)
   ```

### OTP Protection Not Working

#### Symptom: OTP codes not being destroyed
```bash
WARNING: OTP destroyer failed for +1234567890
```

**Solutions:**
1. **Check Account Status**
   ```bash
   # Verify account is active
   /accs
   
   # Check session health
   📱 Account Settings → 🔍 Session Health
   ```

2. **Session Issues**
   ```bash
   # Session may be revoked
   ERROR: Session has been revoked
   
   # Solution: Re-add account
   📱 Account Settings → 🗑️ Remove Account
   📱 Account Settings → ➕ Add Account
   ```

3. **API Permissions**
   ```bash
   # Check API access
   ERROR: The method is not available for this account type
   
   # Solution: Ensure account has proper permissions
   # Some restricted accounts cannot use OTP destroyer
   ```

## 🔧 Performance Issues

### High Memory Usage

#### Symptom: Bot consuming excessive RAM
```bash
# Check memory usage
ps aux | grep python
top -p $(pgrep -f "python main.py")
```

**Solutions:**
1. **Reduce Account Limit**
   ```bash
   # In .env file
   MAX_ACCOUNTS=5  # Reduce from 10
   ```

2. **Enable Cleanup**
   ```bash
   # Add to .env
   MEMORY_CLEANUP_ENABLED=true
   CLEANUP_INTERVAL=3600
   ```

3. **Session Pool Optimization**
   ```bash
   # Optimize session pooling
   SESSION_POOL_SIZE=5
   MAX_CONCURRENT_SESSIONS=25
   ```

### Slow Response Times

#### Symptom: Bot responds slowly to commands
```bash
# Response time > 5 seconds
```

**Solutions:**
1. **Database Optimization**
   ```bash
   # Switch to MongoDB for better performance
   MONGO_URI=mongodb://localhost:27017/teleguard
   
   # Or optimize SQLite
   python scripts/optimize_database.py
   ```

2. **Caching Configuration**
   ```bash
   # Enable caching
   CACHE_ENABLED=true
   CACHE_TTL=3600
   CACHE_MAX_SIZE=1000
   ```

3. **Network Issues**
   ```bash
   # Check network connectivity
   ping telegram.org
   
   # Use proxy if needed
   PROXY_ENABLED=true
   PROXY_HOST=127.0.0.1
   PROXY_PORT=8080
   ```

## 🔐 Security Issues

### Session Backup Failures

#### Symptom: Session backup not working
```bash
ERROR: Failed to backup sessions to GitHub
```

**Solutions:**
1. **GitHub Authentication**
   ```bash
   # Test SSH key
   ssh -T git@github.com
   
   # Should return: Hi username! You've successfully authenticated
   ```

2. **GPG Configuration**
   ```bash
   # Test GPG key
   gpg --list-secret-keys
   
   # Test encryption
   echo "test" | gpg --encrypt -r YOUR_KEY_ID | gpg --decrypt
   ```

3. **Repository Access**
   ```bash
   # Check repository exists and is accessible
   git clone git@github.com:username/sessions-backup.git test_clone
   rm -rf test_clone
   ```

### Encryption Errors

#### Symptom: Cannot decrypt session data
```bash
ERROR: Invalid token or corrupted data
```

**Solutions:**
1. **Fernet Key Issues**
   ```bash
   # Generate new key (will lose existing data)
   python -c "
   from cryptography.fernet import Fernet
   print(f'FERNET_KEY={Fernet.generate_key().decode()}')
   "
   ```

2. **Backup Recovery**
   ```bash
   # Restore from backup if available
   💾 Session Backup → 📥 Restore Sessions
   ```

3. **Manual Recovery**
   ```bash
   # Re-add accounts manually
   # Previous encrypted data will be lost
   ```

## 📱 Menu System Issues

### Menu Not Responding

#### Symptom: Inline keyboards not working
```bash
# Buttons don't respond to clicks
```

**Solutions:**
1. **Bot Permissions**
   ```bash
   # Check bot has inline keyboard permissions
   # Message @BotFather → /mybots → Select bot → Bot Settings → Inline Mode
   ```

2. **Message ID Conflicts**
   ```bash
   # Clear message cache
   🔄 Refresh menu system
   
   # Or restart bot
   python main.py
   ```

3. **Telegram API Issues**
   ```bash
   # Check Telegram API status
   curl -s https://api.telegram.org/bot$BOT_TOKEN/getMe
   ```

### Developer Mode Issues

#### Symptom: Text commands not working
```bash
# /add, /accs commands not responding
```

**Solutions:**
1. **Enable Developer Mode**
   ```bash
   ⚙️ Bot Settings → 🔧 Developer Mode → Enable
   ```

2. **Command Registration**
   ```bash
   # Restart bot to register commands
   python main.py
   ```

## 🗄️ Database Issues

### SQLite Corruption

#### Symptom: Database file corrupted
```bash
ERROR: database disk image is malformed
```

**Solutions:**
1. **Database Repair**
   ```bash
   # Backup current database
   cp config/bot_data.db config/bot_data.db.backup
   
   # Attempt repair
   sqlite3 config/bot_data.db ".recover" | sqlite3 config/bot_data_recovered.db
   mv config/bot_data_recovered.db config/bot_data.db
   ```

2. **Fresh Start**
   ```bash
   # Remove corrupted database (will lose data)
   rm config/bot_data.db
   python main.py  # Will create new database
   ```

### MongoDB Connection Issues

#### Symptom: Cannot connect to MongoDB
```bash
ERROR: ServerSelectionTimeoutError
```

**Solutions:**
1. **Check MongoDB Service**
   ```bash
   # Linux/macOS
   sudo systemctl status mongodb
   sudo systemctl start mongodb
   
   # Windows
   net start MongoDB
   ```

2. **Connection String**
   ```bash
   # Verify connection string
   MONGO_URI=mongodb://localhost:27017/teleguard
   
   # Test connection
   mongo mongodb://localhost:27017/teleguard --eval "db.stats()"
   ```

## 🌐 Network Issues

### Proxy Configuration

#### Symptom: Cannot connect through proxy
```bash
ERROR: ProxyConnectionError
```

**Solutions:**
1. **Proxy Settings**
   ```bash
   # HTTP Proxy
   PROXY_TYPE=http
   PROXY_HOST=127.0.0.1
   PROXY_PORT=8080
   
   # SOCKS5 Proxy
   PROXY_TYPE=socks5
   PROXY_HOST=127.0.0.1
   PROXY_PORT=1080
   ```

2. **Authentication**
   ```bash
   # If proxy requires auth
   PROXY_USERNAME=username
   PROXY_PASSWORD=password
   ```

### Firewall Issues

#### Symptom: Connection timeouts
```bash
ERROR: Connection timeout
```

**Solutions:**
1. **Check Firewall Rules**
   ```bash
   # Allow Telegram IPs
   # 149.154.160.0/20
   # 91.108.4.0/22
   # 91.108.56.0/22
   ```

2. **Test Connectivity**
   ```bash
   # Test Telegram API
   curl -s https://api.telegram.org/bot$BOT_TOKEN/getMe
   
   # Test direct connection
   telnet api.telegram.org 443
   ```

## 📊 Logging and Debugging

### Enable Debug Logging

```bash
# In .env file
LOG_LEVEL=DEBUG
DEBUG_MODE=true

# Restart bot
python main.py
```

### Log Analysis

```bash
# View recent logs
tail -f logs/teleguard.log

# Search for errors
grep -i error logs/teleguard.log

# Filter by component
grep "otp_destroyer" logs/teleguard.log
grep "session_backup" logs/teleguard.log
```

### Performance Profiling

```bash
# Enable profiling
PROFILING_ENABLED=true

# View performance metrics
📊 Bot Status → 📈 Performance Metrics
```

## 🔄 Recovery Procedures

### Complete Reset

If all else fails, perform a complete reset:

```bash
# 1. Backup important data
cp config/.env config/.env.backup
cp config/bot_data.db config/bot_data.db.backup

# 2. Clean installation
rm -rf venv/
rm config/bot_data.db
rm config/*.session

# 3. Reinstall
python -m venv venv
source venv/bin/activate
pip install -r config/requirements.txt

# 4. Restore configuration
cp config/.env.backup config/.env

# 5. Start fresh
python main.py
```

### Selective Recovery

```bash
# Reset only specific components

# Reset database only
rm config/bot_data.db

# Reset sessions only
rm config/*.session

# Reset logs only
rm -rf logs/
mkdir logs
```

## 📞 Getting Help

### Before Contacting Support

1. **Check Logs**
   ```bash
   tail -100 logs/teleguard.log
   ```

2. **Gather System Info**
   ```bash
   python --version
   pip list | grep -E "(telethon|cryptography|sqlalchemy)"
   uname -a  # Linux/macOS
   systeminfo  # Windows
   ```

3. **Test Basic Functionality**
   ```bash
   # Test bot response
   /start
   
   # Test account list
   /accs
   ```

### Support Channels

- **GitHub Issues**: [Report bugs](https://github.com/mehermankar/teleguard/issues)
- **Telegram Support**: [@ContactXYZrobot](https://t.me/ContactXYZrobot)
- **Documentation**: [Wiki](https://github.com/mehermankar/teleguard/wiki)

### Information to Include

When reporting issues, include:
- **Error messages** (exact text)
- **Steps to reproduce** the issue
- **System information** (OS, Python version)
- **Configuration** (without sensitive data)
- **Log excerpts** (relevant portions only)

---

**🆘 Remember**: Most issues can be resolved by checking logs, verifying configuration, and following the troubleshooting steps systematically.