# ULE NETWORK — Managed-cloud MVP

This is a real, runnable starter application for ULE NETWORK. It includes a 100-channel directory, SQLite persistence, a browser-based TV guide/player, HLS playback for authorized feeds, an authenticated admin control room, and playback event logging.

**It is not yet a deployed public streaming service or a signed Android TV APK.** No TV feeds or movie catalog are bundled. The 100 entries are directory records; they start as `RIGHTS_REQUIRED` and cannot play until an administrator supplies an authorized HTTPS feed and a documented rights/provider reference.

## Requirements

- Node.js 20+
- npm
- A managed host that supports Docker or persistent Node services and persistent disk/volume storage

## Run locally

```bash
cp .env.example .env
# Set ADMIN_TOKEN to a long random secret in .env
npm install
npm start
```

Open `http://localhost:3000`.

The database is created automatically at `./data/ule-network.db` and seeded with channels 001–100.

## Admin

Set `ADMIN_TOKEN` in the hosting environment. Open **ADMIN** in the app and enter that token.

To mark a channel LIVE, the admin API requires:
- An HTTPS stream URL supplied by an authorized provider
- A rights/provider reference (for example, a contract or written authorization identifier)

The API rejects `LIVE` without both fields. The public channel API does not expose stream URLs for channels not marked LIVE.

## Managed cloud deployment

1. Create a managed application/service from this repository using the included `Dockerfile`.
2. Set `ADMIN_TOKEN` to a unique long random secret.
3. Set `DATABASE_PATH=/app/data/ule-network.db`.
4. Attach a persistent volume at `/app/data`. SQLite data must not live on ephemeral container storage.
5. Set `PORT` to the port required by your host (the default is 3000).
6. Enable HTTPS and point your domain at the service.
7. Test `/api/health`, channel browsing, admin login, and playback with a provider-approved test stream.

Do not commit `.env`, provider credentials, private keys, or stream tokens to source control. For production scale, move from SQLite to managed PostgreSQL and store video assets in object storage/CDN.

## API

- `GET /api/health`
- `GET /api/categories`
- `GET /api/channels`
- `POST /api/events` — `{ "channelNumber": 91, "event": "play", "detail": "" }`
- `GET /api/admin/channels` — Bearer admin token
- `PUT /api/admin/channels/:number` — Bearer admin token
- `GET /api/admin/summary` — Bearer admin token

## Important next production steps

- Deploy to a managed cloud provider and configure a persistent database.
- Obtain written distribution rights and authorized feed credentials.
- Integrate provider-specific authentication/DRM where required.
- Add PostgreSQL, managed secrets, backups, observability, rate limiting, and admin audit logs.
- Add user identity, subscriptions, billing, parental controls, and device authorization before public paid launch.
- Add a native Android TV client (Media3/ExoPlayer) and compile/sign/test the APK on real onn. hardware.
- Add licensed VOD ingestion, storage, transcoding, CDN delivery, and content metadata.
- Have counsel review broadcast, music, film, privacy, and consumer subscription requirements.

## Security note

The included admin token is a minimal MVP gate, not a complete enterprise identity system. Use a long random token, HTTPS, restricted admin access, and rotate it if exposed. Do not use this MVP as a public paid service until the production hardening steps are completed.
