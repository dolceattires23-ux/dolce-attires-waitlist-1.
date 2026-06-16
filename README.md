# Dolce Attires — Pre-Order Landing Page

Luxury pre-order waitlist landing page for Dolce Attires (Est. 2023).
Built with **React 18 + Vite 5**.

## Quick Start

```bash
npm install
npm run dev        # http://localhost:3000
npm run build      # production build → /dist
npm run preview    # preview production build
```

## Deploy to Vercel

```bash
npm i -g vercel
vercel
```

Or connect your GitHub repo at vercel.com — zero config needed.

## Structure

```
dolce-attires/
├── index.html
├── vite.config.js
├── package.json
├── .gitignore
├── public/
│   └── favicon.svg
└── src/
    ├── main.jsx
    └── App.jsx
```

## Customise

All settings in `src/App.jsx`:
- `TALLY_URL` — your Tally form link
- `SIZE_CHARTS` — measurement tables
- CSS variables at top of `GlobalStyles`
