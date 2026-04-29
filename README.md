# HydroTrack Backend

This repository contains the backend API for the HydroTrack Water Reminder App.

## Features
- User registration and login with JWT authentication
- Water log CRUD endpoints
- Settings management with daily goal and notification preferences
- Weekly hydration statistics
- Sync endpoint for offline clients
- Push notification subscription endpoints
- MongoDB persistence
- Docker and Docker Compose support

## Environment
Copy `.env.example` to `.env` and configure the values.

Required environment variables:
- `PORT`
- `MONGODB_URI`
- `JWT_SECRET`
- `JWT_EXPIRE`
- `CORS_ORIGIN`
- `VAPID_SUBJECT`
- `VAPID_PUBLIC_KEY`
- `VAPID_PRIVATE_KEY`

## Local development
1. Install dependencies with `npm install`
2. Create `.env` from `.env.example`
3. Start the server:
   - `npm run dev`

## Docker
Build and run with Docker Compose:

```bash
docker compose up --build
```

The API will be available at `http://localhost:3000`.

## API endpoints
- `POST /api/auth/register`
- `POST /api/auth/login`
- `GET /api/auth/me`
- `POST /api/auth/logout`
- `GET /api/water-logs`
- `POST /api/water-logs`
- `PUT /api/water-logs/:id`
- `DELETE /api/water-logs/:id`
- `GET /api/water-logs/weekly/stats`
- `GET /api/settings`
- `PUT /api/settings`
- `PUT /api/settings/daily-goal`
- `POST /api/push/subscribe`
- `POST /api/push/unsubscribe`
- `POST /api/push/send`
- `POST /api/notifications/remind`
- `POST /api/sync`
- `GET /api/sync`

## Notes
If you do not have `npm` installed locally, use Docker Compose to run the app.

## Frontend Push Notification Integration

To integrate push notifications into a React frontend:

1. Copy `frontend/push-client.ts` and `frontend/PushNotificationSetup.tsx` into your React app.
2. Ensure your React app registers `public/service-worker.js` or `public/push-sw.js`.
3. Set `REACT_APP_API_URL` and `REACT_APP_VAPID_PUBLIC_KEY` in your `.env`.
4. Use the `PushNotificationSetup` component in your settings or profile screen.

Sample API usage:
- Subscribe: `POST /api/push/subscribe`
- Unsubscribe: `POST /api/push/unsubscribe`
- Send test notification: `POST /api/push/send`

### React sample integration

```tsx
import React from 'react';
import { PushNotificationSetup } from './PushNotificationSetup';

export const NotificationPage: React.FC = () => {
  return (
    <div>
      <h1>Notifications</h1>
      <PushNotificationSetup />
    </div>
  );
};
```

### Service worker requirements

- Register the service worker from your app startup.
- Ensure `navigator.serviceWorker.register('/service-worker.js')` or `/push-sw.js` is available.
- Use HTTPS in production or `localhost` during development.
