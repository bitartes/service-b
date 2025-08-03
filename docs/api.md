# User Service API Documentation

## Authentication Endpoints

### POST /api/v1/auth/login
Authenticates a user and returns JWT tokens.

**Dependencies:**
- **Payment Service**: Called to determine user subscription status
- **Analytics Service**: Login event sent asynchronously
- **Notification Service**: Login notification sent if enabled

**Request:**
```json
{
  "email": "user@example.com",
  "password": "securepassword"
}
```

**Response:**
```json
{
  "accessToken": "eyJ...",
  "refreshToken": "eyJ...",
  "user": {
    "id": "user123",
    "email": "user@example.com",
    "tier": "premium",
    "features": ["advanced_analytics", "priority_support"]
  }
}
```

**Service Interactions:**
1. Validate credentials against MongoDB
2. Call **Payment Service** `/api/v1/users/{userId}/subscription` to get tier
3. Generate JWT with user + payment claims
4. Send login event to **Analytics Service** via Kafka
5. Optionally notify **Notification Service** for security alerts

### POST /api/v1/auth/register
Creates a new user account.

**Dependencies:**
- **Notification Service**: Welcome email and email verification
- **Analytics Service**: Registration event tracking
- **Profile Service**: Creates extended profile data

**Request:**
```json
{
  "email": "newuser@example.com",
  "password": "securepassword",
  "firstName": "John",
  "lastName": "Doe"
}
```

**Service Flow:**
1. Create user in MongoDB
2. Send welcome email via **Notification Service**
3. Create profile in **Profile Service**
4. Track registration in **Analytics Service**
5. Return user data with verification status

## User Management Endpoints

### GET /api/v1/users/{id}
Retrieves user profile information.

**Dependencies:**
- **Profile Service**: Extended profile data
- **Payment Service**: Current subscription details
- **Preferences Service**: User settings and preferences

**Response:**
```json
{
  "id": "user123",
  "email": "user@example.com",
  "profile": {
    "firstName": "John",
    "lastName": "Doe",
    "avatar": "https://cdn.example.com/avatars/user123.jpg"
  },
  "subscription": {
    "tier": "premium",
    "expiresAt": "2024-12-31T23:59:59Z",
    "features": ["advanced_analytics", "priority_support"]
  },
  "preferences": {
    "notifications": true,
    "theme": "dark"
  }
}
```

### PUT /api/v1/users/{id}
Updates user profile information.

**Dependencies:**
- **Profile Service**: Updates extended profile
- **Analytics Service**: Profile update events
- **Cache Service**: Invalidates user cache

**Cross-Service Impact:**
When a user profile is updated, the following services are notified:
- **Order Service**: Updates customer information
- **Support Service**: Refreshes customer data
- **Recommendation Service**: Updates user preferences

## Password Management

### POST /api/v1/auth/forgot-password
Initiates password reset process.

**Dependencies:**
- **Notification Service**: Sends password reset email
- **Security Service**: Logs password reset attempts
- **Rate Limiting Service**: Prevents abuse

**Service Flow:**
1. Validate email exists in system
2. Generate secure reset token
3. Store token in Redis with 15-minute TTL
4. Send reset email via **Notification Service**
5. Log attempt in **Security Service**

### POST /api/v1/auth/reset-password
Completes password reset with token.

**Dependencies:**
- **Security Service**: Logs successful password changes
- **Session Service**: Invalidates all existing sessions
- **Notification Service**: Sends confirmation email

## Service Health and Dependencies

### GET /api/v1/health
Returns service health status including dependency checks.

**Response:**
```json
{
  "status": "healthy",
  "timestamp": "2024-01-15T10:30:00Z",
  "dependencies": {
    "mongodb": "healthy",
    "redis": "healthy",
    "payment-service": "healthy",
    "notification-service": "degraded",
    "analytics-service": "healthy"
  },
  "version": "1.2.3"
}
```

## Error Handling

### Dependency Failure Scenarios

**Payment Service Unavailable:**
- Fallback: Default to free tier features
- User experience: Limited functionality with notification
- Recovery: Retry payment status check on next request

**Notification Service Unavailable:**
- Fallback: Queue messages for later delivery
- User experience: No immediate impact
- Recovery: Process queued messages when service recovers

**Analytics Service Unavailable:**
- Fallback: Log events locally
- User experience: No impact
- Recovery: Batch send logged events when service recovers