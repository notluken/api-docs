# API Reference

## Base URL

```
http://localhost
```

## Authentication

The API uses session-based authentication. Include the session cookie in all authenticated requests.

```
Cookie: PHPSESSID=<session_id>
```

## Endpoints

### System Information

#### GET /

Returns general API information and available endpoints.

**Response:**
```json
{
  "name": "Support System API",
  "version": "2.1.3",
  "description": "Internal support system API for ticket management and user administration",
  "endpoints": {
    "POST /register": "Register new user account",
    "POST /login": "Authenticate user session",
    "POST /logout": "Terminate user session",
    "POST /support/update": "Update user profile information",
    "GET /support/list": "Retrieve support tickets",
    "POST /support/create": "Create new support ticket",
    "GET /users": "List system users (admin only)",
    "GET /tickets": "Alias for /support/list",
    "GET /api": "API information",
    "GET /": "General API information"
  },
  "authentication": "Session-based authentication",
  "documentation": "Contact system administrator for API documentation"
}
```

### User Management

#### POST /register

Register a new user account.

**Request Body:**
```json
{
  "username": "string (required)",
  "email": "string (required)",
  "password": "string (required, min 6 characters)"
}
```

**Response (201 Created):**
```json
{
  "success": true,
  "message": "User registered successfully",
  "user": {
    "id": 123,
    "username": "john.doe",
    "email": "john.doe@company.com",
    "role": "user"
  }
}
```

**Error Responses:**
- `400 Bad Request`: Missing required fields or invalid data
- `409 Conflict`: Username or email already exists
- `500 Internal Server Error`: Server error

#### POST /login

Authenticate user and create session.

**Request Body:**
```json
{
  "username": "string (required)",
  "password": "string (required)"
}
```

**Response (200 OK):**
```json
{
  "success": true,
  "message": "Login successful",
  "user": {
    "id": 123,
    "username": "john.doe",
    "email": "john.doe@company.com",
    "role": "user"
  },
  "session_id": "abc123def456"
}
```

**Error Responses:**
- `400 Bad Request`: Missing username or password
- `401 Unauthorized`: Invalid credentials
- `500 Internal Server Error`: Server error

#### POST /logout

Terminate user session.

**Headers:** `Cookie: PHPSESSID=<session_id>`

**Response (200 OK):**
```json
{
  "success": true,
  "message": "Logout successful"
}
```

### Support Tickets

#### GET /support/list

Retrieve support tickets for the authenticated user.

**Headers:** `Cookie: PHPSESSID=<session_id>`

**Response (200 OK):**
```json
{
  "success": true,
  "tickets": [
    {
      "id": 1,
      "user_id": 123,
      "title": "System Issue",
      "description": "Description of the issue",
      "status": "open",
      "priority": "high",
      "created_at": "2024-01-15 10:30:00",
      "updated_at": "2024-01-15 10:30:00",
      "username": "john.doe"
    }
  ],
  "count": 1,
  "user_role": "user"
}
```

**Note:** Admin users can see all tickets, regular users only see their own tickets.

#### POST /support/create

Create a new support ticket.

**Headers:** `Cookie: PHPSESSID=<session_id>`

**Request Body:**
```json
{
  "title": "string (required)",
  "description": "string (required)",
  "priority": "low|medium|high|critical (optional, default: medium)"
}
```

**Response (201 Created):**
```json
{
  "success": true,
  "message": "Ticket created successfully",
  "ticket": {
    "id": 123,
    "title": "System Issue",
    "description": "Description of the issue",
    "priority": "high",
    "status": "open"
  }
}
```

### Profile Management

#### POST /support/update

Update user profile information.

**Headers:** `Cookie: PHPSESSID=<session_id>`

**Request Body:**
```json
{
  "role": "user|support|admin (required)"
}
```

**Response (200 OK):**
```json
{
  "success": true,
  "message": "Profile updated successfully",
  "new_role": "support",
  "user": {
    "id": 123,
    "username": "john.doe",
    "role": "support"
  }
}
```

**Error Responses:**
- `400 Bad Request`: Invalid role or missing role field
- `401 Unauthorized`: Authentication required
- `500 Internal Server Error`: Server error

### Administration

#### GET /users

List all system users. Requires admin privileges.

**Headers:** `Cookie: PHPSESSID=<session_id>`

**Response (200 OK):**
```json
{
  "success": true,
  "users": [
    {
      "id": 1,
      "username": "admin",
      "email": "admin@company.com",
      "role": "admin",
      "created_at": "2024-01-15 10:00:00",
      "last_login": "2024-01-15 10:30:00"
    }
  ],
  "count": 1
}
```

**Error Responses:**
- `401 Unauthorized`: Authentication required
- `403 Forbidden`: Admin privileges required

## Data Models

### User

```json
{
  "id": "integer",
  "username": "string",
  "email": "string",
  "role": "user|support|admin",
  "created_at": "datetime",
  "last_login": "datetime"
}
```

