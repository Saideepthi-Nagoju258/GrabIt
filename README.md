# Grab It source code

This archive contains the complete Grab It managed website source and a standalone offline version.

## Managed website

The managed website uses React, Vite, Express, tRPC and Drizzle. Install dependencies with `pnpm install`, then run `pnpm dev` from the project root. The managed version is designed for the Manus Webdev environment and uses its server/database configuration.

## Offline version

Open `offline/index.html` directly in a browser. It requires no server, Node.js or external dependencies. It stores demo menu, order and login data in browser localStorage.

Demo logins:

- Student: `student / 1234`
- Owner: `owner / admin123`
