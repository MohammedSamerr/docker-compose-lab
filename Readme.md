# docker-compose-lab

This repository is a small docker-compose demo that runs a static proxy frontend (nginx) and a simple auth/demo service (whoami). It's intended as a learning / lab project to demonstrate how to wire an nginx reverse proxy to backend services inside Docker Compose.

Contents
- `proxy/` — static frontend and nginx configuration
  - `index.html` — single-file demo storefront (products, cart and demo auth modal)
  - `nginx.conf` — nginx server block (mounted into the container)
- `docker-compose.yml` — compose file that runs the services
- other service folders (auth, order, delivery, profile) — placeholders for your microservices

Services
- `proxy` (nginx)
  - Serves the static `index.html` from `/usr/share/nginx/html`
  - Proxies requests under `/auth/` to the `auth` service
- `auth` (demo)
  - `traefik/whoami` image (simple HTTP responder) used as a placeholder for an authentication service

How this repo is wired
- The nginx configuration is mounted into the container as a `conf.d` fragment (`/etc/nginx/conf.d/default.conf`) so the container's default layout remains intact.
- The `index.html` is mounted to `/usr/share/nginx/html/index.html`.
- The `auth` service listens on port `80` inside its container; nginx proxies `/auth/` to `http://auth/` (service name resolution provided by Docker Compose network).

Run locally

Prerequisites
- Docker (Engine) and Docker Compose (v2 CLI `docker compose` recommended).

Start the stack:

```bash
# from repository root
docker compose up -d --build
```

Check status and logs:

```bash
docker compose ps
docker logs nginx_proxy --tail 200
docker logs $(docker compose ps -q auth) --tail 100
```

Visit the frontend in your browser:

  http://localhost/

Try the proxied endpoint (whoami service):

  http://localhost/auth/

Notes and troubleshooting
- If you get a 404 at `/auth/`, check the nginx logs (see command above). The proxy location must be present in the active nginx config (mounted into `conf.d`).
- Avoid mounting a full `nginx.conf` that overrides the image defaults unless you know the image expects a full config. Mounting server-block fragments to `conf.d` is the easiest approach.
- If nginx complains about `user` directive or other top-level directives, it usually means a config fragment was placed where the main config is expected. Use `conf.d/default.conf` for server blocks.
- If compose complains about `version` being obsolete, you can safely remove the `version` attribute from `docker-compose.yml` (Compose v2 ignores it with a warning).

Pushing the repo to GitHub

If you want to push this local workspace to the remote repository you gave me (`https://github.com/MohammedSamerr/docker-compose-lab.git`), run the following from the repository root:

```bash
# initialize if there is not already a git repo
if [ ! -d .git ]; then
  git init
fi

# add, commit and push
git add .
git commit -m "Initial commit: docker-compose lab + proxy frontend + nginx config" || true
git branch -M main
git remote remove origin 2>/dev/null || true
git remote add origin https://github.com/MohammedSamerr/docker-compose-lab.git
# push (you may be prompted for credentials or need to set up SSH)
git push -u origin main
```

If the push fails because of authentication, do one of:
- Set up SSH and use an SSH remote: `git remote set-url origin git@github.com:MohammedSamerr/docker-compose-lab.git` then push.
- Use a personal access token (PAT) for HTTPS pushes, or sign in with your GitHub credentials when prompted.

Cleanup and next steps
- Extract `index.html` styles and JS into `proxy/styles.css` and `proxy/app.js` if you want cleaner structure.
- Replace the `whoami` demo with your actual auth service and adjust the upstream port if it listens on another port.
- Add a `Makefile` or shell scripts to make starting/testing easier.

Questions?
If you'd like, I can run the git commands here to attempt the push (you will likely be prompted for credentials). Tell me whether you want me to: (A) run the push now, (B) just print the commands for you to run, or (C) set up SSH remote instead.
