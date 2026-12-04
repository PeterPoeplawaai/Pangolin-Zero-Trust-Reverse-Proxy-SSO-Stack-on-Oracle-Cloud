# Pangolin Zero-Trust Reverse Proxy & SSO Stack on Oracle Cloud (Ubuntu 24.04 + DuckDNS)

![Pangolin-DuckDNS-Deployment-Architecture-Banner](Pangolin-DuckDNS-Deployment-Architecture.png)

A complete, production-ready deployment guide for **Pangolin** (`fosrl/pangolin`) on an Oracle Cloud Infrastructure (OCI) Ubuntu 24.04 instance using **DuckDNS.org** as a free public DNS provider. This architecture combines **Traefik**, **Gerbil** (WireGuard gateway), and **Pangolin** (identity-aware reverse proxy & SSO dashboard) to protect self-hosted applications like **Open WebUI** and **n8n** behind centralized Single Sign-On (SSO) and Time-Based One-Time Password (TOTP) 2FA.

## Table of Contents

1. [Architecture & Network Topology](#1-architecture--network-topology)
2. [Why Pangolin is the Best Choice](#2-why-pangolin-is-the-best-choice)
3. [Step 1: Oracle Cloud (OCI) & Ubuntu 24.04 Preparation](#3-step-1-oracle-cloud-oci--ubuntu-2404-preparation)
4. [Step 2: DuckDNS.org Configuration & Auto-Updater](#4-step-2-duckdnsorg-configuration--auto-updater)
5. [Step 3: Installing & Configuring Pangolin](#5-step-3-installing--configuring-pangolin)
6. [Step 4: WireGuard Integration (Gerbil & Site Tunnels)](#6-step-4-wireguard-integration-gerbil--site-tunnels)
7. [Step 5: Connecting Open WebUI & n8n with SSO + TOTP 2FA](#7-step-5-connecting-open-webui--n8n-with-sso--totp-2fa)
8. [Maintenance & Security Hardening](#8-maintenance--security-hardening)

---

## 1. Architecture & Network Topology

Oracle Cloud instances use a 1:1 NAT architecture where your Linux network interface (`ens3` or `enp0s6`) only sees the **Private IP (`10.0.0.25`)**, while Oracle's edge gateway routes traffic from your **Public IP (`1.2.3.4`)**. 

Because **DuckDNS** automatically resolves both your base subdomain (`yourdomain.duckdns.org`) and any nested sub-subdomains (`*.yourdomain.duckdns.org`) to `1.2.3.4`, you can host Pangolin and all your protected apps under a single free DuckDNS domain.

```
Internet Clients (HTTPS :443 / WireGuard UDP :51820, :21820)
        │
        ▼  (*.yourdomain.duckdns.org ──► 1.2.3.4)
[ OCI Public IP: 1.2.3.4 ] ──(1:1 NAT)──► [ Ubuntu 24.04 Private IP: 10.0.0.25 ]
                                                  │
                                    ┌─────────────┴─────────────┐
                                    ▼                           ▼
                          [ Gerbil (WireGuard) ]      [ Traefik + Badger ]
                                    │                           │
                        ┌───────────┴───────────┐               ▼
                        ▼                       ▼       [ Pangolin SSO/2FA ]
               [ Remote Homelab ]       [ Local Docker ]        │
               (Pangolin Site CLI)      (Open WebUI/n8n) ◄──────┘
```

---

## 2. Why Pangolin is the Best Choice

When compared to traditional GUI reverse proxies like **Nginx Proxy Manager (NPM)** or **Zoraxy**, Pangolin solves three major infrastructure problems out of the box:

| Feature | Pangolin | Nginx Proxy Manager | Zoraxy |
| :--- | :--- | :--- | :--- |
| **Underlying Engine** | Traefik (Cloud-native, dynamic routing) | Nginx (Static config generation) | Custom Go proxy |
| **Built-in SSO & TOTP 2FA** | **Native** (Users, Roles, 2FA, PINs) | Basic HTTP Auth only (needs Authelia) | Basic Auth / Whitelists |
| **Zero-Port-Forward Tunnels** | **Native** (Gerbil + Pangolin Site WireGuard) | None (requires manual VPN) | None |
| **WebSocket Support** | Automatic (crucial for n8n & Open WebUI) | Manual toggle per host | Automatic |
| **Let's Encrypt SSL** | Automated HTTP-01 & DNS-01 via Traefik | Automated via Certbot | Automated |

* **Eliminates Extra Auth Stacks:** Instead of deploying and maintaining Authentik or Authelia alongside your reverse proxy, Pangolin's **Badger** Traefik plugin enforces authentication and TOTP 2FA at the edge before unauthenticated packets ever touch Open WebUI or n8n.
* **Native WireGuard Mesh:** With **Gerbil** built into the stack, your Oracle Cloud VPS acts as a static-IP WireGuard ingress node. You can proxy containers running locally on `10.0.0.25` *and* seamlessly tunnel services from a home server behind CGNAT without opening home router ports.

---

## 3. Step 1: Oracle Cloud (OCI) & Ubuntu 24.04 Preparation

Oracle Cloud enforces firewall rules at **two** layers: the Cloud Virtual Network (VCN) Security List and the OS-level `iptables` / `netfilter` rules on Ubuntu. Both must be configured.

### 3.1 Configure OCI VCN Security List

1. Log into the **Oracle Cloud Console** $\rightarrow$ **Networking** $\rightarrow$ **Virtual Cloud Networks**.
2. Select your VCN $\rightarrow$ **Security Lists** $\rightarrow$ **Default Security List**.
3. Add the following **Ingress Rules** (Source CIDR: `0.0.0.0/0`):
   * **TCP Port `80`**: HTTP (Required for Let's Encrypt ACME HTTP-01 challenges & HTTP $\rightarrow$ HTTPS redirects).
   * **TCP Port `443`**: HTTPS (Web dashboard and all proxied applications).
   * **UDP Port `51820`**: WireGuard Site Tunnels (Gerbil).
   * **UDP Port `21820`**: WireGuard Client Tunnels (Gerbil).

### 3.2 Configure Ubuntu 24.04 OS Firewall & Docker

SSH into your instance (`ssh ubuntu@1.2.3.4`) and run the following commands to update the system, open the OCI `iptables` rules cleanly, and install Docker:

```bash
# 1. Update system packages
sudo apt update && sudo apt upgrade -y
sudo apt install -y curl git ufw iptables-persistent

# 2. Open required ports in Ubuntu's default OCI iptables rules
sudo iptables -I INPUT 6 -m state --state NEW -p tcp --dport 80 -j ACCEPT
sudo iptables -I INPUT 6 -m state --state NEW -p tcp --dport 443 -j ACCEPT
sudo iptables -I INPUT 6 -m state --state NEW -p udp --dport 51820 -j ACCEPT
sudo iptables -I INPUT 6 -m state --state NEW -p udp --dport 21820 -j ACCEPT
sudo netfilter-persistent save

# 3. Install official Docker Engine & Docker Compose plugin
curl -fsSL https://get.docker.com | sudo sh
sudo usermod -aG docker $USER
newgrp docker
```

---

## 4. Step 2: DuckDNS.org Configuration & Auto-Updater

DuckDNS supports native wildcard resolution: once `yourdomain.duckdns.org` points to `1.2.3.4`, any subdomain you create in Pangolin (such as `pangolin.yourdomain.duckdns.org`, `chat.yourdomain.duckdns.org`, and `n8n.yourdomain.duckdns.org`) automatically resolves to `1.2.3.4` without creating separate DNS records.

### 4.1 Register Your DuckDNS Subdomain

1. Go to [https://www.duckdns.org](https://www.duckdns.org) and sign in (GitHub, Google, Reddit, etc.).
2. Copy your **Account Token** displayed at the top of the page.
3. Under **Domains**, enter your desired subdomain (e.g., `mycloudstack` $\rightarrow$ `mycloudstack.duckdns.org`) and click **Add domain**.
4. Set the **Current IP** to `1.2.3.4` and click **Update IP**.

### 4.2 Set Up an Automated DuckDNS Keep-Alive Updater

Even though OCI Reserved Public IPs (`1.2.3.4`) are static, running a lightweight DuckDNS updater script ensures your domain never expires from inactivity and automatically updates if your public IP ever changes.

```bash
mkdir -p ~/duckdns
cat << 'EOF' > ~/duckdns/duck.sh
#!/bin/bash
echo url="https://www.duckdns.org/update?domains=YOUR_SUBDOMAIN&token=YOUR_DUCKDNS_TOKEN&ip=" | curl -k -o ~/duckdns/duck.log -K -
EOF

# Replace placeholders with your actual subdomain (without .duckdns.org) and token
sed -i 's/YOUR_SUBDOMAIN/mycloudstack/g' ~/duckdns/duck.sh
sed -i 's/YOUR_DUCKDNS_TOKEN/your-actual-token-here/g' ~/duckdns/duck.sh

chmod 700 ~/duckdns/duck.sh
~/duckdns/duck.sh
cat ~/duckdns/duck.log
```

Confirm the output prints `OK`. Next, add a cron job so it checks in every 5 minutes:

```bash
(crontab -l 2>/dev/null; echo "*/5 * * * * ~/duckdns/duck.sh >/dev/null 2>&1") | crontab -
```

### 4.3 Verify DNS Resolution

Test that both your root DuckDNS domain and nested subdomains resolve to `1.2.3.4`:

```bash
getent hosts mycloudstack.duckdns.org
getent hosts pangolin.mycloudstack.duckdns.org
```

Both commands should return `1.2.3.4`.

> **Let's Encrypt Rate Limit Tip:** Because `duckdns.org` is on the Public Suffix List (PSL), each registered subdomain (`mycloudstack.duckdns.org`) gets its own dedicated Let's Encrypt certificate quota. Pangolin uses HTTP-01 challenges by default, which works out of the box with DuckDNS without needing DNS API plugins.

---

## 5. Step 3: Installing & Configuring Pangolin

### 5.1 Run the Official Interactive Installer

Create a dedicated directory for Pangolin and run the official installer script:

```bash
mkdir -p ~/pangolin && cd ~/pangolin
curl -fsSL https://static.pangolin.net/get-installer.sh | bash
sudo ./installer
```

Provide the following answers when prompted by the installer (substituting `mycloudstack` with your DuckDNS subdomain):

* **Base Domain:** `mycloudstack.duckdns.org`
* **Dashboard Subdomain:** `pangolin` (creates `https://pangolin.mycloudstack.duckdns.org`)
* **Let's Encrypt Email:** `your-email@example.com`
* **Install Gerbil (WireGuard Tunneling):** `Yes`
* **Admin Email & Password:** Enter your primary administrator credentials
* **Install CrowdSec:** `Yes` *(Recommended for automated brute-force protection)*

### 5.2 Verify Core Containers & Network Binding

Once the installer finishes, verify that `pangolin`, `gerbil`, and `traefik` are running:

```bash
sudo docker compose ps
```

Note how Pangolin structures networking:
* `gerbil` binds ports `80/tcp`, `443/tcp`, `51820/udp`, and `21820/udp` on the host.
* `traefik` shares Gerbil's network namespace (`network_mode: service:gerbil`) so it seamlessly handles both public HTTPS traffic and tunneled WireGuard traffic.

Log in to `https://pangolin.mycloudstack.duckdns.org` with your admin email and password to access the dashboard.

### 5.3 Enable TOTP 2FA on Your Admin Account

1. In the Pangolin dashboard, click your **User Profile / Settings** in the top-right or sidebar.
2. Navigate to **Security** $\rightarrow$ **Two-Factor Authentication (2FA)**.
3. Scan the QR code using your authenticator app (Bitwarden, 1Password, Google Authenticator, or Ente Auth).
4. Enter the 6-digit verification code and save your backup recovery codes.

---

## 6. Step 4: WireGuard Integration (Gerbil & Site Tunnels)

Pangolin integrates WireGuard natively through **Gerbil** (the server-side WireGuard router running on `1.2.3.4:51820`) and **Sites** (lightweight userspace WireGuard connectors). This allows you to connect both **local containers** on `10.0.0.25` and **remote machines** (such as a home server) without exposing backend ports.

### 6.1 Create a Site in the Pangolin Dashboard

1. Log into `https://pangolin.mycloudstack.duckdns.org`.
2. Navigate to **Sites** $\rightarrow$ **Add Site**.
3. Name your site (e.g., `OCI-Local-Node` for services on `10.0.0.25`, or `Homelab-Node` for a remote machine).
4. Select **Pangolin CLI / Docker** as the connection method.
5. Copy the generated credentials:
   * `PANGOLIN_ENDPOINT` (`https://pangolin.mycloudstack.duckdns.org`)
   * `SITE_ID`
   * `SITE_SECRET`

### 6.2 Deploy the WireGuard Site Connector

Whether you are connecting containers on your Oracle Cloud host (`10.0.0.25`) or a remote server, deploy the site connector via Docker Compose so it establishes an outbound encrypted WireGuard tunnel to Gerbil (`1.2.3.4:51820`):

```bash
mkdir -p ~/pangolin-site && cd ~/pangolin-site
cat << 'EOF' > docker-compose.yml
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

sudo docker compose up -d
```

Return to the Pangolin web UI under **Sites**. Within a few seconds, the site status will switch to **Online (Connected)**, showing active WireGuard tunnel telemetry.

> **Why `network_mode: host`?** Using `network_mode: host` on the site connector allows the WireGuard tunnel to reach any Docker container bound to `127.0.0.1` or `10.0.0.25` without publishing backend ports to `0.0.0.0` (the public internet).

---

## 7. Step 5: Connecting Open WebUI & n8n with SSO + TOTP 2FA

By binding **Open WebUI** and **n8n** strictly to localhost (`127.0.0.1`) or your private IP (`10.0.0.25`), they become completely unreachable directly via `http://1.2.3.4:3000` or `http://1.2.3.4:5678`. All external traffic is forced through Pangolin's HTTPS reverse proxy and SSO + TOTP 2FA login wall.

### 7.1 Deploy Open WebUI & n8n Bound to Localhost (`127.0.0.1`)

Create a stack directory for your applications (replace `mycloudstack.duckdns.org` with your DuckDNS domain):

```bash
mkdir -p ~/apps && cd ~/apps
cat << 'EOF' > docker-compose.yml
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
```

### 7.2 Create Protected Resources in Pangolin

#### A. Configure Open WebUI (`https://chat.mycloudstack.duckdns.org`)

1. In Pangolin, go to **Resources** $\rightarrow$ **Add Resource**.
2. **Name:** `Open WebUI`
3. **Subdomain:** `chat` (Domain: `mycloudstack.duckdns.org`)
4. **Site:** Select `OCI-Local-Node`
5. **Target Configuration:**
   * **Protocol:** `http`
   * **IP / Hostname:** `127.0.0.1` (or `10.0.0.25`)
   * **Port:** `3000`
6. Click **Save**, then open the resource's **Authentication** tab:
   * Toggle **Use Pangolin SSO** $\rightarrow$ **Enabled**.
   * Assign the users or roles permitted to access Open WebUI.
   * Enable **Require 2FA** (ensures any user without TOTP configured cannot bypass the gateway).

#### B. Configure n8n (`https://n8n.mycloudstack.duckdns.org`)

1. Go to **Resources** $\rightarrow$ **Add Resource**.
2. **Name:** `n8n Automation`
3. **Subdomain:** `n8n` (Domain: `mycloudstack.duckdns.org`)
4. **Site:** Select `OCI-Local-Node`
5. **Target Configuration:**
   * **Protocol:** `http`
   * **IP / Hostname:** `127.0.0.1` (or `10.0.0.25`)
   * **Port:** `5678`
6. Click **Save**, then open the **Authentication** tab:
   * Toggle **Use Pangolin SSO** $\rightarrow$ **Enabled**.
   * Assign your authorized users/roles.

#### C. Exempting n8n Webhooks from SSO (Optional)

If external services (like Stripe, GitHub, or Telegram) need to send automated POST requests to n8n webhooks without hitting the human SSO login page:

1. Open your **n8n Automation** resource in Pangolin $\rightarrow$ **Rules / Bypass Paths**.
2. Add an authentication bypass rule for the path prefix:
   ```text
   /webhook/*
   ```
   *(Keep `/webhook-test/*` and `/` protected behind SSO + TOTP 2FA so the n8n editor UI remains locked down.)*

### 7.3 Verify the End-to-End Flow

1. Open an incognito browser window and visit `https://chat.mycloudstack.duckdns.org` or `https://n8n.mycloudstack.duckdns.org`.
2. You will automatically be redirected to `https://pangolin.mycloudstack.duckdns.org` to authenticate with your Pangolin SSO account and **TOTP 2FA code**.
3. Once verified, Pangolin issues a signed session cookie and transparently proxies WebSockets and HTTP traffic directly to your backend container.

---

## 8. Maintenance & Security Hardening

* **Verify No Accidental Public Ports:** Run `sudo ss -tulpn` on your Ubuntu host to confirm that only ports `22` (SSH), `80`, `443`, `51820`, and `21820` are listening on `0.0.0.0`, while `3000` and `5678` are bound exclusively to `127.0.0.1`.
* **Updating the Stack:**
  ```bash
  # Update Pangolin, Gerbil, and Traefik
  cd ~/pangolin && sudo docker compose pull && sudo docker compose up -d

  # Update Open WebUI and n8n
  cd ~/apps && sudo docker compose pull && sudo docker compose up -d
  ```
* **Backup Critical State:** Regularly back up `~/pangolin/config` (which contains your SQLite database `db.sqlite`, WireGuard keys, and Let's Encrypt `acme.json`).
