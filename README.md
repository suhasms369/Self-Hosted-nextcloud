# 🏠 Self-Hosted Cloud Server with Cloudflare Tunnel

> Exposing a home-based Nextcloud instance to the public internet — permanently, securely, and for free — using Cloudflare Tunnel and a custom domain.

---

## 📌 Project Overview

This project documents how I set up a self-hosted **Nextcloud** instance on a home Ubuntu server and made it publicly accessible via a permanent custom domain (`cloudnext.syslk.space`) using **Cloudflare Tunnel** — without any port forwarding, static IP, or paid hosting.

The goal was to understand how real infrastructure works: DNS resolution, reverse proxying, tunneling, and security hardening — hands-on, from scratch.

---

## 🧱 Architecture

```
Browser (anywhere in the world)
        │
        ▼
https://cloudnext.syslk.space
        │
        ▼
Cloudflare Edge (DNS + WAF + HTTPS termination)
        │
        ▼
Cloudflare Tunnel (persistent outbound connection)
        │
        ▼
cloudflared daemon (running on home server)
        │
        ▼
Nextcloud on localhost:80 (Ubuntu, i5 2nd Gen, 8GB RAM)
```

**Key insight:** The home server never opens any inbound ports. Instead, `cloudflared` dials *out* to Cloudflare and keeps a persistent tunnel open. All traffic flows back through this tunnel — no port forwarding, no static IP required.

---

## 🛠️ Stack

| Component | Tool | Purpose |
|-----------|------|---------|
| Cloud storage | Nextcloud (snap) | Self-hosted file/sync server |
| Tunnel | Cloudflare Tunnel (`cloudflared`) | Expose server without open ports |
| DNS | Cloudflare | Nameserver, routing, WAF |
| Domain registrar | Namecheap | Domain registration |
| Domain | `syslk.space` | Custom permanent domain |
| OS | Ubuntu 24.04 LTS | Server OS |
| Security | Cloudflare WAF, HSTS, Bot Protection | Public-facing hardening |

---

## 🗺️ Journey & Decision Log

This section documents every major decision, problem, and workaround encountered — because the path matters as much as the destination.

---

### Phase 1 — The Random URL Problem

**Problem:**
Cloudflare's quick tunnel (`cloudflared tunnel --url http://localhost:80`) generates a random URL like `https://random-words.trycloudflare.com` every time the process restarts. There's no persistence — every session requires re-trusting the domain and reconfiguring clients.

**What we tried:**
- Cloudflare named tunnels require a domain added to Cloudflare's dashboard
- Cloudflare only accepts **root domains** (e.g. `example.com`) — not subdomains
- Free subdomain services like Afraid.org (`syslk.mooo.com`) could not be added to Cloudflare because `mooo.com` is not owned by us — Cloudflare needs nameserver control

**Dead ends:**

| Option | Why it failed |
|--------|--------------|
| Afraid.org subdomain | Can't change nameservers on a shared domain |
| Freenom free domain (.tk/.ml) | Service is defunct — website broken |
| DuckDNS alone | No nameserver delegation — Cloudflare rejects it |
| GoDaddy ₹1 offer | Forces 3-year purchase — actual cost ~₹2100 upfront |

**Solution:**
Purchased `syslk.space` on **Namecheap** (~₹108 first year). This gave us a real root domain with full nameserver control.

---

### Phase 2 — DNS & Nameserver Setup

**How it works:**
When someone types `cloudnext.syslk.space`, their browser starts a DNS resolution chain:

```
Browser → ISP DNS Resolver
        → Root DNS servers ("who handles .space?")
        → .space TLD server ("who handles syslk.space?")
        → Cloudflare nameservers ("what is cloudnext.syslk.space?")
        → Cloudflare answers with its own edge IP
```

**Steps taken:**
1. Added `syslk.space` to Cloudflare dashboard → got assigned nameservers:
   ```
   noel.ns.cloudflare.com
   annabel.ns.cloudflare.com
   ```
2. Updated nameservers on Namecheap from default (`registrar-servers.com`) to Cloudflare's
3. Waited ~10 minutes for propagation
4. Cloudflare sent confirmation email — DNS active ✅

**Key concept:**
Namecheap's role ends after the nameserver update. It now only holds the domain registration. All DNS queries are answered by Cloudflare, not Namecheap.

---

### Phase 3 — Cloudflare Tunnel Setup

**How the tunnel works (low level):**

