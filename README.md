# immich-compose

Self-hosted [Immich](https://immich.app) as a **private photo/video frontend**, deployed
git-ops style (GitHub Actions → `deploy` branch → Portainer webhook), behind **Traefik**
and protected by your **oauth2-proxy** layer.

The twist in this setup: the actual videos live **elsewhere** (Google Drive / Yandex Disk,
mounted with `rclone`). Immich indexes them **in place** as a read-only *External Library*
rather than owning the storage. Immich's own managed library, thumbnails, and ML model
cache live on local / external disk.

---

## Architecture

```
                         ┌──────────── Traefik (websecure / TLS) ────────────┐
  immich.yourdomain.com  │                                                   │
  ──────────────────────►│  router immich-api    /api*    ──┐  (no auth)     │
                         │  router immich-share  /share*  ──┤                │
                         │  router immich-web    /*       ──┤  forward-auth ──┼──► oauth2-proxy
                         └───────────────────────────────────┼───────────────┘     (your stack)
                                                              ▼
                                                       immich-server :2283
                                                        │   │        │
                                          internal net  │   │        │
                                  ┌───────────────┐ ┌───┘   │        └────────────┐
                                  ▼               ▼         ▼                     ▼
                              database(pg)     redis     immich-machine-learning  (reads)
                                                          model-cache on ext disk  │
                                                                                   ▼
   host: rclone mount  /mnt/clouddrive  ──(ro bind)──►  /mnt/media  ◄── External Library
   (GDrive / Yandex, you manage it)
```

Three Traefik routers share one backend so that **auth applies only where it should**:

| Router          | Matches            | Auth            | Why                                                        |
| --------------- | ------------------ | --------------- | ---------------------------------------------------------- |
| `immich-api`    | `/api*`, `/.well-known*` | **none**  | Mobile app, the web SPA, share API, OIDC mobile redirect, websocket, and mobile server-discovery (`/.well-known/immich`). Protected by Immich's *own* auth (token/session). |
| `immich-share`  | `/share*`          | **none**        | Public share links must be reachable without your SSO.     |
| `immich-web`    | everything else    | **forward-auth**| The web UI shell — guarded by your oauth2-proxy + auth-errors. |

> **What protects what.** Immich's data API (`/api`) is guarded by **Immich's own auth**
> (now your IdP, via OIDC). The oauth2-proxy `forward-auth` is a second gate on the **web
> UI entry**. This is the trade-off you chose ("+ Immich OIDC for mobile"): the mobile app
> and share links keep working *because* `/api` and `/share` bypass the proxy. If you'd
> rather have the proxy guard literally everything (no mobile, no shares), delete the two
> public routers and the carve-out — then everything sits behind forward-auth.

---

## Prerequisites

- **Traefik** stack running, exposing the `${TRAEFIK_NETWORK_NAME}` (default `traefik_default`)
  external network and a cert resolver (default `myresolver`). See `../traefik-compose`.
- **oauth2-proxy** stack running and exposing the `forward-auth@docker` and `auth-errors@docker`
  middlewares. See `../oauth2-proxy-compose`.
- An **OIDC provider** (your Authentik / Pocket-ID / Ory). You'll register an Immich client there.
- **DNS** `immich.yourdomain.com` → your server.
- **rclone** configured on the host, mounting your cloud storage to a stable mountpoint
  (you manage this — see "External Library" below).
- An **external disk** mounted for the ML model cache (you mentioned you have one).

---

## Quick start

```bash
cp .env.example .env
$EDITOR .env          # set IMMICH_HOST, DB_PASSWORD, paths, TZ, network name

# Create the host directories referenced by .env BEFORE first deploy:
mkdir -p ./library ./postgres                 # or your absolute paths
mkdir -p /mnt/models/immich                    # MODEL_CACHE_LOCATION (external disk)
mkdir -p /mnt/clouddrive                       # EXTERNAL_MEDIA_LOCATION (rclone target)

docker compose up -d
```

Then open `https://immich.yourdomain.com` — you'll first hit your oauth2-proxy login,
then Immich's own first-run screen.

### First-run admin (do this before turning on OIDC)

1. After the stack is up, the **first account you register** in Immich becomes the **admin**.
   Register it with an email + password at the Immich screen.
2. Configure OIDC (next section) while logged in as that admin.
3. (Optional) once OIDC works, disable password login to force SSO — see below.

> Chicken-and-egg note: you need a password admin to *configure* OIDC, so don't disable
> password login until OIDC is verified working.

---

## External Library (your cloud videos)

Immich does **not** stream from the cloud on demand the way a file browser would — it
**indexes media in place** from a mounted folder, then generates and caches thumbnails
locally. So the flow is:

```
rclone mount (host)  →  /mnt/clouddrive  →  (ro bind)  →  /mnt/media  →  Immich External Library
```

**You own the rclone mount.** This repo only provides the read-only bind slot
(`EXTERNAL_MEDIA_LOCATION` → `/mnt/media`). A typical host-side mount:

```bash
# Example only — tune to your remote and hardware.
rclone mount gdrive:Family/Videos /mnt/clouddrive \
  --allow-other \
  --read-only \
  --vfs-cache-mode full \
  --vfs-cache-max-size 50G \
  --dir-cache-time 12h \
  --poll-interval 1m
```

Run it under **systemd** (or a `@reboot` supervisor) so it survives reboots. The compose
bind uses `rslave` propagation, so if rclone re-mounts on the host the container sees it;
if you ever change that, restart `immich_server`.

**Register it in Immich:** *Administration → Libraries → Create External Library* (assign to
your user), set the **import path** to `/mnt/media`, then **Scan**.

### Expectations & cost (read this)

- **First scan is heavy.** Immich reads each file once to extract metadata and build
  thumbnails — that pulls bytes through rclone. Mind provider **egress / API quotas**
  (Google Drive has a daily download cap; Yandex throttles). Scan in batches if large.
- **Playback streams from the cloud** through rclone every time. A generous
  `--vfs-cache-mode full` + cache size helps a lot. Browsing thumbnails is cheap (local).
- **External libraries are read-only** in Immich — exactly right for "frontend to videos
  hosted elsewhere." Nothing gets written back to your remote.
- **Transcoding**: by default Immich may transcode some videos (reads the whole file from
  cloud). If bandwidth is precious, set *Admin → Settings → Video Transcoding → Transcode
  policy* to **"Don't transcode"** so originals are served directly. Trade-off: some codecs
  won't play in-browser.

---

## OIDC (Immich native single sign-on)

> **Configured in the Immich admin UI — not via Portainer env vars.** Immich removed
> env-based OAuth config; OIDC settings live in the database (which persists in the
> `postgres` volume), so they survive redeploys and need **no host files**. That's the
> right fit for a Portainer-managed stack.

*Administration → Settings → Authentication → OAuth*. Fill in:

| Field                    | Value                                                                 |
| ------------------------ | --------------------------------------------------------------------- |
| Issuer URL               | `https://idp.yourdomain.com/application/o/immich/.well-known/openid-configuration` |
| Client ID / Secret       | from the client you create at the IdP                                 |
| Scope                    | `openid email profile`                                                |
| Storage Label Claim      | `preferred_username` (optional)                                       |
| Auto Register            | on (auto-creates users on first SSO login)                            |
| Mobile Redirect Override | **on** — needed when your IdP rejects custom URL schemes              |

> Want it fully declarative instead? Immich supports a config file (`IMMICH_CONFIG_FILE`),
> but since the file isn't delivered to the Portainer host you'd have to bake it into a
> custom image — and that means handling the OIDC client secret inside the image. Not worth
> it here; the admin UI is the clean path.

### Register the client at your IdP

Add these **redirect URIs** to the Immich OAuth client (exact, verbatim):

```
https://immich.yourdomain.com/auth/login
https://immich.yourdomain.com/user-settings
https://immich.yourdomain.com/api/oauth/mobile-redirect      # mobile override
app.immich:///oauth-callback                                  # REQUIRED for iOS/Android
```

### Disabling password login (optional, after OIDC works)

*Settings → Authentication → Password Login → off*. Now everyone authenticates via your IdP
on both web and mobile. (Keep a recovery plan — e.g. re-enable via the config file or DB.)

### The two-login nuance on web

Because the web UI sits behind **both** oauth2-proxy *and* Immich's own login, a fresh web
visitor authenticates twice: once to oauth2-proxy (gate), once to Immich (app session). The
second is usually a silent redirect if your IdP session is still valid. The **mobile app**
hits only `/api`, so it sees a single OIDC login. If the double prompt annoys you, drop the
`immich-web` forward-auth middleware and rely on Immich OIDC alone.

---

## Deployment (git-ops)

Same pattern as the other `*-compose` stacks:

1. **Portainer** → *Stacks* → *Add stack* → *Repository*, point at this repo, branch `deploy`,
   compose path `docker-compose.yml`. Define every variable from `.env.example` in
   **Portainer's stack environment-variables UI** — there is no `.env` file on the host;
   the compose interpolates `${VAR}` from those, and the immich containers receive their
   runtime config through the explicit `environment:` blocks.
2. Copy the stack's **redeploy webhook** URL into the GitHub repo secret
   `PORTAINER_REDEPLOY_HOOK`.
3. Push to `master` → the `Deploy Immich Stack` workflow force-updates the `deploy` branch and
   pings the webhook → Portainer re-pulls and redeploys.

> All config (incl. secrets like `DB_PASSWORD`) is supplied via Portainer stack variables.
> OIDC is set once in the Immich admin UI and persists in the `postgres` volume — nothing
> secret is ever committed or placed on the host as a file.

---

## Updating

- Bump `IMMICH_VERSION` in `.env` (pin to a tag like `v2.1.0` for predictable upgrades; avoid
  blind `release` in production). **Read the [Immich release notes](https://github.com/immich-app/immich/releases)**
  for breaking changes before major bumps — and **back up the DB first** (see below).
- redis/postgres images are pinned by digest in `docker-compose.yml`; update deliberately.

---

## Backups

What's precious and how to protect it:

- **Postgres DB** (`DB_DATA_LOCATION`) — *the* critical piece: albums, faces, metadata,
  external-library index. Dump regularly:
  ```bash
  docker exec -t immich_postgres pg_dumpall --clean --if-exists \
    --username=postgres | gzip > immich-db-$(date +%F).sql.gz
  ```
- **`UPLOAD_LOCATION`** — uploaded originals + generated thumbnails/transcodes. Back up the
  originals; thumbnails regenerate.
- **External library** (`/mnt/clouddrive`) — already lives in your cloud; nothing to back up
  here (it's read-only to Immich).
- **`model-cache`** — disposable; re-downloads.

See `../paperlessngx-compose/BACKUP.md` for a fuller backup pattern you can adapt.

---

## Troubleshooting

| Symptom                                   | Likely cause / fix                                                                 |
| ----------------------------------------- | ---------------------------------------------------------------------------------- |
| Stack won't start, bind mount error       | `EXTERNAL_MEDIA_LOCATION` host dir doesn't exist — `mkdir` it (empty is OK). Or drop the long-form bind for the simple `:ro` line (see compose comment). |
| External library scan finds nothing       | rclone not mounted, or `--allow-other` missing so root/container can't read it. Check `ls /mnt/clouddrive` on the host. |
| Mobile app can't log in                   | Missing `app.immich:///oauth-callback` redirect URI, or `/api` is being caught by forward-auth (check router priorities). |
| Endless redirect / "Unauthorized" no page | oauth2-proxy middleware order must be `auth-errors@docker,forward-auth@docker`, and you must be on `traefik_default`. |
| Double login on web every time            | Expected with the hybrid model; means your IdP session expired. To remove, drop `immich-web`'s forward-auth middleware. |
| Slow video playback / quota warnings      | Cloud egress. Raise rclone `--vfs-cache-*`, set transcode policy to "Don't transcode", scan in smaller batches. |
| TLS cert errors                           | DNS not pointing to host yet, or cert resolver name ≠ Traefik config. Wait 1–2 min. |

---

## Files

| File                                | Purpose                                                       |
| ----------------------------------- | ------------------------------------------------------------- |
| `docker-compose.yml`                | Immich + ML + redis + postgres, Traefik routers               |
| `.env.example`                      | The variables to set as Portainer stack env (or local `.env`) |
| `.github/workflows/deploy.yml`      | Push to `master` → update `deploy` branch → webhook           |

## References

- Immich docs: <https://docs.immich.app>
- External libraries: <https://docs.immich.app/features/libraries>
- OAuth/OIDC: <https://docs.immich.app/administration/oauth>
- Protecting services with oauth2-proxy: `../oauth2-proxy-compose/PROTECT_SERVICE.md`

## License

MIT — see [LICENSE](LICENSE). This repo only orchestrates Immich; Immich itself is licensed
separately by the [Immich project](https://github.com/immich-app/immich).
