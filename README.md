# KokoroGo（心GO）

AI-powered passion discovery & venture platform for girls aged 12-16.

**好きを見つけて、未来をつくろう。** Find your spark. Build your future.

## Setup

1. Push this repo to GitHub
2. Connect to Vercel
3. Add your custom domain in Vercel settings

## Structure

```
kokorogo-site/
├── public/
│   └── index.html      # Landing page (waitlist form posts to Google Sheets via Apps Script)
├── api/
│   └── auth.js          # Vercel serverless function for the password gate
├── middleware.js        # Edge middleware — password-protects the site (excludes /api)
├── vercel.json          # Vercel configuration
├── package.json
└── .gitignore
```

## Waitlist

Waitlist signups are sent from the landing page form to a **Google Sheet** via a Google
Apps Script web app (the endpoint URL lives in `public/index.html`). No database or
server-side env vars are required for signups.

## Deployment

This is a static site with a serverless auth endpoint, deployed on Vercel.

Built with heart in Hawaii & Japan.
