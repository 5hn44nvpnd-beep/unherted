# UNHEARD

## Deploy

This repository uses a Cloudflare Worker. The Worker serves the restored UNHEARD interface from `worker.js`.

## Owner-only Studio: required Cloudflare setup

The Studio editor is protected by the Worker secret `STUDIO_ADMIN_KEY`. The shared design is stored in Cloudflare KV and served to every visitor.

1. In Cloudflare, create a KV namespace, for example `UNHEARD_SETTINGS`.
2. Open the Worker settings → Bindings → Add → KV Namespace.
   - Variable name: `UNHEARD_SETTINGS`
   - KV namespace: select the namespace you just created.
3. Open Worker settings → Variables and Secrets → Add secret.
   - Name: `STUDIO_ADMIN_KEY`
   - Value: create a long, unique secret. Do not put it in GitHub or share it in chat.
4. Redeploy the Worker after saving the bindings and secret.

After this setup, the Studio button asks for the owner key. Publishing a design saves it to KV, so all visitors receive the same design.

## Current demo limitations

The profile editor and review data are preserved from the previous demo version and currently use browser-local storage / in-memory demo data. They are not yet real multi-user accounts or a production database. Authentication, persistent user profiles, real audio uploads, and playback still need implementation.

When Cloudflare Git integration is connected to this repository, pushes to the `main` branch trigger a production deployment.
