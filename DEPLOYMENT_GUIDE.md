# Deployment guide: Git-backed app on a VPS with CI

This document describes **how a full-stack web project was wired for production**: VPS, reverse proxy, process manager, database, Cloudflare in front, and **GitHub → automatic deploy** over SSH. It is written so a visitor can understand the **stack and workflow** without any project-specific URLs, domains, or secrets.

**Placeholders used everywhere sensitive values belong:**

| Placeholder | Meaning |
|-------------|---------|
| `YOUR_VPS_IP_OR_HOSTNAME` | Server address you SSH into |
| `YOUR_DEPLOY_USER` | Linux user that owns the app directory |
| `YOUR_APP_DIRECTORY` | Path on the server (e.g. `/var/www/your-app`) |
| `YOUR_GITHUB_ORG/YOUR_REPO` | Repository on GitHub |
| `YOUR_SSH_PRIVATE_KEY` | Private key stored **only** in GitHub Actions secrets (full `BEGIN`…`END` block) |
| `YOUR_SSH_PUBLIC_KEY` | Matching public key in `~/.ssh/authorized_keys` on the VPS |
| `YOUR_CLOUDFLARE_ACCOUNT` | Cloudflare dashboard login |
| `YOUR_API_BASE_URL` | Public HTTPS base URL for the API (no need to put the real value in this doc) |
| `YOUR_SMTP_HOST`, `YOUR_SMTP_USER`, `YOUR_GMAIL_APP_PASSWORD` | Mail provider settings (use app passwords for Gmail, not the normal password) |
| `YOUR_MONGODB_URI` | MongoDB connection string |
| `YOUR_PAT` | GitHub personal access token, if the VPS clones over HTTPS |
| `YOUR_TOKEN` | Any other API or bot token |

Never commit real passwords, tokens, or private keys into the repository. Keep production `.env` **only on the server** (or in a secrets manager).

---

## 1. Architecture (high level)

1. **Visitors** → **Cloudflare** (DNS, HTTPS to edge, optional caching/WAF).
2. Cloudflare → **VPS** on port **443** (or 80, then redirect to HTTPS).
3. **Nginx** terminates TLS at the origin (or Cloudflare “Flexible”/“Full” depending on your choice; **Full (strict)** with a valid origin cert is the usual goal).
4. Nginx routes:
   - Frontend (e.g. Next.js) → local Node process (often via PM2).
   - Backend API → local Python/ASGI process (PM2 or similar).
   - **`/uploads/`** (or your static media path) must be **proxied to the backend**, not to Next.js, or uploaded files will 404 or break.
5. **MongoDB** runs on the same VPS or a managed host; the app connects with `YOUR_MONGODB_URI`.

---

## 2. Technology stack (what was used)

| Layer | Technology |
|-------|------------|
| Frontend | Next.js (Node.js), production build served by Node/PM2 behind Nginx |
| Backend | Python (e.g. FastAPI), virtualenv, `pip` + `requirements.txt` |
| Database | MongoDB |
| Process manager | PM2 (restart on deploy, `pm2 save` for persistence) |
| Reverse proxy | Nginx (SSL, `proxy_pass`, `client_max_body_size` for uploads) |
| Edge / DNS | Cloudflare |
| Source control | Git + GitHub |
| CI/CD | GitHub Actions: SSH to VPS and run a deploy shell script |
| Server | Generic Linux VPS (Ubuntu/Debian-style commands) |

---

## 3. VPS baseline

Typical steps (adjust for your distro):

1. Create a sudo user (avoid root for daily use): `YOUR_DEPLOY_USER`.
2. Firewall: allow **22** (SSH), **80**, **443**; deny the rest as appropriate.
3. Install:
   - **Git**
   - **Python 3** + `venv`
   - **Node.js** (LTS, matching your frontend)
   - **Nginx**
   - **MongoDB** (or point to Atlas / another host)
   - **PM2** (`npm install -g pm2`)
4. Clone the repo once on the server:

   ```bash
   sudo mkdir -p YOUR_APP_DIRECTORY
   sudo chown YOUR_DEPLOY_USER:YOUR_DEPLOY_USER YOUR_APP_DIRECTORY
   cd YOUR_APP_DIRECTORY
   git clone https://github.com/YOUR_GITHUB_ORG/YOUR_REPO.git .
   ```

   If the repo is private, use a **deploy key** or HTTPS with `YOUR_PAT` (prefer SSH deploy key with read-only access).

5. Create **`backend/.env`** on the server only (not in Git), including at least:
   - `YOUR_MONGODB_URI`
   - Public URL env vars your code expects (e.g. API/media base URLs — names depend on your codebase)
   - Mail: `YOUR_SMTP_HOST`, `YOUR_SMTP_USER`, `YOUR_GMAIL_APP_PASSWORD` (or provider equivalent)

---

## 4. Nginx (critical patterns)

- **Upstream** to frontend (e.g. `127.0.0.1:PORT_FOR_NEXT`) and backend (e.g. `127.0.0.1:PORT_FOR_API`).
- **`client_max_body_size`** large enough for image/file uploads (e.g. 25m or as needed).
- **Location for uploads**: proxy `/uploads/` (or your chosen path) to the **backend**, not the Next server.
- After editing: `sudo nginx -t` then reload Nginx.

---

## 5. PM2

- Start backend and frontend with PM2 (either `pm2 start` with args or an ecosystem file).
- After deploy: `pm2 restart <name>` for each app, then `pm2 save`.
- Ensure apps bind to **localhost** ports that Nginx expects.

