# Docker Networking Internals

## 1. Every container gets 3 things

| # | What | Meaning |
|---|------|---------|
| 1 | **Interfaces: `lo`, `eth0`** | `lo` = localhost (the container itself). `eth0` = its network card |
| 2 | **Private IP** | e.g. `172.17.0.2`. Only exists on this host |
| 3 | **veth pair** | A virtual cable: `eth0` in the container ↔ `vethXXXX` on the host |

## 2. Big picture

```
Container (eth0, 172.17.0.2)
   │  veth pair
   ▼
docker0  (virtual switch + gateway 172.17.0.1)
   │
   ▼
NAT      (swaps private IP ↔ host IP)
   │
   ▼
host enX0 ──▶ Internet
```

## 3. Request journey (`wget` in a container)

```
OUT:  wget → eth0 → veth → docker0 → NAT (172.17.0.2 → host IP) → enX0 → Internet
BACK: Internet → enX0 → NAT (host IP → 172.17.0.2) → docker0 → veth → eth0 → wget
```

**Why NAT?** The internet can't reply to a private IP, so the host sends the traffic out using its own IP and translates it back on the reply.

> On AWS, `enX0` holds the private VPC IP. AWS maps it to the public IP outside the machine.

## 4. Real output: `ip link show` inside a container

```bash
docker exec -it e72ddc5aa6e0 /bin/sh
/ # ip link show
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 ... state UNKNOWN
2: eth0@if37: <BROADCAST,MULTICAST,UP,LOWER_UP,M-DOWN> mtu 1500 ... state UP
    link/ether b6:47:eb:62:4b:aa
```

| Part | Meaning |
|------|---------|
| `lo` ... `state UNKNOWN` | Loopback. `UNKNOWN` is normal for `lo` |
| `eth0@if37` | ⭐ The veth pair: its other end is **interface #37 on the host** |
| `state UP` | Working |
| `M-DOWN` | Harmless. The container can't see the host side, so it's shown as down |
| `link/ether ...` | The container's virtual MAC address |

Find the other end on the host:
```bash
ip link | grep "^37:"     # → 37: vethXXXX@if2 ... master docker0 (or br-xxxx)
```
`@if2` points back to the container's `eth0`. `master` shows which bridge it's plugged into.

## 5. Useful commands

```bash
# inside the container
ip addr                    # lo + eth0 with its 172.x IP
ip route                   # default via 172.17.0.1 (docker0)

# on the host
ip addr show docker0       # 172.17.0.1
bridge link                # veths plugged into the bridge
sudo iptables -t nat -L POSTROUTING -n   # Docker's NAT (MASQUERADE) rule
```

## 6. Remember

- **Outgoing** traffic uses NAT automatically. No `-p` needed.
- **Incoming** traffic needs `-p 8080:80`, which forwards host:8080 → container:80.
- Compose and user-defined networks work the same way, but use a `br-xxxx` bridge and add DNS, so containers find each other by name.