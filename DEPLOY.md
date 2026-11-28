# Deploying the server (Hostinger VPS + PM2)

`.github/workflows/deploy.yml` follows the same pattern as the Next.js app on this VPS: `appleboy/ssh-action` SSHes in and runs the deploy script there.

- **check**: `npm ci` and `node --check index.js`. Runs on every PR and every push to `main`.
- **deploy**: runs on every push to `main`, or manually from the Actions tab. The script:
  1. loads nvm
  2. runs `git fetch` and `git merge --ff-only origin/main` in the server folder
  3. runs `npm ci --omit=dev`
  4. runs `pm2 reload` (or `pm2 start` the first time), then `pm2 save`
  5. waits until `http://localhost:<port>/` answers, or fails with the PM2 logs

The live site calls this server at `https://api.shihandev.com`; nginx on the VPS proxies it to `localhost:<port>`. The old Vercel deployment (`vercel.json`) is legacy.

## GitHub settings (Settings → Secrets and variables → Actions)

**Secrets**: use the same values as your Next.js project.

| Name | Value |
| --- | --- |
| `VPS_HOST` | VPS IP or hostname |
| `VPS_USER` | SSH user (the same user that runs PM2) |
| `VPS_SSH_KEY` | private SSH key |
| `VPS_PORT` | optional, default 22 |

**Variables** (secrets with the same names also work)

| Name | Value |
| --- | --- |
| `SERVER_APP_DIR` | absolute path of this repo's clone on the VPS, e.g. `/usr/src/my-portfolio-server` |
| `PM2_APP_NAME` | the name shown in `pm2 list` |
| `SERVER_PORT` | optional, default `4000` (must match `PORT` in the VPS `.env`) |

## One-time VPS setup

1. `SERVER_APP_DIR` must be a git clone with its `.env` inside it:
   ```
   git clone https://github.com/mh-shihan/my-portfolio-server.git /usr/src/my-portfolio-server
   cp <old-folder>/.env /usr/src/my-portfolio-server/.env
   ```
2. If PM2 currently runs the server from a different folder, re-point it:
   ```
   pm2 delete <old-name>
   cd /usr/src/my-portfolio-server && pm2 start index.js --name <name>
   pm2 save
   ```
3. Don't edit tracked files on the VPS. If you do, `git merge --ff-only` will fail on the next deploy. The `.env` file is git-ignored, so it's fine.
4. `curl` must be installed for the health check: `sudo apt install curl`.
