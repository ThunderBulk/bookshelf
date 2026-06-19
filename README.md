# Bookshelf 📚

Self-hosted physical book library. Scan an ISBN with an iPhone, browse your collection in a browser.

## Stack

- **FastAPI** — backend + serves HTML
- **SQLite** — database (single file, lives in `./data/`)
- **Jinja2** — server-rendered HTML templates
- **Open Library API** — free book metadata lookup
- **Tailscale sidecar** — Tailnet access, no open ports

## Setup

### 1. Clone the repo

```bash
git clone https://github.com/YOUR_USERNAME/bookshelf.git
cd bookshelf
```

### 2. Configure environment

```bash
cp .env.example .env
# Edit .env and fill in TS_AUTHKEY and your timezone
```

Generate a Tailscale auth key at: https://login.tailscale.com/admin/settings/keys

### 3. Update Tailscale ACL

Add a rule to allow `tag:family` to access `tag:server` on port 8000 (or whichever port you choose).

### 4. Deploy

```bash
docker compose up -d
```

The app will be available at `https://bookshelf.YOUR-TAILNET.ts.net`

## Updating

```bash
git pull
docker compose up -d --build
```

## iOS Shortcut

See `shortcuts/README.md` for setup instructions.

## Backup

The entire database is a single file: `./data/books.db`. Back it up however you like.
