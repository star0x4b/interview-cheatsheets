# Cloudflare and Hetzner Cheatsheet (Senior DevOps)

This sheet explains how to use Cloudflare as the edge in front of production traffic. It also explains how to use Hetzner as a low-cost compute provider next to Amazon Web Services (AWS). It is for interview preparation for a Senior DevOps role. Each section starts with a short explanation, then gives the details. Prices and limits change often, so check the vendor documentation before you quote a number. Terms are explained in the glossary at the end.

---

## Table of Contents

**Part A: Cloudflare**
1. [How the Cloudflare Proxy Works](#1-how-the-cloudflare-proxy-works)
2. [DNS](#2-dns)
3. [SSL/TLS Modes and Origin Security](#3-ssltls-modes-and-origin-security)
4. [Caching](#4-caching)
5. [Security: WAF, Rate Limiting, DDoS, Bots](#5-security-waf-rate-limiting-ddos-bots)
6. [Load Balancing and Multi-Origin Failover](#6-load-balancing-and-multi-origin-failover)
7. [Cloudflare Tunnel](#7-cloudflare-tunnel)
8. [Zero Trust, Workers, R2](#8-zero-trust-workers-r2)
9. [Terraform for Cloudflare](#9-terraform-for-cloudflare)

**Part B: Hetzner**

10. [Hetzner Products](#10-hetzner-products)
11. [Hetzner Networking and Storage](#11-hetzner-networking-and-storage)
12. [Kubernetes on Hetzner](#12-kubernetes-on-hetzner)
13. [Terraform for Hetzner](#13-terraform-for-hetzner)
14. [Connecting Hetzner and AWS](#14-connecting-hetzner-and-aws)
15. [Uses and Risks of Hetzner](#15-uses-and-risks-of-hetzner)

**Part C: Troubleshooting and Interview**

16. [Troubleshooting: Cloudflare 5xx Errors](#16-troubleshooting-cloudflare-5xx-errors)
17. [Interview Questions](#17-interview-questions)
18. [Glossary](#18-glossary)

---

# Part A: Cloudflare

## 1. How the Cloudflare Proxy Works

Cloudflare is a reverse proxy and Content Delivery Network (CDN) in front of your origin servers. Clients connect to Cloudflare, and Cloudflare connects to your origin. This gives caching, security and load balancing in one place. The Domain Name System (DNS) answer decides if traffic goes through Cloudflare.

- **Anycast**: every Cloudflare data center announces the same IP addresses with BGP (Border Gateway Protocol). The internet routes each client to the nearest data center.
- **Orange cloud (proxied)**: DNS returns Cloudflare IPs. Traffic goes through Cloudflare. Caching, the Web Application Firewall (WAF) and Distributed Denial of Service (DDoS) protection apply.
- **Grey cloud (DNS-only)**: DNS returns your origin IP. Cloudflare is only the DNS server. No protection, and the origin IP is public.
- The client Transport Layer Security (TLS) session ends at Cloudflare. Cloudflare opens a second connection to the origin.

Flow: `Client → nearest Cloudflare data center (TLS, WAF, cache) → origin (only on cache miss)`

### Important facts
- The origin sees Cloudflare IPs as the source. Read the real client IP from the `CF-Connecting-IP` or `X-Forwarded-For` header. Configure nginx `real_ip` or Apache `mod_remoteip` with the Cloudflare IP ranges.
- Proxied traffic works only on some ports. HTTP: 80, 8080, 8880, 2052, 2082, 2086, 2095. HTTPS: 443, 2053, 2083, 2087, 2096, 8443.
- Non-HTTP traffic (Secure Shell (SSH), databases, game servers) does not go through the normal proxy. Use Spectrum or Cloudflare Tunnel for it.
- Response header `cf-ray` identifies each request. Give it to Cloudflare support when you open a ticket.

---

## 2. DNS

Cloudflare DNS is an authoritative DNS service with fast global propagation. The proxy status of each record decides if Cloudflare features apply.

| Setting | Proxied (orange) | DNS-only (grey) |
|---|---|---|
| DNS answer | Cloudflare anycast IPs | Origin IP |
| Caching, WAF, DDoS | Yes | No |
| TTL | Auto (fixed by Cloudflare) | You set it |
| Use for | Web apps, APIs | Mail (MX targets), SSH, virtual private network (VPN), non-HTTP services, Automatic Certificate Management Environment (ACME) DNS checks |

- **CNAME flattening**: the DNS standard does not allow a CNAME at the zone apex (`example.com`). Cloudflare resolves the CNAME target and returns A/AAAA records instead. This lets you point the apex at a load balancer hostname (for example an AWS Application Load Balancer (ALB)).
- **Partial (CNAME) setup**: your DNS stays at another provider. You point single hostnames at Cloudflare with CNAMEs. Only some plans support it.
- **DNSSEC**: turn it on in Cloudflare, then add the Delegation Signer (DS) record at the registrar.
- Any DNS-only record that points at the same origin IP leaks the origin. Check `mail.`, `ftp.`, `direct.` and old records.

---

## 3. SSL/TLS Modes and Origin Security

Secure Sockets Layer (SSL) is the old name of TLS. The SSL/TLS mode controls how Cloudflare connects to your origin. The client to Cloudflare connection is always encrypted when the client uses HTTPS. The mode decides the Cloudflare to origin part.

| Mode | Cloudflare to origin | Certificate check | Use |
|---|---|---|---|
| **Off** | HTTP only | None | Never in production |
| **Flexible** | HTTP | None | Dangerous. Avoid. |
| **Full** | HTTPS | Not validated (self-signed accepted) | Temporary only |
| **Full (strict)** | HTTPS | Valid, trusted, hostname matches (public certificate authority (CA) or Cloudflare Origin CA) | **Default choice** |
| **Strict (SSL-Only Origin Pull)** | Always HTTPS, even for HTTP visitors | Like Full (strict) | Enterprise |
| **Automatic SSL/TLS** | Cloudflare probes the origin and selects the most secure working mode | — | Good default if you do not manage the mode yourself |

### Why Flexible is dangerous
- Traffic between Cloudflare and the origin is plain HTTP. Anyone on that path can read or change it.
- The user sees a padlock, so the user thinks the connection is safe. This is a false sense of security.
- If the origin redirects HTTP to HTTPS, you get an infinite redirect loop (`ERR_TOO_MANY_REDIRECTS`).

### Origin certificates
- **Cloudflare Origin CA** certificates are free and valid for up to 15 years. Only Cloudflare trusts them. Browsers do not.
- Use them on the origin with Full (strict) mode. Do not use them on DNS-only hostnames.
- A public certificate (for example Let's Encrypt) on the origin also works with Full (strict).

### Authenticated Origin Pulls (AOP)
- Cloudflare presents a client certificate to the origin. This is mutual TLS (mTLS).
- The origin accepts only connections with that certificate. Other clients that know the origin IP cannot connect.
- Use a per-hostname certificate (your own CA) for strong isolation. The global Cloudflare certificate proves only "this is Cloudflare", not "this is my zone".

```nginx
ssl_client_certificate /etc/nginx/certs/cloudflare-origin-pull-ca.pem;
ssl_verify_client on;
```

### Lock the origin (defense in depth)
1. Set Full (strict) with an origin certificate.
2. Allow inbound 443 only from Cloudflare IP ranges (security group, Hetzner firewall).
3. Turn on Authenticated Origin Pulls.
4. Or remove the public IP completely and use Cloudflare Tunnel.

---

## 4. Caching

The Cloudflare cache stores responses at the edge. A high cache hit ratio decreases origin load, latency and egress cost.

### Default behavior
- Cloudflare caches by file extension (images, CSS, JS, fonts and others). It does **not** cache HTML or JSON by default.
- It respects the origin `Cache-Control` header. It does not cache responses with `Set-Cookie`, `private` or `no-store`.
- Check the result in the `cf-cache-status` header: `HIT`, `MISS`, `EXPIRED`, `STALE`, `BYPASS`, `DYNAMIC`, `REVALIDATED`, `UPDATING`.
- `DYNAMIC` means the resource is not eligible for cache by the current rules.

### Cache Rules
Cache Rules replace the old Page Rules for cache settings. A rule has a filter expression and settings.

| Setting | Meaning |
|---|---|
| **Eligible for cache** | Cache this content (for example HTML or API responses) |
| **Edge TTL** | How long Cloudflare keeps the object. Can override the origin header. |
| **Browser TTL** | The `Cache-Control` max-age that Cloudflare sends to the browser |
| **Cache key** | Which request parts make an object unique: host, path, query string, headers, cookies, device type |
| **Bypass cache** | Never cache (for example `/api/*`, `/admin/*`) |
| **Serve stale** | Serve the old object while Cloudflare revalidates it |

### Cache-Control at the origin
```http
# Fingerprinted static assets (app.3f9a2c.js): cache for a long time
Cache-Control: public, max-age=31536000, immutable

# HTML: short cache at the edge, browser must revalidate
Cache-Control: public, max-age=0, s-maxage=60, must-revalidate

# User-specific data
Cache-Control: private, no-store
```
- `s-maxage` applies to shared caches (Cloudflare). `max-age` applies to the browser.
- A long Browser TTL cannot be purged. Purge removes content only from Cloudflare, not from browsers.

### Cache keys
- Remove query strings that do not change the content (`utm_*`, `fbclid`). They fragment the cache and lower the hit ratio.
- Add a header or cookie to the key only if the content really depends on it (for example language).
- Too many key parts mean many cache variants and a low hit ratio.

### Purge
- Purge by URL, by hostname, by prefix, by cache tag, or purge everything. Available options depend on the plan.
- Purge everything sends all traffic to the origin at once. Avoid it under load.
- Better: use versioned file names for assets, and purge only HTML and API objects after a deploy.

```bash
curl -X POST "https://api.cloudflare.com/client/v4/zones/$ZONE_ID/purge_cache" \
  -H "Authorization: Bearer $CF_API_TOKEN" \
  -H "Content-Type: application/json" \
  --data '{"files":["https://example.com/index.html"]}'
```

### Tiered Cache and Cache Reserve
- **Tiered Cache**: edge data centers ask a regional upper-tier data center before the origin. Fewer requests reach the origin.
- **Cache Reserve**: a persistent cache layer built on R2 for long-lived objects. It is a paid add-on.

---

## 5. Security: WAF, Rate Limiting, DDoS, Bots

Cloudflare blocks attacks before they reach the origin. Each layer handles a different type of threat.

| Feature | What it does |
|---|---|
| **WAF managed rules** | Web Application Firewall (WAF) rulesets: Cloudflare Managed Ruleset and the Open Worldwide Application Security Project (OWASP) Core Ruleset. They block SQL injection, Cross-Site Scripting (XSS), known Common Vulnerabilities and Exposures (CVEs). |
| **WAF custom rules** | Your own expressions: block countries, Autonomous System Numbers (ASNs), paths, user agents. Actions: block, managed challenge, log, skip. |
| **Rate limiting rules** | Count requests per IP (or header, cookie, API key) over a period. Block or challenge above a threshold. |
| **DDoS protection** | Automatic and unmetered for L3/L4 (network) and L7 (HTTP) attacks on all plans |
| **Bot management** | Bot score (1–99) per request. Bot Fight Mode and the full Bot Management product (higher plans). |
| **Managed challenge** | Cloudflare selects a non-interactive or interactive check (Turnstile) for the client |
| **API Shield** | Schema validation, mTLS for API clients, discovery of API endpoints |

### Good practices
- Start new WAF rules in **Log** mode. Check false positives in Security Events. Then change to Block.
- Rate limit login, password reset and expensive search endpoints. Use a key that fits (IP, or an API key header).
- Use `Skip` rules for trusted sources (monitoring, partners). Keep them narrow.
- Keep all rules in Terraform. Click changes in the dashboard drift from the code.

```text
# Custom rule expression: challenge login requests from outside the EU
(http.request.uri.path eq "/login" and not ip.src.continent in {"EU"})
```

---

## 6. Load Balancing and Multi-Origin Failover

Cloudflare Load Balancing distributes traffic between origin pools and removes unhealthy origins. It works at the edge, so it can fail over between clouds (for example AWS and Hetzner).

### Building blocks
| Object | Meaning |
|---|---|
| **Monitor** | A health check: HTTP(S) or TCP, path, expected status code and body, interval, retries |
| **Pool** | A group of origins (for example "aws-eu" with an ALB, "hetzner-fsn" with two servers). Has a health threshold. |
| **Load balancer** | A hostname that sends traffic to pools by a steering policy. Has a fallback pool. |
| **Health check regions** | Cloudflare checks from several regions. A pool is unhealthy when most regions see it fail. |

### Steering policies
| Policy | Behavior |
|---|---|
| **Off (failover)** | Use pools in the listed order. Use the next pool when the first one is unhealthy. |
| **Random / weighted** | Split traffic by weight (for example 80% AWS, 20% Hetzner) |
| **Dynamic** | Send traffic to the pool with the lowest measured round-trip time (RTT) |
| **Geo** | Map regions or countries to pools |
| **Proximity** | Send traffic to the nearest pool by GPS coordinates |
| **Least outstanding requests / least connections** | Send traffic to the least busy pool or origin |

### AWS + Hetzner failover design
- Pool 1: AWS (ALB in front of Elastic Kubernetes Service (EKS)). Pool 2: Hetzner (load balancer or servers). Use failover steering, or weighted steering for active-active.
- Use a deep health check path (`/healthz` that checks critical dependencies). A shallow check misses a broken database.
- Turn on **session affinity** only if the app needs it. It slows failover for existing users.
- Data is the hard part. Both pools need the same data: a replicated database, or a primary in one cloud that the other cloud reads with higher latency.
- Test failover regularly. Disable a pool and watch traffic move.
- DNS-based failover (Route 53 health checks) is the alternative. Client DNS caches make it slower than Cloudflare proxy failover.

---

## 7. Cloudflare Tunnel

Cloudflare Tunnel connects an origin to Cloudflare with outbound connections only. The origin does not need a public IP or open inbound ports, so attackers cannot reach it directly.

- The `cloudflared` daemon runs next to the app (virtual machine (VM), container, or Kubernetes Deployment). It opens outbound connections to Cloudflare data centers.
- Run at least 2 replicas of `cloudflared` for high availability.
- A proxied CNAME points the hostname at `<tunnel-id>.cfargotunnel.com`.
- The tunnel can also give private network access (to IP ranges) for Zero Trust users through WARP.

```bash
cloudflared tunnel login
cloudflared tunnel create app
cloudflared tunnel route dns app app.example.com
cloudflared tunnel run app
```

```yaml
# /etc/cloudflared/config.yml
tunnel: <TUNNEL-UUID>
credentials-file: /etc/cloudflared/<TUNNEL-UUID>.json
ingress:
  - hostname: app.example.com
    service: http://localhost:8080
  - hostname: grafana.example.com
    service: http://grafana.monitoring.svc:3000
  - service: http_status:404
```

- The last ingress rule must be a catch-all.
- Remotely managed tunnels (token-based, configured in the dashboard or Terraform) are easier to run in Kubernetes.
- If the tunnel is down, users get error 1033 (Argo Tunnel error).

---

## 8. Zero Trust, Workers, R2

These products extend Cloudflare from a proxy to an access layer, an edge compute platform and an object store.

### Zero Trust / Access
- **Access** is an identity-aware proxy. It puts single sign-on (SSO) in front of internal apps (Grafana, Argo CD, admin panels). It replaces a VPN for web apps.
- Policies use identity provider groups, email domains, device posture, country.
- **Gateway** filters DNS and HTTP traffic of employees. The **WARP** client sends device traffic to Cloudflare.
- Access sends a signed JSON Web Token (JWT) (`Cf-Access-Jwt-Assertion` header). The origin can verify it as a second check.

### Workers
- Workers run JavaScript, TypeScript or WebAssembly at the edge in V8 isolates. Cold starts are very short.
- Use cases: redirects, header changes, A/B tests, authentication at the edge, API gateways, image or HTML changes.
- Storage options: KV (key-value, eventually consistent), D1 (SQLite), Durable Objects (strong consistency), R2, Queues.
- Workers have CPU time and memory limits. They do not replace long-running backend services.

### R2 object storage
R2 is Amazon Simple Storage Service (S3)-compatible object storage with **no egress fees**. You pay for storage and for operations.

| Item | Detail |
|---|---|
| API | S3-compatible API (most S3 SDKs and tools work, with endpoint `https://<account_id>.r2.cloudflarestorage.com`), Workers API |
| Egress | Free to the internet, through the S3 API, Workers and `r2.dev` |
| Operations | Class A (write, list) and Class B (read) are billed per million requests |
| Storage classes | Standard, Infrequent Access (minimum storage duration and retrieval fee) |
| Object size | Up to about 5 GiB in one PUT. Up to about 5 TiB with multipart upload. |
| Public access | Custom domain on the bucket (with Cloudflare cache) or the `r2.dev` domain (for development) |
| Data migration | Super Slurper (bulk copy) and Sippy (copy on first read) from S3 and other stores |

- **Use cases**: public downloads, media, machine learning (ML) datasets and model files, static assets, backups copied to other clouds.
- **Trade-offs**: not all S3 features exist (check the compatibility list). There are fewer location choices than S3.
- For many small objects, the operation cost can be larger than the storage cost.

---

## 9. Terraform for Cloudflare

Manage Cloudflare with Terraform so that DNS, rules and settings are reviewed and reproducible. Provider version 5 renamed many resources. For example, `cloudflare_record` (v4) is now `cloudflare_dns_record` (v5), and `value` is now `content`.

```hcl
terraform {
  required_providers {
    cloudflare = {
      source  = "cloudflare/cloudflare"
      version = "~> 5.0"
    }
  }
}

provider "cloudflare" {
  api_token = var.cloudflare_api_token
}

resource "cloudflare_dns_record" "app" {
  zone_id = var.zone_id
  name    = "app.example.com"
  type    = "CNAME"
  content = "my-alb-123456.eu-central-1.elb.amazonaws.com"
  proxied = true
  ttl     = 1 # 1 = automatic (required for proxied records)
}

resource "cloudflare_zone_setting" "ssl" {
  zone_id    = var.zone_id
  setting_id = "ssl"
  value      = "strict"
}
```

- Use an API token with the smallest set of permissions. Do not use the Global API Key.
- Use `cf-terraforming` to generate Terraform code from an existing zone.
- Use `tf-migrate` and `moved` blocks when you move from v4 to v5.

---

# Part B: Hetzner

## 10. Hetzner Products

Hetzner is a German hosting provider with low prices for compute and traffic. It has two main product lines: Hetzner Cloud (virtual machines) and dedicated servers (managed in the Robot console).

| | Hetzner Cloud | Dedicated servers (Robot) |
|---|---|---|
| What | Virtual machines (shared or dedicated vCPU, x86 or ARM) | Physical servers (AMD/Intel, graphics processing unit (GPU) models, large disks) |
| Billing | Hourly, with a monthly cap | Monthly, some with a setup fee. Server auction for used servers. |
| Provisioning | Seconds, by API, CLI (`hcloud`) or Terraform | Minutes to hours. Install with `installimage` from the rescue system. |
| Locations | Falkenstein (`fsn1`), Nuremberg (`nbg1`), Helsinki (`hel1`), Ashburn (`ash`), Hillsboro (`hil`), Singapore (`sin`) | Germany and Finland only |
| Network | Private networks, Cloud firewalls, Cloud load balancers | vSwitch (virtual LAN, VLAN), can connect to Cloud networks |
| Good for | Elastic workloads, Kubernetes nodes, Continuous Integration (CI) runners | Steady heavy load: databases, batch, GPU, storage |

- Server type names change over time. List the current ones with `hcloud server-type list`.
- Each Cloud location has one data center. There are no Availability Zones (AZs) like in AWS. Use several locations for high availability.
- Locations belong to network zones: `eu-central` (fsn1, nbg1, hel1), `us-east` (ash), `us-west` (hil), `ap-southeast` (sin).
- Included traffic per server is large in the EU and differs by location. Check the current numbers on the price page.
- Hetzner also offers S3-compatible Object Storage in some EU locations.

---

## 11. Hetzner Networking and Storage

Hetzner Cloud gives the basic building blocks of a cloud network. There are fewer features than in AWS, so you build more yourself.

| Feature | Details |
|---|---|
| **Private networks** | An IP range (for example `10.0.0.0/16`) with subnets in one network zone. Servers, load balancers and vSwitch (dedicated servers) can join. Custom routes are possible. |
| **Firewalls** | Stateful, free, inbound and outbound rules. Apply them to servers directly or by label selector. They filter public interfaces, not private network traffic. |
| **Load balancers** | L4 (TCP) and L7 (HTTP/HTTPS with managed certificates). Targets: servers, label selectors, IPs. Health checks. Can use the private network to reach targets. |
| **Volumes** | Block storage attached to one server in the same location. Resize online. |
| **Snapshots** | Manual full image of a server. Billed per GB. Use them as images for new servers. |
| **Backups** | Automatic daily backups with a fixed number of slots. Billed as a percentage of the server price. Not application-consistent. |
| **Primary IPs** | The public IPv4/IPv6 of a server. You can keep them when you delete the server. |
| **Floating IPs** | Extra IPs that you move between servers in the same network zone. Use for failover (with keepalived or a script). The operating system (OS) must configure the IP. |

- Hetzner Cloud has no managed NAT gateway. Give servers a public IP, or run your own NAT server and add a route in the private network.
- Backups are not a database backup strategy. Use `pg_dump` / write-ahead log (WAL) archiving to object storage.
- Dedicated servers have no API firewall like Cloud firewalls. Use the Robot firewall (stateless) plus a host firewall (nftables).

---

## 12. Kubernetes on Hetzner

Hetzner has no native managed Kubernetes product (as of late 2026; check before the interview). You run Kubernetes yourself or use a third-party control plane. Two official components connect Kubernetes to Hetzner Cloud.

### Official integrations
| Component | What it does |
|---|---|
| **hcloud-cloud-controller-manager (CCM)** | Creates Hetzner load balancers for `Service type: LoadBalancer`. Sets node addresses and removes deleted nodes. Configures routes in the private network. |
| **hcloud-csi-driver (CSI)** | Creates and attaches Hetzner volumes for PersistentVolumeClaims (PVCs) |

- Set CCM options with Service annotations, for example `load-balancer.hetzner.cloud/location: fsn1` and `load-balancer.hetzner.cloud/use-private-ip: "true"`.

### Options to run a cluster
| Option | Notes |
|---|---|
| **k3s** | Light Kubernetes distribution. Simple. Good for small and medium clusters. |
| **hetzner-k3s** | CLI tool that creates k3s clusters on Hetzner Cloud with CCM, CSI and autoscaler |
| **kube-hetzner** | Terraform module: k3s on openSUSE MicroOS, automatic upgrades |
| **Talos Linux** | Immutable, API-managed OS only for Kubernetes. No SSH. Strong security. |
| **KubeOne** | Kubermatic tool for cluster lifecycle (create, upgrade) on many providers |
| **Cluster API (CAPH)** | Cluster API provider for Hetzner. Declarative clusters, managed from another cluster. |
| **Third-party managed** | Services that run the control plane for you on your Hetzner account (for example Cloudfleet, Syself, Edka) |

- Cluster Autoscaler has a Hetzner provider. It adds and removes Cloud servers.
- You own etcd backups, upgrades, certificates and the control plane availability.
- Volumes are local to one location. A pod with a volume cannot move to another location.

---

## 13. Terraform for Hetzner

The `hetznercloud/hcloud` provider manages Cloud resources. Dedicated servers (Robot) need other tools or a community provider.

```hcl
terraform {
  required_providers {
    hcloud = {
      source  = "hetznercloud/hcloud"
      version = ">= 1.45"
    }
  }
}

provider "hcloud" {
  token = var.hcloud_token
}

resource "hcloud_network" "main" {
  name     = "main"
  ip_range = "10.0.0.0/16"
}

resource "hcloud_network_subnet" "nodes" {
  network_id   = hcloud_network.main.id
  type         = "cloud"
  network_zone = "eu-central"
  ip_range     = "10.0.1.0/24"
}

resource "hcloud_firewall" "runner" {
  name = "runner"
  rule {
    direction  = "in"
    protocol   = "tcp"
    port       = "22"
    source_ips = [var.admin_cidr]
  }
}

resource "hcloud_server" "runner" {
  count        = 2
  name         = "ci-runner-${count.index}"
  image        = "ubuntu-24.04"
  server_type  = var.server_type # check `hcloud server-type list`
  location     = "fsn1"
  ssh_keys     = [var.ssh_key_name]
  firewall_ids = [hcloud_firewall.runner.id]
  labels       = { role = "ci-runner", team = "platform" }

  network {
    network_id = hcloud_network.main.id
  }

  depends_on = [hcloud_network_subnet.nodes]
}
```

- `depends_on` on the subnet is needed. Without it, the server can be created before the subnet exists.
- Put `labels` on all resources. Firewalls and load balancers can select servers by label.
- Store state in a remote backend (for example S3 or Google Cloud Storage (GCS)). Hetzner Object Storage also works as an S3 backend.

---

## 14. Connecting Hetzner and AWS

Traffic between Hetzner and AWS goes over the public internet. Encrypt it and control the routes. Remember that AWS charges egress for data that leaves AWS.

| Option | How it works | Good for |
|---|---|---|
| **AWS Site-to-Site VPN** | Internet Protocol Security (IPsec) tunnels from a Virtual Private Gateway or Transit Gateway to a VPN server on Hetzner (strongSwan, VyOS) | Managed AWS side, BGP routing, two tunnels for redundancy |
| **WireGuard** | Simple, fast VPN. Gateway VMs in both clouds, or a mesh between nodes. | Low cost, high throughput, full control |
| **Tailscale / Headscale** | WireGuard mesh with identity and key management. Subnet routers expose Virtual Private Cloud (VPC) and Hetzner ranges. | Fast setup, admin access, small teams |
| **Cloudflare Tunnel / Magic WAN** | Connect services through Cloudflare | HTTP services, Zero Trust access |

### Design rules
- Plan IP ranges without overlap (for example AWS `10.10.0.0/16`, Hetzner `10.20.0.0/16`).
- Run two VPN gateways on each side. A single gateway is a single point of failure.
- On AWS, disable the source/destination check on the Elastic Compute Cloud (EC2) gateway instance. Add routes in the VPC route tables.
- Lower the MTU inside tunnels (WireGuard often uses 1420) to avoid fragmentation problems.
- Monitor tunnel state, latency and packet loss. Alert on tunnel down.
- Place Hetzner workloads near the AWS region (for example Falkenstein/Nuremberg near Frankfurt `eu-central-1`) for low latency.

```ini
# /etc/wireguard/wg0.conf on the Hetzner gateway
[Interface]
Address = 10.99.0.2/30
PrivateKey = <hetzner-private-key>
ListenPort = 51820

[Peer]
PublicKey = <aws-public-key>
Endpoint = <aws-gateway-elastic-ip>:51820
AllowedIPs = 10.99.0.1/32, 10.10.0.0/16
PersistentKeepalive = 25
```

---

## 15. Uses and Risks of Hetzner

Hetzner is cheap compute, not a full cloud platform. Use it where low price matters and managed services do not.

Typical uses: CI runners, batch jobs, dedicated GPU servers, dev and staging, a secondary origin behind Cloudflare, high-egress services.

### Risks
| Risk | Mitigation |
|---|---|
| Few managed services (no managed DB, queue, Identity and Access Management (IAM), managed Kubernetes) | Keep stateful core systems on AWS/GCP, or invest in operators and runbooks |
| Single data center per location | Spread across locations. Keep backups in another provider. |
| Support model (ticket-based, less hands-on) | Design for self-service recovery. Rebuild servers from code. |
| Account or abuse lock (automated abuse checks) | Keep contact data current, respond fast, have a second provider ready |
| Network to AWS over the internet | VPN with redundancy, monitor latency, accept AWS egress cost |
| Limited capacity of some server types | Allow several server types in automation |
| Hardware failure on dedicated servers | Redundant disks (RAID), replication, disk health monitoring (SMART) |

---

# Part C: Troubleshooting and Interview

## 16. Troubleshooting: Cloudflare 5xx Errors

Cloudflare 52x errors mean that Cloudflare could not get a good response from your origin. The problem is almost always at the origin or between Cloudflare and the origin, not in Cloudflare itself.

| Code | Meaning | Common causes | What to check |
|---|---|---|---|
| **520** | Unknown error: empty or invalid response from the origin | App crash, connection reset, headers too large | Origin app logs, header size, keepalive settings |
| **521** | Web server is down: the origin refused the connection | Web server stopped, firewall blocks Cloudflare IPs | Is the server listening on 443/80? Allow Cloudflare IP ranges. |
| **522** | Connection timed out: TCP handshake did not finish | Origin overloaded, firewall drops packets, wrong IP in DNS | Security groups, Hetzner firewall, origin IP in DNS, server load |
| **523** | Origin is unreachable | Wrong DNS record, routing problem | DNS record value, origin network |
| **524** | A timeout occurred: TCP connected, but no HTTP response before the proxy read timeout | Slow queries, long reports, long uploads | App latency. Move long work to a background job, or use a DNS-only hostname. Enterprise can raise the timeout. |
| **525** | SSL handshake failed between Cloudflare and the origin | No certificate on origin, no common cipher, Server Name Indication (SNI) problem, AOP misconfiguration | `openssl s_client -connect origin:443 -servername app.example.com` |
| **526** | Invalid SSL certificate (Full (strict) mode) | Expired, self-signed, or hostname mismatch on the origin | Origin certificate dates and Subject Alternative Name (SAN), use Origin CA or public CA |
| **530** | Returned with a 1xxx error | For example 1016 (origin DNS error), 1033 (Tunnel down) | The 1xxx code in the page body |

Debug tip: bypass Cloudflare with `curl -v --resolve app.example.com:443:<origin-ip> https://app.example.com/`. If the origin fails too, the problem is at the origin.

---

## 17. Interview Questions

### "Users report stale content after a deploy. What do you do?"
- I check the response headers: `cf-cache-status`, `Age`, `Cache-Control`. They show if the edge or the browser serves the old object.
- If the edge serves it: I purge the changed URLs (or by tag/prefix). I do not purge everything under load.
- If the browser serves it: purge does not help. The Browser TTL was too long.
- Long-term fix: fingerprinted asset names (`app.3f9a2c.js`) with long TTLs, and short `s-maxage` on HTML. The deploy pipeline purges HTML automatically.

### "The origin IP leaked and the origin is under attack. What do you do?"
- Immediate: allow inbound traffic only from Cloudflare IP ranges at the cloud firewall. This stops direct attacks at the network edge.
- If the volume saturates the link, I move the origin to a new IP (new load balancer or Floating IP) that I never publish.
- I find the leak: DNS-only records, MX records, old DNS history, emails sent from the origin, certificate transparency logs, error pages.
- Prevention: Cloudflare Tunnel (no public IP), Authenticated Origin Pulls, Full (strict) mode, and no DNS-only records to the origin.

### "Route traffic between AWS and Hetzner with failover."
- Cloudflare Load Balancing with two pools: AWS (ALB) and Hetzner (Hetzner load balancer). Failover steering, or weights for active-active.
- Health monitors check a deep `/healthz` from several regions. The fallback pool is the other cloud.
- Data replicates between the clouds over WireGuard or a site-to-site VPN. I decide which side is the database primary.
- I test failover in a planned exercise and document the failback.
- Trade-off: active-active needs data replication in both directions. Active-passive is simpler but the passive side can drift.

### "Cloudflare shows 52x errors. How do you debug them?"
- I identify the exact code. 521 and 522 point to the network or firewall, 524 to a slow app, 525 and 526 to TLS.
- I bypass Cloudflare with `curl --resolve` to the origin IP. If the origin fails too, the problem is at the origin.
- I check the origin logs and metrics at the time of the `cf-ray`.
- I check the firewall allow-list against the current Cloudflare IP ranges, and the SSL mode and origin certificate.

### "How do you increase the cache hit ratio?"
- I check which content is `DYNAMIC` or `BYPASS` in analytics.
- I cache HTML and public API responses with short edge TTLs and serve stale content during revalidation.
- I remove tracking query strings from the cache key and turn on Tiered Cache.
- I make sure the origin does not send `Set-Cookie` on static content.

### "When do you use R2 instead of S3?"
- When many clients download the data (public assets, datasets, model files) and egress is a large part of the cost.
- I keep S3 when AWS services process the data. I also keep it for S3-only features: Lambda events, Glacier classes, deep IAM integration.
- Migration: Sippy copies objects on first read, so there is no big one-time copy.

### "How do you run Kubernetes on Hetzner in production?"
- Self-managed cluster with Talos or k3s, three control plane nodes spread over locations or placement groups.
- hcloud CCM for load balancers and node lifecycle, hcloud CSI for volumes, Cluster Autoscaler with the Hetzner provider.
- Private network for node traffic, Cloud firewalls for public interfaces, Cloudflare in front.
- etcd backups to object storage, upgrades through GitOps, and tested restore.
- For stateful services I prefer to keep the managed database on AWS, or run an operator (CloudNativePG) with backups to object storage.

### "What are the risks of putting Cloudflare in front of everything?"
- Cloudflare becomes a critical dependency. A Cloudflare outage or a bad rule change takes down all sites.
- Mitigation: all config in Terraform with review, staged rule changes (log mode first), a documented plan to switch DNS to grey cloud or another provider.

---

## 18. Glossary

- **ACME**: Automatic Certificate Management Environment. The protocol that Let's Encrypt uses to issue certificates.
- **Anycast**: many servers in different places announce the same IP. The network routes each client to the nearest one.
- **ASN (Autonomous System Number)**: the number of a network on the internet. WAF rules can match it.
- **CA (Certificate Authority)**: an organization or system that signs certificates.
- **CCM (Cloud Controller Manager)**: the Kubernetes component that connects a cluster to a cloud API.
- **CSI (Container Storage Interface)**: the standard plugin interface for Kubernetes storage.
- **Egress**: data that leaves a network. Clouds usually charge for it per GB.
- **MTU (Maximum Transmission Unit)**: the largest packet size on a link. Tunnels need a smaller MTU.
- **mTLS (mutual TLS)**: both sides of a TLS connection show a certificate.
- **OWASP (Open Worldwide Application Security Project)**: a project that publishes web security standards and the Core Ruleset.
- **TTL (Time To Live)**: how long a cache or DNS resolver keeps an answer.
- **vSwitch**: a Hetzner VLAN that connects dedicated servers to each other and to Cloud networks.
