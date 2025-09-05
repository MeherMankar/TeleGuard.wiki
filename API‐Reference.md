# 📡 API Reference

Complete API documentation for TeleGuard's internal APIs and external integrations.

## 🔗 REST API Endpoints

### Authentication

#### Get API Token
```http
POST /api/auth/token
Content-Type: application/json

{
  "telegram_id": 123456789,
  "password": "your_password"
}
```

**Response:**
```json
{
  "token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9...",
  "expires_in": 3600,
  "refresh_token": "refresh_token_here"
}
```

#### Refresh Token
```http
POST /api/auth/refresh
Authorization: Bearer <refresh_token>
```

### Account Management

#### List Accounts
```http
GET /api/accounts
Authorization: Bearer <token>
```

**Response:**
```json
{
  "accounts": [
    {
      "id": 1,
      "phone": "+1234567890",
      "name": "John Doe",
      "is_active": true,
      "otp_protection": true,
      "created_at": "2024-01-15T10:30:00Z"
    }
  ],
  "total": 1,
  "limit": 10
}
```

#### Add Account
```http
POST /api/accounts
Authorization: Bearer <token>
Content-Type: application/json

{
  "phone": "+1234567890",
  "otp_code": "12345",
  "password": "2fa_password"
}
```

#### Update Account
```http
PUT /api/accounts/{account_id}
Authorization: Bearer <token>
Content-Type: application/json

{
  "name": "New Name",
  "otp_protection": true,
  "online_maker": false
}
```

#### Remove Account
```http
DELETE /api/accounts/{account_id}
Authorization: Bearer <token>
```

### OTP Protection

#### Toggle OTP Protection
```http
POST /api/accounts/{account_id}/otp/toggle
Authorization: Bearer <token>
Content-Type: application/json

{
  "enabled": true,
  "disable_password": "optional_password"
}
```

#### Get OTP Statistics
```http
GET /api/accounts/{account_id}/otp/stats
Authorization: Bearer <token>
```

**Response:**
```json
{
  "total_attacks": 12,
  "blocked_attacks": 12,
  "success_rate": 100.0,
  "last_attack": "2024-01-15T14:30:00Z",
  "protection_enabled": true
}
```

### Profile Management

#### Update Profile
```http
PUT /api/accounts/{account_id}/profile
Authorization: Bearer <token>
Content-Type: application/json

{
  "first_name": "John",
  "last_name": "Doe", 
  "bio": "Software Developer",
  "username": "johndoe"
}
```

#### Upload Profile Photo
```http
POST /api/accounts/{account_id}/profile/photo
Authorization: Bearer <token>
Content-Type: multipart/form-data

photo: <file>
```

### Session Management

#### List Sessions
```http
GET /api/accounts/{account_id}/sessions
Authorization: Bearer <token>
```

**Response:**
```json
{
  "sessions": [
    {
      "id": "session_1",
      "device": "Windows Desktop",
      "location": "New York, US",
      "ip": "192.168.1.100",
      "created_at": "2024-01-15T10:00:00Z",
      "last_active": "2024-01-15T14:30:00Z",
      "is_current": true
    }
  ]
}
```

#### Terminate Session
```http
DELETE /api/accounts/{account_id}/sessions/{session_id}
Authorization: Bearer <token>
```

### Automation

#### List Automation Jobs
```http
GET /api/accounts/{account_id}/automation
Authorization: Bearer <token>
```

#### Create Automation Job
```http
POST /api/accounts/{account_id}/automation
Authorization: Bearer <token>
Content-Type: application/json

{
  "job_type": "online_maker",
  "config": {
    "interval": 3600,
    "enabled": true
  },
  "schedule": "0 */1 * * *"
}
```

## 🔌 Webhook API

### Webhook Events

#### OTP Attack Detected
```json
{
  "event": "otp_attack_detected",
  "timestamp": "2024-01-15T14:30:00Z",
  "account": {
    "id": 1,
    "phone": "+1234567890"
  },
  "attack": {
    "source_ip": "203.0.113.1",
    "country": "Russia",
    "blocked": true,
    "response_time": 1.2
  }
}
```

