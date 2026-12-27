# Auth Journey: Learning Authentication from Scratch

A step-by-step project building authentication from zero,
breaking it intentionally, and fixing it.

## Current Step
Step 3: Session-based authentication (HMAC-signed)

## How to Run
```bash
cd backend
npm install
cp .env.example .env
npm run dev
```

## Testing
See JOURNEY.md for curl commands

On this branch the backend runs on port 5001, so use `localhost:5001` instead of `localhost:3000` in those commands.

## What You'll Learn
- HTTP statelessness
- Session management
- JWT tokens
- XSS and CSRF attacks
- Cookie security
- Token refresh strategies

## Project Structure
- backend/: Node.js/Express backend
- frontend/: Next.js frontend (coming soon)