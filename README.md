# Deploying a Dockerised Service to a VPS via GitHub Actions

This document captures the full end-to-end pattern used by this repo so it
can be reused for other projects. The shape is:

- **Push to `main`** → GitHub Actions builds Docker images and pushes them to
  **GHCR** as `:latest`.
- **GH Actions then SSHes into the VPS** → it runs `git pull origin main`
  inside an existing repo clone, runs `docker compose pull`, then
  `docker compose up -d` against a *production* compose file.
- **A host-level systemd nginx** terminates TLS and routes traffic to the
  containerised services on `127.0.0.1:<port>`.
- **Quickwork webhook** is pinged on success or real failure (cancelled
  runs are silent).

## Architecture at a glance

```
                           ┌────────────────────────────────────────┐
       Browser ── HTTPS ──►│    Host systemd nginx (TLS)            │
                           │  • / → http://127.0.0.1:3000           │
                           │  • /api/   → http://127.0.0.1:5000     │
                           │  • /health → http://127.0.0.1:5000/... │
                           └──────────────┬─────────────────────────┘
                                          │ proxies to docker
                                          ▼
                           ┌────────────────────────────────────────┐
                           │ docker compose -f docker-compose.prod  │
                           │   • frontend  (nginx static)  :3000    │
                           │   • api       (gunicorn)      :5000    │
                           └────────────────────────────────────────┘
                                          ▲
                                          │ docker compose pull
                           ┌────────────────────────────────────────┐
                           │ GHCR — images pushed by CI as :latest  │
                           └────────────────────────────────────────┘
                                          ▲
                                          │ docker buildx push
                           ┌────────────────────────────────────────┐
                           │ GitHub Actions (build + ssh deploy)    │
                           └────────────────────────────────────────┘
```

Local dev uses a separate compose file that *builds* images instead of
pulling them.

## Repo file layout (the deployment-relevant bits)

```
.
├── Dockerfile                       # backend image
├── frontend/
│   ├── Dockerfile                   # frontend image
│   ├── nginx.conf.template          # envsubst template (BACKEND_URL)
│   └── ... static assets
├── docker-compose.yaml              # LOCAL: build: from source
├── docker-compose.prod.yaml         # PROD: image: from GHCR :latest
├── .env.example                     # template for VPS .env
└── .github/workflows/
    └── deploy-prod.yaml             # the workflow
```

## 1. The two compose files

### Local (`docker-compose.yaml`)

Builds from source, mounts host paths, useful for development.

```yaml
services:
  evaluator-api:
    build: .
    ports:
      - "5000:5000"
    env_file: [.env]
    # ... healthcheck etc.

  frontend:
    image: nginx:1.27-alpine
    ports:
      - "3000:80"
    volumes:
      - ./frontend:/usr/share/nginx/html:ro
      - ./frontend/nginx.conf.template:/etc/nginx/templates/default.conf.template:ro
    environment:
      - BACKEND_URL=${BACKEND_URL:-http://evaluator-api:5000}
```

### Production (`docker-compose.prod.yaml`)

Pulls pre-built `:latest` images from GHCR, binds ports to localhost only
(host nginx fronts everything).

```yaml
services:
  evaluator-api:
    image: ${GHCR_REPO}-api:latest
    pull_policy: always
    restart: unless-stopped
    ports:
      - "127.0.0.1:5000:5000"
    env_file: [.env]
    environment:
      - FLASK_ENV=production

  frontend:
    image: ${GHCR_REPO}-frontend:latest
    pull_policy: always
    restart: unless-stopped
    ports:
      - "127.0.0.1:3000:80"
    environment:
      - BACKEND_URL=${BACKEND_URL:-http://evaluator-api:5000}
    depends_on:
      - evaluator-api
```

`GHCR_REPO` is set in the VPS's `.env`, e.g.:

```
GHCR_REPO=ghcr.io/<org>/<repo>
```

The workflow appends `-api` and `-frontend` to it for the two image names.

## 2. The frontend Dockerfile

Bake the static files and the nginx config template into the image so the
prod container is self-contained (no host volume mounts in prod).

```dockerfile
FROM nginx:1.27-alpine

COPY index.html styles.css app.js /usr/share/nginx/html/
COPY nginx.conf.template /etc/nginx/templates/default.conf.template

EXPOSE 80
```

The official nginx image runs `envsubst` on every file in
`/etc/nginx/templates/*.template` at startup, so `${BACKEND_URL}` inside the
template is replaced from the container's environment.

## 3. The host nginx config (systemd)

`/etc/nginx/sites-available/<service>`:

```nginx
server {
    listen 443 ssl http2;
    server_name <your-domain>;

    ssl_certificate     /etc/letsencrypt/live/<domain>/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/<domain>/privkey.pem;

    client_max_body_size 30m;     # match MAX_CONTENT_LENGTH_MB

    location = /health {
        proxy_pass http://127.0.0.1:5000/health;
        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location /api/ {
        proxy_pass http://127.0.0.1:5000;
        proxy_http_version 1.1;
        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        # LLM calls can take 20-30s; let the request finish.
        proxy_request_buffering off;
        proxy_buffering         off;
        proxy_read_timeout      180s;
        proxy_send_timeout      180s;
    }

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;
        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}

# Plus a port-80 server block redirecting to HTTPS.
```

