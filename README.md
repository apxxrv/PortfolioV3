# Portfolio v3

An earlier iteration of my personal website built with Next.js and TypeScript. Visit [apoorv.dev](https://apoorv.dev) for the current portfolio.

Run `npm ci` and `npm run dev`, then open http://localhost:3000. The GitHub GraphQL endpoint in `app/api/github/route.ts` uses a server-side `GITHUB_TOKEN`. To test that endpoint, copy `.env.example` to `.env.local`, set the token, and restart the server.

Use `npm run build` to check a production build and `npm start` to preview it locally.
