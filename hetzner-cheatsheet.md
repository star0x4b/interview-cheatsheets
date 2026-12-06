# Hetzner Cheatsheet (Senior DevOps)

This sheet explains how to use Hetzner as a low-cost compute provider, alone or next to a large cloud such as Amazon Web Services (AWS). It covers products, networking, Kubernetes, Terraform, connections to AWS, and risks. It is for interview preparation for a Senior DevOps role. Each section starts with a short explanation, then gives the details. Prices and limits change often, so check the vendor documentation before you quote a number. Terms are explained in the glossary at the end.

---

## Table of Contents

1. [Hetzner Products](#1-hetzner-products)
2. [Hetzner Networking and Storage](#2-hetzner-networking-and-storage)
3. [Kubernetes on Hetzner](#3-kubernetes-on-hetzner)
4. [Terraform for Hetzner](#4-terraform-for-hetzner)
5. [Connecting Hetzner and AWS](#5-connecting-hetzner-and-aws)
6. [Uses and Risks of Hetzner](#6-uses-and-risks-of-hetzner)
7. [Interview Questions](#7-interview-questions)
8. [Glossary](#8-glossary)

---

## 1. Hetzner Products

Hetzner is a German hosting provider with low prices for compute and traffic. It has two main product lines: Hetzner Cloud (virtual machines) and dedicated servers (managed in the Robot console).

| | Hetzner Cloud | Dedicated servers (Robot) |
|---|---|---|
| What | Virtual machines (shared or dedicated vCPU, x86 or ARM) | Physical servers (AMD/Intel, graphics processing unit (GPU) models, large disks) |
| Billing | Hourly, with a monthly cap | Monthly, some with a setup fee. Server auction for used servers. |
| Provisioning | Seconds, by API, command-line interface (CLI) (`hcloud`) or Terraform | Minutes to hours. Install with `installimage` from the rescue system. |
| Locations | Falkenstein (`fsn1`), Nuremberg (`nbg1`), Helsinki (`hel1`), Ashburn (`ash`), Hillsboro (`hil`), Singapore (`sin`) | Germany and Finland only |
| Network | Private networks, Cloud firewalls, Cloud load balancers | vSwitch (virtual LAN, VLAN), can connect to Cloud networks |
| Good for | Elastic workloads, Kubernetes nodes, Continuous Integration (CI) runners | Steady heavy load: databases, batch, GPU, storage |

- Server type names change over time. List the current ones with `hcloud server-type list`.
- Each Cloud location has one data center. There are no Availability Zones (AZs) like in AWS. Use several locations for high availability.
- Locations belong to network zones: `eu-central` (fsn1, nbg1, hel1), `us-east` (ash), `us-west` (hil), `ap-southeast` (sin).
- Included traffic per server is large in the EU and differs by location. Check the current numbers on the price page.
- Hetzner also offers S3-compatible Object Storage in some EU locations.

---

## 2. Hetzner Networking and Storage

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

- Hetzner Cloud has no managed network address translation (NAT) gateway. Give servers a public IP, or run your own NAT server and add a route in the private network.
- Backups are not a database backup strategy. Use `pg_dump` / write-ahead log (WAL) archiving to object storage.
- Dedicated servers have no API firewall like Cloud firewalls. Use the Robot firewall (stateless) plus a host firewall (nftables).

---

## 3. Kubernetes on Hetzner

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

## 4. Terraform for Hetzner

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

## 5. Connecting Hetzner and AWS

Traffic between Hetzner and AWS goes over the public internet. Encrypt it and control the routes. Remember that AWS charges egress for data that leaves AWS.

| Option | How it works | Good for |
|---|---|---|
| **AWS Site-to-Site VPN** | Internet Protocol Security (IPsec) tunnels from a Virtual Private Gateway or Transit Gateway to a virtual private network (VPN) server on Hetzner (strongSwan, VyOS) | Managed AWS side, Border Gateway Protocol (BGP) routing, two tunnels for redundancy |
| **WireGuard** | Simple, fast VPN. Gateway VMs in both clouds, or a mesh between nodes. | Low cost, high throughput, full control |
| **Tailscale / Headscale** | WireGuard mesh with identity and key management. Subnet routers expose Virtual Private Cloud (VPC) and Hetzner ranges. | Fast setup, admin access, small teams |
| **Cloudflare Tunnel / Magic WAN** | Connect services through Cloudflare (see [cloudflare-cheatsheet.md](cloudflare-cheatsheet.md)) | HTTP services, Zero Trust access |

### Design rules
- Plan IP ranges without overlap (for example AWS `10.10.0.0/16`, Hetzner `10.20.0.0/16`).
- Run two VPN gateways on each side. A single gateway is a single point of failure.
- On AWS, disable the source/destination check on the Elastic Compute Cloud (EC2) gateway instance. Add routes in the VPC route tables.
- Lower the maximum transmission unit (MTU) inside tunnels (WireGuard often uses 1420) to avoid fragmentation problems.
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

- To fail over public traffic between AWS and Hetzner, use Cloudflare Load Balancing. See section 6 of [cloudflare-cheatsheet.md](cloudflare-cheatsheet.md#6-load-balancing-and-multi-origin-failover).

---

## 6. Uses and Risks of Hetzner

Hetzner is cheap compute, not a full cloud platform. Use it where low price matters and managed services do not.

Typical uses: CI runners, batch jobs, dedicated GPU servers, dev and staging, a secondary origin behind Cloudflare, high-egress services.

### Risks
| Risk | Mitigation |
|---|---|
| Few managed services (no managed database, queue, Identity and Access Management (IAM), managed Kubernetes) | Keep stateful core systems on AWS/GCP, or invest in operators and runbooks |
| Single data center per location | Spread across locations. Keep backups in another provider. |
| Support model (ticket-based, less hands-on) | Design for self-service recovery. Rebuild servers from code. |
| Account or abuse lock (automated abuse checks) | Keep contact data current, respond fast, have a second provider ready |
| Network to AWS over the internet | VPN with redundancy, monitor latency, accept AWS egress cost |
| Limited capacity of some server types | Allow several server types in automation |
| Hardware failure on dedicated servers | Redundant disks (RAID), replication, disk health monitoring (SMART) |

---

---

## 7. Interview Questions

### "How do you run Kubernetes on Hetzner in production?"
- Self-managed cluster with Talos or k3s, three control plane nodes spread over locations or placement groups.
- hcloud CCM for load balancers and node lifecycle, hcloud CSI for volumes, Cluster Autoscaler with the Hetzner provider.
- Private network for node traffic, Cloud firewalls for public interfaces, Cloudflare in front.
- etcd backups to object storage, upgrades through GitOps, and tested restore.
- For stateful services I prefer to keep the managed database on AWS, or run an operator (CloudNativePG) with backups to object storage.

### "How do you get high availability on Hetzner without Availability Zones?"
- Each Cloud location has one data center. I spread servers over several locations in one network zone (for example `fsn1`, `nbg1`, `hel1`).
- A Hetzner load balancer or a Floating IP moves traffic away from a failed server.
- Volumes are local to one location. I replicate data in the application or the database, not on the disk.
- I keep backups in another provider and rebuild servers from Terraform.
- Trade-off: more locations give more availability, but more latency between nodes.

### "How do you connect Hetzner to AWS privately?"
- There is no private interconnect. Traffic goes over the internet, so I encrypt it.
- Options: AWS Site-to-Site VPN to strongSwan or VyOS on Hetzner, or WireGuard gateways on both sides.
- I run two gateways on each side and plan IP ranges without overlap.
- On AWS, I disable the source/destination check on the gateway instance and add VPC routes. I lower the MTU in the tunnel.
- I monitor tunnel state, latency and packet loss. AWS charges egress for data that goes to Hetzner.

### "When do you use Hetzner, and when do you not?"
- Use it for steady, cheap compute: CI runners, batch jobs, GPU servers, dev and staging, high-egress services.
- Do not use it when the workload needs managed services: database, queue, IAM, managed Kubernetes. Keep those on AWS or Google Cloud Platform (GCP).
- Cost details are in the FinOps sheet ([finops-cost-optimization-cheatsheet.md](finops-cost-optimization-cheatsheet.md)).

---

## 8. Glossary

- **CCM (Cloud Controller Manager)**: the Kubernetes component that connects a cluster to a cloud API.
- **CSI (Container Storage Interface)**: the standard plugin interface for Kubernetes storage.
- **Egress**: data that leaves a network. Clouds usually charge for it per GB.
- **Floating IP**: an extra public IP that you can move between servers in the same network zone.
- **MTU (Maximum Transmission Unit)**: the largest packet size on a link. Tunnels need a smaller MTU.
- **Network zone**: a group of Hetzner Cloud locations. A private network can span only one network zone.
- **Robot**: the Hetzner console and API for dedicated servers.
- **vSwitch**: a Hetzner VLAN that connects dedicated servers to each other and to Cloud networks.
- **WireGuard**: a simple, fast VPN protocol that is part of the Linux kernel.
