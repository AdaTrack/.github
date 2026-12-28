<div align="center">

# AdaTrack

**Real-time IoT tracking and geospatial analytics — self-hosted or SaaS**

[![Website](https://img.shields.io/badge/adatrack.io-Live%20Platform-0366d6?style=for-the-badge&logo=satellite&logoColor=white)](https://adatrack.io)
[![Docs](https://img.shields.io/badge/Docs-GitBook-3884FF?style=for-the-badge&logo=gitbook&logoColor=white)](https://adatrack.gitbook.io)
[![Discord](https://img.shields.io/badge/Discord-Community-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/sdZjavNUtS)

</div>

---

AdaTrack ingests telemetry straight off the wire — UDP, MQTT, Teltonika Codec8, Queclink `@Track` — decodes it with JavaScript decoders you can edit live, and streams it to a WebGL map that handles thousands of moving assets without breaking a sweat.

It runs as a **single Go binary** on your own hardware, air-gapped if you need it, or as a managed service at [adatrack.io](https://adatrack.io).

```yaml
services:
  adatrack:
    image: ghcr.io/adatrack/adatrack:latest
    ports: ["8080:8080", "9000:9000/udp"]
    environment:
      ADATRACK_RUN_MODE: SELF_HOSTED
      DB_HOST: db
      DB_USER: postgres
      DB_PASSWORD: change-me
      DB_NAME: adatrack
      DB_SSLMODE: disable
      JWT_SECRET: ${JWT_SECRET:?set JWT_SECRET in .env}
    depends_on:
      db: { condition: service_healthy }
  db:
    image: timescale/timescaledb-ha:pg16   # includes PostGIS
    environment: { POSTGRES_DB: adatrack, POSTGRES_PASSWORD: change-me }
    volumes: ["pgdata:/home/postgres/pgdata/data"]
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres -d adatrack"]
      interval: 5s
      retries: 10
volumes: { pgdata: {} }
```

```bash
echo "JWT_SECRET=$(openssl rand -base64 32)" >> .env   # once; keep this file
docker compose up -d
docker compose exec adatrack ./adatrack-ctl user create \
  --email you@example.com --username siteadmin --role ADMIN
```

Open `http://localhost:8080` and sign in. The schema is created on first start.

> **Upgrading from v1.12 or earlier?** The server no longer starts with an example or short `JWT_SECRET`. Follow the [upgrade steps](https://adatrack.gitbook.io/docs/changelog) before you pull the new image.

The **Community tier is free and needs no license key**: 5 devices, 3 profiles, 5 geofences and 30-day retention, with the full core platform. Bundled plugins (MQTT, Codec8, Queclink, Chat Bot, AI Assistant, Floorplans) need a Standard or Enterprise license. Full walkthrough in the [self-hosted guide](https://adatrack.gitbook.io).

---

## What's in the box

**Ingestion & decoding**
- UDP-first pipeline with batched `recvmmsg` reads (64 packets per syscall), sharded worker pools and HMAC-SHA256 packet authentication
- Dynamic payload decoders written in JavaScript, compiled once and pooled — update them from the dashboard without a redeploy
- Protocol plugins for MQTT, Teltonika Codec8 and Queclink `@Track` (Standard+), plus a `json_passthrough` decoder for devices that already speak JSON

**Tracking & analytics**
- Deck.gl / WebGL live map with smooth interpolation and historical breadcrumbs
- Travel log with automatic trip detection, plus route planning, assignment and replay
- Drag-and-drop dashboards, a visual statistics query builder and scheduled PDF reports
- Indoor floorplans — georeferenced floor rasters with device placement (Standard+)

**Automation**
- PostGIS geofences with enter/exit triggers
- Telemetry, threshold and device-offline alert rules, dispatched to Email, Slack, Telegram or any webhook
- No-code workflow engine for trigger-action automation
- AI assistant that understands the page you're on and proposes changes for you to approve (Standard+)

**Platform**
- Self-hosted OpenStreetMap tile server (PMTiles) — no Mapbox account, no outbound map calls
- RBAC with granular permissions, per-tier quotas, feature flags and white-labeling
- Two-step verification: TOTP authenticator apps, WebAuthn passkeys and recovery codes
- Plugin system with compiled Go and sandboxed JavaScript runtimes, hooking workflows, reports, alerts, HTTP routes, cron jobs and dashboard widgets
- `adatrack-ctl` admin CLI: install, upgrade, backup, restore, doctor, user and license management — no running server required

**Stack:** Go · PostgreSQL + TimescaleDB + PostGIS · React 19 + TypeScript · Deck.gl · Goja

---

## Get it

- **Docker:** [`ghcr.io/adatrack/adatrack`](https://github.com/AdaTrack/adatrack/pkgs/container/adatrack)
- **Binaries:** [GitHub Releases](https://github.com/AdaTrack/adatrack/releases) — Linux, macOS and Windows, server + CLI
- **SaaS:** [adatrack.io](https://adatrack.io)

## About us

We're a software company in Košice, Slovakia, building high-performance infrastructure for the IoT industry.

- **Website:** [adatrack.io](https://adatrack.io)
- **Documentation:** [adatrack.gitbook.io](https://adatrack.gitbook.io)
- **Discord:** [Join the community](https://discord.gg/sdZjavNUtS)
- **Email:** adatrack@adatrack.io