Notes:

- Use `127.0.0.1` consistently (avoids IPv6 fall-through and DNS quirks).
- `client_max_body_size` must be at least the largest multipart upload your
  API accepts.
- The compose file binds `127.0.0.1:<port>:<port>`, so nothing is reachable
  from outside without going through host nginx.

## 4. VPS one-time setup

1. **Install** docker engine + docker-compose plugin.
2. **Create a deploy user** (e.g. `deploy`), add to the `docker` group.
3. **Clone the repo** at the path you'll use for `VPS_DEPLOY_DIR`:

   ```bash
   sudo mkdir -p /opt/<service> && sudo chown deploy:deploy /opt/<service>
   sudo -u deploy git clone https://github.com/<org>/<repo>.git /opt/<service>
   ```

4. **Create `.env`** at the same level as `docker-compose.prod.yaml`:

   ```
   GHCR_REPO=ghcr.io/<org>/<repo>
   API_KEY=...
   # ... all your runtime secrets
   ```

5. **Generate a deploy SSH key** *on the VPS as the deploy user*:

   ```bash
   ssh-keygen -t ed25519 -f ~/.ssh/gha_deploy -N "" -C "github-actions deploy"
   cat ~/.ssh/gha_deploy.pub >> ~/.ssh/authorized_keys
   chmod 600 ~/.ssh/authorized_keys
   ```

   The contents of `~/.ssh/gha_deploy` (the **private** half) go into the
   `VPS_SSH_KEY` repo secret in step 5.

6. **`docker login ghcr.io`** as the deploy user, with a PAT
   (`read:packages`):

   ```bash
   echo "<PAT>" | docker login ghcr.io -u <github-user> --password-stdin
   ```

   Or skip this entirely by making the GHCR packages **Public**
   (Repo → Packages → Package settings → Change visibility).

## 5. GitHub repo setup

### Secrets

| Name              | Used by                            |
|-------------------|------------------------------------|
| `VPS_HOST`        | SSH connect                        |
| `VPS_USER`        | SSH connect                        |
| `VPS_SSH_KEY`     | SSH connect (private OpenSSH key)  |
| `VPS_SSH_PORT`    | SSH connect (optional, default 22) |
| `VPS_DEPLOY_DIR`  | Where to `cd` on the VPS           |
| `QW_WEBHOOK_NOTIFICATION_TOKEN` | Quickwork webhook auth |

If your GHCR packages are private and the VPS isn't logged in:

| Name                | Used by                  |
|---------------------|--------------------------|
| `GHCR_PULL_USER`    | `docker login` on VPS    |
| `GHCR_PULL_TOKEN`   | `docker login` on VPS    |

But the simpler model is: log the VPS in **once**, drop these secrets.

### Workflow permissions

The build job needs to write to GHCR. Inside the job:

```yaml
permissions:
  contents: read
  packages: write
```

That gives `secrets.GITHUB_TOKEN` the right scope automatically — no PAT
needed for the *push* side.

## 6. The workflow

`.github/workflows/deploy-prod.yaml`:

```yaml
name: Deploy to production

on:
  push:
    branches: [main]
  workflow_dispatch:

# Cancel any in-flight deploy when a newer commit lands.
concurrency:
  group: deploy-prod
  cancel-in-progress: true

env:
  REGISTRY: ghcr.io
  QW_WEBHOOK_URL: https://automation.quickwork.co/.../<your-id>

jobs:
  build-and-push:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
    outputs:
      ghcr-repo: ${{ steps.meta.outputs.ghcr-repo }}
    steps:
      - uses: actions/checkout@v4
      - uses: docker/setup-buildx-action@v3
      - uses: docker/login-action@v3
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - id: meta
        run: |
          REPO_LOWER=$(echo "${{ github.repository }}" | tr '[:upper:]' '[:lower:]')
          echo "ghcr-repo=${{ env.REGISTRY }}/${REPO_LOWER}" >> "$GITHUB_OUTPUT"

      - uses: docker/build-push-action@v5
        with:
          context: .
          file: Dockerfile
          push: true
          tags: ${{ steps.meta.outputs.ghcr-repo }}-api:latest
          cache-from: type=gha,scope=api
          cache-to: type=gha,mode=max,scope=api

      - uses: docker/build-push-action@v5
        with:
          context: ./frontend
          file: ./frontend/Dockerfile
          push: true
          tags: ${{ steps.meta.outputs.ghcr-repo }}-frontend:latest
          cache-from: type=gha,scope=frontend
          cache-to: type=gha,mode=max,scope=frontend

  deploy:
    needs: build-and-push
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: appleboy/ssh-action@v1.0.3
        with:
          host:     ${{ secrets.VPS_HOST }}
          username: ${{ secrets.VPS_USER }}
          key:      ${{ secrets.VPS_SSH_KEY }}
          port:     ${{ secrets.VPS_SSH_PORT || 22 }}
          script: |
            set -euo pipefail
            cd "${{ secrets.VPS_DEPLOY_DIR }}"
            git stash
            git pull origin main
            docker compose -f docker-compose.prod.yaml pull
            docker compose -f docker-compose.prod.yaml up -d --remove-orphans
            docker image prune -af

  notify:
    needs: [build-and-push, deploy]
    if: always()
    runs-on: ubuntu-latest
    steps:
      - name: success
        if: needs.build-and-push.result == 'success' && needs.deploy.result == 'success'
        run: |
          curl -sS --fail-with-body --retry 2 --max-time 15 \
            -X POST "$QW_WEBHOOK_URL" \
            -H "x-auth-token-qw: ${{ secrets.QW_WEBHOOK_NOTIFICATION_TOKEN }}" \
            -H "Content-Type: application/json" \
            -d '{"message": "<service> deployed to production successfully!"}'
      - name: failure
        # Only real failures — cancelled / skipped runs are silent.
        if: needs.build-and-push.result == 'failure' || needs.deploy.result == 'failure'
        run: |
          curl -sS --fail-with-body --retry 2 --max-time 15 \
            -X POST "$QW_WEBHOOK_URL" \
            -H "x-auth-token-qw: ${{ secrets.QW_WEBHOOK_NOTIFICATION_TOKEN }}" \
            -H "Content-Type: application/json" \
            -d '{"message": "Error while deploying <service> to production!"}'
```

