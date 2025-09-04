# Support System API Documentation

## Overview

The Support System API provides a RESTful interface for managing support tickets and user accounts. This API is designed for internal use by company employees and support staff.

## Base URL

```
http://localhost
```

## Authentication

The API uses session-based authentication. After successful login, include the session cookie in subsequent requests.

### Headers
```
Content-Type: application/json
Cookie: PHPSESSID=<session_id>
```

## Endpoints

### System Information

#### GET /
Get general API information and available endpoints.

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

### User Registration

#### POST /register
Register a new user account.

**Request Body:**
```json
{
  "username": "string",
  "email": "string",
  "password": "string"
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

### User Authentication

#### POST /login
Authenticate user and create session.

**Request Body:**
```json
{
  "username": "string",
  "password": "string"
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

### User Logout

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
  "title": "string",
  "description": "string",
  "priority": "low|medium|high|critical"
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

### User Profile Management

#### POST /support/update
Update user profile information.

**Headers:** `Cookie: PHPSESSID=<session_id>`

**Request Body:**
```json
{
  "role": "user|support|admin"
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

### User Management (Admin Only)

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

## Error Codes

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

## Security Considerations

1. **Authentication**: Always use HTTPS in production
2. **Session Management**: Sessions expire after 24 hours of inactivity
3. **Input Validation**: All inputs are validated and sanitized
4. **SQL Injection**: Protected with prepared statements
5. **XSS Protection**: Output is properly escaped
6. **CSRF Protection**: Implemented for state-changing operations

## Examples

### Complete Workflow Example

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

### Python Example

```python
import requests
import json

class SupportAPI:
    def __init__(self, base_url):
        self.base_url = base_url
        self.session = requests.Session()
    
    def register(self, username, email, password):
        data = {"username": username, "email": email, "password": password}
        response = self.session.post(f"{self.base_url}/register", json=data)
        return response.json()
    
    def login(self, username, password):
        data = {"username": username, "password": password}
        response = self.session.post(f"{self.base_url}/login", json=data)
        return response.json()
    
    def create_ticket(self, title, description, priority="medium"):
        data = {"title": title, "description": description, "priority": priority}
        response = self.session.post(f"{self.base_url}/support/create", json=data)
        return response.json()
    
    def list_tickets(self):
        response = self.session.get(f"{self.base_url}/support/list")
        return response.json()
    
    def update_profile(self, role):
        data = {"role": role}
        response = self.session.post(f"{self.base_url}/support/update", json=data)
        return response.json()

# Usage
api = SupportAPI("http://localhost")
api.register("testuser", "test@company.com", "password123")
api.login("testuser", "password123")
api.create_ticket("Test Issue", "This is a test", "high")
tickets = api.list_tickets()
print(json.dumps(tickets, indent=2))
```

## Support

For technical support or questions about this API:

- **Internal Documentation**: Contact IT department
- **Bug Reports**: Submit through internal ticketing system  
- **Security Issues**: Contact security team immediately
- **API Access**: Request through proper channels

---

**Version**: 2.1.3  
**Last Updated**: January 2024  
**Maintained by**: IT Department
