# Nick Solar

A tiny Express server that serves the static site in `public/` and exposes a `/see` route that returns the homepage.

## Requirements

- Node.js 18+ (ESM enabled)

## Setup

Install dependencies:

```bash
npm install
```

## Run

Start the server:

```bash
node server.js
```

Then open:

- http://localhost:3000
- http://localhost:3000/see

## Project structure

```
.
├── public/
│   ├── index.html
│   └── styles.css
├── package.json
└── server.js
```

## Notes

- The project uses ES modules (`"type": "module"`).
- Static assets are served from `public/`.
