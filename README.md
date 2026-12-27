# Spotify Playlist Mixer

A React and TypeScript prototype for turning a prompt into a playlist. The client scores tracks against the prompt and listening preferences. A small Express server handles Spotify sign-in.

## Explore the code

| File | What to look for |
| --- | --- |
| [src/App.tsx](src/App.tsx) | Track scoring, mix creation, and the playlist interface |
| [server/index.js](server/index.js) | Spotify authorization and session handling |

## Run locally

Install Node.js and pnpm. From the repository root, start the frontend.

```sh
pnpm install
pnpm dev
```

In a second terminal, start the API server.

```sh
cd server
npm ci
npm start
```

The server defaults to port 3002. To use another address, set `VITE_API_BASE` in the frontend environment.

## Spotify configuration

Set `SPOTIFY_CLIENT_ID`, `SPOTIFY_CLIENT_SECRET`, `SPOTIFY_REDIRECT_URI`, and `FRONTEND_ORIGIN` in the server environment before starting the API. The redirect URI must match the registered callback and end in `/auth/callback`. Keep the client secret on the server.

The interface also shows Apple Music and YouTube Music options. Treat these as interface prototypes. The login flow implemented in this server is for Spotify.

## Check the frontend

Run `pnpm build` for a TypeScript check and production build, or `pnpm lint` to run ESLint.
