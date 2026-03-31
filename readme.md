Project Overview

This project is the frontend implementation of the Authentication and Authorization module for the Password Manager System.

The purpose of this module is to:

Allow users to log in securely
Store authentication data on the client side
Restrict access to protected pages based on authentication state and user role

This module was created for Task List 3, focusing on frontend design and API integration.

Technologies Used
HTML5
Vanilla JavaScript (ES6+)
Tailwind CSS (CDN)
Fetch API
localStorage
UI Design and Layout
Components
Login form
Email input
Password input
Show password checkbox
Login button
Error/status message area
Footer
UI States
Initial state
Loading state (“Logging in…”)
Success state (redirect)
Error state
Module Interaction and Logic
Authentication Flow
User enters email and password
Clicks login
Frontend validates input
Sends request to API
Receives JWT + role
Saves to localStorage
Redirects user
Authorization Flow
requireAuth() → checks token
requireRole("admin") → checks role
Navigation
Admin → dummyadmin.html
User → dummydash.html
Logout → clears storage + redirect
Error Handling
Invalid input
Wrong credentials
Missing token
Network errors
Demo Accounts
Admin
Email: admin@test.com
Password: 1234
User
Email: user@test.com
Password: 1234
API Integration Documentation
Backend APIs Needed
1. Login Endpoint

Purpose:
Used when a user logs into the system with email and password. Returns a JWT token and user role.

Method: POST
URL: /api/v1/auth/login

Request
{
  "email": "user@example.com",
  "password": "password123"
}
Response
{
  "token": "jwt_token_here",
  "role": "user"
}
2. Register Endpoint

Purpose:
Creates a new user account. The backend should validate input and prevent duplicate emails.

Method: POST
URL: /api/v1/auth/register

Request
{
  "name": "Kyle Chau",
  "email": "kyle@example.com",
  "password": "password123"
}
Response
{
  "message": "User created successfully"
}

Headers

Content-Type: application/json
3. Current User Endpoint

Purpose:
Returns the currently logged-in user’s information. Used to verify authentication and role.

Method: GET
URL: /api/v1/auth/me

Headers
Authorization: Bearer <token>
Response
{
  "id": 1,
  "name": "Kyle Chau",
  "email": "kyle@example.com",
  "role": "admin"
}
4. Logout Endpoint

Purpose:
Logs the user out of the system. Can be used to invalidate sessions on the backend.

Method: POST
URL: /api/v1/auth/logout

Headers
Authorization: Bearer <token>
Response
{
  "message": "Logged out successfully"
}
5. Refresh Token Endpoint

Purpose:
Generates a new JWT token when the current one expires, so the user does not need to log in again.

Method: POST
URL: /api/v1/auth/refresh

Response
{
  "token": "new_jwt_token_here"
}
6. User Dashboard Endpoint

Purpose:
Provides data for authenticated users. Requires a valid token.

Method: GET
URL: /api/v1/user/dashboard

Headers
Authorization: Bearer <token>
Response
{
  "message": "User dashboard data"
}
7. Admin Panel Endpoint

Purpose:
Provides admin-only data. Requires both a valid JWT token and admin role.

Method: GET
URL: /api/v1/admin/panel

Headers
Authorization: Bearer <token>
Response
{
  "message": "Admin panel data"
}