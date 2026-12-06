# Linux, Networking & Security Fundamentals Cheatsheet (Senior DevOps)

This sheet covers the Linux, networking and security basics that a Senior DevOps interview tests. It is for engineers who run production on Amazon Web Services (AWS), Google Cloud Platform (GCP), Kubernetes and Linux hosts. Each section starts with a short explanation, then gives commands, tables and checks. Terms are explained in the glossary at the end.

**Main acronyms:**
- Central processing unit (CPU), Transmission Control Protocol (TCP), Domain Name System (DNS)
- Hypertext Transfer Protocol (HTTP), Transport Layer Security (TLS), Network Address Translation (NAT)
- Classless Inter-Domain Routing (CIDR), Maximum Transmission Unit (MTU), Maximum Segment Size (MSS), Path MTU (PMTU)

## Contents

- **Linux:** [1. Boot and systemd](#1-boot-and-systemd) · [2. Processes and signals](#2-processes-and-signals) · [3. Load average, CPU and memory](#3-load-average-cpu-and-memory) · [4. Disks and filesystems](#4-disks-and-filesystems) · [5. File descriptors and limits](#5-file-descriptors-and-limits) · [6. cgroups v2 and namespaces](#6-cgroups-v2-and-namespaces-how-containers-work) · [7. Performance troubleshooting toolkit](#7-performance-troubleshooting-toolkit) · [8. Kernel tuning with sysctl](#8-kernel-tuning-with-sysctl)
- **Networking:** [9. Network models and TCP](#9-network-models-and-tcp) · [10. MTU, MSS and PMTU problems](#10-mtu-mss-and-pmtu-problems) · [11. DNS](#11-dns) · [12. HTTP versions](#12-http11-http2-and-http3) · [13. TLS and certificates](#13-tls-and-certificates) · [14. Load balancing, NAT, CIDR and routing](#14-load-balancing-nat-cidr-and-routing) · [15. Firewalls and conntrack](#15-firewalls-iptables-nftables-and-conntrack) · [16. Network troubleshooting tools](#16-network-troubleshooting-tools) · [17. What happens when you type a URL](#17-what-happens-when-you-type-a-url)
- **Security:** [18. Host and access security](#18-host-and-access-security) · [19. Secrets and encryption](#19-secrets-and-encryption) · [20. Container and supply chain security](#20-container-and-supply-chain-security) · [21. Cloud attack paths and audit logging](#21-cloud-attack-paths-and-audit-logging)
- [22. Interview questions](#22-interview-questions) · [23. Glossary](#23-glossary)

## 1. Boot and systemd

The boot sequence tells you where to look when a host does not come up. systemd is the init system on almost all modern distributions. It is the first process, with process ID (PID) 1. It starts services, restarts them, and collects their logs.

**Boot flow:** `firmware (BIOS/UEFI) → bootloader (GRUB) → kernel + initramfs → systemd (PID 1) → default.target`

- A **unit** is one object that systemd manages. Types: `.service`, `.socket`, `.timer`, `.mount`, `.target`.
- A **target** is a group of units, for example `multi-user.target` (a server without a graphical interface).
- `After=` sets the start order only. `Wants=`/`Requires=` set the dependency. You usually need both.

```ini
# /etc/systemd/system/api.service
[Unit]
Description=My API
After=network-online.target
Wants=network-online.target

[Service]
User=api
ExecStart=/usr/local/bin/api
Restart=on-failure
LimitNOFILE=65536
MemoryMax=1G
NoNewPrivileges=true
ProtectSystem=strict
ReadWritePaths=/var/lib/api

[Install]
WantedBy=multi-user.target
```

```bash
systemctl daemon-reload                 # after you edit a unit file
systemctl enable --now api              # start now and at boot
systemctl status api
systemctl list-units --failed
systemd-analyze blame                   # slow boot: which unit took longest
journalctl -u api -f                    # follow logs of one unit
journalctl -u api --since "1 hour ago"
journalctl -b -1 -p err                 # errors from the previous boot
journalctl -k                           # kernel messages (like dmesg)
```

- `Restart=on-failure` restarts the service when it exits with an error. `StartLimitBurst` stops a restart loop.
- Use `systemctl edit api` for overrides. It writes a drop-in file and does not change the vendor unit.
- `/etc/security/limits.conf` does **not** apply to systemd services. Set `LimitNOFILE=` in the unit.

## 2. Processes and signals

A process is a running program with a PID. Signals are how the kernel and other processes tell a process to stop, reload or pause. Correct signal handling gives you graceful shutdowns.

| Signal | Number | Meaning | Can the process catch it? |
|---|---|---|---|
| `SIGHUP` | 1 | Terminal closed; by convention "reload config" | Yes |
| `SIGINT` | 2 | Ctrl+C | Yes |
| `SIGKILL` | 9 | Kill now | **No** |
| `SIGTERM` | 15 | Polite stop (default of `kill`) | Yes |

| State (in `ps`/`top`) | Meaning |
|---|---|
| `R` | Running or runnable (waiting for a CPU) |
| `S` | Interruptible sleep (waiting for an event) |
| `D` | Uninterruptible sleep, usually disk or Network File System (NFS) I/O. `kill -9` does not stop it. |
| `Z` | Zombie: the process exited, but the parent did not read its exit code |
| `T` | Stopped |

- A **zombie** uses no memory, only a PID slot. Fix the parent, or kill the parent so that PID 1 adopts and reaps the zombie.
- In a container, your app is often PID 1. PID 1 ignores signals that it has no handler for, and it must reap zombies. Use `tini` or `docker run --init`.
- Kubernetes sends `SIGTERM`, waits for the grace period, then sends `SIGKILL`. Your app must handle `SIGTERM`.

```bash
ps -eo pid,ppid,stat,%cpu,%mem,cmd --sort=-%cpu | head
ps -eo stat,pid,cmd | awk '$1 ~ /^D/'   # processes stuck in D state
kill -TERM <pid>; kill -HUP <pid>
```

## 3. Load average, CPU and memory

These numbers are the first things you see in `uptime` and `top`. You must know what they mean, because they often look bad when the real cause is somewhere else.

### Load average
- Three numbers: the average over 1, 5 and 15 minutes.
- On Linux, it counts tasks that are **running, runnable, and in uninterruptible sleep (D state)**. Other Unix systems count only CPU tasks.
- Compare it with the CPU count (`nproc`). Load 8 on 8 CPUs is full. Load 40 on 8 CPUs is a queue.
- High load with idle CPU usually means tasks wait for disk or network storage (D state). Check `iowait` and `iostat`.

### CPU
- `us` user, `sy` kernel, `wa` waiting for I/O, `st` **steal** (the hypervisor gave your CPU to another virtual machine (VM)), `si` softirq (network packet work).
- High `st` on a cloud VM means that other VMs on the same physical host use the CPU. It can also mean that burstable credits are used up (AWS T-family instances).
- Run queue (`r` in `vmstat`) larger than the CPU count means CPU saturation.

### Memory
- Linux uses free RAM as **page cache** (cached file data). This is normal. The kernel frees it when apps need memory.
- Read the `available` column in `free -m`, not `free`.
- **Swap** moves memory pages to disk. It prevents out-of-memory (OOM) kills, but it makes the app slow. `vm.swappiness` controls how early the kernel swaps.
- Kubernetes nodes usually run without swap. Databases usually use low swappiness.

### OOM killer
The OOM killer stops a process when the kernel cannot free memory.
- It selects the process with the highest `oom_score`. Change the choice with `/proc/<pid>/oom_score_adj` (-1000 means "never kill").
- A **cgroup OOM** (container limit reached) kills only inside that cgroup. A **global OOM** can kill any process on the host.

```bash
free -m
vmstat 1 5
dmesg -T | grep -i -E 'oom|killed process'
cat /proc/<pid>/oom_score
cat /proc/pressure/memory          # PSI: how long tasks waited for memory
```

## 4. Disks and filesystems

"Disk full" is a common incident. The cause is not always big files: inodes and deleted files that are still open also fill a disk.

- An **inode** stores the metadata of one file. A filesystem has a fixed number of inodes. Millions of small files can use all inodes while bytes are still free.
- `df` asks the filesystem how many blocks are used. `du` adds the sizes of files that it can find in the directory tree.

### Why `df` shows full but `du` shows little
1. **Deleted but open files.** A process still holds the file open. The space returns only when the process closes it.
2. **Files hidden under a mount point.** Files were written to `/data` before a volume was mounted over it.
3. **Reserved blocks.** ext4 keeps about 5% for root by default.

```bash
df -h; df -i                               # bytes and inodes
du -xh --max-depth=1 / | sort -h | tail    # biggest directories, one filesystem
lsof +L1                                   # open files with link count 0 (deleted)
: > /proc/<pid>/fd/<fd>                    # truncate a deleted open file without restart
iostat -xz 1                               # %util, await, queue size per device
```

- Fix deleted-open files: restart the process, or truncate the file through `/proc`. Then fix log rotation (`copytruncate` or a reload signal).
- Disk performance: high `await` and high `%util` mean saturation. On cloud disks (AWS Elastic Block Store (EBS), GCP Persistent Disk), also check the input/output operations per second (IOPS) and throughput limits of the volume.

## 5. File descriptors and limits

A file descriptor (FD) is a handle to an open file, socket or pipe. Every network connection uses one FD. A busy proxy or database runs out of FDs before it runs out of CPU.

- Error: `Too many open files` (`EMFILE` per process, `ENFILE` system-wide).
- Per-process limit: `ulimit -n` (soft and hard). System-wide limit: `fs.file-max`. Per-process ceiling: `fs.nr_open`.

```bash
cat /proc/<pid>/limits | grep -i 'open files'
ls /proc/<pid>/fd | wc -l                  # FDs in use now
cat /proc/sys/fs/file-nr                   # allocated, unused, max (system)
```

- For systemd services, set `LimitNOFILE=`. For containers, the runtime sets the limit (Docker `--ulimit`).

## 6. cgroups v2 and namespaces (how containers work)

A container is a normal Linux process. **Namespaces** control what it can see. **cgroups** control how much it can use. Capabilities, seccomp and an overlay filesystem add isolation.

### Namespaces
| Namespace | Isolates |
|---|---|
| `pid` | Process IDs. The container sees its own PID 1. |
| `net` | Interfaces, addresses, routes, ports, iptables |
| `mnt` | Mount points (the container filesystem) |
| `uts` | Hostname |
| `ipc` | Shared memory, message queues |
| `user` | User IDs. Root in the container can map to a normal user on the host. |
| `cgroup` | The view of the cgroup tree |

### cgroups v2
Control groups (cgroups) limit and measure CPU, memory, I/O and PIDs. Version 2 uses one unified tree under `/sys/fs/cgroup`.

| File | Meaning |
|---|---|
| `memory.max` | Hard memory limit. Above it, the OOM killer acts in this cgroup. |
| `memory.events` | Counters, including `oom_kill` |
| `cpu.max` | CPU quota and period. A Kubernetes CPU limit becomes this value. |
| `cpu.stat` | Includes `nr_throttled` and `throttled_usec` |
| `pids.max` | Maximum number of processes (stops fork bombs) |
| `*.pressure` | Pressure Stall Information (PSI) for this cgroup |

```bash
lsns                                        # list namespaces
nsenter -t <pid> -n ss -tlnp                # run host's ss inside a container's net namespace
cat /sys/fs/cgroup/<path>/cpu.stat          # throttling
```

- `nsenter -t <pid> -n` is useful when the container image has no debug tools.

## 7. Performance troubleshooting toolkit

The USE method checks each resource for **Utilization, Saturation and Errors (USE)**. Brendan Gregg's 60-second checklist applies it with standard tools. Run it before you guess.

### The 60-second checklist
| # | Command | What to look for |
|---|---|---|
| 1 | `uptime` | Load average trend (rising or falling) |
| 2 | `dmesg -T \| tail` | OOM kills, disk errors, conntrack drops, TCP errors |
| 3 | `vmstat 1` | `r` (run queue), `si`/`so` (swap), `wa`, `st` |
| 4 | `mpstat -P ALL 1` | One CPU at 100% (single-thread bottleneck) |
| 5 | `pidstat 1` | Which process uses the CPU |
| 6 | `iostat -xz 1` | `await`, `%util`, queue size |
| 7 | `free -m` | `available` memory, swap |
| 8 | `sar -n DEV 1` | Network throughput against the interface limit |
| 9 | `sar -n TCP,ETCP 1` | Connection rate, retransmits |
| 10 | `top` / `htop` | Final check of the whole picture |

### Deeper tools
| Tool | Use it to |
|---|---|
| `ss` | List sockets, queues, TCP state, retransmits (`ss -ti`) |
| `strace -f -tt -p <pid>` | See system calls. High overhead: use it for a short time only in production. |
| `strace -c -p <pid>` | Count system calls and time per call |
| `perf top` | See which functions use the most CPU now |
| `perf record -g -p <pid> -- sleep 30` | Record a CPU profile for a flame graph |
| `sar` | Read history (if `sysstat` collects it) |
| `pidstat -d 1` / `iotop` | Find the process that does the I/O |

## 8. Kernel tuning with sysctl

sysctl changes kernel parameters at run time. Change a value only when a metric or log line shows that you hit its limit. Defaults change between kernel versions and depend on RAM, so read the current value first.

| Parameter | What it controls | When to change it |
|---|---|---|
| `net.core.somaxconn` | Maximum accept queue (listen backlog) per socket. Default 4096 since kernel 5.4, 128 before. | `ListenOverflows` grows in `nstat`. The app must also ask for a big backlog. |
| `net.ipv4.tcp_max_syn_backlog` | Queue of half-open connections (synchronize (SYN) packet received) | SYN floods or very high connection rates |
| `net.netfilter.nf_conntrack_max` | Maximum entries in the connection tracking table | `nf_conntrack: table full, dropping packet` in `dmesg` |
| `fs.file-max` | System-wide FD limit | `ENFILE` errors (rare on modern kernels) |
| `net.ipv4.ip_local_port_range` | Range of ephemeral (client) ports | Many outbound connections to one destination fail with `EADDRNOTAVAIL` |
| `net.ipv4.tcp_tw_reuse` | Reuse `TIME_WAIT` sockets for **outbound** connections | Clients that open many short connections |
| `net.ipv4.tcp_keepalive_time` | Idle time before TCP sends keepalives (default 7200 s) | Idle connections drop at a NAT or load balancer (LB) idle timeout |
| `net.core.rmem_max`, `net.ipv4.tcp_rmem` | Socket buffer sizes | High-bandwidth, high-latency links (large bandwidth-delay product, BDP) |
| `vm.swappiness` | How early the kernel swaps | Lower it for databases |
| `vm.max_map_count` | Memory map areas per process | OpenSearch/Elasticsearch requires at least `262144` |

```bash
sysctl net.core.somaxconn                         # read
sysctl -w net.netfilter.nf_conntrack_max=262144   # change now (lost at reboot)
echo 'net.netfilter.nf_conntrack_max = 262144' > /etc/sysctl.d/99-tuning.conf
sysctl --system                                   # load all files
nstat -az | grep -i -E 'listenoverflow|retrans'
```

- Do not use `net.ipv4.tcp_tw_recycle`. It broke clients behind NAT, and Linux removed it in kernel 4.12.
- On Kubernetes, kube-proxy sets some conntrack values. Node sysctls belong in the node image or the node bootstrap script.

## 9. Network models and TCP

The Open Systems Interconnection (OSI) and TCP/IP models give you a shared vocabulary, for example "a Layer 4 (L4) problem". Transmission Control Protocol (TCP) behaviour explains most timeouts, slow connections and port exhaustion.

| OSI layer | TCP/IP layer | Examples | Tools |
|---|---|---|---|
| 7 Application, 6 Presentation, 5 Session | Application | HTTP, DNS, TLS, gRPC | `curl`, `dig`, `openssl` |
| 4 Transport | Transport | TCP, User Datagram Protocol (UDP), QUIC | `ss`, `nc` |
| 3 Network | Internet | Internet Protocol (IP), Internet Control Message Protocol (ICMP), routing | `ping`, `ip route`, `mtr` |
| 2 Data link, 1 Physical | Link | Ethernet, Address Resolution Protocol (ARP) | `ip link`, `ethtool` |

### Handshake and teardown
- **Open (3-way handshake):** `SYN → SYN-ACK → ACK`. It costs one round-trip time (RTT) before data.
- **Close (4-way):** `FIN → ACK`, then `FIN → ACK` from the other side. An `RST` closes at once (error or refused).
- No answer to `SYN` usually means a firewall drop or a routing problem. An immediate `RST` means nothing listens on the port, or a firewall rejects.

### TIME_WAIT
- The side that closes **first** (the active closer) keeps the socket in `TIME_WAIT` for 2×MSL (Maximum Segment Lifetime). On Linux this is a fixed 60 seconds.
- Purpose: it catches late packets and makes sure the last `ACK` arrives.
- `net.ipv4.tcp_fin_timeout` does **not** change `TIME_WAIT`. It controls `FIN_WAIT_2`.
- Many `TIME_WAIT` sockets on a client can use up ephemeral ports. Fixes: connection pooling and keepalive, a wider `ip_local_port_range`, `tcp_tw_reuse=1`.

### Retransmits
- TCP sends a segment again when it gets no `ACK`. The retransmit timeout doubles each time.
- Causes: packet loss, a full queue, a bad link, MTU black holes, an overloaded peer.
- A connect timeout of about 1 s, 3 s or 7 s often means a lost `SYN` that TCP sent again.

```bash
ss -s                                   # summary by state
ss -tan state time-wait | wc -l
ss -tanp '( dport = :5432 )'            # connections to PostgreSQL
ss -ti dst 10.0.1.20                    # rtt, cwnd, retrans per socket
nstat -az TcpRetransSegs
```

## 10. MTU, MSS and PMTU problems

The maximum transmission unit (MTU) is the largest packet a link carries. If a packet is too big and nobody tells the sender, large transfers hang while small requests work.

- Ethernet MTU is 1500 bytes. An AWS Virtual Private Cloud (VPC) supports jumbo frames (9001) inside the VPC. Traffic through an internet gateway or a virtual private network (VPN) uses 1500 or less.
- **MSS** (maximum segment size) is the TCP payload size. For IPv4: `MSS = MTU - 40` (20 bytes IP + 20 bytes TCP), so 1460 for MTU 1500.
- Tunnels add headers (VXLAN, WireGuard, IPsec, GRE). The inner MTU must be smaller.
- **Path MTU Discovery (PMTUD)** uses ICMP "fragmentation needed" messages (type 3, code 4). If a firewall blocks this ICMP, you get a **PMTU black hole**.

**Symptoms:** the TCP handshake works, small requests work, large responses or TLS handshakes hang. Secure Shell (SSH) connects, but `ls` of a big directory freezes.

```bash
ping -M do -s 1472 10.0.2.15       # 1472 + 28 = 1500; lower the size until it passes
ip link show eth0                  # current MTU
tracepath 10.0.2.15                # shows the path MTU
# Clamp MSS on a router or VPN gateway:
iptables -t mangle -A FORWARD -p tcp --tcp-flags SYN,RST SYN -j TCPMSS --clamp-mss-to-pmtu
```

- Fixes: allow ICMP type 3 in security groups and firewalls. Clamp MSS on tunnel gateways. Set a matching MTU on the Container Network Interface (CNI) or VPN interface.

## 11. DNS

The Domain Name System (DNS) maps names to IP addresses. Many outages that look like network problems are DNS problems: bad records, long cache times or a slow resolver.

| Record | Use |
|---|---|
| `A` / `AAAA` | Name to IPv4 / IPv6 address |
| `CNAME` | Alias to another name. Not allowed at the zone apex (`example.com`). |
| `ALIAS` / flattening | Provider feature for apex aliases (Route 53 alias, Cloudflare CNAME flattening) |
| `MX` | Mail servers |
| `TXT` | Free text: SPF, domain verification, DKIM |
| `NS` | Name servers for the zone (delegation) |
| `SOA` | Zone metadata. Its last field sets how long resolvers cache a negative answer. |
| `SRV` | Service host and port |
| `PTR` | Reverse lookup (IP to name) |
| `CAA` | Which certificate authorities can issue certificates for the domain |

### Resolution path
`app → /etc/nsswitch.conf → /etc/hosts → /etc/resolv.conf resolver → recursive resolver → root → top-level domain (TLD) → authoritative server`

- The **TTL** (time to live) says how long a resolver can cache an answer. Lower the TTL **before** a migration, not during it.
- A negative answer (`NXDOMAIN`) is also cached.
- On systemd hosts, `/etc/resolv.conf` often points to `127.0.0.53` (systemd-resolved). Use `resolvectl status` to see the real upstream servers.

### Common failures
| Symptom | Likely cause |
|---|---|
| `NXDOMAIN` | The name does not exist, a typo, or a wrong search domain |
| `SERVFAIL` | The authoritative server is down or DNS Security Extensions (DNSSEC) validation failed |
| Old IP after a change | TTL or app-level caching (for example the Java Virtual Machine (JVM) DNS cache) |
| Works on one host, not on another | Different resolver, `/etc/hosts` entry, or split-horizon DNS |
| Slow or random lookup failures at scale | Resolver rate limit (AWS VPC resolver: 1024 packets per second per network interface), `ndots:5` in Kubernetes |

```bash
dig example.com +short
dig @1.1.1.1 example.com A +noall +answer   # ask a specific resolver; shows TTL
dig +trace example.com                      # follow delegation from the root
dig -x 203.0.113.10                         # reverse lookup
dig example.com NS; dig example.com SOA
```

## 12. HTTP/1.1, HTTP/2 and HTTP/3

The HTTP version changes connection reuse, latency and load balancer behaviour. You must know which version each hop uses.

| | HTTP/1.1 | HTTP/2 | HTTP/3 |
|---|---|---|---|
| Transport | TCP | TCP (TLS in practice) | QUIC over UDP |
| Requests per connection | One at a time (keep-alive reuses the connection) | Many streams at the same time (multiplexing) | Many streams |
| Header format | Text | Binary, HPACK compression | Binary, QPACK compression |
| Head-of-line blocking | Per connection | Fixed at HTTP level, but one lost TCP packet blocks all streams | Fixed. Each stream is independent. |
| Handshake | TCP + TLS | TCP + TLS (ALPN, the TLS protocol negotiation, selects `h2`) | 1 RTT for QUIC with TLS 1.3 built in; 0-RTT on resume |
| Notes | Simple, easy to debug | gRPC needs it | Needs UDP 443 open. Connections survive IP changes (mobile clients). |

- **gRPC and L4:** gRPC keeps long-lived HTTP/2 connections. An L4 load balancer balances connections, not requests. Use a Layer 7 (L7) load balancer or client-side balancing.
- Match idle timeouts. The backend keep-alive timeout must be **longer** than the load balancer idle timeout. If not, you get random 502 errors.

## 13. TLS and certificates

Transport Layer Security (TLS) encrypts traffic and proves the server identity. Expired or wrongly chained certificates cause outages that are easy to prevent.

### TLS 1.3 handshake (1 RTT)
1. **ClientHello:** supported versions, cipher suites, a key share, **Server Name Indication (SNI)** (the host name), **Application-Layer Protocol Negotiation (ALPN)** (for example `h2`).
2. **ServerHello:** the selected cipher and the server key share. Both sides now compute the shared keys with Elliptic Curve Diffie-Hellman Ephemeral (ECDHE).
3. The server sends, encrypted: its certificate chain, a `CertificateVerify` signature and `Finished`.
4. The client checks the chain and the host name, then sends `Finished`. Application data starts.

- TLS 1.2 needs 2 RTT. TLS 1.3 removes weak ciphers. Every full handshake gives forward secrecy.
- In TLS 1.3, the certificate is encrypted, but the SNI is still plain text. Encrypted Client Hello (ECH) hides it.

### Certificates
- **Chain:** leaf certificate → intermediate certificate(s) → root certificate. The root is in the client trust store.
- The server must send the leaf **and the intermediates**. A missing intermediate works in some browsers and fails in `curl` or Java ("unable to get local issuer certificate").
- The host name must match a Subject Alternative Name (SAN). The Common Name (CN) is not used for this.
- **SNI** lets one IP serve many certificates. Old clients or a wrong `-servername` get the default certificate.
- **mTLS** (mutual TLS): the client also shows a certificate. Service meshes use it for service-to-service identity.
- **Lifetime:** public TLS certificates are limited to 200 days from 15 March 2026. The limit drops to 100 days in March 2027 and 47 days in March 2029. Automate renewal with Automatic Certificate Management Environment (ACME) (cert-manager, Let's Encrypt, cloud certificate managers).
- Monitor expiry. Alert at 21 and 7 days. The Prometheus blackbox exporter gives `probe_ssl_earliest_cert_expiry`.

```bash
openssl s_client -connect api.example.com:443 -servername api.example.com -showcerts </dev/null
openssl s_client -connect api.example.com:443 -servername api.example.com </dev/null 2>/dev/null \
  | openssl x509 -noout -subject -issuer -dates -ext subjectAltName
openssl x509 -in cert.pem -noout -enddate
openssl verify -CAfile chain.pem cert.pem
```

## 14. Load balancing, NAT, CIDR and routing

These are the building blocks of every VPC design. Most "service A cannot reach service B" problems are in this layer.

### Load balancing: L4 against L7
| | L4 (transport) | L7 (application) |
|---|---|---|
| Sees | IP, port, TCP/UDP | HTTP host, path, headers, cookies |
| Balances | Connections | Requests |
| TLS | Passes it through (or terminates it) | Terminates it, can re-encrypt |
| Features | Very fast, static IPs, any protocol, keeps client IP | Path routing, retries, web application firewall (WAF), header changes |
| AWS / GCP | NLB / Network Load Balancer | ALB / Application Load Balancer |
| Weak points | No HTTP health checks per path, long-lived connections stay uneven | More latency and cost; client IP only in `X-Forwarded-For` |

- Algorithms: round robin, least connections, consistent hashing (keeps a client on one backend).
- Health checks must test a real dependency path, but not so deep that one database error removes all backends.

### NAT
- **SNAT** (source NAT) changes the source IP. Private hosts use it to reach the internet through a NAT gateway.
- **DNAT** (destination NAT) changes the destination IP. Port forwarding and kube-proxy use it.
- **Port exhaustion:** one NAT IP has a limited number of source ports per destination. An AWS NAT gateway supports up to 55,000 simultaneous connections to each unique destination per IP. Add IPs, or use VPC endpoints for AWS services.
- NAT and stateful firewalls drop idle connections after a timeout. Use TCP keepalives shorter than that timeout.

### CIDR quick math
Addresses in a block = `2^(32 - prefix)`.

| Prefix | Addresses | Typical use |
|---|---|---|
| /32 | 1 | One host (firewall rule) |
| /28 | 16 | Smallest AWS subnet |
| /24 | 256 | Small subnet |
| /22 | 1,024 | |
| /20 | 4,096 | Elastic Kubernetes Service (EKS) node or pod subnet |
| /16 | 65,536 | Whole VPC |

- Private ranges (RFC 1918): `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`.
- AWS reserves 5 addresses per subnet (the first 4 and the last). GCP reserves 4.
- Plan non-overlapping CIDRs across AWS, GCP, Hetzner and office networks. You cannot peer or route between overlapping ranges without NAT.

### Routing
- The kernel uses **longest prefix match**: the most specific route wins. `0.0.0.0/0` is the default route.
- **Asymmetric routing** (reply goes back on a different path) breaks stateful firewalls and NAT. `rp_filter` can also drop such packets.

```bash
ip addr; ip route
ip route get 10.30.4.7          # which interface and gateway the kernel uses
```

## 15. Firewalls: iptables, nftables and conntrack

Linux filters packets with netfilter. iptables and nftables are two front ends for it. Kubernetes, Docker and cloud agents write many rules here, so you must be able to read them.

### iptables
- **Tables:** `filter` (allow/drop), `nat`, `mangle` (change packets), `raw` (before conntrack).
- **Chains:** `PREROUTING → INPUT` (to this host), `FORWARD` (through this host), `OUTPUT → POSTROUTING` (from this host).
- Rules match in order. The first match with a final target (`ACCEPT`, `DROP`, `REJECT`) wins.

```bash
iptables -L -n -v --line-numbers
iptables -t nat -L -n -v
iptables -A INPUT -p tcp --dport 22 -s 10.0.0.0/8 -j ACCEPT
```

### nftables
nftables replaces iptables. It has one syntax for IPv4 and IPv6, and it handles big rule sets with sets and maps.

```
table inet filter {
  chain input {
    type filter hook input priority 0; policy drop;
    ct state established,related accept
    iif lo accept
    ip saddr 10.0.0.0/8 tcp dport 22 accept
    icmp type { echo-request, destination-unreachable } accept
    meta l4proto ipv6-icmp accept
  }
}
```

```bash
nft list ruleset
nft -f /etc/nftables.conf
```

### conntrack (connection tracking)
- conntrack records every flow so that stateful rules (`ESTABLISHED,RELATED`) and NAT work.
- AWS security groups are also stateful: reply traffic is allowed automatically. Network access control lists (NACLs) are stateless.
- **Table full:** the kernel drops new connections and logs `nf_conntrack: table full, dropping packet`. You see random timeouts on busy nodes, NAT hosts and Kubernetes nodes.

```bash
cat /proc/sys/net/netfilter/nf_conntrack_count
sysctl net.netfilter.nf_conntrack_max
conntrack -S                       # per-CPU stats: drop, insert_failed
dmesg -T | grep conntrack
```

- Fixes: raise `nf_conntrack_max`, lower timeouts for short flows, use connection pooling, or skip tracking for high-volume traffic (`NOTRACK` in the `raw` table).

## 16. Network troubleshooting tools

Work from the bottom layer up: name, route, port, TLS, then HTTP. Each command below answers one question.

```bash
dig api.example.com +short                 # does the name resolve?
nc -vz db.internal 5432                    # is the port open?
mtr -rwc 100 api.example.com               # where is loss or latency on the path?
ss -tlnp                                   # what listens on this host?

# Where does the time go? (DNS, TCP connect, TLS, first byte, total)
curl -o /dev/null -s -w 'dns=%{time_namelookup} connect=%{time_connect} tls=%{time_appconnect} ttfb=%{time_starttransfer} total=%{time_total}\n' https://api.example.com/health

curl -v https://api.example.com/                         # headers, TLS, redirects
curl -v --resolve api.example.com:443:10.0.1.5 https://api.example.com/   # test one backend, keep SNI
```

```bash
tcpdump -i any -nn port 443
tcpdump -i eth0 -nn host 10.0.1.20 and port 5432
tcpdump -i eth0 -nn 'tcp[tcpflags] & (tcp-syn|tcp-rst) != 0'   # only SYN and RST
tcpdump -i eth0 -nn -w /tmp/cap.pcap -c 10000                   # save for Wireshark
```

- `mtr` shows loss per hop. Loss at one middle hop only is often ICMP rate limiting. Real loss continues to the last hop.
- SYN sent and no reply means a drop (security group, NACL, firewall, route). SYN followed by RST means "nothing listens" or a reject rule.

## 17. What happens when you type a URL

This question tests if you can connect all the layers. Give the steps in order, and name a failure at each step.

1. The browser parses the Uniform Resource Locator (URL). It checks HTTP Strict Transport Security (HSTS) and its own caches.
2. **DNS:** browser cache, OS cache, `/etc/hosts`, recursive resolver, root, TLD, authoritative server. Result: an IP, often a content delivery network (CDN) edge (for example Cloudflare).
3. **Routing:** the OS selects a route and a source IP. ARP finds the gateway hardware (MAC) address.
4. **TCP handshake** to port 443 (or a QUIC handshake over UDP for HTTP/3).
5. **TLS handshake:** SNI, certificate check, key exchange, ALPN selects the HTTP version.
6. **HTTP request:** the CDN or edge serves it from cache, or sends it to the origin.
7. **Load balancer:** an L7 LB terminates TLS, applies WAF rules and routes by host and path.
8. **Backend:** the app (for example a pod behind a Kubernetes Service) reads from caches, databases and queues.
9. The response returns. The browser parses HTML and repeats steps for CSS, JS and images (with connection reuse).

## 18. Host and access security

Host security is about a small attack surface and few privileges. Each control below removes a common path that attackers use.

### Least privilege
- Give each person, service and pod only the permissions it needs, for the time it needs them.
- Use roles and short-lived credentials. Do not use long-lived access keys.
  - AWS Identity and Access Management (IAM) roles and IAM Roles for Service Accounts (IRSA).
  - GCP Workload Identity.
  - OpenID Connect (OIDC) tokens from continuous integration (CI).
- Run services as a dedicated non-root user. Use `sudo` rules for specific commands only.

### SSH hardening
```
# /etc/ssh/sshd_config
PermitRootLogin no
PasswordAuthentication no
KbdInteractiveAuthentication no
PubkeyAuthentication yes
AllowGroups ssh-users
MaxAuthTries 3
X11Forwarding no
```
- Test the file with `sshd -t` before a reload. Keep a second session open while you change it.
- Better: no open port 22. Use AWS Systems Manager (SSM) Session Manager or GCP Identity-Aware Proxy (IAP) TCP forwarding. They give access through IAM and log every session.
- Use SSH certificates with short validity (Vault SSH, Teleport) instead of copying public keys to every host.

### Patching
- Use immutable images: build a new image (Packer, EKS Amazon Machine Image (AMI), Container-Optimized OS) and replace hosts. Do not patch hosts by hand.
- For hosts that live long (for example Hetzner bare metal), use `unattended-upgrades` or `dnf-automatic`, and plan reboots for kernel updates.
- Track Common Vulnerabilities and Exposures (CVEs) with a scanner (AWS Inspector, GCP OS Config, Trivy). Set patch time limits by severity.

### CIS benchmarks
- The Center for Internet Security (CIS) publishes hardening benchmarks for Linux, Kubernetes, AWS and GCP.
- Tools: `kube-bench` (Kubernetes), AWS Security Hub CIS controls, hardened CIS images.
- Apply them as code (image build, Ansible, Terraform). Document the controls you skip and the reason.

### Network segmentation
- Put tiers in separate subnets: public (load balancers only), private (apps), data (databases).
- Allow traffic by security group reference, not by wide CIDR. Deny by default.
- Use VPC endpoints or Private Service Connect for cloud APIs. Traffic then stays off the internet.
- In Kubernetes, use NetworkPolicy with a default deny per namespace.

## 19. Secrets and encryption

A secret is any value that gives access: passwords, API keys, tokens, private keys. Secrets must not be in Git, images, logs or environment dumps.

| Tool | Strengths | Notes |
|---|---|---|
| **HashiCorp Vault** | Dynamic secrets (short-lived database credentials), public key infrastructure (PKI), leases, many auth methods | You must run it with high availability, unseal and backups |
| **AWS Secrets Manager** | Managed, built-in rotation, IAM policies | Cost per secret; SSM Parameter Store is a cheaper option for config |
| **GCP Secret Manager** | Managed, IAM, versions | Rotation needs your own job (Pub/Sub notification) |
| **SOPS** (Secrets OPerationS) | Encrypts values in YAML/JSON files in Git with Key Management Service (KMS) or age keys | Good for GitOps. Key access controls who can decrypt. |
| **External Secrets Operator** | Syncs cloud secrets into Kubernetes Secrets | Kubernetes Secrets are only base64 encoded; enable etcd encryption |

```bash
sops --encrypt --age age1examplepublickey secrets.yaml > secrets.enc.yaml
sops --decrypt secrets.enc.yaml
```

### Encryption
- **In transit:** TLS everywhere, also inside the VPC. Use mTLS between services where identity is important.
- **At rest:** encrypt disks, buckets, databases and backups with KMS keys (EBS, S3, RDS, Google Cloud Storage (GCS), BigQuery).
- **Envelope encryption:** a data key encrypts the data. A KMS key encrypts the data key. The master key never leaves KMS.
- Customer-managed keys (CMKs) give you key policy control, rotation and audit. Deleting the key destroys the data.
- If a secret leaks: rotate it first, then investigate. Removing it from Git history is not enough.

## 20. Container and supply chain security

Containers share the host kernel, so a container escape gives access to the node. Supply chain security makes sure that the image you run is the image you built.

### Runtime hardening
```yaml
securityContext:
  runAsNonRoot: true
  runAsUser: 10001
  allowPrivilegeEscalation: false
  readOnlyRootFilesystem: true
  capabilities:
    drop: ["ALL"]
  seccompProfile:
    type: RuntimeDefault
```
- Use small base images (distroless, Alpine, slim). Fewer packages give fewer CVEs.
- Do not use `privileged: true`, `hostPath`, `hostNetwork` or the Docker socket in app pods.
- A read-only root filesystem needs an `emptyDir` for `/tmp` and caches.
- Enforce the rules with Pod Security Admission (`restricted`) or Kyverno/Gatekeeper.

### Image scanning, SBOM and signing
```bash
trivy image --severity HIGH,CRITICAL --exit-code 1 registry.example.com/api:1.4.2
syft registry.example.com/api:1.4.2 -o spdx-json > sbom.spdx.json

# Key-based signing
cosign sign --key cosign.key registry.example.com/api@sha256:<digest>
cosign verify --key cosign.pub registry.example.com/api@sha256:<digest>

# Keyless signing (OIDC identity from CI, Sigstore)
cosign sign --yes registry.example.com/api@sha256:<digest>
cosign verify \
  --certificate-identity-regexp 'https://github.com/my-org/.*' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  registry.example.com/api@sha256:<digest>
```
- A **Software Bill of Materials (SBOM)** lists every package in the image (SPDX or CycloneDX format). When a new CVE appears, you can find affected images fast.
- Sign the **digest**, not the tag. Tags can move.
- Verify signatures at admission (Kyverno `verifyImages`, Sigstore policy-controller).

### Supply chain basics
- Pin dependencies and base images by version or digest. Use lock files.
- Build in CI only, with short-lived OIDC credentials. Do not use long-lived cloud keys in CI variables.
- Protect the main branch: required reviews, signed commits where needed, no direct pushes.
- SLSA (Supply-chain Levels for Software Artifacts) is a framework for build provenance. Provenance records who built an artifact, from which commit, and how.
- Scan for secrets in commits (gitleaks, GitHub secret scanning).

## 21. Cloud attack paths and audit logging

Most cloud breaches use simple mistakes, not new exploits. Know the common paths and the control that blocks each one.

| Attack path | How it works | Controls |
|---|---|---|
| **Leaked access keys** | Keys in Git, CI logs, images or laptops | No long-lived keys; OIDC and roles; secret scanning; alert on key use from new locations |
| **IMDS SSRF** | The Instance Metadata Service (IMDS) gives role credentials. A server-side request forgery (SSRF) bug makes the app call `169.254.169.254`. The attacker reads the instance role credentials. | Require IMDSv2 (token from a `PUT` request); hop limit 1 blocks containers; IRSA/Pod Identity for pods |
| **Public buckets** | A bucket or object is readable by everyone | S3 Block Public Access at account level; GCS public access prevention; AWS Config and GCP Security Command Center alerts |
| **Wide IAM permissions** | `*:*` policies, `iam:PassRole` to admin roles | Least privilege; IAM Access Analyzer; service control policies (SCPs) and organization policies as account-wide limits |
| **Open management ports** | SSH, Remote Desktop Protocol (RDP), database or dashboards open to `0.0.0.0/0` | No public admin ports; SSM/IAP; security group reviews |
| **Container escape** | Privileged pod or mounted Docker socket gives node access | Pod Security `restricted`; no node credentials with wide rights |
| **Compromised CI pipeline** | Attacker changes the build or steals deploy credentials | Short-lived OIDC credentials; protected branches; signed artifacts |

```bash
# IMDSv2: get a token, then use it
TOKEN=$(curl -s -X PUT "http://169.254.169.254/latest/api/token" -H "X-aws-ec2-metadata-token-ttl-seconds: 300")
curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/instance-id
```

### Audit logging
Audit logs record who did what, when and from where. You need them to investigate an incident and to prove compliance.
- **AWS CloudTrail:** an organization trail for all regions and accounts. Turn on log file validation. Send logs to a separate, locked log account (S3 Object Lock).
- **GCP Cloud Audit Logs:** Admin Activity logs are always on. Data Access logs are mostly off by default; turn them on for sensitive data.
- **Kubernetes audit logs:** on EKS, turn on control plane logging for `audit`.
- **Linux hosts:** `auditd` rules for `sudo`, changes in `/etc`, and SSH logins. Send logs off the host, because an attacker with root can change local logs.
- Alert on high-risk events: root account use, CloudTrail stopped, new access keys, security group opened to `0.0.0.0/0`.
- Do not let anyone (including automation that you run) turn off the audit trail without an alert.

## 22. Interview questions

### "A server is slow. What do you check?"
First define "slow": latency, throughput or errors, and since when. Then run the USE checklist. `uptime` shows the load trend. `dmesg` shows OOM kills and disk errors. `vmstat 1` shows run queue, swap, iowait and steal. `mpstat` finds one CPU at 100%. `pidstat` finds the process. `iostat -xz` shows disk saturation. `free -m` shows available memory. `sar -n DEV,TCP,ETCP` shows network limits and retransmits. Compare with metrics from before the problem and with recent deploys. If one process uses the CPU, profile it with `perf` or check system calls with `strace -c`.

### "Connections between two services time out. How do you find the cause?"
Separate the layers. Check DNS with `dig` from the client host or pod. Check the route with `ip route get`. Test the port with `nc -vz`. Use `tcpdump` on both sides. SYN without a reply means a drop: security group, NACL, NetworkPolicy, host firewall or route. SYN followed by RST means nothing listens. If connect works but requests hang, check MTU, TLS and app thread pools. If failures are random under load, check conntrack (`table full`), NAT port exhaustion, ephemeral ports and the accept queue (`ListenOverflows`).

### "The disk is full, but `du` shows little. Why?"
Usually a deleted file that a process still holds open. `lsof +L1` lists it. Restart the process or truncate the file through `/proc/<pid>/fd/<n>`. Then fix log rotation. Other causes: files hidden under a mount point, ext4 reserved blocks, or inodes full (`df -i`) with many small files.

### "How do you harden a new Linux host?"
Start from a minimal, patched, CIS-hardened image built by code. Turn on automatic security updates or use image replacement. Disable password and root SSH login, or close SSH and use SSM/IAP. Set a default-deny firewall and security groups. Run services as non-root users with systemd sandboxing. Use an instance role and IMDSv2, with no static keys. Encrypt disks. Send logs and `auditd` events off the host. Scan the host for CVEs and check drift from the benchmark.

### "Explain the TLS handshake."
In TLS 1.3, the client sends ClientHello with versions, ciphers, a key share, SNI and ALPN. The server answers with ServerHello and its key share. Both sides compute shared keys with ECDHE. The server sends its certificate chain, a signature that proves it has the private key, and Finished, all encrypted. The client checks the chain against its trust store and the host name against the SAN, then sends Finished. This takes 1 RTT. TLS 1.2 takes 2 RTT.

### "Random connection resets and timeouts on busy Kubernetes nodes. Your ideas?"
Check `dmesg` for `nf_conntrack: table full`, and compare `nf_conntrack_count` with `nf_conntrack_max`. kube-proxy in iptables mode and NAT use conntrack for every flow. Also check `conntrack -S` for `insert_failed`, which is a known race with DNS over UDP. Fixes: raise the conntrack limit, use NodeLocal DNSCache, use connection pooling, or move to an eBPF data plane. The trade-off: a bigger table uses more kernel memory.

### "Large responses hang, but small requests work through a VPN. Why?"
This is a typical PMTU black hole. The tunnel adds headers, so full-size packets are too big. A firewall blocks the ICMP "fragmentation needed" message, so the sender never learns this. Test with `ping -M do -s <size>`. Fix it with MSS clamping on the tunnel gateway, a lower interface MTU, or by allowing ICMP type 3.

### "An AWS access key was pushed to a public GitHub repository. What do you do?"
Deactivate the key at once, then create a new one if it is still needed. Check CloudTrail for every call made with the key ID since the push, in all regions. Look for new IAM users, keys, roles and instances, which show persistence. Remove the resources the attacker made. Then fix the root cause: replace static keys with roles and OIDC, and add secret scanning in pre-commit and CI. Removing the commit is not enough, because bots scan public repositories within minutes.

### "How do you design network segmentation across AWS, GCP and Hetzner?"
Plan one non-overlapping IP address plan first. Use private connectivity (VPN or interconnect) with routes only for the ranges that need them. Inside each cloud, use public, private and data subnets, and allow traffic by security group or tag, not by wide CIDR. Encrypt all traffic between providers with TLS or mTLS, because the link crosses networks you do not control. On Hetzner, use Hetzner Cloud Firewalls and host firewalls (nftables) in place of security groups. The trade-off: more segmentation limits the damage of one breach, but gives more rules to manage and debug.

### "A certificate expired in production. How do you prevent the next one?"
Renew it now and confirm with `openssl s_client`. Then remove manual steps: issue certificates with ACME (cert-manager, cloud certificate managers) and auto-renew them. Add expiry monitoring for every endpoint with the blackbox exporter, and alert at 21 and 7 days. Keep an inventory that includes internal and mTLS certificates. Public certificate lifetimes are getting shorter, so manual renewal will not scale.

## 23. Glossary

- **ACME**: Automatic Certificate Management Environment. A protocol to issue and renew certificates automatically.
- **ALPN**: Application-Layer Protocol Negotiation. A TLS extension that selects the HTTP version (`h2`, `http/1.1`).
- **BDP**: Bandwidth-delay product. Bandwidth × RTT; the amount of data "in flight". Large values need big socket buffers.
- **cgroup**: control group. A kernel feature that limits and measures resources for a group of processes.
- **CIDR**: Classless Inter-Domain Routing. The `10.0.0.0/16` notation for an IP range.
- **conntrack**: the netfilter table that tracks every connection for stateful firewall rules and NAT.
- **CVE**: Common Vulnerabilities and Exposures. A public ID for a known security bug.
- **D state**: uninterruptible sleep. The process waits for I/O and cannot be killed until the I/O ends.
- **Ephemeral port**: a temporary source port that the OS gives to an outbound connection.
- **Forward secrecy**: a stolen private key cannot decrypt traffic recorded earlier, because each session uses temporary keys.
- **IMDS**: Instance Metadata Service. The local endpoint (`169.254.169.254`) that gives a VM its metadata and role credentials.
- **Inode**: a filesystem record that stores the metadata of one file.
- **mTLS**: mutual TLS. Both client and server show certificates.
- **MSL**: Maximum Segment Lifetime. The longest time a TCP segment can live in the network.
- **MSS**: Maximum Segment Size. The largest TCP payload in one packet.
- **MTU**: Maximum Transmission Unit. The largest packet a link can carry.
- **Namespace (Linux)**: a kernel feature that gives a process its own view of a resource (PIDs, network, mounts).
- **NAT**: Network Address Translation. Changes the source (SNAT) or destination (DNAT) address of packets.
- **OOM killer**: the kernel function that stops a process when memory runs out.
- **Page cache**: RAM that the kernel uses to cache file data. The kernel frees it when apps need memory.
- **PMTUD**: Path MTU Discovery. Finds the smallest MTU on a path with ICMP messages.
- **PSI**: Pressure Stall Information. Shows how long tasks waited for CPU, memory or I/O.
- **RTT**: round-trip time. The time for a packet to go to the peer and back.
- **SAN**: Subject Alternative Name. The certificate field that lists the valid host names.
- **SBOM**: Software Bill of Materials. A list of all packages and versions in an artifact.
- **SLSA**: Supply-chain Levels for Software Artifacts. A framework of levels for build integrity and provenance.
- **SNI**: Server Name Indication. The host name that the client sends in the TLS ClientHello.
- **SOPS**: Secrets OPerationS. A tool that encrypts values in config files with KMS, age or PGP keys.
- **SSRF**: Server-Side Request Forgery. An attack that makes a server send requests to a target that the attacker selects.
- **Steal time**: CPU time that the hypervisor gave to other VMs while your VM wanted to run.
- **TIME_WAIT**: the TCP state of the side that closed first. It lasts 2×MSL (60 s on Linux).
- **TTL (DNS)**: time to live. How long a resolver can cache a DNS answer.
- **USE method**: check Utilization, Saturation and Errors for every resource.