Key design choices and why:

- **`concurrency: cancel-in-progress: true`** — when a newer commit lands,
  the older deploy run is killed. Prevents the "older code overwrites
  `:latest` because it finished pushing later" race.
- **`if` conditions on notify** — `result == 'failure'` (not `!= 'success'`)
  so cancelled or skipped jobs don't ping the webhook with spurious errors.
- **`git stash` before `git pull`** — defensive against accidental local
  edits on the VPS; `stash` is a no-op when the tree is clean.
- **`pull_policy: always`** in the prod compose — even a manual
  `docker compose up -d` re-checks GHCR for a newer `:latest`.
- **GHCR cache via `gha` scope** — separate scopes per image so they don't
  fight each other for the cache slot.

## 7. First deploy checklist

```
[ ] Repo settings → Actions → "Read and write permissions" or
    confirm permissions: packages: write in workflow
[ ] Secrets: VPS_HOST, VPS_USER, VPS_SSH_KEY, VPS_SSH_PORT (opt),
    VPS_DEPLOY_DIR, QW_WEBHOOK_NOTIFICATION_TOKEN
[ ] VPS: deploy user in docker group, repo cloned at VPS_DEPLOY_DIR,
    .env present (GHCR_REPO + runtime secrets)
[ ] VPS: ssh-keygen + authorized_keys with the deploy public key
[ ] VPS: docker login ghcr.io (or make packages public)
[ ] Host nginx: server block deployed, sudo nginx -t && reload
```

Push to `main` and watch the Actions tab. First run is slow (no cache),
subsequent runs land in 1–3 minutes.

## 8. Common pitfalls

- **403 from GHCR pull.** The PAT identity isn't on the package's allow-list.
  Either grant it Read in *Package settings → Manage permissions*, or change
  visibility to Public.
- **`cd: ***: No such file or directory`.** The masked secret is a tilde-
  expanded path like `~/foo`. Bash inside double-quotes doesn't expand `~`.
  Use absolute paths in `VPS_DEPLOY_DIR`.
- **SSH handshake "no supported methods remain".** Wrong key type or wrong
  user. The CI must hold the **private** key whose **public** counterpart is
  in `authorized_keys` of `VPS_USER`.
- **`localhost` vs `127.0.0.1` in nginx.** Mixed usage causes IPv6 fall-
  through retries. Pick one (prefer `127.0.0.1`).
- **Spurious "deploy failed" webhook.** Means the failure step's `if:` is
  too broad — should be `== 'failure'`, not `!= 'success'`.
- **VPS got the new compose but old image.** `pull_policy: always` is
  missing in the prod compose, or the SSH script forgot the
  `docker compose pull` line.
- **Two deploys racing each other.** Forgot the `concurrency:` block.

## 9. Rolling back

With `:latest`-only tagging, the simplest rollback is to revert the bad
commit on `main` and let CI re-deploy. If you need faster recovery, switch
to dual tags (`:latest` + `:<sha>`) and bump an `IMAGE_TAG` variable in the
prod `.env` to a previous SHA, then `docker compose -f ... up -d`.

## 10. Adapting this for a different project

Find-and-replace:

- `<service>` → your service name
- `internship-evaluator-api` / `evaluator-api` → your service slug
- Image suffixes (`-api`, `-frontend`) — drop the second one if you don't
  ship a separate frontend image.
- Ports `5000` and `3000` — pick whatever your service uses.
- `MAX_CONTENT_LENGTH_MB` and `client_max_body_size` — match your upload
  needs.
- LLM-specific env vars (`OPENAI_API_KEY`, `ALAN_*`) — replace with your
  service's runtime config.

The CI workflow itself, the host nginx pattern, and the two-compose-files
split are reusable as-is.
