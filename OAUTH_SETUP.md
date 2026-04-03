# OAuth Setup Guide - Google & Facebook Login

This guide explains how to set up and enable OAuth login (Google & Facebook) for the School Management application.

## Architecture Overview

- **Backend**: ASP.NET Core auth-service (validates OAuth tokens)
- **Frontend**: Flutter app (handles OAuth sign-in flow)
- **Already Implemented**: All OAuth endpoints and validators are in place
- **What's Missing**: OAuth credentials from Google & Facebook dashboards

## Backend Setup

### 1. Update `backend/.env` with OAuth Credentials

Edit `backend/.env` and add your real OAuth credentials:

```env
# Google OAuth (get from console.cloud.google.com)
GOOGLE_CLIENT_ID=your_actual_google_client_id_from_google_cloud_console.apps.googleusercontent.com

# Facebook OAuth (get from developers.facebook.com)
FACEBOOK_APP_ID=your_actual_facebook_app_id
FACEBOOK_APP_SECRET=your_actual_facebook_app_secret_from_settings_advanced
```

### 2. Get Google OAuth Credentials

1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Select your project
3. Navigate to **APIs & Services** → **Credentials**
4. Look for an existing **OAuth 2.0 Client ID** (or create one):
   - Application type: **Web application**
   - Authorized JavaScript origins: `http://localhost:5001` (and your production domain)
   - Authorized redirect URIs: `http://localhost:5001` (and your production domain)
5. Copy the **Client ID** value and add it to `backend/.env` as `GOOGLE_CLIENT_ID`

### 3. Get Facebook OAuth Credentials

1. Go to [Facebook Developers](https://developers.facebook.com/)
2. Select your app
3. Navigate to **Settings** → **Basic**
   - Copy the **App ID** and add to `backend/.env` as `FACEBOOK_APP_ID`
4. Navigate to **Settings** → **Advanced**
   - Copy the **Client Secret** and add to `backend/.env` as `FACEBOOK_APP_SECRET`
5. Configure **Valid OAuth Redirect URIs**:
   - Add: `https://www.facebook.com/connect/login_success.html`

### 4. Restart Auth Service

After updating `backend/.env`, restart the auth-service:

```bash
cd backend
docker compose up -d auth-service
```

Verify it's running:

```bash
docker ps | grep auth_service
docker logs auth_service --tail 50
```

## Frontend Setup

### 1. Create `frontend/secrets.json`

This file is already created with placeholders. Add your real credentials:

```json
{ 
  "GOOGLE_SERVER_CLIENT_ID": "your_actual_google_server_client_id.apps.googleusercontent.com"
}
```

**Important**: 
- Use the **Web application** Client ID from Google Cloud Console
- Never commit `secrets.json` to version control (it's in `.gitignore`)

### 2. Run Flutter App with Secrets

```bash
cd frontend
flutter run --dart-define-from-file=secrets.json
```

Or build:

```bash
flutter build apk --dart-define-from-file=secrets.json
```

### 3. Android Facebook Configuration

Edit `frontend/android/app/src/main/res/values/strings.xml`:

```xml
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <string name="app_name">School Management</string>
    <string name="facebook_app_id">YOUR_ACTUAL_FACEBOOK_APP_ID</string>
    <string name="facebook_client_token">YOUR_FACEBOOK_CLIENT_TOKEN</string>
    <string name="fb_login_protocol_scheme">fbYOUR_ACTUAL_FACEBOOK_APP_ID</string>
</resources>
```

Facebook Client Token location:
1. Go to [Facebook Developers](https://developers.facebook.com/)
2. Select your app
3. Navigate to **Settings** → **Advanced**
4. Look for **Client Token**

## Testing OAuth

### Test Google Login

```bash
curl -X POST http://localhost:5002/api/auth/oauth/google \
  -H "Content-Type: application/json" \
  -d '{"idToken":"your_valid_google_id_token_here"}'
```

### Test Facebook Login

```bash
curl -X POST http://localhost:5002/api/auth/oauth/facebook \
  -H "Content-Type: application/json" \
  -d '{"accessToken":"your_valid_facebook_access_token_here"}'
```

Both endpoints should return:
- `200 OK` with an JWT token if the token is valid
- `401 Unauthorized` if the token is invalid

## API Endpoints

### OAuth Google Login

- **Endpoint**: `POST /api/auth/oauth/google`
- **Request Body**:
  ```json
  {
    "idToken": "google_id_token_from_client"
  }
  ```
- **Response** (200 OK):
  ```json
  {
    "accessToken": "jwt_token",
    "refreshToken": "refresh_token",
    "user": {
      "id": "...",
      "email": "...",
      "displayName": "..."
    }
  }
  ```

### OAuth Facebook Login

- **Endpoint**: `POST /api/auth/oauth/facebook`
- **Request Body**:
  ```json
  {
    "accessToken": "facebook_access_token_from_client"
  }
  ```
- **Response** (200 OK):
  ```json
  {
    "accessToken": "jwt_token",
    "refreshToken": "refresh_token",
    "user": {
      "id": "...",
      "email": "...",
      "displayName": "..."
    }
  }
  ```

## Troubleshooting

### Issue: "Google Client ID not configured"

**Solution**: Make sure `backend/.env` has `GOOGLE_CLIENT_ID=...` set, then restart auth-service:

```bash
docker compose up -d auth-service --force-recreate
```

### Issue: "Facebook App ID not configured"

**Solution**: Make sure `backend/.env` has `FACEBOOK_APP_ID=...` and `FACEBOOK_APP_SECRET=...` set, then restart:

```bash
docker compose up -d auth-service --force-recreate
```

### Issue: Flutter app can't find Google credentials

**Solution**: Make sure you used `--dart-define-from-file=secrets.json` when running:

```bash
flutter run --dart-define-from-file=secrets.json
```

### Issue: "Invalid token" when testing

**Solution**: You need a valid, fresh token from Google/Facebook. The test token must be:
1. Valid and not expired
2. Issued for the correct app (Client ID/App ID)
3. Not modified or corrupted

## Services Configuration

### Backend Environment Variables (docker-compose)

The auth-service container receives these from `backend/.env`:

```yaml
Authentication__Google__ClientId: ${GOOGLE_CLIENT_ID}
Authentication__Facebook__AppId: ${FACEBOOK_APP_ID}
Authentication__Facebook__AppSecret: ${FACEBOOK_APP_SECRET}
```

### Frontend Configuration

- **Google**: Passed via `GOOGLE_SERVER_CLIENT_ID` from `secrets.json`
- **Facebook**: Configured in Android project via `strings.xml`

## Security Notes

1. **Never commit credentials** to version control:
   - `backend/.env` is in `.gitignore`
   - `frontend/secrets.json` is in `.gitignore`

2. **Use environment-specific credentials**:
   - Development: Use test app credentials
   - Production: Use production app credentials

3. **Rotate secrets regularly** in Facebook/Google dashboards

4. **Use HTTPS in production** for all OAuth flows

## References

- [Google Cloud OAuth 2.0 Setup](https://developers.google.com/identity/protocols/oauth2)
- [Facebook Login Documentation](https://developers.facebook.com/docs/facebook-login/overview)
- [Flutter Google Sign-In Plugin](https://pub.dev/packages/google_sign_in)
- [Flutter Facebook Auth Plugin](https://pub.dev/packages/flutter_facebook_auth)
