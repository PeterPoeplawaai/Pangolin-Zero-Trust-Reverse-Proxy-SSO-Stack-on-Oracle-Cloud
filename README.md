# Pangolin Zero-Trust Reverse Proxy & SSO Stack on Oracle Cloud (Ubuntu 24.04 + DuckDNS)

![Pangolin-DuckDNS-Deployment-Architecture-Banner](Pangolin-DuckDNS-Deployment-Architecture.png)

A practical, security-focused deployment guide for **Pangolin** (`fosrl/pangolin`) on an Oracle Cloud Infrastructure (OCI) Ubuntu 24.04 instance using **DuckDNS.org** as a free public DNS provider. The stack combines **Traefik**, **Gerbil** (WireGuard gateway), and **Pangolin** (identity-aware reverse proxy and SSO dashboard) to protect self-hosted applications such as **Open WebUI** and **n8n** behind centralized SSO and TOTP 2FA.

> **Scope:** This guide targets Pangolin **1.27.x** (verified December 2026). Pangolin changes quickly; if a menu label or installer prompt differs, check the [official Pangolin documentation](https://docs.pangolin.net).
>
> **What this guide is not:** It is not a substitute for a full security review. It assumes a single-node personal or small-team deployment. For multi-node, high-availability, or Enterprise-only features, use the official Pangolin documentation.

## Table of Contents

1. [Prerequisites](#1-prerequisites)
2. [Architecture](#2-architecture)
3. [Why This Stack](#3-why-this-stack)
4. [Step 1: Oracle Cloud and Ubuntu](#4-step-1-oracle-cloud-and-ubuntu)
5. [Step 2: DuckDNS](#5-step-2-duckdns)
6. [Step 3: Install Pangolin](#6-step-3-install-pangolin)
7. [Step 4: Sites and Tunnels](#7-step-4-sites-and-tunnels)
8. [Step 5: Open WebUI and n8n](#8-step-5-open-webui-and-n8n)
9. [Hardening and Maintenance](#9-hardening-and-maintenance)
10. [Troubleshooting](#10-troubleshooting)
11. [Validation and Limitations](#11-validation-and-limitations)
12. [Appendix A: File Map](#appendix-a-file-map)
13. [Appendix B: Command Cheat Sheet](#appendix-b-command-cheat-sheet)
14. [Appendix C: References](#appendix-c-references)

---

## 1. Prerequisites

### 1.1 What you need

* An **Oracle Cloud Infrastructure** account and a running Ubuntu 24.04 instance (AMD64 or ARM64).
* A **public IPv4 address** for the instance. A reserved public IP is strongly recommended.
* A free **[DuckDNS](https://www.duckdns.org)** account and one registered subdomain, for example `mycloudstack.duckdns.org`.
* An SSH client, a modern browser, and an authenticator app for TOTP.
* About **45–90 minutes**.

> **Replace every occurrence of `mycloudstack`** with your own DuckDNS subdomain. The examples use:
>
> | Placeholder | Example | Meaning |
> | :--- | :--- | :--- |
> | `mycloudstack` | `mycloudstack` | DuckDNS subdomain, without `.duckdns.org` |
> | `mycloudstack.duckdns.org` | `mycloudstack.duckdns.org` | Pangolin base domain |
> | `pangolin.mycloudstack.duckdns.org` | `pangolin.mycloudstack.duckdns.org` | Pangolin dashboard |
> | `chat.mycloudstack.duckdns.org` | `chat.mycloudstack.duckdns.org` | Open WebUI |
> | `n8n.mycloudstack.duckdns.org` | `n8n.mycloudstack.duckdns.org` | n8n |
> | `1.2.3.4` | your public IP | OCI public IPv4 address |
> | `you@example.com` | your email | Let's Encrypt registration |

### 1.2 Ports

| Port | Protocol | Purpose | Required |
| :--- | :--- | :--- | :--- |
| `22` | TCP | SSH administration | Yes, restrict the source if possible |
| `80` | TCP | Let's Encrypt HTTP-01 and HTTP → HTTPS redirect | Yes |
| `443` | TCP | HTTPS dashboard and resources | Yes |
| `443` | UDP | HTTP/3 (QUIC) | Optional; the default Compose file publishes it, but browsers fall back to TCP if OCI does not allow it |
| `51820` | UDP | Pangolin **site** tunnels (Gerbil) | Yes, if you use sites |
| `21820` | UDP | Pangolin **client** tunnels | Only if you use Pangolin client apps |
| `6060` | TCP | CrowdSec metrics endpoint | No; only exists with CrowdSec, and it should not be public |

Oracle Cloud enforces firewall rules at **two** layers: the VCN Security List (or Network Security Group) and the OS-level `iptables` rules. **Both must allow the ports.** Docker-published ports are also handled by Docker's own NAT rules; see [9.1](#91-audit-exposed-ports).

The default Pangolin Compose file already publishes `443/udp` for HTTP/3. Opening it in the OCI Security List is optional; without it, browsers use TCP. The optional CrowdSec service publishes `6060/tcp`; remove that mapping or keep it closed, because Pangolin does not need it.

---

## 2. Architecture

OCI gives the instance a **private IP** on its network interface (for example `10.0.0.25`). The public IPv4 address (`1.2.3.4`) is mapped to that private address by OCI's edge NAT. You cannot bind a service directly to `1.2.3.4`; clients reach services through the public IP/DNS name, while the instance itself only sees the private IP.

DuckDNS resolves both the registered subdomain and **nested subdomains** to the same IP. After `mycloudstack.duckdns.org` points to `1.2.3.4`, `pangolin.mycloudstack.duckdns.org`, `chat.mycloudstack.duckdns.org`, and `n8n.mycloudstack.duckdns.org` resolve to `1.2.3.4` without separate DNS records. This was verified against DuckDNS during the preparation of this guide.

```text
Internet clients (HTTPS :443, WireGuard UDP :51820/:21820)
        │
        ▼  *.mycloudstack.duckdns.org ──► 1.2.3.4
[ OCI public IP: 1.2.3.4 ] ──(1:1 NAT)──► [ Ubuntu 24.04 private IP: 10.0.0.25 ]
                                                    │
                                      ┌─────────────┴─────────────┐
                                      ▼                           ▼
                            [ Gerbil (WireGuard) ]      [ Traefik + Badger ]
                                      │                           │
                          ┌───────────┴───────────┐               ▼
                          ▼                       ▼       [ Pangolin SSO/2FA ]
                 [ Remote homelab ]       [ Pangolin Site ]
                 (Pangolin Site)          (host network)
                                                    │
                                                    ▼
                                          [ Open WebUI / n8n ]
                                          (127.0.0.1 only)
```

### 2.1 Components

| Component | Role |
| :--- | :--- |
| **Traefik** | TLS termination, HTTP routing, Let's Encrypt certificates |
| **Badger** | Traefik plugin that enforces Pangolin authentication and injects identity headers |
| **Pangolin** | Control plane, dashboard, API, users, roles, resources |
| **Gerbil** | WireGuard gateway for site and client tunnels |
| **Pangolin Site** | Outbound connector that joins a private network to Gerbil |
| **Open WebUI / n8n** | The protected applications, bound to `127.0.0.1` |

### 2.2 Traffic flow

1. A browser resolves `chat.mycloudstack.duckdns.org` to the OCI public IP.
2. OCI forwards TCP `443` to the instance.
3. Traefik terminates TLS and Badger checks the Pangolin session.
4. An unauthenticated user is redirected to the Pangolin login page.
5. After login and TOTP, Badger authorizes the request; Traefik forwards it through the site tunnel.
6. The Pangolin Site connector delivers the request to `127.0.0.1:3000` on the same host.
7. The application never listens on a public interface.

---

## 3. Why This Stack

Pangolin is a good fit when you want a reverse proxy, an identity-aware access layer, and WireGuard tunnels in one stack. The comparison below is a snapshot; check the current documentation for each project.

| Feature | Pangolin | Nginx Proxy Manager | Zoraxy |
| :--- | :--- | :--- | :--- |
| **Underlying engine** | Traefik (dynamic routing) | Nginx (generated config) | Custom Go proxy |
| **Built-in users, roles, SSO** | **Yes** | Access lists / basic auth; external IdP needed for SSO | Basic auth / allow-lists; external IdP needed for SSO |
| **TOTP 2FA** | **Yes, per user** (enforcement is Enterprise-only) | No native TOTP | No native TOTP |
| **Zero-port-forward tunnels** | **Yes** (Gerbil + Pangolin Site) | No | No |
| **WebSocket support** | Automatic | Per-host toggle | Automatic |
| **Let's Encrypt** | HTTP-01 and DNS-01 via Traefik | Certbot | Built-in |

**What this buys you:**

* **One auth layer instead of two.** You do not need to deploy and maintain Authentik or Authelia next to the proxy. Badger enforces authentication at the edge, before a request reaches Open WebUI or n8n.
* **Tunnels without opening home ports.** Gerbil turns the OCI instance into a WireGuard ingress node. The same Pangolin Site connector can expose local containers and services on a home server behind CGNAT.
* **A smaller attack surface.** Backends bind to `127.0.0.1`; the only public services are SSH and Pangolin's ports (`80/tcp`, `443/tcp`, `51820/udp`, `21820/udp`, and the default `443/udp` for HTTP/3). If you install CrowdSec, its metrics port `6060/tcp` is also published unless you remove it.

**Trade-offs to know:**

* Pangolin is younger than Nginx Proxy Manager. Pin versions and read release notes before updating.
* Some features, such as organization-wide 2FA enforcement, are **Enterprise Edition** only.
* You are responsible for the OCI host, Docker, backups, and the DuckDNS token.

---

## 4. Step 1: Oracle Cloud and Ubuntu

### 4.1 Reserve the public IP (recommended)

By default, OCI may give the instance an **ephemeral** public IP. It can change if the instance is stopped and started. A **reserved public IP** avoids that.

1. Open the OCI Console.
2. Go to **Compute → Instances → your instance → Attached VNICs**.
3. Open the VNIC and find **Public IP**.
4. Use **Reserve public IP** (or go to **Networking → IP Management → Reserved Public IPs**).

If you skip this, the DuckDNS updater in [Step 2](#5-step-2-duckdns) will follow IP changes, but there will be a window where DNS points to the old address.

### 4.2 Configure the VCN Security List

1. Go to **Networking → Virtual Cloud Networks**.
2. Select your VCN → **Security Lists** → **Default Security List**.
3. Add these **Ingress Rules** (source `0.0.0.0/0`, unless you want to restrict them):

| Stateless | Source | IP Protocol | Destination Port Range | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| No | `0.0.0.0/0` | TCP | `80` | HTTP-01 and redirect |
| No | `0.0.0.0/0` | TCP | `443` | HTTPS |
| No | `0.0.0.0/0` | UDP | `443` | HTTP/3 (optional) |
| No | `0.0.0.0/0` | UDP | `51820` | Site tunnels |
| No | `0.0.0.0/0` | UDP | `21820` | Client tunnels (optional) |

The default list already allows SSH (`22`); restrict its source if you can. If you use **Network Security Groups** instead of Security Lists, add the same rules there. Do **not** open `3000`, `5678`, or CrowdSec's `6060`.

### 4.3 Configure the Ubuntu firewall

SSH into the instance:

```bash
ssh ubuntu@1.2.3.4
```

Then run:

```bash
# 1. Update the system
sudo apt-get update
sudo DEBIAN_FRONTEND=noninteractive apt-get -y upgrade
sudo apt-get install -y curl ca-certificates

# 2. Install persistence for iptables rules
sudo DEBIAN_FRONTEND=noninteractive apt-get install -y iptables-persistent

# 3. Insert ACCEPT rules at the top of INPUT, before the image's REJECT rule
sudo iptables -I INPUT 1 -p tcp --dport 80 -j ACCEPT
sudo iptables -I INPUT 1 -p tcp --dport 443 -j ACCEPT
sudo iptables -I INPUT 1 -p udp --dport 51820 -j ACCEPT
sudo iptables -I INPUT 1 -p udp --dport 21820 -j ACCEPT
# Optional: HTTP/3 (QUIC). The default Compose file publishes 443/udp.
# sudo iptables -I INPUT 1 -p udp --dport 443 -j ACCEPT

# 4. Persist the rules across reboots
sudo netfilter-persistent save

# 5. Verify
sudo iptables -L INPUT -n --line-numbers
```

> **Why `-I INPUT 1`?** The OCI Ubuntu image ends its `INPUT` chain with a `REJECT` rule. Inserting at the top guarantees the new rules are evaluated first. If you have a custom `INVALID`-drop rule that must run before them, insert after that rule instead. Do not flush the chain; OCI's SSH rule lives there.

> **Docker and iptables:** Docker publishes the Pangolin ports through its own NAT rules, so the rules above are belt-and-braces for host-level traffic. Run `netfilter-persistent save` **before** installing Docker, as shown here, so you do not persist Docker's dynamic NAT rules. Do not rely on `iptables` alone to protect container ports; bind applications to `127.0.0.1` (see [9.1](#91-audit-exposed-ports)).

If the upgrade installed a new kernel, reboot before continuing:

```bash
[ -f /var/run/reboot-required ] && sudo reboot
```

### 4.4 Install Docker

```bash
curl -fsSL https://get.docker.com | sudo sh
sudo systemctl enable --now docker
sudo usermod -aG docker "$USER"

docker --version
docker compose version
```

> **About `usermod`:** log out and back in, or run `newgrp docker` in an interactive shell, for the group change to apply. All commands in this guide use `sudo docker`, so the group change is optional.

### 4.5 Harden SSH (optional but recommended)

Only do this after confirming that key-based login works in a second terminal.

```bash
echo "PasswordAuthentication no" | sudo tee /etc/ssh/sshd_config.d/00-pangolin-guide.conf
sudo sshd -t
sudo sshd -T | grep -i '^passwordauthentication'
sudo systemctl reload ssh
```

> **Why the `00-` prefix?** `sshd` uses the first value it reads, and Ubuntu cloud images may ship a `50-` or `60-cloud-init` file that sets `PasswordAuthentication yes`. A `00-` file is read first. The `sshd -T` command shows the effective value; it must print `passwordauthentication no`.

The OCI serial console remains available if you lock yourself out. Do not change the SSH port unless you also update the OCI Security List.

### 4.6 Verify

```bash
sudo ss -tulpn | grep -E ':(22|80|443|51820|21820)\b' || true
```

At this point only SSH (`22`) should be listening. The other ports open after Pangolin is installed.

---

## 5. Step 2: DuckDNS

### 5.1 Register the subdomain

1. Go to [https://www.duckdns.org](https://www.duckdns.org) and sign in.
2. Copy the **Account Token** shown at the top of the page.
3. Under **Domains**, enter your subdomain (for example `mycloudstack`) and click **Add domain**.
4. Set **Current IP** to `1.2.3.4` and click **Update IP**.

### 5.2 Install the keep-alive updater

The updater keeps the DuckDNS record pointed at the current public IP and follows IP changes. Run this as the `ubuntu` user, **not** with `sudo`.

```bash
mkdir -p "$HOME/duckdns"

cat > "$HOME/duckdns/duck.env" <<'EOF'
DUCKDNS_SUBDOMAIN=mycloudstack
DUCKDNS_TOKEN=your-duckdns-account-token
EOF
chmod 600 "$HOME/duckdns/duck.env"

cat > "$HOME/duckdns/duck.sh" <<'EOF'
#!/usr/bin/env bash
set -euo pipefail

# shellcheck disable=SC1091
source "$HOME/duckdns/duck.env"

# Use curl's config-on-stdin mode so the token does not appear in `ps`.
printf 'url = "https://www.duckdns.org/update?domains=%s&token=%s&ip="\n' \
  "$DUCKDNS_SUBDOMAIN" "$DUCKDNS_TOKEN" |
  curl -fsS -K - -o "$HOME/duckdns/duck.log"
EOF
chmod 700 "$HOME/duckdns/duck.sh"

"$HOME/duckdns/duck.sh"
cat "$HOME/duckdns/duck.log"
```

The log should contain:

```text
OK
```

If it does not, check the token, the subdomain, and outbound HTTPS.

> **Do not use `curl -k` here.** There is no reason to disable TLS verification for `duckdns.org`; doing so would expose the DuckDNS token to interception.

### 5.3 Schedule the updater

```bash
( crontab -l 2>/dev/null; echo "*/5 * * * * $HOME/duckdns/duck.sh >/dev/null 2>&1" ) | crontab -
crontab -l
```

`$HOME` is expanded when the cron line is written, so the job points to `/home/ubuntu/duckdns/duck.sh`. Run this as `ubuntu`; if you use `sudo`, the job is installed in root's crontab instead of yours.

### 5.4 Verify DNS

```bash
getent ahostsv4 mycloudstack.duckdns.org | awk 'NR==1 {print $1}'
getent ahostsv4 pangolin.mycloudstack.duckdns.org | awk 'NR==1 {print $1}'
```

Both commands should print `1.2.3.4`. From your laptop, you can also run:

```bash
dig +short pangolin.mycloudstack.duckdns.org
```

### 5.5 DuckDNS and Let's Encrypt notes

* **Wildcard resolution works.** Any `*.mycloudstack.duckdns.org` name resolves to the same IP; you do not need a DNS record per app. This was verified with a live DNS query.
* **`duckdns.org` is on the Public Suffix List (PSL).** Each registered subdomain (`mycloudstack.duckdns.org`) is treated as its own registered domain for Let's Encrypt rate limits. The limits are roughly **50 certificates per registered domain per 7 days** and **5 duplicate certificates per week**. A handful of subdomains is well within that.
* **HTTP-01 works out of the box.** Pangolin's installer configures Traefik with the HTTP-01 challenge, and DuckDNS resolves each hostname publicly.
* **Wildcard certificates are possible, but not enabled by default.** A wildcard certificate (`*.mycloudstack.duckdns.org`) requires DNS-01. Traefik supports DuckDNS through Lego (`provider: duckdns` plus the `DUCKDNS_TOKEN` environment variable), but you must switch the ACME resolver from HTTP-01 to DNS-01 and restart the stack. For a handful of subdomains, per-host HTTP-01 is simpler and avoids exposing the DuckDNS token to the Traefik container.
* **Keep the record updated.** DuckDNS is designed for periodic updates. The five-minute cron job keeps the A record current if the OCI public IP changes and avoids a stale DNS entry.

---

## 6. Step 3: Install Pangolin

### 6.1 Run the installer

```bash
mkdir -p "$HOME/pangolin" && cd "$HOME/pangolin"
curl -fsSL https://static.pangolin.net/get-installer.sh | bash
sudo ./installer --crowdsec
```

* The `get-installer.sh` script downloads the latest `installer` binary into the current directory.
* `--crowdsec` is **optional**. It enables the CrowdSec prompts at the end of the installer. Omit it for a minimal install: `sudo ./installer`.
* **The 1.27.x installer defaults to `/opt/pangolin`, not the current directory.** When it asks for the installation directory, enter `/home/ubuntu/pangolin` so the paths in this guide work. Alternatively, pass `--install-dir "$HOME/pangolin"` on the installer command line. If you accept `/opt/pangolin`, use that path in every later command instead of `~/pangolin`.
* The installer writes the stack and its `config/` directory into the directory you choose.

### 6.2 Installer prompts

The exact wording changes between releases. For Pangolin 1.27.x, the important prompts and recommended answers are:

| Prompt | Recommended answer |
| :--- | :--- |
| Installation directory | `/home/ubuntu/pangolin` (the default is `/opt/pangolin`) |
| Edition | **Community** (answer **No** to Enterprise) |
| Use PostgreSQL | **No** (SQLite is fine for this scale) |
| Base domain (no subdomain) | `mycloudstack.duckdns.org` |
| Dashboard domain | `pangolin.mycloudstack.duckdns.org` |
| Let's Encrypt email | your real email address |
| Use Gerbil for tunneled connections | **Yes** |
| Enable email / SMTP | **No** (you can add it later) |
| Is your server IPv6 capable? | **No** unless your OCI VCN has IPv6 enabled |
| Download MaxMind GeoLite2 databases | **No** (only needed for geo-blocking) |
| Install and start the containers | **Yes** |
| Container runtime (Docker or Podman) | **Docker** |
| Install CrowdSec (only with `--crowdsec`) | **Yes**, if you accept managing it |
| Willing to manage CrowdSec? | **Yes** only if you will maintain it; otherwise answer **No** |
| CrowdSec bot detection (alpha) | **No** if you use n8n webhooks |

The prompt order is not guaranteed; answer by the prompt text, not by the row number.

> **Important:** The current installer does **not** ask for an admin email and password. It prints a **one-time setup token**. You create the first admin account in the browser.

> **CrowdSec bot detection** makes browsers solve a challenge before reaching any resource. That can break n8n webhooks, mobile apps, and API clients. Leave it off unless you have tested your integrations.

### 6.3 Complete the initial setup

```bash
cd "$HOME/pangolin"
sudo docker compose ps
sudo docker logs pangolin | grep -A2 -B2 'SETUP TOKEN'
```

The installer normally prints the token at the end. The command above retrieves it from the container logs if you missed it.

1. Open `https://pangolin.mycloudstack.duckdns.org/auth/initial-setup`.
2. Paste the setup token.
3. Create the admin account with a strong, unique password.
4. Create your first organization.

The token is invalid after the first admin is created. Keep it until setup is complete.

If the browser shows a certificate warning, wait a minute and refresh; the first Let's Encrypt certificate can take a moment.

### 6.4 Verify the containers and network layout

```bash
cd "$HOME/pangolin"
sudo docker compose ps
sudo docker compose logs --tail=100 traefik

# From your laptop:
curl -I "https://pangolin.mycloudstack.duckdns.org"

# Or, on the OCI host if hairpin NAT is unavailable:
curl -I --resolve "pangolin.mycloudstack.duckdns.org:443:127.0.0.1" \
  "https://pangolin.mycloudstack.duckdns.org"
```

> Testing the public hostname from the instance itself depends on OCI hairpin NAT. The `--resolve` form connects to the local Traefik listener while keeping the correct SNI and `Host` header.

Expected:

* `pangolin`, `gerbil`, and `traefik` are running.
* If you chose CrowdSec, `crowdsec` is running too. If it is missing, check the installer output and follow the [official CrowdSec guide](https://docs.pangolin.net/self-host/community-guides/crowdsec).
* `curl -I` returns `200`, `301`, `302`, or `307` (not a connection error).
* `gerbil` publishes `80/tcp`, `443/tcp`, `443/udp` (HTTP/3), `51820/udp`, and `21820/udp`.
* `traefik` uses `network_mode: service:gerbil`, so it shares Gerbil's network namespace.

### 6.5 Enable TOTP 2FA

1. Open the Pangolin dashboard.
2. Click your profile menu (top right).
3. Enable **Two-Factor Authentication**.
4. Scan the QR code with your authenticator app.
5. Enter the 6-digit code and save the single-use backup codes.

> **Community Edition limitation:** TOTP works per user, but **enforcing** 2FA for an organization is an **Enterprise Edition** feature. There is no documented per-resource “Require 2FA” toggle. In Community Edition, each user must enable TOTP voluntarily. If you need enforced 2FA, use an external identity provider with MFA or upgrade to Enterprise.

---

## 7. Step 4: Sites and Tunnels

### 7.1 Create a site

1. In Pangolin, go to **Sites → Add Site**.
2. Choose **Pangolin Site** (the recommended site type).
3. Name it, for example `oci-local`.
4. Save it. Pangolin shows `SITE_ID` and `SITE_SECRET` once; `PANGOLIN_ENDPOINT` is your dashboard URL:

| Value | Example | Where it goes |
| :--- | :--- | :--- |
| `PANGOLIN_ENDPOINT` | `https://pangolin.mycloudstack.duckdns.org` | Compose environment |
| `SITE_ID` | `31frd0uzbjvp721` | Compose environment |
| `SITE_SECRET` | `h51mmlknrvrwv8s4r1i210azhumt6isgbpyavxodibx1k2d6` | Compose environment |

### 7.2 Deploy the site connector

The connector runs in **host network mode** so it can reach services bound to `127.0.0.1` on the OCI host.

```bash
mkdir -p "$HOME/pangolin-site" && cd "$HOME/pangolin-site"

cat > docker-compose.yml <<'EOF'
name: pangolin-site
services:
  pangolin-site:
    image: fosrl/pangolin-cli:latest
    container_name: pangolin-site
    restart: unless-stopped
    network_mode: host
    environment:
      - PANGOLIN_ENDPOINT=https://pangolin.mycloudstack.duckdns.org
      - SITE_ID=YOUR_SITE_ID_HERE
      - SITE_SECRET=YOUR_SITE_SECRET_HERE
EOF
chmod 600 docker-compose.yml

sudo docker compose up -d
sudo docker compose logs -f pangolin-site
```

The `fosrl/pangolin-cli` entrypoint automatically runs `pangolin up site` when `SITE_ID` and `SITE_SECRET` are set, so no `command:` is needed.

### 7.3 Verify the tunnel

* In the Pangolin UI, **Sites** should show `oci-local` as **Online**.
* The connector logs should show a successful connection.
* The application-level checks are in [8.1](#81-deploy-the-applications).

### 7.4 Site connector or Local Site?

Pangolin also supports a **Local Site** for resources on the same host as the Pangolin server. It creates no tunnel, which is simpler. However, the target must be reachable **from the Pangolin container**, not from the host's loopback:

* `127.0.0.1` inside the Pangolin container is the container itself, not the host.
* Use the gateway of the Docker network that Pangolin uses (for example `172.18.0.1`; check with `docker network inspect pangolin_frontend`) or a shared Docker network, and make the app listen on an address the container can reach.

If your apps are bound to `127.0.0.1` (as in this guide), keep the **site connector with host networking**; it is the simplest option for loopback-bound services. The connector still has to reach Gerbil's WireGuard endpoint (the dashboard domain on UDP `51820`). If your OCI setup cannot hairpin that traffic back to the instance, run the connector on another machine, or attach the apps to `pangolin_frontend` and use a Local Site with `open-webui:8080` / `n8n:5678` as targets.

---

## 8. Step 5: Open WebUI and n8n

### 8.1 Deploy the applications

```bash
mkdir -p "$HOME/apps" && cd "$HOME/apps"

cat > docker-compose.yml <<'EOF'
name: apps
services:
  open-webui:
    image: ghcr.io/open-webui/open-webui:main
    container_name: open-webui
    restart: unless-stopped
    ports:
      - "127.0.0.1:3000:8080"
    volumes:
      - open-webui-data:/app/backend/data
    environment:
      - WEBUI_AUTH=true

  n8n:
    image: docker.n8n.io/n8nio/n8n:latest
    container_name: n8n
    restart: unless-stopped
    ports:
      - "127.0.0.1:5678:5678"
    volumes:
      - n8n-data:/home/node/.n8n
    environment:
      - N8N_HOST=n8n.mycloudstack.duckdns.org
      - N8N_PORT=5678
      - N8N_PROTOCOL=https
      - WEBHOOK_URL=https://n8n.mycloudstack.duckdns.org/
      - N8N_PROXY_HOPS=1

volumes:
  open-webui-data:
  n8n-data:
EOF

sudo docker compose up -d
sudo docker compose ps
```

Verify that the apps are reachable only from the host:

```bash
curl -I http://127.0.0.1:3000
curl -I http://127.0.0.1:5678
```

> **First user wins:** The first account created in Open WebUI becomes the administrator, and the first account in n8n becomes the owner. Create those accounts immediately after the resources are protected.

> **Why `127.0.0.1:` in `ports`?** It binds the published port to loopback only. A plain `"3000:8080"` would publish on `0.0.0.0` and expose the app directly, bypassing Pangolin.

### 8.2 Create the protected resources

#### Open WebUI

1. Go to **Resources → Add Resource → Public → HTTP(S)**.
2. Fill in:

| Field | Value |
| :--- | :--- |
| Name | `Open WebUI` |
| Domain | `mycloudstack.duckdns.org` |
| Subdomain | `chat` |
| Site | `oci-local` |
| Protocol | `http` |
| Target address | `127.0.0.1` |
| Port | `3000` |

3. Save.
4. Open the **Authentication** section and ensure **Pangolin SSO** is enabled.
5. Add the users or roles that may access Open WebUI.

#### n8n

1. Go to **Resources → Add Resource → Public → HTTP(S)**.
2. Fill in:

| Field | Value |
| :--- | :--- |
| Name | `n8n Automation` |
| Domain | `mycloudstack.duckdns.org` |
| Subdomain | `n8n` |
| Site | `oci-local` |
| Protocol | `http` |
| Target address | `127.0.0.1` |
| Port | `5678` |

3. Save.
4. Enable **Pangolin SSO** and assign the authorized users or roles.

> **Two layers of accounts:** Pangolin SSO controls who can reach the resource; Open WebUI and n8n still have their own user accounts. Create the application accounts after the resources are protected.

> Menu labels can change between Pangolin releases. The values above are the important part; the exact field names may differ slightly.

### 8.3 Exempt n8n webhooks from SSO (optional)

External services such as Stripe, GitHub, or Telegram cannot complete an interactive SSO login. If they must call n8n webhooks directly:

1. Open the **n8n Automation** resource.
2. Go to the **Rules** tab.
3. Add a rule with the action **Bypass Auth** and the path:

```text
webhook/*
```

4. Save the rule.

Pangolin matches path patterns **segment by segment**. `webhook/*` matches `/webhook/<one-segment>`. If your webhook paths contain additional slashes, add another wildcard:

```text
webhook/*/*
```

Keep `/` and `webhook-test/*` protected. Do not bypass the editor UI.

> **Security note:** A bypassed webhook is public to anyone who knows the URL. Prefer n8n's own webhook authentication (Header Auth or Basic Auth) where the caller supports it. Also remember that CrowdSec bot detection can block webhook calls.

### 8.4 Verify end to end

1. Open an incognito window and visit `https://chat.mycloudstack.duckdns.org`.
2. You should be redirected to `https://pangolin.mycloudstack.duckdns.org` to sign in.
3. Complete the login and the TOTP challenge.
4. You should land in Open WebUI.
5. Repeat for `https://n8n.mycloudstack.duckdns.org`.
6. In the browser developer tools, confirm that the WebSocket connection stays open (important for n8n and Open WebUI).
7. Test a webhook with `curl` if you configured the bypass:

```bash
curl -i -X POST "https://n8n.mycloudstack.duckdns.org/webhook/YOUR_WEBHOOK_PATH"
```

A `200`, `404`, or `500` from n8n means the request reached n8n. A `302` to the Pangolin login page means the bypass rule is missing or the path does not match.

---

## 9. Hardening and Maintenance

### 9.1 Audit exposed ports

```bash
sudo ss -tulpn
sudo iptables -L INPUT -n -v
sudo iptables -t nat -L DOCKER -n -v
```

Expected:

* `22`, `80`, `443`, `51820`, and `21820` are public. The default Compose file also publishes `443/udp` for HTTP/3.
* If CrowdSec is installed, `6060/tcp` is published on `0.0.0.0` by the CrowdSec service. Pangolin does not need it; remove the `ports:` entry under `crowdsec` in `~/pangolin/docker-compose.yml` or block `6060` in the OCI Security List.
* `3000` and `5678` are bound to `127.0.0.1` only.
* No application port other than the optional CrowdSec metrics port is published on `0.0.0.0`.

> **Docker bypasses host firewall rules for published ports.** Docker handles published ports through its own NAT and `FORWARD` rules, not the host `INPUT` chain. Binding a port to `127.0.0.1` is the real protection; do not rely on UFW or `iptables` alone for containers. See the [Docker packet-filtering documentation](https://docs.docker.com/engine/network/packet-filtering-firewalls/).

### 9.2 Update the stack

Stop the stack for a consistent backup, then update:

```bash
cd "$HOME/pangolin"
sudo docker compose down
STAMP="$(date +%F-%H%M)"
sudo tar -czf "$HOME/pangolin-config-$STAMP.tar.gz" config
sudo chmod 600 "$HOME/pangolin-config-$STAMP.tar.gz"
sudo docker compose pull
sudo docker compose up -d
sudo docker compose logs -f
```

Update the applications separately:

```bash
cd "$HOME/apps"
sudo docker compose pull
sudo docker compose up -d
```

Notes:

* Pangolin runs database migrations on startup. A failed migration blocks startup.
* Downgrades are not always possible. Back up the database before every update.
* For reproducible deployments, pin image tags instead of using `latest`.

### 9.3 Back up critical state

Back up:

* `~/pangolin/config` — `config.yml`, `db/db.sqlite`, `key`, `letsencrypt/acme.json`, Traefik config, and `privateConfig.yml` if present.
* `~/apps/docker-compose.yml` and the `open-webui-data` / `n8n-data` volumes.
* `~/pangolin-site/docker-compose.yml`.
* `~/duckdns/duck.env` (contains the DuckDNS token).

For a consistent SQLite backup, stop the stack first:

```bash
cd "$HOME/pangolin"
STAMP="$(date +%F)"
sudo docker compose stop
sudo tar -czf "$HOME/pangolin-config-$STAMP.tar.gz" -C "$HOME/pangolin" config
sudo chmod 600 "$HOME/pangolin-config-$STAMP.tar.gz"
sudo docker compose start

sudo tar -czf "$HOME/compose-files-$STAMP.tar.gz" \
  -C "$HOME" apps/docker-compose.yml pangolin-site/docker-compose.yml duckdns/duck.env
sudo chmod 600 "$HOME/compose-files-$STAMP.tar.gz"

sudo docker volume ls | grep -E 'open-webui-data|n8n-data'
```

The archives contain private keys, the database, and the DuckDNS token; keep them off public storage and encrypt them if possible.

Volume backup example (adjust the volume name if your Compose project name differs; stop the apps for a consistent copy):

```bash
cd "$HOME/apps"
STAMP="$(date +%F)"
sudo docker compose stop
sudo docker run --rm \
  -v apps_open-webui-data:/data \
  -v "$HOME":/backup \
  alpine tar czf "/backup/open-webui-data-$STAMP.tar.gz" -C /data .
sudo chmod 600 "$HOME/open-webui-data-$STAMP.tar.gz"
sudo docker compose start
```

Restore the Pangolin config:

```bash
cd "$HOME/pangolin"
sudo docker compose down
sudo tar -xzf "$HOME/pangolin-config-YYYY-MM-DD.tar.gz"
sudo docker compose up -d
```

### 9.4 Logs and monitoring

```bash
cd "$HOME/pangolin"
sudo docker compose logs -f pangolin traefik gerbil
```

If CrowdSec is installed:

```bash
sudo docker exec crowdsec cscli metrics
```

CrowdSec enables Traefik access logging. The installer sets up log rotation; if you installed without CrowdSec, monitor disk usage and add rotation if you enable access logs manually.

### 9.5 Security checklist

- [ ] SSH key authentication only; password login disabled and verified with `sudo sshd -T`.
- [ ] OCI Security List allows only SSH and the Pangolin ports (`80/tcp`, `443/tcp`, `51820/udp`, `21820/udp`; `443/udp` only if you want HTTP/3).
- [ ] No application port is published on `0.0.0.0`; CrowdSec's `6060/tcp` is removed or blocked.
- [ ] Pangolin admin password is strong and unique.
- [ ] TOTP enabled for every admin account (enforcement requires Enterprise).
- [ ] Backups exist and have been test-restored.
- [ ] Updates are applied regularly, with a backup first.
- [ ] DuckDNS token, `config/config.yml`, and `~/pangolin-site/docker-compose.yml` are not committed to Git.
- [ ] CrowdSec bot detection is disabled unless all integrations were tested.
- [ ] The OCI public IP is reserved, or the DuckDNS updater is confirmed working.

---

## 10. Troubleshooting

| Symptom | Likely cause | Fix |
| :--- | :--- | :--- |
| Dashboard does not load | DNS, OCI Security List, host firewall, or certificate | Check `dig`, OCI ingress rules, `sudo iptables -L INPUT -n`, and `sudo docker compose logs traefik` |
| Certificate warning on first load | Let's Encrypt challenge still pending | Wait a minute, refresh, and check that port `80` is reachable |
| `too many redirects` | App thinks it is on HTTP, or proxy headers are wrong | Set `N8N_PROTOCOL=https` and `WEBHOOK_URL=https://...`; check Traefik logs |
| `502` or `504` on a resource | Target unreachable from the site connector | Run `curl -I http://127.0.0.1:3000` on the site host; confirm the site is online |
| Site stays offline | Wrong endpoint, ID, secret, or blocked UDP | Check `sudo docker compose logs pangolin-site`; confirm UDP `51820` in OCI and iptables |
| Site stays offline when the connector runs on the Pangolin host | The connector cannot reach Gerbil's public UDP endpoint (hairpin NAT) | Check UDP `51820` from the host to the public IP; if it fails, run the connector on another machine, or use a Local Site with the apps attached to `pangolin_frontend` |
| Setup token is missing | Installer output scrolled past, or containers were not started | Run `sudo docker logs pangolin` and look for `SETUP TOKEN`; start the containers if needed |
| CrowdSec metrics port `6060` is reachable from the internet | The CrowdSec service publishes `6060/tcp` | Remove the `ports:` entry under `crowdsec` in `docker-compose.yml`, or block `6060` in OCI |
| SSH password login still works | A cloud-init `sshd_config.d` file is read before your override | Use a `00-` prefix and verify the effective value with `sudo sshd -T` |
| n8n webhook redirects to login | Bypass rule missing or path depth mismatch | Add `webhook/*` (or `webhook/*/*`) under **Rules → Bypass Auth** |
| n8n webhook returns `404` | Wrong path or workflow inactive | Use the production `/webhook/...` URL, not `/webhook-test/...`; activate the workflow |
| Open WebUI loads but chat does not stream | WebSocket blocked | Check browser dev tools and Traefik logs; ensure no intermediary blocks WebSockets |
| DuckDNS record does not update | Wrong token, cron not running, or script permission | `cat ~/duckdns/duck.log`, `crontab -l`, and run `~/duckdns/duck.sh` manually |
| `iptables` rules disappear after reboot | Rules not saved | Save the base `INPUT` rules before installing Docker with `sudo netfilter-persistent save`; Docker recreates its own NAT rules on start |
| Port `3000` is reachable from the internet | App published on `0.0.0.0` | Change the port mapping to `127.0.0.1:3000:8080` |
| Let's Encrypt rate limit | Too many certificate requests | Wait, reduce resource churn, and avoid repeated stack recreation |

---

## 11. Validation and Limitations

This guide was checked against the official Pangolin documentation and live endpoints where possible. The following items were verified while preparing this version:

| Check | Method | Result |
| :--- | :--- | :--- |
| Installer URL | Downloaded `https://static.pangolin.net/get-installer.sh` | Works; downloads the release installer |
| Installer prompts | Inspected the `installer_linux_amd64` 1.27.2 binary strings and the installer source | Confirmed installation directory, edition, PostgreSQL, base domain, dashboard domain, email, Gerbil, SMTP, IPv6, MaxMind, start-containers, runtime, CrowdSec, and bot-detection prompts |
| Installer directory default | Reviewed `install/main.go` | Default is `/opt/pangolin`; the guide uses an explicit `~/pangolin` path |
| Setup token output | Reviewed `install/main.go` and Pangolin logs documentation | Token is printed after startup; no admin email/password prompt |
| CrowdSec ports | Reviewed `install/config/crowdsec/docker-compose.yml` and `install/crowdsec.go` | CrowdSec is merged into the main Compose file and publishes `6060/tcp`; the guide warns to remove or block it |
| HTTP/3 default | Reviewed the default Compose and Traefik templates | `443/udp` is published and HTTP/3 is enabled by default; opening it in OCI is optional |
| SSH override order | Checked OpenSSH first-value semantics and the Ubuntu `sshd_config.d` include path | Guide uses a `00-` prefix and verifies with `sshd -T` |
| Resource and target labels | Reviewed Pangolin UI messages | Guide uses the `HTTP(S)`, `Address`, and `Port` labels |
| DuckDNS wildcard | Live DNS query for a nested subdomain of a DuckDNS domain | Nested name resolved to the same IP |
| DuckDNS PSL status | Fetched the Public Suffix List | `duckdns.org` is listed |
| `fosrl/pangolin-cli` image | Docker Hub API | `latest` and versioned tags exist |
| Pangolin release | GitHub Releases API | Latest stable at the time: `1.27.2` |
| Compose files | Parsed with `yq` | Valid YAML |
| Site connector entrypoint | Inspected `fosrl/cli` `entrypoint.sh` | Confirms `SITE_ID`/`SITE_SECRET` automatically run `up site` |
| Live OCI/Docker deployment | Not performed in this environment | Not executed end to end |

**Limitations:** A live OCI instance, Docker daemon, and public DNS zone were not available in the preparation environment. The commands are based on the official docs and validated syntax, but you should still run the verification steps after each phase.

---

## Appendix A: File Map

```text
~/pangolin/
├── docker-compose.yml
└── config/
    ├── config.yml
    ├── db/
    │   └── db.sqlite
    ├── key
    ├── privateConfig.yml   # only with Redis/Enterprise
    ├── letsencrypt/
    │   └── acme.json
    └── traefik/
        ├── traefik_config.yml
        ├── dynamic_config.yml
        └── logs/
            └── access.log

~/pangolin-site/
└── docker-compose.yml

~/apps/
└── docker-compose.yml

~/duckdns/
├── duck.sh
└── duck.env
```

Paths assume you entered `~/pangolin` at the installer prompt. If you accepted `/opt/pangolin`, substitute that path. `traefik/logs/access.log` exists when access logging is enabled (for example, with CrowdSec). With CrowdSec, `config/crowdsec/` also exists.

---

## Appendix B: Command Cheat Sheet

```bash
# Pangolin stack
cd ~/pangolin
sudo docker compose ps
sudo docker logs pangolin | grep -A2 -B2 'SETUP TOKEN'
sudo docker compose logs -f pangolin traefik gerbil
sudo docker compose down
sudo docker compose pull && sudo docker compose up -d

# Site connector
cd ~/pangolin-site
sudo docker compose ps
sudo docker compose logs -f pangolin-site

# Applications
cd ~/apps
sudo docker compose ps
sudo docker compose logs -f

# Firewall and ports
sudo ss -tulpn
sudo iptables -L INPUT -n --line-numbers
sudo sshd -T | grep -i '^passwordauthentication'
# Save only before Docker is installed; Docker manages its own NAT rules.
sudo netfilter-persistent save

# DuckDNS
~/duckdns/duck.sh && cat ~/duckdns/duck.log
crontab -l

# DNS checks
getent ahostsv4 pangolin.mycloudstack.duckdns.org
```

These commands assume the installer was pointed at `~/pangolin`. Use `/opt/pangolin` if you accepted the default.

---

## Appendix C: References

* [Pangolin documentation](https://docs.pangolin.net)
* [Pangolin quick install](https://docs.pangolin.net/self-host/quick-install)
* [Pangolin DNS and networking](https://docs.pangolin.net/self-host/dns-and-networking)
* [Pangolin sites](https://docs.pangolin.net/manage/sites/understanding-sites)
* [Pangolin site installation](https://docs.pangolin.net/manage/sites/install-site)
* [Pangolin resources](https://docs.pangolin.net/manage/resources/understanding-resources)
* [Pangolin targets](https://docs.pangolin.net/manage/resources/public/targets)
* [Pangolin authentication](https://docs.pangolin.net/manage/resources/public/authentication)
* [Pangolin rules](https://docs.pangolin.net/manage/access-control/rules)
* [Pangolin MFA](https://docs.pangolin.net/manage/access-control/mfa)
* [Pangolin CrowdSec guide](https://docs.pangolin.net/self-host/community-guides/crowdsec)
* [Pangolin updates](https://docs.pangolin.net/self-host/how-to-update)
* [Pangolin installer source](https://github.com/fosrl/pangolin/tree/main/install)
* [DuckDNS](https://www.duckdns.org)
* [Oracle Cloud reserved public IPs](https://docs.oracle.com/en-us/iaas/Content/Network/Tasks/managingpublicIPs.htm)
* [Open WebUI documentation](https://docs.openwebui.com)
* [n8n documentation](https://docs.n8n.io)
* [Docker packet filtering and firewalls](https://docs.docker.com/engine/network/packet-filtering-firewalls/)