#### Account Added
```json
{
  "event": "account_added",
  "timestamp": "2024-01-15T10:30:00Z",
  "account": {
    "id": 1,
    "phone": "+1234567890",
    "name": "John Doe"
  },
  "user": {
    "telegram_id": 123456789
  }
}
```

#### Session Backup Completed
```json
{
  "event": "session_backup_completed",
  "timestamp": "2024-01-15T02:00:00Z",
  "backup": {
    "accounts_count": 5,
    "file_size": "2.1MB",
    "duration": 15.3,
    "success": true
  }
}
```

### Webhook Configuration

```http
POST /api/webhooks
Authorization: Bearer <token>
Content-Type: application/json

{
  "url": "https://your-webhook.com/teleguard",
  "events": ["otp_attack_detected", "account_added"],
  "secret": "your_webhook_secret",
  "enabled": true
}
```

## 🐍 Python SDK

### Installation
```bash
pip install teleguard-sdk
```

### Basic Usage
```python
from teleguard import TeleGuardClient

# Initialize client
client = TeleGuardClient(
    api_token="your_api_token",
    base_url="https://your-teleguard-instance.com"
)

# List accounts
accounts = client.accounts.list()

# Add account
account = client.accounts.add(
    phone="+1234567890",
    otp_code="12345"
)

# Enable OTP protection
client.accounts.enable_otp_protection(account.id)

# Get statistics
stats = client.accounts.get_otp_stats(account.id)
print(f"Blocked attacks: {stats.blocked_attacks}")
```

### Advanced Usage
```python
# Async client
import asyncio
from teleguard import AsyncTeleGuardClient

async def main():
    client = AsyncTeleGuardClient(api_token="token")
    
    # Bulk operations
    accounts = await client.accounts.list()
    for account in accounts:
        await client.accounts.enable_otp_protection(account.id)
    
    # Real-time monitoring
    async for event in client.events.stream():
        if event.type == "otp_attack_detected":
            print(f"Attack blocked on {event.account.phone}")

asyncio.run(main())
```

## 📊 GraphQL API

### Schema
```graphql
type Account {
  id: ID!
  phone: String!
  name: String
  isActive: Boolean!
  otpProtection: Boolean!
  createdAt: DateTime!
  sessions: [Session!]!
  otpStats: OTPStats!
}

type Session {
  id: ID!
  device: String!
  location: String
  ip: String
  createdAt: DateTime!
  lastActive: DateTime!
  isCurrent: Boolean!
}

type OTPStats {
  totalAttacks: Int!
  blockedAttacks: Int!
  successRate: Float!
  lastAttack: DateTime
}

type Query {
  accounts: [Account!]!
  account(id: ID!): Account
  otpStats(accountId: ID!): OTPStats!
}

type Mutation {
  addAccount(input: AddAccountInput!): Account!
  removeAccount(id: ID!): Boolean!
  toggleOTPProtection(accountId: ID!, enabled: Boolean!): Account!
  updateProfile(accountId: ID!, input: ProfileInput!): Account!
}
```

### Example Queries
```graphql
# Get all accounts with OTP stats
query GetAccounts {
  accounts {
    id
    phone
    name
    otpProtection
    otpStats {
      totalAttacks
      blockedAttacks
      successRate
    }
  }
}

# Add new account
mutation AddAccount($input: AddAccountInput!) {
  addAccount(input: $input) {
    id
    phone
    name
    isActive
  }
}
```

## 🔐 Authentication & Security

### API Key Authentication
```http
Authorization: Bearer <api_token>
```

### JWT Token Structure
```json
{
  "header": {
    "alg": "HS256",
    "typ": "JWT"
  },
  "payload": {
    "user_id": 123456789,
    "telegram_id": 123456789,
    "permissions": ["read", "write"],
    "exp": 1642262400,
    "iat": 1642176000
  }
}
```

### Rate Limiting
```http
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 95
X-RateLimit-Reset: 1642176000
```

### Error Responses
```json
{
  "error": {
    "code": "INVALID_TOKEN",
    "message": "The provided token is invalid or expired",
    "details": {
      "token_expired": true,
      "expires_at": "2024-01-15T10:00:00Z"
    }
  }
}
```

