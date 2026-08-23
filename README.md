# Northpoint Roleplay CAD

Public community CAD for Northpoint Roleplay. Source lives at [freddyfoxyten1/NRP_CAD_test](https://github.com/freddyfoxyten1/NRP_CAD_test). The live site is published with GitHub Pages on a custom domain:

**https://northpointrp.xyz**

GitHub Pages serves the static website. Discord login, member counts, and CAD data come from the API (`nrp-cad-api` on Render), which uses your Discord bot and Supabase Postgres.

**Setup guide:** [`docs/LIVE-SETUP.md`](docs/LIVE-SETUP.md)  
**If the live site 404s:** [`docs/GITHUB-PAGES-SETUP.md`](docs/GITHUB-PAGES-SETUP.md)

The Pages build calls `https://nrp-cad-api.onrender.com`. Deploy the API with:

```bash
# Add RENDER_API_KEY to .env, then:
bun run render:setup
```

Or use [Render Blueprint](https://dashboard.render.com/select-repo?type=blueprint) once, then paste these **environment values** in the Render dashboard (do not put them in git):

- `DATABASE_URL` — Supabase session pooler URI
- `DISCORD_CLIENT_ID` / `DISCORD_CLIENT_SECRET` / `DISCORD_BOT_TOKEN`

In the [Discord Developer Portal](https://discord.com/developers/applications) OAuth2 redirects, add:

- `http://localhost:5173/dojcad/discord-callback`
- `https://northpointrp.xyz/dojcad/discord-callback`

```bash
bun install
bun run preview
```

That starts a **local live-reload test preview** at http://localhost:5173/ — save a file and the browser updates. This preview is only on your machine (or this Cloud Agent). Nothing is committed or pushed to GitHub until you ask.

Cloud Agents also auto-start the same preview from `.cursor/environment.json`.

| Command | What it does |
|---|---|
| `bun run preview` | Live reload of your unpublished files (use this while editing) |
| `bun run preview:edit` | Production-style build preview on port 4173 |
| `bun run dev:live` | Live reload + live Render API data (Supabase) |
| `bun run preview:live` | Local build preview + live Render API data |
| `bun run render:setup` | Create/update Render API + sync secrets from `.env` |
| `bun run render:check` | Probe `https://nrp-cad-api.onrender.com/api/healthz` |