`cloudflared` on the home server makes an **outbound HTTPS/QUIC connection** to Cloudflare's edge. This connection stays permanently open.

```
Home Server ══════ QUIC/TLS tunnel ══════ Cloudflare Edge
            (outbound, initiated by server)
```

When a request arrives at `cloudnext.syslk.space`:
- Cloudflare receives it at the edge
- Wraps it in the tunnel protocol
- Sends it through the open connection to `cloudflared`
- `cloudflared` forwards it to `localhost:80` (Nextcloud)
- Response travels back the same way

**Steps taken:**
1. Created a named tunnel via Cloudflare Zero Trust dashboard
2. Ran the install command on the server — `cloudflared` registered with Cloudflare
3. Configured public hostname:
   - Subdomain: `cloudnext`
   - Domain: `syslk.space`
   - Service type: `HTTP`
   - URL: `192.168.1.50:80`
4. Tunnel showed **healthy** status ✅

**Problem encountered:**
Initial config used `localhost:80` but Nextcloud was bound to the LAN IP `192.168.1.50:80`. The tunnel returned connection errors until the URL was corrected to the actual LAN IP.

---

### Phase 4 — Nextcloud Configuration

Once the tunnel was live, Nextcloud threw security warnings and login issues because it didn't know it was being accessed through a reverse proxy.

**config.php changes made:**

```php
'trusted_domains' =>
  array (
    0 => 'localhost',
    1 => 'cloudnext.syslk.space',
  ),
'trusted_proxies'        => ['127.0.0.1'],
'forwarded_for_headers'  => ['HTTP_X_FORWARDED_FOR'],
'overwriteprotocol'      => 'https',
'overwritehost'          => 'cloudnext.syslk.space',
'overwrite.cli.url'      => 'https://cloudnext.syslk.space',
'default_phone_region'   => 'IN',
```

**Why each line matters:**

| Config key | Reason |
|-----------|--------|
| `trusted_domains` | Nextcloud rejects requests from unrecognized hostnames by default |
| `trusted_proxies` | Without this, all requests appear to come from Cloudflare's IP — triggers brute force throttle |
| `forwarded_for_headers` | Tells Nextcloud to read the real visitor IP from Cloudflare's header |
| `overwriteprotocol` | Forces Nextcloud to generate `https://` links internally |
| `overwritehost` | Ensures redirects and share links use the correct public hostname |
| `overwrite.cli.url` | Required for background jobs and CLI commands |

**Additional fixes run:**
```bash
# Fix missing database indices
sudo nextcloud.occ db:add-missing-indices

# Fix brute force throttle after misconfigured proxy
sudo nextcloud.occ security:bruteforce:reset 192.168.1.115

# Run mimetype migrations
sudo nextcloud.occ maintenance:repair --include-expensive
```

---

### Phase 5 — Security Hardening

Since the server is publicly accessible, several security layers were configured:

**Cloudflare-side:**

| Feature | Status | Notes |
|---------|--------|-------|
| Always Use HTTPS | ✅ Enabled | Forces HTTP → HTTPS redirect at edge |
| Bot Fight Mode | ✅ Enabled | Challenges automated bot traffic |
| Block AI Bots | ✅ Enabled | Blocks AI training crawlers |
| Browser Integrity Check | ✅ Enabled | Blocks suspicious HTTP headers |
| DDoS Protection | ✅ Always active | Automatic, no config needed |
| WAF Managed Ruleset | ✅ Active | Cloudflare-maintained exploit rules |

**Nextcloud-side:**
- HSTS enforced via `overwriteprotocol`
- Brute force protection active with correct IP resolution
- Trusted proxy headers configured
- 2FA (TOTP) available for user accounts

---

### Phase 6 — Cloudflare Worker Fallback (Attempted)

**Goal:** Show a custom "server offline" page when the tunnel is down instead of Cloudflare's generic error.

**Approach tried:**
Deployed a Cloudflare Worker that proxies requests to the tunnel and returns a static HTML fallback page on connection failure. Route `cloudnext.syslk.space/*` was mapped to the Worker.

**Problem:**
The Worker and the Cloudflare Tunnel conflict at the routing layer on the free plan. The Worker intercepted all requests — even when Nextcloud was running — blocking the tunnel entirely.

**Outcome:** Worker route removed. This is a known limitation of combining Workers with Tunnels on the free tier. Custom error pages for Tunnel-backed services require Cloudflare Pro.