---

## 6. Cloudflare (typical setup)

1. Add the domain to Cloudflare; point **A/AAAA** records to `YOUR_VPS_IP_OR_HOSTNAME`.
2. **Proxy** (orange cloud) if you want Cloudflare features on that hostname.
3. **SSL/TLS** mode: aim for **Full (strict)** with a valid certificate on the origin (Let’s Encrypt via Certbot, or Cloudflare origin cert).
4. If assets look “stale” after deploy, consider **cache rules** or **purge cache** for HTML/JS/CSS — not always required for API-heavy apps.

---

## 7. Git repository hygiene

- **`.gitignore`**: `backend/.env`, `**/node_modules/`, Python caches, local uploads under `static/uploads/` (keep a `.gitkeep` if you want the folder in Git empty).
- If `.env` or real uploads were ever committed, remove them from tracking (`git rm --cached`), rotate secrets, and consider history cleanup if the repo was public.

---

## 8. GitHub Actions: deploy on push to `main`

**Goal:** On every push to `main`, a runner SSHs into the VPS and runs a deploy script.

### 8.1 Repository secrets (GitHub → Settings → Secrets)

| Secret name (example) | Value |
|----------------------|--------|
| `VPS_HOST` | `YOUR_VPS_IP_OR_HOSTNAME` |
| `VPS_USER` | `YOUR_DEPLOY_USER` |
| `VPS_SSH_KEY` | `YOUR_SSH_PRIVATE_KEY` (entire key block) |

### 8.2 Workflow idea

- **Trigger:** `push` to `main` and optional `workflow_dispatch` for manual re-run.
- **Job:** `appleboy/ssh-action` (or equivalent) runs remote commands:

  ```bash
  cd YOUR_APP_DIRECTORY
  chmod +x scripts/deploy_vps.sh
  ./scripts/deploy_vps.sh
  ```

- **Concurrency:** optional `concurrency` group so two deploys do not stomp each other.

### 8.3 SSH access from GitHub to VPS

1. Generate a **dedicated** key pair for CI (do not reuse your personal laptop key).
2. Put **`YOUR_SSH_PUBLIC_KEY`** in `~YOUR_DEPLOY_USER/.ssh/authorized_keys` on the VPS.
3. Put **`YOUR_SSH_PRIVATE_KEY`** in the `VPS_SSH_KEY` secret.

If deploy fails with **permission denied (publickey)**, almost always: wrong user, wrong key in secret, or `authorized_keys` missing the public key.

---

## 9. Deploy script (what it should do)

A typical `scripts/deploy_vps.sh`:

1. `git fetch origin main && git reset --hard origin/main` — server tree matches GitHub `main` (tracked files only; untracked `.env` usually remains).
2. Backend: activate `venv`, `pip install -r requirements.txt`.
3. Frontend: `npm ci` then `npm run build`.
4. `pm2 restart` backend and frontend, `pm2 save`.
5. **Health check:** `curl` local API health endpoint with **retries** (PM2 may need a few seconds after restart).

`npm ci` already gives a **clean** `node_modules` each time; you do not need to manually wipe every cache on every deploy unless debugging.

---

## 10. Issues encountered and how they were addressed

| Symptom | Likely cause | What fixed it |
|---------|--------------|----------------|
| Data “missing” after a config change | `YOUR_MONGODB_URI` pointed at a **different** database or cluster | Confirm URI and database name; restore or migrate data if needed |
| Signup or mail-related requests return **502** with a Cloudflare page | App returned **502** when SMTP failed; edge shows branded error | Return a **4xx** with a clear message when email send fails; log the exception server-side |
| Images/avatars broken in production | Frontend built with wrong API/media base URL; or **Nginx** sent `/uploads` to Next instead of API | Set public URL env vars correctly for prod; **proxy `/uploads/` to backend**; set `client_max_body_size` |
| GitHub Action fails: script not found | VPS repo was behind; `deploy_vps.sh` not on server yet | `git pull` on VPS once, or ensure first clone includes `scripts/` |
| GitHub Action: SSH **publickey** error | `authorized_keys` empty or wrong key/secret | Add CI public key to VPS; store **private** key in `VPS_SSH_KEY` |
| Deploy “succeeds” but health check fails | Race: API not up immediately after `pm2 restart` | Retry loop on `/api/health` (or your endpoint) in the deploy script |
| Local `git push` fails | Auth / network | Use Git Credential Manager, SSH key for GitHub, or `YOUR_PAT` with HTTPS |

---

## 11. Security checklist (public repo)

- [ ] No real tokens or passwords in Git history for public repos; rotate anything ever pasted in chat or screenshots.
- [ ] Production `.env` only on the server; documented in this file as placeholders only.
- [ ] CI SSH key is **deploy-only**, not your personal key.
- [ ] MongoDB not open to `0.0.0.0` without auth and firewall rules.
- [ ] SMTP: use app-specific password / provider token, not the primary mailbox password.

---

## 12. Day-to-day developer flow

1. Change code locally → `git add` (only what you intend) → `git commit` → `git push origin main`.
2. Watch **GitHub → Actions**; fix failures from logs.
3. Optional: manual **Run workflow** only if you need a redeploy without a new commit.

---

## 13. What this document deliberately omits

- No production domain, no public site links, no real IP addresses, and no real credentials — only **your** placeholders when you copy this for your own notes.

---

*End of guide.*
