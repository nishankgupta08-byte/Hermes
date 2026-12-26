---
name: ship-web-games
description: Package, deploy, and verify a playable Three.js or web game. Use for release builds, asset delivery, private/public deployment, production smoke tests, browser proof, release notes, rollback readiness, and cleanup of temporary QA resources.
---

# Ship Web Games

Release only a verified commit and prove the deployed game, not merely the local build.

## Local development

Serve the game locally before any release step so it can be played and verified in a real browser.

- Run `python3 -m http.server <port> --directory <game-dir>` from the game directory.
- Open `http://localhost:<port>` in the browser and confirm load, first input, and core interaction.
- Leave the dev server running while you create the public exposure; do not kill it until QA is done.

## Public exposure via Cloudflare Tunnel

Use Cloudflare Tunnel (`cloudflared`) to expose a locally running game on a public URL without a Cloudflare account.

- Install `cloudflared` if missing (e.g. `~/.local/bin/cloudflared` if `sudo` is unavailable).
- Run `cloudflared tunnel --url http://localhost:<port>`.
- Capture the generated `trycloudflare.com` URL from the output; this is the public link to share and test.
- Account-less tunnels have no uptime guarantee — treat them as ephemeral QA links, not production hosting.

## Release sequence

1. Confirm the exact integration commit and preserve unrelated work.
2. Run focused tests, lint/type checks, production build, and diff checks.
3. Package and deploy the exact validated commit (or expose locally via Cloudflare Tunnel for quick QA).
4. Poll deployment status and open the production game in the repository-approved browser.

## Production proof

Verify load, first input, one combat or core interaction, assets, save/settings if applicable, responsive view, console health, and representative performance. Report the deployed state separately from local readiness. When using a Cloudflare Tunnel URL, confirm the game loads and is playable through that public link, not just localhost.

## Finish cleanly

Record release evidence and rollback target. Close temporary dev servers, benchmarks, and QA tabs once no longer needed; do not terminate resources owned by another active task. Stop the `cloudflared` tunnel process when the QA link is no longer needed.