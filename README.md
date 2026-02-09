# NextAuth - Google Authentication Backend

A Node.js/Express backend server with Google OAuth authentication.

## Features

- Google OAuth 2.0 authentication
- Session management
- Protected routes
- RESTful API endpoints

## Prerequisites

- Node.js (v14 or higher)
- npm or yarn
- Google Cloud Console account (for OAuth credentials)

## Setup Instructions

### 1. Install Dependencies

```bash
npm install
```

### 2. Set Up Google OAuth Credentials

1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Create a new project or select an existing one
3. Enable the Google+ API:
   - Navigate to "APIs & Services" > "Library"
   - Search for "Google+ API" and enable it
4. Create OAuth 2.0 credentials:
   - Go to "APIs & Services" > "Credentials"
   - Click "Create Credentials" > "OAuth client ID"
   - Choose "Web application"
   - Add authorized redirect URIs:
     - `http://localhost:3000/auth/google/callback` (for development)
     - Your production URL (for production)
   - Copy the Client ID and Client Secret

### 3. Configure Environment Variables

1. Copy `.env.example` to `.env`:
   ```bash
   cp .env.example .env
   ```

2. Edit `.env` and add your credentials:
   ```
   GOOGLE_CLIENT_ID=your-client-id.apps.googleusercontent.com
   GOOGLE_CLIENT_SECRET=your-client-secret
   GOOGLE_CALLBACK_URL=http://localhost:3000/auth/google/callback
   SESSION_SECRET=your-random-secret-key
   ```

### 4. Update Frontend HTML Files

Update your HTML files to connect to the backend:

**For the Google Sign In button**, change the button to link to:
```html
<a href="http://localhost:3000/auth/google" class="...">
  Sign in with Google
</a>
```

### 5. Run the Server

Development mode (with auto-reload):
```bash
npm run dev
```

Production mode:
```bash
npm start
```

The server will run on `http://localhost:3000`

## API Endpoints

### Authentication

- `GET /auth/google` - Initiates Google OAuth flow
- `GET /auth/google/callback` - Google OAuth callback (handled automatically)
- `GET /api/auth/status` - Check if user is authenticated
- `GET /api/auth/logout` - Logout user

### Protected Routes

- `GET /api/user/profile` - Get current user profile (requires authentication)

## Frontend Integration

### Check Authentication Status

```javascript
fetch('http://localhost:3000/api/auth/status')
  .then(res => res.json())
  .then(data => {
    if (data.authenticated) {
      console.log('User:', data.user);
    } else {
      console.log('Not authenticated');
    }
  });
```

### Logout

```javascript
fetch('http://localhost:3000/api/auth/logout', { method: 'GET' })
  .then(res => res.json())
  .then(data => {
    console.log(data.message);
    // Redirect to login page
    window.location.href = '/sign in.html';
  });
```

## Security Notes

- Change `SESSION_SECRET` to a strong random string in production
- Use HTTPS in production
- Set `NODE_ENV=production` in production
- Configure CORS properly for your frontend domain

## Troubleshooting

### Common Issues

1. **"redirect_uri_mismatch" error**
   - Make sure the callback URL in Google Console matches exactly with `GOOGLE_CALLBACK_URL` in `.env`

2. **CORS errors**
   - Update `FRONTEND_URL` in `.env` to match your frontend URL

3. **Session not persisting**
   - Check that cookies are enabled in your browser
   - Ensure `SESSION_SECRET` is set

## License

ISC
