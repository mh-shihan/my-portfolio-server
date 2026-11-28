# Deploying the server (Hostinger VPS + PM2)

`.github/workflows/deploy.yml` runs on every push and pull request:

- **check**: `npm ci` and `node --check index.js`. Runs on every PR and push.
- **deploy**: runs only on pushes to `main`. It SSHes into the VPS and then:
  1. `git reset --hard origin/main` in the server folder
  2. `npm ci --omit=dev`
  3. `pm2 reload <app>` (or `pm2 start` if the app isn't running)
  4. waits until `http://localhost:<port>/` answers

`git reset --hard` only touches tracked files. The VPS `.env` is git-ignored and is kept. **Don't edit tracked files on the VPS**, because the next deploy overwrites them.

The live site calls this server at `https://api.shihandev.com` (nginx on the VPS proxies to `localhost:<port>`). The old Vercel deployment (`vercel.json`) is legacy.

## GitHub settings (Settings → Secrets and variables → Actions)

**Secrets**: `VPS_HOST`, `VPS_USER`, `VPS_PORT` (optional, default 22), `VPS_SSH_KEY`, `VPS_KNOWN_HOSTS`. Use the same values as the frontend repo; see `my-portfolio/DEPLOY.md` for creating the key.

**Variables**

| Name | Value |
| --- | --- |
| `SERVER_APP_DIR` | absolute path of this repo's clone on the VPS, e.g. `/home/<user>/my-portfolio-server` |
| `PM2_APP_NAME` | the name shown in `pm2 list` |
| `SERVER_PORT` | optional, default `4000` (must match `PORT` in the VPS `.env`) |

## One-time VPS setup

1. `SERVER_APP_DIR` must be a git clone. If the code was uploaded by hand, set it up once:
   ```
   git clone https://github.com/mh-shihan/my-portfolio-server.git ~/my-portfolio-server
   cp <old-folder>/.env ~/my-portfolio-server/.env
   ```
   Then point PM2 at it:
   ```
   pm2 delete <old-name>
   cd ~/my-portfolio-server && pm2 start index.js --name <name>
   pm2 save
   ```
2. The SSH user in `VPS_USER` must be the **same user that runs PM2**, because PM2 keeps a separate process list per user.
3. Run `pm2 startup` once and follow the command it prints, so the server comes back after a reboot.
4. `curl` must be installed on the VPS for the health check: `sudo apt install curl`.
