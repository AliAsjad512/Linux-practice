# Docker Network Types

## 1. All network types at a glance

| Type | What it does | When to use it |
|---|---|---|
| **bridge** (default) | Private network on one host through `docker0` + NAT. **No DNS** | Quick tests only |
| **user-defined bridge** | Same as bridge, **plus DNS by name** and isolation | ✅ **Most apps on one server.** Compose uses this by default |
| **host** | Shares the host's network directly. No isolation, `-p` ignored | Max performance, monitoring tools (Linux) |
| **none** | No network at all, only `lo` | Isolated jobs, processing sensitive data |
| **overlay** | One network spanning **multiple Docker hosts** | Docker Swarm / multi-server clusters |
| **macvlan** | Container gets its **own MAC + IP on the real LAN**, so it looks like a physical machine | Legacy apps or devices that need a real LAN IP |
| **ipvlan** | Like macvlan, but shares the host's MAC | When the network limits how many MAC addresses are allowed |
| **container:\<name\>** | Joins **another container's** network (shares its IP and localhost) | Sidecars, debugging another container's network |

```bash
docker run nginx                                     # bridge (default)
docker network create app-net                        # user-defined bridge
docker run --network host nginx                      # host
docker run --network none alpine                     # none
docker network create -d overlay my-overlay          # overlay (needs: docker swarm init)
docker network create -d macvlan --subnet 192.168.1.0/24 -o parent=eth0 lan-net   # macvlan
docker run --network container:web nicolaka/netshoot # join the "web" container's network
```

> macvlan and ipvlan are mostly used **on-premises**. Clouds like AWS usually block them.
> Kubernetes pods use the `container:<name>` idea: all containers in a pod share one network.

**Quick decision:**
- One server, normal app → **user-defined bridge** (or Compose)
- Several servers → **overlay** (or Kubernetes)
- Needs the host's network / max speed → **host**
- No network needed → **none**
- Needs a real LAN IP → **macvlan / ipvlan**

---

## 2. Host mode in detail (`--network host`)

```
Linux VM: host network namespace → lo, enX0
├── C1 (default bridge)    → its OWN namespace: lo, eth0, private IP
└── C2 (--network host)    → NO own namespace → uses the host's lo, enX0 directly
```

```bash
docker run -d --network host nginx     # Nginx listens directly on the host's port 80
```

**Port mapping doesn't apply ❌.** The app's port **is** the host's port. Docker ignores `-p 80:80` and `8080:8080` and warns: *"Published ports are discarded when using host network mode."*

| | Bridge | Host |
|---|---|---|
| Own `lo`, `eth0`, private IP | ✅ | ❌ Uses the host's |
| veth / docker0 / NAT | ✅ | ❌ None |
| Needs `-p` | ✅ | ❌ (ignored) |
| `localhost` inside container means | The container | **The host** |
| Port conflicts | No | **Yes:** two containers can't both use port 80 |
| Isolation | Better | Less |

**Try it:**
```bash
docker run --rm alpine ip addr                   # bridge: only lo + eth0
docker run --rm --network host alpine ip addr    # host: lo, enX0, docker0, veths...
```

---

## 3. Why don't we use the default bridge network?

| Problem with the default bridge | User-defined network |
|---|---|
| ❌ **No DNS:** containers can only reach each other by IP, and IPs change | ✅ `mysql`, `backend` and `catalog-service` work as hostnames |
| ❌ **No isolation:** every container from every project shares one network | ✅ Each app gets its own network |
| ❌ **Can't switch networks while running** | ✅ `docker network connect` / `disconnect` on running containers |
| ❌ The old workaround, `--link`, is deprecated | ✅ Not needed |

```bash
docker network create app-net
docker run -d --name mysql   --network app-net -e MYSQL_ROOT_PASSWORD=root mysql:8.4
docker run -d --name backend --network app-net my-backend   # reaches "mysql" by name ✅
```

**Rule:** default bridge → quick tests only. Real apps → a user-defined network (Compose creates one for you).