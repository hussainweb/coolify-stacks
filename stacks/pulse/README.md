# Pulse on Coolify

This stack runs [Pulse](https://github.com/rcourtman/pulse) — a lightweight, self-hosted monitoring platform for Proxmox VE, Proxmox Backup Server, TrueNAS, Docker, Kubernetes, and Linux/Windows hosts.

---

## 🚀 Coolify Deployment Guide

### 1. Add Resource
1. In your Coolify dashboard, navigate to your **Project** and **Environment**.
2. Click **+ New Resource** → **Public Repository**.
3. Enter `https://github.com/hussainweb/coolify-stacks` and select branch `main`.
4. Select **Docker Compose** as the build pack.

### 2. Configure Paths
Under **General** settings:
- **Base Directory**: `/stacks/pulse`
- **Docker Compose Location**: `docker-compose.yaml`
- **Watch Paths**: `/stacks/pulse/**`

> **Note**: Setting **Watch Paths** is essential in a monorepo setup. It ensures Coolify only rebuilds or redeploys this application when files inside `/stacks/pulse/` change.

### 3. Domains & Reverse Proxy
1. In the **Domains** field, set your domain (e.g., `https://pulse.example.com`).
2. Coolify's reverse proxy (Traefik or Caddy) routes traffic directly to internal port `7655`.
3. **WebSockets**: Pulse uses WebSockets for real-time updates and agent telemetry. Both Traefik and Caddy in Coolify support WebSockets natively without extra routing rules.
4. **Public URL & Forwarded Headers**:
   - Set `PULSE_PUBLIC_URL` to your public HTTPS URL (e.g., `https://pulse.example.com`) so UI links, notifications, and OIDC callbacks use the right origin.
   - Set `PULSE_TRUSTED_PROXY_CIDRS` to the IP/CIDR of Coolify's reverse proxy as seen by the container (avoid broad wildcards; `0.0.0.0/0` and `::/0` are rejected by Pulse).

### 4. Storage & Persistence
The stack defines a named persistent volume:
- `pulse-data` (mounted to `/data`): Persists `system.json`, the auto-generated `.encryption.key`, encrypted node/notification/OIDC credentials (`*.enc`), API tokens (`api_tokens.json`), audit database (`audit/audit.db`), and SQLite metrics history (`metrics.db`).

> **Important**: Back up the `pulse-data` volume carefully. Encrypted files (`nodes.enc`, `oidc.enc`, etc.) require the matching `.encryption.key` inside `/data`.

### 5. First-Time Setup (Bootstrap Token)
Leave `PULSE_AUTH_USER` and `PULSE_AUTH_PASS` unset for a fresh install and complete setup in your browser:
1. Retrieve the one-time bootstrap token from the running container (via Coolify's **Terminal** tab or SSH):
   ```bash
   docker exec pulse /app/pulse bootstrap-token
   ```
2. Open your Pulse URL (e.g., `https://pulse.example.com`), enter the bootstrap token, and create your admin account.

---

## ⚙️ Environment Variables

Configure these in Coolify's **Environment Variables** tab as needed:

| Variable | Description | Default |
| :--- | :--- | :--- |
| `FRONTEND_PORT` | Internal listening port for web UI, API, and agent ingest | `7655` |
| `TZ` | Container timezone (e.g., `America/New_York`, `Europe/London`) | `UTC` |
| `LOG_LEVEL` | Log verbosity (`debug`, `info`, `warn`, `error`) | `info` |
| `PULSE_DATA_DIR` | Directory inside the container for config, keys, and `metrics.db` | `/data` |
| `PULSE_DEPLOYMENT_METHOD` | Deployment method reported by Pulse | `docker_compose` |
| `PULSE_PUBLIC_URL` | Public URL used for UI links, notifications, and OIDC callbacks | Auto-detected |
| `PULSE_AGENT_CONNECT_URL` | Dedicated URL for `pulse-agent` connections if different from `PULSE_PUBLIC_URL` | *(unset)* |
| `PULSE_TRUSTED_PROXY_CIDRS` | Comma-separated immediate reverse-proxy IPs/CIDRs trusted for `X-Forwarded-*` headers | *(unset)* |
| `ALLOWED_ORIGINS` | Comma-separated exact CORS origins (leave empty for same-origin only) | *(unset)* |
| `PULSE_AUTH_USER` | Optional admin username override (prefer browser bootstrap setup) | *(unset)* |
| `PULSE_AUTH_PASS` | Optional admin bcrypt password hash override (prefer browser bootstrap setup) | *(unset)* |
| `PULSE_AUTH_HIDE_LOCAL_LOGIN` | Hide the local username/password form when using OIDC/SSO (`true` / `false`) | `false` |

> **Encryption Keys**: Pulse automatically generates and stores its AES-256-GCM encryption key at `/data/.encryption.key` on first startup. No manual key variable is required.

---

## 🔌 Connecting Infrastructure

All infrastructure connections are managed through the Pulse web UI under **Settings → Infrastructure** (node credentials are encrypted in `/data/nodes.enc`).

### Proxmox VE (and PBS)
1. In Proxmox VE, create a dedicated monitoring user and a read-only API token (e.g., `PVEAuditor` role on `/`).
2. In Pulse, go to **Settings → Infrastructure → Add infrastructure → Proxmox VE**.
3. Enter your Proxmox host URL (e.g., `https://pve.example.com:8006`), token ID, and token secret, then test and save.
4. Ensure Pulse can reach the Proxmox API endpoint over your private network or VPN.

### TrueNAS (SCALE & CORE)
1. In TrueNAS, create an API key under **Settings → API Keys** (SCALE) or **System → API Keys** (CORE).
2. In Pulse, go to **Settings → Infrastructure → Add infrastructure → TrueNAS**.
3. Enter the TrueNAS URL (e.g., `https://truenas.example.com`), the API key, and the username that owns the key.
4. Test and save the connection, then allow one polling interval (~60 seconds) for pools, datasets, disks, apps, and alerts to populate.

### Hosts & Docker (`pulse-agent`)
Use the unified `pulse-agent` binary on standalone Linux/Docker hosts, or on Proxmox nodes when you need local telemetry beyond what the Proxmox API exposes (such as SMART/temperatures or local ZFS/mount detail):
1. Go to **Settings → Infrastructure → Install on a host**.
2. Choose the target profile (Linux Host, Docker, Proxmox VE, etc.) and generate a monitoring token.
3. Run the generated install command on the target host. If agents reach Pulse over a different URL than browsers, set `PULSE_AGENT_CONNECT_URL` first so the generated install command uses that address.

---

## 🧪 Local Verification

To test the stack locally using Docker Compose:

```bash
# Validate Compose syntax
mise run validate

# Run Compose config validation including test port override
mise run test

# Launch locally with host port 7655 published
docker compose -f stacks/pulse/docker-compose.yaml -f stacks/pulse/docker-compose.test.yaml up -d

# Smoke test health endpoint
curl -fsS http://localhost:7655/api/health

# Stop and clean up
docker compose -f stacks/pulse/docker-compose.yaml -f stacks/pulse/docker-compose.test.yaml down -v
```
