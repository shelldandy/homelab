# Arcane

Docker/Compose management UI, used here to see which images have updates and apply them with a click.
Upstream: https://github.com/getarcaneapp/arcane · Docs: https://getarcane.app/docs

## Setup

1. Copy `.env.example` to `.env` and fill it in:
   - `PROJECTS_PATH=/home/bowlinedandy/homelab`: the repo checkout on the host. It is mounted
     at the same path inside the container, so every `<service>/docker-compose.yml` shows up as a
     project that matches the already-running stacks, and relative mounts and `.env` files resolve.
   - `PUID` / `PGID`: `1000` / `1000` (check with `id -u` / `id -g`).
   - `ARCANE_ENCRYPTION_KEY`: generate with `openssl rand -hex 32`.

2. Create a GitHub token (optional, but recommended):
   - Without it, release-note lookups use GitHub's unauthenticated limit of 60 requests an hour,
     which ~70 images can exceed.
   - GitHub → Settings → Developer settings → Personal access tokens → Fine-grained tokens
     (https://github.com/settings/personal-access-tokens/new)
   - Name: `arcane-homelab`. Expiration: your choice.
   - Repository access: **Public repositories (read-only)**. Leave all permissions at none.
   - Generate it, copy it (GitHub only shows it once) and set `ARCANE_GITHUB_TOKEN=github_pat_...`

3. Create a Pocket ID OIDC client:
   - Callback URL: `https://arcane.bowline.im/auth/oidc/callback`
   - Put the client ID/secret into `OIDC_CLIENT_ID` / `OIDC_CLIENT_SECRET`
   - Members of the Pocket ID group named by `OIDC_ADMIN_GROUP` get the Arcane admin role.

4. Start:

   ```bash
   make start-arcane
   ```

5. Visit `https://arcane.bowline.im` and sign in with Pocket ID.
   If SSO fails, use `https://arcane.bowline.im/login/backup` with user `arcane` and the password in
   `${CONFIG_PATH}/initial-admin-password`.

## Updating containers

- Arcane checks for updates every hour. They appear on the **Updates** page (Containers / Projects tabs).
- Select rows and click **Update**. Automatic updates are left off on purpose.
- Before updating, check **Release notes** in the row menu, especially for major version bumps. Those
  are the ones most likely to need migration steps.
- Updating a pinned tag rewrites the compose file (or `.env`) in this repo. Commit the change afterwards
  so git stays the source of truth.

## Notes

- Arcane has the Docker socket, so it can control every container on the host. Keep it behind
  Pocket ID and give admin only to the admin group.
