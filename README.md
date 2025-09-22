# Pokémon Market Tracker

This is a ready-to-deploy React project that shows Pokémon card prices with charts, top gainers, filters, portfolio, and more.

## Setup
1. Copy `.env.example` to `.env` and add your API key.
2. Install dependencies:
   npm install
3. Run locally:
   npm start

## Deployment (Vercel)
1. Push this repo to GitHub.
2. Sign in to Vercel and import the repo.
3. Set environment variables in Vercel (REACT_APP_POKEPRICE_API_KEY & REACT_APP_POKEPRICE_BASE).
4. Deploy — Vercel will give you a URL.

Notes:
- Replace API usage if you want to use another provider.
- Be mindful of API rate limits. Add caching or server-side proxy for heavy usage.