## 📱 Mobile SDK

### iOS SDK
```swift
import TeleGuardSDK

let client = TeleGuardClient(apiToken: "your_token")

// List accounts
client.accounts.list { result in
    switch result {
    case .success(let accounts):
        print("Found \(accounts.count) accounts")
    case .failure(let error):
        print("Error: \(error)")
    }
}

// Enable OTP protection
client.accounts.enableOTPProtection(accountId: "1") { result in
    // Handle result
}
```

### Android SDK
```kotlin
import com.teleguard.sdk.TeleGuardClient

val client = TeleGuardClient("your_token")

// List accounts
client.accounts.list()
    .subscribe(
        { accounts -> println("Found ${accounts.size} accounts") },
        { error -> println("Error: $error") }
    )

// Enable OTP protection
client.accounts.enableOTPProtection("1")
    .subscribe(
        { account -> println("OTP protection enabled") },
        { error -> println("Error: $error") }
    )
```

## 🔧 Integration Examples

### Discord Bot Integration
```python
import discord
from teleguard import TeleGuardClient

class TeleGuardBot(discord.Client):
    def __init__(self):
        super().__init__()
        self.teleguard = TeleGuardClient(api_token="token")
    
    async def on_message(self, message):
        if message.content.startswith('!accounts'):
            accounts = self.teleguard.accounts.list()
            await message.channel.send(f"You have {len(accounts)} accounts")
        
        elif message.content.startswith('!stats'):
            # Get OTP statistics
            stats = self.teleguard.accounts.get_global_stats()
            await message.channel.send(f"Blocked {stats.blocked_attacks} attacks")
```

### Slack Integration
```python
from slack_bolt import App
from teleguard import TeleGuardClient

app = App(token="slack_token")
teleguard = TeleGuardClient(api_token="teleguard_token")

@app.command("/teleguard-stats")
def teleguard_stats(ack, say, command):
    ack()
    
    accounts = teleguard.accounts.list()
    total_attacks = sum(acc.otp_stats.total_attacks for acc in accounts)
    
    say(f"📊 TeleGuard Stats:\n"
        f"Accounts: {len(accounts)}\n"
        f"Attacks Blocked: {total_attacks}")

app.start(port=3000)
```

### Monitoring Integration
```python
import prometheus_client
from teleguard import TeleGuardClient

# Prometheus metrics
attacks_blocked = prometheus_client.Counter(
    'teleguard_attacks_blocked_total',
    'Total number of OTP attacks blocked'
)

accounts_total = prometheus_client.Gauge(
    'teleguard_accounts_total',
    'Total number of managed accounts'
)

def update_metrics():
    client = TeleGuardClient(api_token="token")
    accounts = client.accounts.list()
    
    accounts_total.set(len(accounts))
    
    for account in accounts:
        stats = client.accounts.get_otp_stats(account.id)
        attacks_blocked.inc(stats.blocked_attacks)

# Start metrics server
prometheus_client.start_http_server(8000)
```

## 📚 SDK Documentation

### Error Handling
```python
from teleguard import TeleGuardClient, TeleGuardError

client = TeleGuardClient(api_token="token")

try:
    account = client.accounts.add(phone="+1234567890", otp_code="12345")
except TeleGuardError as e:
    if e.code == "RATE_LIMITED":
        print(f"Rate limited. Retry after {e.retry_after} seconds")
    elif e.code == "INVALID_OTP":
        print("Invalid OTP code provided")
    else:
        print(f"Error: {e.message}")
```

### Pagination
```python
# List accounts with pagination
accounts = client.accounts.list(page=1, limit=50)

# Iterate through all accounts
for account in client.accounts.iter_all():
    print(f"Account: {account.phone}")
```

### Filtering
```python
# Filter accounts by criteria
active_accounts = client.accounts.list(is_active=True)
protected_accounts = client.accounts.list(otp_protection=True)

# Search accounts
search_results = client.accounts.search(query="john")
```

---

**📡 Remember**: Always use HTTPS for API calls in production and implement proper error handling and rate limiting in your applications.