### Ticket

```json
{
  "id": "integer",
  "user_id": "integer",
  "title": "string",
  "description": "string",
  "status": "open|in_progress|closed|confidential",
  "priority": "low|medium|high|critical",
  "created_at": "datetime",
  "updated_at": "datetime",
  "username": "string"
}
```

## Error Handling

All errors follow a consistent format:

```json
{
  "error": "Error message",
  "code": "ERROR_CODE",
  "details": "Additional error details (optional)"
}
```

### Common Error Codes

| Code | Description |
|------|-------------|
| `AUTH_REQUIRED` | Authentication required |
| `INVALID_CREDENTIALS` | Invalid username or password |
| `ACCESS_DENIED` | Insufficient permissions |
| `USER_EXISTS` | Username or email already exists |
| `INVALID_ROLE` | Invalid role specified |
| `MISSING_FIELDS` | Required fields missing |
| `SERVER_ERROR` | Internal server error |

## Rate Limiting

- **Per IP**: 100 requests per minute
- **Per User**: 1000 requests per hour
- **Burst Limit**: 10 requests per second

When rate limits are exceeded, the API returns:

```json
{
  "error": "Rate limit exceeded",
  "code": "RATE_LIMIT_EXCEEDED",
  "retry_after": 60
}
```

## Status Codes

| Code | Description |
|------|-------------|
| `200` | OK - Request successful |
| `201` | Created - Resource created successfully |
| `400` | Bad Request - Invalid request data |
| `401` | Unauthorized - Authentication required |
| `403` | Forbidden - Insufficient permissions |
| `404` | Not Found - Resource not found |
| `409` | Conflict - Resource already exists |
| `429` | Too Many Requests - Rate limit exceeded |
| `500` | Internal Server Error - Server error |

## Examples

### Complete Workflow

```bash
# 1. Register user
curl -X POST "http://localhost/register" \
  -H "Content-Type: application/json" \
  -d '{"username": "testuser", "email": "test@company.com", "password": "password123"}'

# 2. Login
curl -X POST "http://localhost/login" \
  -H "Content-Type: application/json" \
  -d '{"username": "testuser", "password": "password123"}' \
  -c cookies.txt

# 3. Create ticket
curl -X POST "http://localhost/support/create" \
  -H "Content-Type: application/json" \
  -b cookies.txt \
  -d '{"title": "Test Issue", "description": "This is a test ticket", "priority": "medium"}'

# 4. List tickets
curl -X GET "http://localhost/support/list" \
  -b cookies.txt

# 5. Update profile
curl -X POST "http://localhost/support/update" \
  -H "Content-Type: application/json" \
  -b cookies.txt \
  -d '{"role": "support"}'

# 6. Logout
curl -X POST "http://localhost/logout" \
  -b cookies.txt
```

### JavaScript Example

```javascript
class SupportAPI {
  constructor(baseUrl) {
    this.baseUrl = baseUrl;
    this.sessionId = null;
  }

  async register(username, email, password) {
    const response = await fetch(`${this.baseUrl}/register`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ username, email, password })
    });
    return response.json();
  }

  async login(username, password) {
    const response = await fetch(`${this.baseUrl}/login`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ username, password })
    });
    const data = await response.json();
    if (data.success) {
      this.sessionId = data.session_id;
    }
    return data;
  }

  async createTicket(title, description, priority = 'medium') {
    const response = await fetch(`${this.baseUrl}/support/create`, {
      method: 'POST',
      headers: { 
        'Content-Type': 'application/json',
        'Cookie': `PHPSESSID=${this.sessionId}`
      },
      body: JSON.stringify({ title, description, priority })
    });
    return response.json();
  }

  async listTickets() {
    const response = await fetch(`${this.baseUrl}/support/list`, {
      headers: { 'Cookie': `PHPSESSID=${this.sessionId}` }
    });
    return response.json();
  }

  async updateProfile(role) {
    const response = await fetch(`${this.baseUrl}/support/update`, {
      method: 'POST',
      headers: { 
        'Content-Type': 'application/json',
        'Cookie': `PHPSESSID=${this.sessionId}`
      },
      body: JSON.stringify({ role })
    });
    return response.json();
  }

  async logout() {
    const response = await fetch(`${this.baseUrl}/logout`, {
      method: 'POST',
      headers: { 'Cookie': `PHPSESSID=${this.sessionId}` }
    });
    this.sessionId = null;
    return response.json();
  }
}

// Usage
const api = new SupportAPI('http://localhost');
await api.register('testuser', 'test@company.com', 'password123');
await api.login('testuser', 'password123');
await api.createTicket('Test Issue', 'This is a test', 'high');
const tickets = await api.listTickets();
console.log(tickets);
```

## Support

For technical support or questions about this API:

- **Internal Documentation**: Contact IT department
- **Bug Reports**: Submit through internal ticketing system  
- **Security Issues**: Contact security team immediately
- **API Access**: Request through proper channels