---

## 🔁 Full Request Lifecycle (Protocol Level)

What happens when someone visits `cloudnext.syslk.space`:

```
1.  Browser sends UDP DNS query to ISP resolver (port 53)
2.  ISP resolver walks the DNS tree:
      Root → .space TLD → noel.ns.cloudflare.com
3.  Cloudflare returns its edge IP (e.g. 104.21.x.x)
4.  Browser initiates TCP 3-way handshake with Cloudflare edge
      SYN → SYN-ACK → ACK
5.  TLS handshake:
      Client Hello (supported ciphers)
      → Server Hello + certificate (syslk.space)
      → Certificate verified against trusted CA
      → Diffie-Hellman key exchange
      → Encrypted session established
6.  Encrypted HTTP request sent to Cloudflare edge
7.  Cloudflare runs WAF rules, checks bot score
8.  Request wrapped in QUIC, sent through persistent tunnel
9.  cloudflared on home server unwraps the packet
10. New TCP connection to 192.168.1.50:80 (Nextcloud)
11. Nextcloud (PHP):
      → Validates session cookie
      → Queries MySQL for user/file data
      → Returns HTTP 200 + HTML response
12. Response travels back: Nextcloud → cloudflared → tunnel
      → Cloudflare edge → re-encrypted → browser
13. Browser renders Nextcloud interface
```

---

## ⚙️ Setup Commands (Quick Reference)

```bash
# Install cloudflared (Ubuntu/Debian)
curl -L https://pkg.cloudflare.com/cloudflare-main.gpg | \
  sudo tee /usr/share/keyrings/cloudflare-main.gpg > /dev/null
echo "deb [signed-by=/usr/share/keyrings/cloudflare-main.gpg] \
  https://pkg.cloudflare.com/cloudflared any main" | \
  sudo tee /etc/apt/sources.list.d/cloudflared.list
sudo apt update && sudo apt install cloudflared

# Install Nextcloud via snap
sudo snap install nextcloud

# Enable cloudflared as a system service (auto-start on boot)
sudo systemctl enable cloudflared
sudo systemctl start cloudflared

# Fix Nextcloud brute force throttle
sudo nextcloud.occ security:bruteforce:reset <IP>

# Add missing database indices
sudo nextcloud.occ db:add-missing-indices

# Limit journald log size (prevents log spam from killing CPU on older hardware)
# Add to /etc/systemd/journald.conf:
# SystemMaxUse=100M
# RatelimitInterval=30s
# RatelimitBurst=100
sudo systemctl restart systemd-journald
```

---

## 🧠 Key Concepts Learned

- **DNS resolution chain** — how a domain resolves across Root → TLD → authoritative nameservers, and the role TTL plays in caching
- **Nameserver delegation** — the difference between a domain registrar (Namecheap) and a DNS provider (Cloudflare), and why they're separate
- **Reverse proxy headers** — why `X-Forwarded-For` and trusted proxy config matter when a CDN sits in front of your origin
- **Cloudflare Tunnel internals** — outbound-only QUIC connection that eliminates the need for inbound port forwarding entirely
- **TLS handshake** — certificate verification, cipher negotiation, Diffie-Hellman key exchange, and why HTTPS is secure
- **TCP/IP stack** — how packets are addressed, routed hop-by-hop, and reassembled at the destination
- **OSI model in practice** — seeing all 7 layers in action during a single web request
- **Filesystem recovery** — diagnosing and recovering from a read-only filesystem using `fsck` and GRUB recovery mode
- **Linux log management** — using `journalctl`, identifying log spam processes, rate-limiting with `journald.conf`
- **HDD failure diagnosis** — identifying physical bad sectors using `dmesg`, `badblocks`, and kernel I/O error logs

---

## 🚧 Known Limitations

- **Cloudflare free plan** — no custom error pages for tunnel downtime; requires Pro plan
- **Snap-based Nextcloud** — `snapd-desktop-integration` and `canonical-livepatch` can cause runaway log spam on older hardware; remove unnecessary snaps
- **Home server uptime** — dependent on home power and internet stability
- **Port 25 blocked** — most Indian ISPs block outbound port 25, making self-hosted email from a home connection impractical 

---

## 👤 Author

**Suhas** — CS Engineering Student, BMSCE Bangalore
Building toward Cloud/Security Ops roles.
Domain: [syslk.space](https://syslk.space)
