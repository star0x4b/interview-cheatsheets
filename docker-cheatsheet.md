# Docker and Containers Deep Dive Cheatsheet (Senior DevOps/SRE)

This sheet explains how containers work inside the Linux kernel and how Docker builds and runs images. It also shows how to make images small, builds fast and pulls quick. It is for senior DevOps and Site Reliability Engineering (SRE) interviews. Each section starts with a short explanation, then gives tables, commands and checks. Terms are explained in the glossary at the end.

**Main acronyms:**
- Open Container Initiative (OCI), Container Runtime Interface (CRI), Container Network Interface (CNI)
- Process ID (PID), Out Of Memory (OOM), Copy-On-Write (CoW), Network Address Translation (NAT)
- Continuous Integration (CI), Software Bill of Materials (SBOM), Virtual Machine (VM), Domain Name System (DNS), Central Processing Unit (CPU)
- Destination NAT (DNAT), Virtual Extensible LAN (VXLAN), Inter-Process Communication (IPC), User/Group ID (UID/GID)
- Pressure Stall Information (PSI), Common Vulnerabilities and Exposures (CVE), Amazon Machine Image (AMI), Linux Security Module (LSM)

## Contents

- **Inside a container:** [1. A container is a process](#1-a-container-is-a-process) · [2. cgroups v1 and v2](#2-cgroups-v1-and-v2) · [3. Isolation and hardening](#3-isolation-and-hardening) · [4. Architecture and runtimes](#4-architecture-and-runtimes)
- **Network and storage:** [5. Networking](#5-networking) · [6. Images, layers and storage](#6-images-layers-and-storage) · [7. Maximum number of layers](#7-maximum-number-of-layers)
- **Build:** [8. Dockerfile essentials](#8-dockerfile-essentials) · [9. Image size optimization](#9-image-size-optimization) · [10. Build time optimization](#10-build-time-optimization)
- **Run:** [11. Image pull and startup speed](#11-image-pull-and-startup-speed) · [12. Security and supply chain](#12-security-and-supply-chain) · [13. Runtime and operations](#13-runtime-and-operations) · [14. Compose and registries](#14-compose-and-registries)
- [15. Interview questions](#15-interview-questions) · [16. Glossary](#16-glossary)

---

## 1. A container is a process

A container is a normal Linux process. Namespaces control what it can see, and control groups (cgroups) control how much it can use. There is no "container" object in the kernel. The [Linux sheet](linux-networking-security-cheatsheet.md) has the basics. This section goes deeper.

### Namespaces
| Namespace | Isolates | Notes |
|---|---|---|
| `pid` | Process IDs | The first process gets PID 1 in the container. The host sees a normal PID. |
| `net` | Interfaces, IPs, routes, ports, iptables, sockets | Each container gets its own stack. `--network host` skips it. |
| `mnt` | The mount table | The container sees its own root filesystem (the image). |
| `uts` | Hostname and NIS domain name | `--hostname` sets it. |
| `ipc` | System V IPC, POSIX message queues | `--ipc host` or `--ipc container:<id>` shares it. |
| `user` | UIDs, GIDs and capabilities | Root (UID 0) in the container maps to an unprivileged UID on the host. |
| `cgroup` | The view of `/sys/fs/cgroup` | The container sees its own cgroup as the root. |
| `time` | `CLOCK_MONOTONIC` and `CLOCK_BOOTTIME` offsets | Used for checkpoint and restore. The wall clock is never isolated. |

- Kubernetes pods share `net`, `ipc` and (optionally) `pid` between containers. A `pause` container holds them.

```bash
docker run -d --name web nginx
PID=$(docker inspect -f '{{.State.Pid}}' web)   # host PID of the container's PID 1
ls -l /proc/$PID/ns                             # namespace IDs
lsns -p $PID                                    # list namespaces of this process
nsenter -t $PID -m -u -i -n -p sh               # enter all namespaces (like docker exec)
unshare --pid --fork --mount-proc sh            # make a "container" by hand: ps shows PID 1
```

---

## 2. cgroups v1 and v2

cgroups limit and measure CPU, memory, I/O and PIDs for a group of processes. Docker and Kubernetes limits are only cgroup files. Know the files to debug throttling and OOM kills.

### v1 against v2
| | cgroup v1 | cgroup v2 |
|---|---|---|
| Layout | One tree per controller (`cpu`, `memory`, `blkio`...) | One unified tree under `/sys/fs/cgroup` |
| Memory | `memory.limit_in_bytes` | `memory.max`, `memory.high`, `memory.low` |
| CPU | `cpu.shares`, `cpu.cfs_quota_us` / `cpu.cfs_period_us` | `cpu.weight`, `cpu.max` (`"quota period"`) |
| I/O | `blkio.*` (buffered writes not counted) | `io.max`, `io.weight` (counts page cache writeback) |
| Pressure | None | `cpu.pressure`, `memory.pressure`, `io.pressure` (PSI) |
| Status | Legacy | Default on modern distributions; required for some new features |

- Check the version: `stat -fc %T /sys/fs/cgroup` prints `cgroup2fs` for v2. With the systemd cgroup driver, a container lives in `/sys/fs/cgroup/system.slice/docker-<id>.scope/`.

### How `docker run` flags map to cgroup v2 files
| Flag | cgroup v2 file | Effect |
|---|---|---|
| `--memory 512m` | `memory.max` | Hard limit. Above it, the kernel OOM-kills a process in this cgroup. |
| `--memory-reservation 256m` | `memory.low` | Soft protection from reclaim |
| `--memory-swap 1g` | `memory.swap.max` | The value is memory plus swap. The file gets the swap part only. |
| `--cpus 1.5` | `cpu.max` = `150000 100000` | Quota of 150 ms CPU time per 100 ms period. Above it, the kernel throttles. |
| `--cpu-shares 512` | `cpu.weight` | Relative weight under contention only. The runtime converts the value. |
| `--cpuset-cpus 0-3` | `cpuset.cpus` | Pins to CPU cores |
| `--pids-limit 200` | `pids.max` | Stops fork bombs |
| `--device-read-bps /dev/sda:10mb` | `io.max` | Throttles block I/O |

### CPU and memory behaviour
- **CPU quota** is per period. A multi-threaded app can use the whole quota early in the period. Then it waits, and latency goes up.
- Check throttling: `nr_throttled` and `throttled_usec` in `cpu.stat`.
- **Memory** counts anonymous memory plus page cache. The kernel reclaims cache first. It OOM-kills only when it cannot reclaim.
- Check OOM kills: `oom_kill` in `memory.events`, or `docker inspect -f '{{.State.OOMKilled}}' <ctr>`.
- Runtimes such as Java and Go read cgroup limits in recent versions. Old runtimes read host memory and CPU count, and size heaps and threads wrong.

```bash
CG=/sys/fs/cgroup/system.slice/docker-$(docker inspect -f '{{.Id}}' web).scope
cat $CG/memory.max $CG/memory.current $CG/memory.events
cat $CG/cpu.max $CG/cpu.stat
```

---

## 3. Isolation and hardening

Namespaces and cgroups are not enough for security. All containers share one kernel, so Docker adds capabilities, seccomp and an LSM profile. A kernel bug can still let a process escape.

### Layers of defence
| Control | What it does | Docker flag |
|---|---|---|
| **Capabilities** | Split root power into small parts. Docker keeps a short default list (for example `CHOWN`, `NET_BIND_SERVICE`, `SETUID`). | `--cap-drop ALL --cap-add NET_BIND_SERVICE` |
| **seccomp** | Filters system calls. The default profile blocks dangerous calls (for example `mount`, `kexec_load`, `bpf`). | `--security-opt seccomp=profile.json` |
| **AppArmor / SELinux** | Mandatory access control. Limits files and actions even for root. | `--security-opt apparmor=<profile>` / `label=...` |
| **no-new-privileges** | setuid binaries cannot gain more privileges | `--security-opt no-new-privileges` |
| **Read-only root fs** | The app cannot change its own files | `--read-only --tmpfs /tmp` |
| **Non-root user** | A process escape lands as a normal user | `--user 10001:10001` or `USER` |

- `--privileged` gives all capabilities and all devices, and turns off seccomp and AppArmor. Treat it as root on the host.
- Mounting `/var/run/docker.sock` into a container gives root on the host. The container can start a privileged container that mounts `/`.

### Rootless Docker and user namespaces
- **userns-remap**: dockerd runs as root. Container root maps to a subordinate UID range from `/etc/subuid`.
- **Rootless mode**: dockerd and the containers run as a normal user inside a user namespace. A daemon escape gives only that user.
- Podman runs rootless by default.

### Containers against VMs
| | Container | VM |
|---|---|---|
| Kernel | Shared with the host | Own kernel per VM |
| Start time | Milliseconds | Seconds |
| Isolation boundary | Kernel (large attack surface) | Hypervisor (small attack surface) |
| Overhead | Very small | Guest OS memory and CPU |

### Sandboxed runtimes
- **gVisor** (`runsc`): a user-space kernel (the Sentry) handles the system calls of the app. Strong isolation, some syscall and I/O overhead.
- **Kata Containers**: each pod runs in a lightweight VM with its own kernel. It uses an OCI interface, so Kubernetes uses it like runc.
- In Kubernetes, select a sandbox with a `RuntimeClass`.

---

## 4. Architecture and runtimes

Docker is a stack of components, not one program. Kubernetes uses only the lower parts of this stack. Know who does what when you debug a hung or lost container.

```
docker CLI ──REST over /var/run/docker.sock──► dockerd (API, BuildKit, networks, volumes)
   ──gRPC──► containerd (images, snapshots, container lifecycle)
   ──► containerd-shim-runc-v2 (one per container) ──► runc (creates namespaces and cgroups, then exits)
```

| Component | Job |
|---|---|
| **docker CLI** | Client. Sends REST calls to the daemon. `DOCKER_HOST` can point to a remote daemon. |
| **dockerd** | Docker API, image build (BuildKit), networks, volumes, logging drivers |
| **containerd** | Starts and stops containers. With the containerd image store, it also pulls and stores images and manages snapshots (layers). |
| **containerd-shim** | Parent of the container process. Keeps stdio open and reports the exit code. Lets dockerd and containerd restart without killing containers. |
| **runc** | The OCI runtime. Reads `config.json`, sets up namespaces, cgroups, mounts, then runs the process and exits. |

### OCI specifications
- **Image spec**: manifest, config, and layers (tar files), all addressed by digest.
- **Runtime spec**: a bundle is a `config.json` plus a root filesystem. Any OCI runtime (runc, crun, runsc, kata) can run it.
- **Distribution spec**: the HTTP API to push and pull images from a registry.
- Because of these standards, an image that Docker builds runs on containerd, CRI-O and Podman.

### What Kubernetes uses
- kubelet → CRI (gRPC) → containerd (CRI plugin) or CRI-O → runc.
- Kubernetes removed dockershim in 1.24. Kubernetes nodes do not need Docker Engine. `cri-dockerd` is an external adapter if you still want it.
- On a node, use `crictl` (CRI view) or `ctr -n k8s.io` (containerd view). `docker ps` shows nothing there.

### Docker Engine image store
The **image store** is the part of Docker Engine that keeps pulled and built images on disk. It also prepares the root filesystem for each container. Docker has two image stores. They behave differently, so check which one a host uses before you debug disk or layer problems.

- A **storage driver** joins the image layers into one filesystem. The classic store calls it a **graph driver**. The containerd store calls it a **snapshotter**.
- **overlay2** is the default graph driver. It uses the kernel OverlayFS filesystem (see [section 6](#6-images-layers-and-storage)).

| | Classic store | containerd image store |
|---|---|---|
| Who stores the images | dockerd | containerd |
| Layer driver | Graph driver: `overlay2` (default), `btrfs`, `zfs`, `fuse-overlayfs`, `vfs` | Snapshotter: `overlayfs` (default), `stargz`, `nydus` and others |
| Data on disk | `/var/lib/docker/overlay2` (layers), `/var/lib/docker/image` (metadata) | containerd content store (compressed blobs) plus snapshots (unpacked layers) |
| Multi-platform images and attestations | Only one platform per image. Attestations are not kept. | Supported locally |
| Default | Before Docker Engine 29, and on hosts upgraded from older versions | Docker Engine 29 and later, on fresh installations |

- Docker Engine 29 and later uses the **containerd image store** by default on fresh installations. Upgrades keep the old store.
- The containerd image store supports multi-platform images and attestations locally. It is not available with `userns-remap`.
- The containerd store keeps the compressed blobs and the unpacked layers. Thus, it can use more disk space than the classic store.
- Images do not move from one store to the other. When you change the store, the old images are not visible. They stay on disk until you change back or delete them.

```bash
docker info -f '{{ .Driver }} {{ .DriverStatus }}'
# classic store:    overlay2 [[Backing Filesystem extfs] ...]
# containerd store: overlayfs [[driver-type io.containerd.snapshotter.v1]]
```

To select the store, set `containerd-snapshotter` in `/etc/docker/daemon.json` (`true` = containerd store, `false` = classic store). Then restart dockerd.

```json
{ "features": { "containerd-snapshotter": true } }
```

### Podman and Buildah
- **Podman**: daemonless and rootless by default. The CLI is compatible with Docker (`alias docker=podman`). `conmon` is the shim.
- **Buildah**: builds OCI images without a daemon. Podman uses it for `podman build`.

---

## 5. Networking

Each container gets its own network namespace. Docker connects these namespaces to the host with virtual links, a bridge and iptables rules. Most "cannot connect" problems are in these three places.

### Default bridge setup
1. Docker creates the `docker0` Linux bridge (default `172.17.0.0/16`).
2. For each container, Docker creates a **veth pair**. One end is `eth0` in the container. The other end connects to the bridge.
3. Outbound traffic: an iptables `MASQUERADE` rule in `nat POSTROUTING` changes the source to the host IP.
4. Inbound traffic (`-p 8080:80`): a `DNAT` rule in the `nat DOCKER` chain changes the destination to the container IP and port.

```bash
iptables -t nat -S POSTROUTING   # -A POSTROUTING -s 172.17.0.0/16 ! -o docker0 -j MASQUERADE
iptables -t nat -S DOCKER        # -A DOCKER ! -i docker0 -p tcp --dport 8080 -j DNAT --to-destination 172.17.0.2:80
iptables -S DOCKER-USER          # put your own filter rules here; Docker does not overwrite them
```

- Docker does the DNAT in `nat PREROUTING`. The packet then goes through `FORWARD`, not `INPUT`, so ufw input rules do not block it. Use `DOCKER-USER` or `-p 127.0.0.1:8080:80`.

### Network drivers
| Driver | What it does | Use case |
|---|---|---|
| `bridge` (user-defined) | Own bridge, embedded DNS, isolation from other networks | Default choice on one host |
| `bridge` (default `docker0`) | No DNS by container name (legacy `--link` only) | Avoid for new work |
| `host` | No network namespace. Uses the host stack. | Maximum performance, no port mapping |
| `none` | Only loopback | Batch jobs, full isolation |
| `macvlan` | Each container gets its own MAC address on the physical network | Legacy apps that need an IP on the LAN |
| `ipvlan` | Shares the host MAC, own IP (L2 or L3 mode) | When the switch limits MAC addresses |
| `overlay` | VXLAN tunnels between hosts | Swarm, multi-host |

### Embedded DNS
- On user-defined networks, the container uses `127.0.0.11` as its resolver. Docker's embedded DNS answers container and service names.
- It forwards other names to the host's resolvers.
- On the default bridge, the container gets a copy of the host `/etc/resolv.conf`. Names of other containers do not resolve.

### Debug the network
```bash
docker network inspect bridge                                # subnet, connected containers
docker exec web cat /sys/class/net/eth0/iflink               # index of the host-side veth
ip -o link | grep "^$(docker exec web cat /sys/class/net/eth0/iflink):"
nsenter -t $PID -n ss -tlnp                                  # host tools in the container namespace
nsenter -t $PID -n tcpdump -i eth0 -nn port 80               # capture inside the namespace
mkdir -p /var/run/netns && ln -sf /proc/$PID/ns/net /var/run/netns/web
ip netns exec web ip route                                   # Docker does not register netns by default
docker run --rm -it --network container:web nicolaka/netshoot   # debug image in the same namespace
```

### Docker compared with Kubernetes CNI
| | Docker | Kubernetes |
|---|---|---|
| Who sets up the network | dockerd (libnetwork) | The CNI plugin, which the runtime calls |
| Pod/container IP | Private, NAT to the outside | Routable in the cluster. No NAT between pods. |
| Port publishing | DNAT per host port | Services (kube-proxy, eBPF) and Ingress |
| Name lookup | Embedded DNS `127.0.0.11` | CoreDNS (`<svc>.<ns>.svc.cluster.local`) |
| Namespace sharing | One per container | One per pod (`pause` container) |

---

## 6. Images, layers and storage

An image is a list of read-only layers plus a config. The storage driver stacks the layers into one filesystem. This design gives fast starts and shared disk space, but it has costs.

### Image anatomy
| Object | What it is |
|---|---|
| **Layer** | A tar file of filesystem changes. Stored compressed. Addressed by the digest of the compressed blob. |
| **diffID** | The digest of the uncompressed layer tar. The config lists diffIDs. |
| **Config** | JSON with `Env`, `Entrypoint`, `Cmd`, `User`, history and the diffIDs. In the classic store, its digest is the image ID. |
| **Manifest** | JSON that lists the config digest and the layer digests for one platform |
| **Manifest list / OCI image index** | Lists one manifest per platform (`linux/amd64`, `linux/arm64`). The client selects its platform. |

- Everything is **content-addressable**. The `sha256` digest is the hash of the content. The same content always gives the same digest.
- A **tag** is a movable pointer. A **digest** (`app@sha256:...`) never changes.

```bash
docker buildx imagetools inspect nginx:1.27          # index and per-platform manifests
docker image inspect -f '{{json .RootFS.Layers}}' nginx:1.27
docker history --no-trunc nginx:1.27                 # instruction and size per layer
```

### overlay2 and copy-on-write
OverlayFS is a Linux kernel filesystem. It joins many directories into one view. overlay2 is the Docker graph driver that uses OverlayFS (see [Docker Engine image store](#docker-engine-image-store)). The containerd `overlayfs` snapshotter uses the same kernel feature, so the rules below apply to both stores.

OverlayFS joins these directories:

| Directory | Role |
|---|---|
| `lowerdir` | The read-only image layers (many, joined with `:`) |
| `upperdir` | The writable container layer. All changes go here. |
| `workdir` | Kernel scratch space for atomic copy-up. Same filesystem as `upperdir`. |
| `merged` | The joined view. This is the container's `/`. |

```bash
docker inspect -f '{{json .GraphDriver.Data}}' web   # LowerDir, UpperDir, WorkDir, MergedDir (overlay2 store)
mount | grep overlay
```

- **Copy-up**: the first write to a file from a lower layer copies the **whole file** to `upperdir`. A small change in a 2 GB file copies 2 GB.
- Write-heavy data (databases, logs, caches) must go to a volume, not to the container layer.

### Whiteouts: why `rm` does not shrink an image
- Layers only add. To delete a file, a later layer adds a **whiteout** marker that hides the file.
- In a layer tar, the marker is `.wh.<name>`. An opaque directory uses `.wh..wh..opq`. On disk, overlayfs uses a 0/0 character device.
- The file stays in the lower layer. It is still downloaded and stored.
- Fix: create and delete in the **same** `RUN`, or copy only the result in a multi-stage build.

```dockerfile
# Bad: 3 layers. The archive stays in layer 1.
COPY big.tar.gz /tmp/
RUN tar -xzf /tmp/big.tar.gz -C /opt
RUN rm /tmp/big.tar.gz
```

### Volumes, bind mounts and tmpfs
| Type | Where data lives | Use case |
|---|---|---|
| **Volume** (`-v data:/var/lib/db`) | `/var/lib/docker/volumes/`, managed by Docker | Persistent app data. Docker copies image content into an empty volume. |
| **Bind mount** (`-v /host/path:/path`) | Any host path | Source code in development, config files |
| **tmpfs** (`--tmpfs /tmp`) | Memory only | Secrets in memory, scratch files with `--read-only` |


---

## 7. Maximum number of layers

Interviewers often ask about the layer limit. The answer depends on the storage backend. In practice, you reach other problems long before this limit.

**Short answer:** about 125–128 layers with Docker and `overlay2`. The usual number people quote is 127.

| Source | Limit | Where it comes from |
|---|---|---|
| Docker layer store (classic store) | Refuses a new layer when the parent chain already has a depth of **125** | `maxLayerDepth = 125` in Moby `layer/layer_store.go`. The comment: the 127 maximum of some graph drivers, minus 2 layers for the container's writable layer. |
| Docker `overlay2` graph driver | **128** lower layers | `maxDepth = 128` in Moby `overlay2/overlay.go`. All lower paths go into the mount options, which must fit in one memory page (4 KiB). |
| Linux kernel overlayfs | **500** lower layers | `OVL_MAX_STACK` in the kernel overlayfs source. Kernel upper bound. Mount data must still fit in one page, so the practical limit can be lower. |
| Older graph drivers (for example AUFS) | 127 | Moby's comment calls it "the 127 max in some graphdrivers". Docker no longer supports AUFS. |

- The error is `max depth exceeded`. You see it in `docker build`, `docker commit` or `docker pull`.
- Fix: merge `RUN` steps, use multi-stage builds, or rebase on a flatter base image.
- Why it rarely matters: normal images have 5 to 30 layers. Only `RUN`, `COPY` and `ADD` create layers. Repeated `docker commit` loops or generated Dockerfiles reach the limit.
- More layers are not free. Each layer adds a mount path, a download and a lookup cost.

---

## 8. Dockerfile essentials

A Dockerfile is the recipe for an image. The order of the instructions controls the cache, the size and the security of the result.

### Layers against metadata
| Creates a filesystem layer | Changes only the config (no layer) |
|---|---|
| `RUN`, `COPY`, `ADD` | `FROM`, `ENV`, `ARG`, `LABEL`, `EXPOSE`, `USER`, `WORKDIR`*, `ENTRYPOINT`, `CMD`, `HEALTHCHECK`, `STOPSIGNAL`, `VOLUME`, `SHELL` |

\* `WORKDIR` creates the directory if it is missing. `docker history` shows metadata steps with size `0B`.

### Build cache rules
- The builder checks each step in order. The cache key is the parent layer plus the instruction.
- `RUN`: only the command string counts. `RUN apt-get update` stays cached even when the mirror changes.
- `COPY` / `ADD`: the checksum of the file content and metadata counts. The modification time does not count.
- `ARG`: a changed value invalidates the cache from the first step that uses it.
- **After the first cache miss, all later steps run again.** Put the steps that change less at the top.
- Typical order: base image → system packages → dependency manifests (`go.mod`, `package*.json`, `requirements.txt`) → install dependencies → source code → build.

### ENTRYPOINT and CMD
Both instructions set the command that starts when the container starts. `ENTRYPOINT` is the fixed program. `CMD` is the default arguments, and the user can replace them easily. Use them correctly to get easy overrides and a clean stop.

**How they join.** Docker runs `ENTRYPOINT` + `CMD` as one command line:

```dockerfile
ENTRYPOINT ["curl", "-s"]
CMD ["https://example.com"]
```

| You run | The container runs | Why |
|---|---|---|
| `docker run img` | `curl -s https://example.com` | `ENTRYPOINT` + default `CMD` |
| `docker run img https://test.org` | `curl -s https://test.org` | Run arguments replace `CMD` only |
| `docker run --entrypoint sh img` | `sh` | `--entrypoint` replaces `ENTRYPOINT` and also clears `CMD` |

**Which one to use:**

| Dockerfile has | Use it when | Example |
|---|---|---|
| Only `CMD` | The image is a general image. Users often run a different command (shell, migration, test). | `CMD ["python", "app.py"]`. `docker run img bash` runs `bash` instead. |
| Only `ENTRYPOINT` | The image is one tool. It always runs the same program. | `ENTRYPOINT ["/app"]` |
| Both | The image is one tool with default arguments that users can change | The `curl` example above |

**Exec form against shell form.** Each instruction has two forms. Use the exec form (JSON array) for `ENTRYPOINT` and `CMD`.

| | Exec form `["/app","--port","8080"]` | Shell form `/app --port 8080` |
|---|---|---|
| How it runs | The kernel runs `/app` directly as PID 1 | `/bin/sh -c "/app --port 8080"`. The shell is PID 1. |
| Signals | `/app` gets SIGTERM | The shell often does not forward SIGTERM |
| Variables | No `$VAR` expansion | The shell expands `$VAR` |

- `ENTRYPOINT` is the program. `CMD` is the default arguments. `docker run img <args>` replaces `CMD` only.
- Shell form `ENTRYPOINT` ignores `CMD` and run arguments.
- If you set `ENTRYPOINT`, the `CMD` from the base image is cleared. Set `CMD` again if you need it.
- You need a variable in exec form? Run a shell explicitly: `CMD ["sh", "-c", "exec /app --port $PORT"]`.

**Wrapper script.** Use a script when the container must do setup before the app starts. Examples: wait for a database, or render a config file.

```dockerfile
COPY entrypoint.sh /entrypoint.sh
ENTRYPOINT ["/entrypoint.sh"]
CMD ["/app", "--port", "8080"]
```

```bash
#!/bin/sh
set -e
# setup steps here, for example: render a config from env variables
exec "$@"   # replace the shell with CMD (/app --port 8080), so /app is PID 1
```

- A wrapper script must end with `exec "$@"`. Then the app replaces the shell and gets signals.
- `docker run img /app --debug` still runs the setup, then runs `/app --debug`.

**Kubernetes names.** In a pod spec, `command` replaces `ENTRYPOINT` and `args` replaces `CMD`. If you set only `command`, Kubernetes ignores the image `CMD`.

### Why PID 1 is special
- The kernel does not apply default signal actions to PID 1. If the app has no SIGTERM handler, SIGTERM does nothing.
- `docker stop` sends SIGTERM, waits 10 seconds (`-t`), then sends SIGKILL. The result is slow stops and exit code 137.
- PID 1 must reap zombies. Orphaned child processes become children of PID 1. If PID 1 does not call `wait()`, they stay as zombies.
- Fix: use exec form and handle SIGTERM. Or use a small init: `docker run --init` (tini), or `ENTRYPOINT ["tini","--"]`.
- In Kubernetes, `shareProcessNamespace: true` makes `pause` the PID 1, and it reaps zombies.

### ARG against ENV
| | `ARG` | `ENV` |
|---|---|---|
| Available | During build only | During build and at run time |
| Set from outside | `--build-arg` | `docker run -e` |
| Scope | Ends at the end of the stage. Redeclare after `FROM`. | Inherited by later stages built `FROM` this stage |
| Secrets | **No.** Values show in `docker history` | **No.** Values stay in the image config |

### Other instructions
- `.dockerignore`: excludes files from the build context. It makes the upload smaller, protects the cache, and keeps `.git`, `.env` and `node_modules` out.
- `COPY --chown=10001:10001`: sets the owner without an extra `chown` layer. A separate `RUN chown -R` duplicates all files.
- `COPY --link`: makes the layer independent from earlier layers. A base image change does not invalidate it.
- `HEALTHCHECK CMD curl -fsS http://localhost:8080/health || exit 1`: Docker marks the container `unhealthy`. Kubernetes ignores it and uses probes.
- `USER 10001`: run as non-root. Use a numeric UID so that Kubernetes `runAsNonRoot` can check it.
- `ADD` can fetch URLs and extract local tar files. Use `COPY` unless you need these features.

---

## 9. Image size optimization

Small images pull faster, start faster and have fewer vulnerabilities. Most of the size comes from the base image, build tools and package caches.

### Choose the base image
| Base | Size (approx.) | Notes |
|---|---|---|
| `scratch` | 0 | Empty. Only for static binaries. Add CA certificates and `/etc/passwd` yourself. |
| Distroless (`gcr.io/distroless/static`, `base`, `cc`) | 2–30 MB | No shell, no package manager. Debug with a `:debug` tag or ephemeral containers. |
| Alpine | ~5–8 MB | Uses **musl** libc and BusyBox. |
| Debian/Ubuntu `-slim` | ~30–80 MB | glibc, `apt`. Safe default for Python and native extensions. |
| Chainguard / Wolfi | Small | glibc, minimal, rebuilt often, few known CVEs |

- musl caveats: Python wheels built for glibc do not install, so builds compile from source and take long. DNS resolver and memory allocator behaviour differ from glibc. Some apps run slower.

### Techniques
1. Use **multi-stage builds**. Build in a large image. Copy only the result into a small runtime image.
2. Combine install and cleanup in **one** `RUN`. A cleanup in a later layer saves nothing.
3. Install only what you need: `--no-install-recommends`, `pip install --no-cache-dir`, `npm ci --omit=dev`.
4. Remove build dependencies in the same layer, or keep them in the build stage.
5. Build static binaries (`CGO_ENABLED=0` for Go). Then use `scratch` or distroless.
6. Use `.dockerignore` so the context does not bring `.git` or test data.
7. Analyze with `docker history` and `dive` (it shows wasted space per layer).

```dockerfile
RUN apt-get update \
 && apt-get install -y --no-install-recommends ca-certificates curl \
 && rm -rf /var/lib/apt/lists/*
```

### Squashing
- `docker build --squash` (experimental, classic builder) merges all layers into one. It removes deleted files, but it breaks layer sharing.
- Every image that uses the same base downloads the full squashed layer again. Multi-stage builds give the same size benefit and keep sharing.

### Before and after (Go)
```dockerfile
# Before: about 1 GB. Full toolchain, source code, root user, shell-form CMD (bad: no signals).
FROM golang:1.23
WORKDIR /src
COPY . .
RUN go build -o /app ./cmd/app
CMD /app
```

```dockerfile
# syntax=docker/dockerfile:1
# After: about 10-20 MB. Static binary, distroless, non-root, exec form.
FROM --platform=$BUILDPLATFORM golang:1.23 AS build
WORKDIR /src
COPY go.mod go.sum ./
RUN --mount=type=cache,target=/go/pkg/mod go mod download
COPY . .
ARG TARGETOS TARGETARCH
RUN --mount=type=cache,target=/go/pkg/mod \
    --mount=type=cache,target=/root/.cache/go-build \
    CGO_ENABLED=0 GOOS=$TARGETOS GOARCH=$TARGETARCH \
    go build -trimpath -ldflags="-s -w" -o /out/app ./cmd/app

FROM gcr.io/distroless/static-debian12:nonroot
COPY --from=build /out/app /app
USER nonroot:nonroot
ENTRYPOINT ["/app"]
```

---

## 10. Build time optimization

A slow build slows every deploy and every developer. BuildKit, a good instruction order and a shared remote cache fix most slow CI builds.

### BuildKit features
- BuildKit is the default builder in Docker Engine 23 and later. `docker buildx build` uses it.
- It builds a dependency graph. Independent stages run **in parallel**. BuildKit skips stages that the target does not need.
- `# syntax=docker/dockerfile:1` at the top gets the newest stable Dockerfile frontend.

| Mount | What it does | Example |
|---|---|---|
| `--mount=type=cache` | A persistent cache directory that is not in the image | Go modules, `~/.m2`, `~/.npm`, pip, apt |
| `--mount=type=secret` | A file that exists only during this `RUN` | npm token, pip index credentials |
| `--mount=type=ssh` | Forwards the SSH agent | `git clone` of a private repository |
| `--mount=type=bind` | Reads files from the context or a stage without a `COPY` layer | Large inputs used once |

```dockerfile
# syntax=docker/dockerfile:1
FROM node:22-slim AS deps
WORKDIR /app
COPY package.json package-lock.json ./
RUN --mount=type=secret,id=npmrc,target=/root/.npmrc \
    --mount=type=cache,target=/root/.npm \
    npm ci --omit=dev

FROM alpine:3.20 AS src
RUN apk add --no-cache git openssh-client \
 && mkdir -p -m 0700 ~/.ssh && ssh-keyscan github.com >> ~/.ssh/known_hosts
RUN --mount=type=ssh git clone git@github.com:example/private-lib.git /lib
```

```bash
docker buildx build --secret id=npmrc,src=$HOME/.npmrc --ssh default -t app:dev .
```

### Remote cache
CI runners are often new machines with an empty cache. A remote cache brings back the layers from the last build.

| Cache backend | Notes |
|---|---|
| `type=inline` | Cache metadata inside the image. Only `mode=min` (final stage layers). Simple. |
| `type=registry` | Separate cache image. Supports `mode=max` (all stages, also build stages). Best default. |
| `type=gha` | GitHub Actions cache service |
| `type=s3` / `type=azblob` | Object storage |
| `type=local` | A directory. Use with a persistent CI volume. |

```bash
docker buildx build \
  --cache-from type=registry,ref=registry.example.com/app:buildcache \
  --cache-to type=registry,ref=registry.example.com/app:buildcache,mode=max \
  -t registry.example.com/app:1.4.2 --push .
```

### Multi-platform builds with buildx
```bash
docker buildx create --name multi --driver docker-container --use
docker run --privileged --rm tonistiigi/binfmt --install all      # QEMU emulators
docker buildx build --platform linux/amd64,linux/arm64 -t registry.example.com/app:1.4.2 --push .
docker buildx create --name multi --append ssh://user@arm-builder  # add a native arm64 node
```
- **QEMU** emulation is simple but much slower for compile steps.
- **Native builders** (one node per architecture) are fast. Use them for large builds.
- **Cross-compilation** is fastest. Run the build stage on `$BUILDPLATFORM` and set `GOOS`/`GOARCH` from `TARGETOS`/`TARGETARCH`.

### CI tips
- Order steps for the cache: dependency manifests first, source code last.
- Use `mode=max` registry cache. Use one cache ref per branch, with a fallback to the main branch cache.
- Keep the build context small (`.dockerignore`). Check the "transferring context" time.
- Pin base images by digest. Then a moved tag does not break the cache without warning.
- Use a persistent BuildKit instance (a remote `buildkitd` or a Kubernetes driver). It keeps a warm cache.

### Builders in CI without a Docker daemon
- Mounting the host Docker socket into CI jobs gives root on the host. Docker-in-Docker needs `--privileged`.
- **BuildKit rootless** (`moby/buildkit:rootless`, `buildctl-daemonless.sh`) builds without root. It needs user namespaces and relaxed seccomp/AppArmor.
- **Buildah** and **Podman** build rootless without a daemon.
- **Kaniko**: Google archived the original project in June 2025. It gets no more fixes from Google. Community forks exist. Prefer BuildKit or Buildah for new work.

---

## 11. Image pull and startup speed

Pull time is often the largest part of pod start time on a new node. It directly slows autoscaling and recovery. A 5 GB image can take minutes to pull, and the container waits for all of it.

### Why pulls are slow
- The runtime downloads every layer, then decompresses it (gzip is single-threaded), then unpacks it to disk.
- The container starts only after all layers are ready. Most apps read only a small part of the image at start.
- New nodes from the autoscaler have an empty cache. Every node pulls the same image at the same time.
- The registry, NAT gateway or rate limits can throttle many parallel pulls.

### Lazy loading (image streaming)
Lazy loading starts the container before the full image download ends. It fetches file contents on demand over HTTP range requests.

| Technology | How it works | Where |
|---|---|---|
| **eStargz** + stargz-snapshotter | Special gzip format with a table of contents. Needs an image conversion. | containerd, any OCI registry |
| **SOCI** (Seekable OCI) snapshotter | A separate index artifact. The original image does not change. | AWS: ECS on Fargate, EKS |
| **SOCI parallel pull mode** | Not lazy. Downloads layer chunks over many connections and unpacks layers in parallel. | Recent EKS-optimized AMIs (AL2023, Bottlerocket) |
| **GKE Image Streaming** | Google streams image data from Artifact Registry | GKE. Needs Artifact Registry and the Container File System API. |
| **Nydus** | RAFS format with chunk deduplication. Part of the Dragonfly project. | containerd (nydus-snapshotter) |

- Lazy loading moves the wait to the first file reads. Measure application start, not only container start.

### Other techniques
| Technique | How |
|---|---|
| Smaller images | Section 9. This is always the first step. |
| Pre-pull | A DaemonSet that pulls the image and sleeps. Or warm the cache on node start. |
| Bake into the node image | Put images into the AMI or node image (Packer). Bottlerocket can attach a data volume snapshot that has pre-pulled images. |
| Registry near the cluster | Same region. Use a pull-through cache (ECR pull-through cache, Artifact Registry remote repository, Harbor). |
| Mirrors | containerd `hosts.toml` in `/etc/containerd/certs.d/<registry>/` |
| Peer-to-peer | Spegel, Dragonfly. Nodes share layers that they already have. |
| Share base layers | Use the same base image for all services. Nodes cache it once. |
| Parallel pulls | kubelet `serializeImagePulls: false` and `maxParallelImagePulls: N` |

### kubelet settings
- `imagePullPolicy`: `IfNotPresent` is the default, except for `:latest` or no tag. These get `Always`.
- `Always` asks the registry for the digest. It downloads only layers that the node does not have. It fails if the registry is down.
- Upstream kubelet pulls one image at a time by default (`serializeImagePulls: true`). Some managed node images change this. Check your node configuration.
- `maxParallelImagePulls` limits parallel pulls when serial pulls are off. It has no limit by default.
- Image garbage collection (`imageGCHighThresholdPercent`) can delete pre-pulled images on full disks.

```yaml
# KubeletConfiguration
serializeImagePulls: false
maxParallelImagePulls: 5
```

---

## 12. Security and supply chain

An image is code that runs in production. Know what is in it, who built it, and make sure that it runs with the least privilege. The [Linux sheet](linux-networking-security-cheatsheet.md) has a Kubernetes `securityContext` example.

### Build-time controls
| Control | Tools | Notes |
|---|---|---|
| Vulnerability scan | Trivy, Grype, registry scanners (ECR, Artifact Registry) | Fail CI on fixable HIGH/CRITICAL. Scan again on a schedule. |
| SBOM | syft, `docker buildx build --sbom=true` | Lists all packages (SPDX or CycloneDX). Find affected images fast when a new CVE appears. |
| Provenance | `docker buildx build --provenance=mode=max` | A Supply-chain Levels for Software Artifacts (SLSA) attestation: source, commit, builder, parameters |
| Signing | cosign (Sigstore), Notation (Notary Project) | Sign the digest. Verify at admission (Kyverno, Sigstore policy-controller, Ratify). |
| Secret scanning | gitleaks, trufflehog, Trivy | Check the image layers too, not only Git |

```bash
trivy image --severity HIGH,CRITICAL --ignore-unfixed --exit-code 1 registry.example.com/app:1.4.2
grype registry.example.com/app:1.4.2
docker buildx build --sbom=true --provenance=mode=max -t registry.example.com/app:1.4.2 --push .
docker buildx imagetools inspect registry.example.com/app:1.4.2 --format '{{ json .SBOM }}'
cosign sign --yes registry.example.com/app@sha256:<digest>
notation sign registry.example.com/app@sha256:<digest>
```

### Rules
- **Pin by digest** in production manifests: `app@sha256:...`. A tag can change after you test it.
- **Run as non-root** with a numeric UID. Drop all capabilities and add back only what you need.
- **Read-only root filesystem** with a `tmpfs` or `emptyDir` for `/tmp`.
- **Secrets never go into layers, `ARG` or `ENV`.** `docker history` and `docker inspect` show them. Deleting them in a later layer does not remove them.
- Use BuildKit secret mounts at build time. At run time, use mounted files or a secrets manager.
- **Docker socket mount = root on the host.** Do not give it to CI jobs or apps. Use rootless builders or a socket proxy with a strict allow-list.
- Rebuild images often. A new base image brings security fixes. A pinned digest without rebuilds gets old.

---

## 13. Runtime and operations

Most production incidents with Docker hosts are full disks, missing log rotation, OOM kills and restart loops. Know the tools that find each one fast.

### Logging
- Apps write to stdout and stderr. A logging driver stores or forwards the output.
- The default `json-file` driver has **no rotation** by default. Logs can fill the disk.
- The `local` driver rotates by default and uses less disk. `docker logs` works with `json-file`, `local` and `journald`.
- Remote drivers: `fluentd`, `awslogs`, `gcplogs`, `syslog`, `splunk`. Use `mode=non-blocking` with a buffer so slow log targets do not block the app.

```json
{
  "log-driver": "local",
  "log-opts": { "max-size": "10m", "max-file": "3" },
  "live-restore": true
}
```
- Put it in `/etc/docker/daemon.json`. It applies to new containers only. `live-restore` keeps containers running during a daemon restart.

### Restart policies
| Policy | Behaviour |
|---|---|
| `no` | Default. No restart. |
| `on-failure[:N]` | Restart on non-zero exit, at most N times |
| `always` | Always restart. Also starts on daemon start, after a manual stop. |
| `unless-stopped` | Like `always`, but not after a manual `docker stop` |

### Disk usage
```bash
docker system df -v                     # images, containers, volumes, build cache
docker system prune                     # stopped containers, unused networks, dangling images, build cache
docker image prune -a --filter "until=168h"
docker builder prune --filter "until=72h"
du -sh /var/lib/docker/* /var/lib/containerd/* 2>/dev/null
docker ps -s                            # size of each writable container layer
```
- `docker system prune -a --volumes` also deletes unused volumes. Volumes can hold data, so check first.
- Common causes of a full disk: old images, build cache, logs without rotation, apps that write to the container layer.
- A deleted log file that a process still holds keeps its space. Check with `lsof +L1`.

### Monitoring
- `docker stats`: live CPU, memory, network and block I/O per container.
- `docker inspect -f '{{.State.ExitCode}} {{.State.OOMKilled}} {{.RestartCount}}' <ctr>`
- cAdvisor or the node exporter export container metrics to Prometheus.

### Exit codes
| Code | Meaning |
|---|---|
| 0 | Normal exit |
| 1 | Application error |
| 125 | `docker run` itself failed (bad flag, daemon error) |
| 126 | The command cannot run (permission, not executable) |
| 127 | Command not found (wrong path, missing in a distroless image) |
| 137 | 128 + 9 = SIGKILL. OOM kill, or `docker stop` timeout after SIGTERM |
| 139 | 128 + 11 = SIGSEGV. Segmentation fault (often musl/glibc or native library problems) |
| 143 | 128 + 15 = SIGTERM. Normal graceful stop |

### Troubleshooting table
| Symptom | Likely cause | Check |
|---|---|---|
| Exit 137, `OOMKilled: true` | Memory limit too low or a leak | `memory.events`, `docker stats`, heap settings |
| Exit 137, `OOMKilled: false` | SIGKILL after stop timeout, or a host OOM | App ignores SIGTERM (PID 1). `dmesg` |
| Slow `docker stop` (10 s) | Shell-form `CMD`, no signal handler | Use exec form, `--init` |
| Many zombie processes | PID 1 does not reap | `--init`, tini |
| `no space left on device` | Images, build cache, logs, inodes | `docker system df`, `df -i` |
| Container cannot resolve other containers | Default bridge network | Use a user-defined network |
| Published port not reachable | App binds to `127.0.0.1` in the container | Bind to `0.0.0.0`. Check `ss -tlnp` with `nsenter`. |
| Port open to the internet despite ufw | Docker DNAT bypasses `INPUT` | `DOCKER-USER` chain, bind to `127.0.0.1` |
| `exec format error` | Wrong CPU architecture (arm64 against amd64) | `docker image inspect -f '{{.Architecture}}'`. Build multi-platform. |
| `toomanyrequests` on pull | Docker Hub rate limit | Log in, mirror, pull-through cache |
| High latency with low CPU use | CPU throttling by `--cpus` | `nr_throttled` in `cpu.stat` |
| `max depth exceeded` | Too many layers | Section 7 |

---

## 14. Compose and registries

Docker Compose runs multi-container apps for local development and simple single-host setups. A registry stores and distributes images, and its settings affect security and cost.

### Docker Compose
- Compose v2 is a CLI plugin: `docker compose` (no dash). The top-level `version:` key is obsolete.
- Compose creates one user-defined network per project. Services find each other by service name.

```yaml
services:
  api:
    build: .
    ports: ["127.0.0.1:8080:8080"]
    environment:
      DATABASE_URL: postgres://app:app@db:5432/app
    depends_on:
      db:
        condition: service_healthy
  db:
    image: postgres:16
    environment:
      POSTGRES_USER: app
      POSTGRES_PASSWORD: app
    volumes: ["dbdata:/var/lib/postgresql/data"]
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U app"]
      interval: 5s
      retries: 10
volumes:
  dbdata:
```
- `depends_on` without a condition waits only for the start, not for readiness.
- Use `compose.override.yaml` for local settings, `profiles` for optional services, `docker compose watch` for live sync.

### Registries
| Registry | Notes |
|---|---|
| **Docker Hub** | Rate limits on pulls by IP for anonymous users and by account for free users. Paid plans have higher limits. |
| **Amazon ECR** | IAM auth, tag immutability setting, lifecycle policies, scanning, pull-through cache, SOCI support |
| **Google Artifact Registry** | Replaces Container Registry (`gcr.io`). Remote and virtual repositories, Image Streaming. |
| **GitHub (ghcr.io), GitLab, Harbor, Quay** | You host Harbor yourself. It has replication and scanning. |

- Docker Hub limits (Docker documentation, checked December 2026): 100 pulls per 6 hours per IP for anonymous users, 200 for free accounts. Limits change often.
- Protect CI from Hub limits. Authenticate, use a pull-through cache or mirror, and copy base images to your own registry.

### Tags against digests
- A tag is a mutable name. `latest` is only a default name. It does not mean "newest".
- Use unique tags per build (Git SHA, semantic version). Turn on **immutable tags** in the registry so nobody can overwrite them.
- Deploy by digest when you need exact reproducibility. Tools such as Kustomize, Helm and Argo CD Image Updater can resolve tags to digests.

---

## 15. Interview questions

### "What is a container really?"
A container is a Linux process with its own namespaces (what it sees) and a cgroup (what it uses). It has an overlay root filesystem from the image, plus capabilities, seccomp and an LSM profile. It shares the host kernel, so it is not a VM.

### "The image is 2 GB. How do you make it small?"
Run `docker history` and `dive` to find the large layers. Use a multi-stage build and a slim or distroless base. Install with `--no-install-recommends` and clean caches in the same `RUN`. Add a `.dockerignore`. Copy only build output, and use a static binary on `scratch` or distroless where possible.

### "The build takes 15 minutes in CI. Speed it up."
First, measure each step with BuildKit output. Copy dependency manifests before the source. Add `RUN --mount=type=cache` for package managers. Add a registry cache with `mode=max`. Split independent work into parallel stages, shrink the context, and use native builders, not QEMU, for multi-platform builds.

### "A container exits with code 137. What do you do?"
137 is SIGKILL. Check `docker inspect` for `OOMKilled`. If it is true, check `memory.events`, the memory limit and the heap settings. If it is false, the app probably ignored SIGTERM and got killed after the stop timeout. Fix PID 1 signal handling.

### "Why does `rm` in a later layer not reduce the image size?"
Layers are immutable and only add. The `rm` adds a whiteout file that hides the file in the merged view. The original bytes stay in the lower layer, and clients still download them. Delete in the same `RUN`, or use a multi-stage build.

### "How does port publishing work?"
`-p 8080:80` adds a DNAT rule in the `nat` table. Traffic to host port 8080 goes to the container IP on port 80 through the `docker0` bridge and a veth pair. Conntrack reverses the NAT for return traffic. Outbound traffic uses MASQUERADE. The DNAT happens in `PREROUTING` and the packet takes `FORWARD`, so ufw `INPUT` rules do not apply.

### "Pods start slowly after scale-up because of image pulls. What do you do?"
Measure pull time from pod events. Make the image smaller and share base layers. Put a registry or pull-through cache in the same region. Turn on parallel pulls in the kubelet. Use lazy loading (SOCI, GKE Image Streaming, eStargz) or SOCI parallel pull. Pre-pull into the node image or a data volume snapshot. Keep warm capacity for critical workloads.

### "What is the maximum number of layers?"
In classic Docker, the layer store refuses a new layer when the parent chain has a depth of 125. The overlay2 driver allows 128 lower layers, because the mount options must fit in one page. The error is `max depth exceeded`. The kernel overlayfs limit is 500. Real images have far fewer layers.

### "Why is PID 1 special?"
The kernel does not apply default signal actions to PID 1, so PID 1 ignores SIGTERM without a handler. PID 1 also adopts orphans and must reap zombies. Use exec form, handle SIGTERM, or add tini with `--init`.

### "What happens when you run `docker run nginx`?"
The CLI calls the dockerd API. If the image is missing, containerd pulls it by digest and unpacks the layers into snapshots. dockerd creates the network namespace setup and asks containerd to create the container. containerd starts a shim, and the shim calls runc. runc creates namespaces and cgroups, mounts the overlay root, applies seccomp and capabilities, and starts the process. Then runc exits.

### "Is a container a security boundary?"
It is a weak boundary. All containers share the kernel, so a kernel bug or a bad configuration (`--privileged`, Docker socket, host mounts) gives host access. For untrusted code, use gVisor, Kata or separate VMs. Always run as non-root, drop capabilities and keep seccomp on.

### "Volume or bind mount?"
Use a volume for app data in production. Docker manages it, it has no host path dependency, and it supports drivers. Use a bind mount for source code and config in development. Never write heavy data to the container layer, because copy-up is slow and the data is lost on `rm`.

### "How do you build multi-arch images?"
Use `docker buildx build --platform linux/amd64,linux/arm64 --push`. The result is one tag with an image index. Prefer cross-compilation in a `$BUILDPLATFORM` stage or native builder nodes. QEMU emulation works but is slow.

### "How do you keep secrets out of images?"
Never use `ARG`, `ENV` or `COPY` for secrets. Use `RUN --mount=type=secret` or `--mount=type=ssh` at build time. At run time, mount secrets as files from a secrets manager. Scan images for secrets, and rotate any secret that was in a layer.

### "The host disk is full of Docker data. What do you check?"
Run `docker system df -v`. Look for old images, build cache, large container layers (`docker ps -s`) and logs without rotation. Prune with filters, set log rotation in `daemon.json`, and move write-heavy data to volumes.

---

## 16. Glossary

- **Attestation**: signed metadata attached to an image, such as an SBOM or build provenance.
- **BuildKit**: the modern Docker build engine. It builds a dependency graph, runs stages in parallel and supports cache and secret mounts.
- **cgroup (control group)**: a kernel feature that limits and measures resources for a group of processes.
- **Capability**: one part of root power, for example `NET_BIND_SERVICE` or `SYS_ADMIN`.
- **Content-addressable**: the store saves and finds data by the hash of its content (the digest).
- **Copy-on-write (CoW) / copy-up**: the first write to a lower-layer file copies the whole file to the writable layer.
- **CRI**: the gRPC interface between the kubelet and the container runtime.
- **Digest**: a `sha256:` hash that identifies one exact image, manifest or layer.
- **Distroless**: base images with only the app runtime. No shell and no package manager.
- **diffID**: the digest of an uncompressed layer tar.
- **eStargz**: a seekable gzip layer format for lazy loading.
- **Graph driver (storage driver)**: the classic Docker component that joins image layers into one filesystem. The default is overlay2.
- **Image index / manifest list**: a list of manifests, one per platform.
- **Image store**: the part of Docker Engine that keeps images on disk. It is the classic store (graph drivers) or the containerd image store (snapshotters).
- **Lazy loading (image streaming)**: the container starts before the full image download ends. The snapshotter fetches files on demand.
- **Manifest**: JSON that lists the config and layers of one image for one platform.
- **musl**: a small C library used by Alpine. It is not fully compatible with glibc.
- **Namespace**: a kernel feature that gives a process its own view of one resource type.
- **OCI**: the standards body for the image, runtime and distribution specifications.
- **OverlayFS / overlay2**: the union filesystem that joins image layers. overlay2 is the Docker driver that uses it.
- **PSI (Pressure Stall Information)**: kernel data that shows how long tasks wait for CPU, memory or I/O.
- **Provenance**: a record of how, where and from what source an artifact was built.
- **Rootless**: the daemon and the containers run as a normal user inside a user namespace.
- **runc**: the reference OCI runtime. It creates the container and exits.
- **seccomp**: a kernel filter that allows or blocks system calls.
- **SLSA**: a framework of levels for supply chain security and build provenance.
- **Snapshotter**: the containerd component that prepares layer filesystems (overlayfs, stargz, SOCI, nydus).
- **SOCI (Seekable OCI)**: an AWS index format and snapshotter for lazy loading, without image changes.
- **tini**: a minimal init process. It forwards signals and reaps zombies.
- **veth pair**: two connected virtual network interfaces. One end is in the container, one end is on the host.
- **Whiteout**: a marker in an upper layer that hides a file from a lower layer.
- **Zombie**: a process that has exited but whose parent has not read its exit status.
