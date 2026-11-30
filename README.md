# RangpurEvent — Community Event Platform

A full-stack community platform for discovering upcoming events and creating, joining, and managing social events in Rangpur. The project uses a Next.js client with a separate Express.js and MongoDB backend.

## Live Site

- **Client:** https://rangpur-event-frontend.vercel.app/

## Key Features

- Browse upcoming community events.
- Create events and edit or delete events you created.
- Join events and view your joined events.
- Sign in with email/password or Google using Better Auth.
- Verify authenticated API requests with JWT.
- Update your profile and switch between light and dark themes.

## Technology Stack

**Frontend**
- Next.js 16, React 19, TypeScript
- Tailwind CSS 4, Shadcn UI
- Better Auth, React Hot Toast

**Backend**
- Node.js, Express.js
- MongoDB
- JWT verification with jose
- CORS, dotenv

## Repositories

- **Client:** https://github.com/Nafsun-baust/rangpur-event-client
- **Server:** https://github.com/Nafsun-baust/rangpur-event

## Run Locally

### Frontend

```bash
git clone https://github.com/Nafsun-baust/rangpur-event-client.git
cd rangpur-event-client
npm install
npm run dev
```

Open http://localhost:3000.

Configure the client environment before running the app. The authentication setup uses `MONGODB_URI`, `BETTER_AUTH_URL`, `GOOGLE_CLIENT_ID`, and `GOOGLE_CLIENT_SECRET`.

### Backend

```bash
git clone https://github.com/Nafsun-baust/rangpur-event.git
cd rangpur-event
npm install
npm start
```

Configure `MONGODB_URI` and `CLIENT_URL` for the API. The server supports an optional `PORT` value.

---
Developed by **MD Nafsun Kabir**.
