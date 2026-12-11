# MX Trends

A virtual clothing try-on web application with a React client and Express server.

## Stack

- React, TypeScript, and Vite
- Express and Node.js
- Tailwind CSS
- In-memory application storage

## Infrastructure

The application builds both the Vite frontend and the bundled Node server with `npm run build`, then starts with `npm run start`.

The earlier CodeSandbox URL is not listed as canonical hosting because that deployment is not owned by the intended ahilxdesigns account. A new provider deployment should be created under ahilxdesigns before a homepage is added back.

## Local development

```bash
npm install
npm run dev
```

Production uses the platform-provided `PORT` and should bind through `HOST=0.0.0.0` in the hosting environment.