# Networking 01 - Foundation 
Master the complete networking stack from container basics to internet connectivity. Learn IP addressing,  hostname resolution, firewall filtering, and gateway routing. Understand why "ping works but curl fails"  and how local vs external communication differs. This comprehensive foundation prepares you for  real-world networking troubleshooting across the entire network stack.
## Lab Summary
- Difficulty: beginner
- Estimated time: 45 minutes
- Tasks: 13
- Validation checks: 0
- Interview questions: 9
- Topic: networking
- Skill Hubs: hub04-linux-gold

---

## Theory Notes

Networking Foundations

Networking is how one system reaches another system.

At the beginner level, the most useful mental model is simple: a machine has an IP address, traffic follows a route, names must resolve to addresses, firewalls can allow or block traffic, and gateways help reach networks outside the local one.

This lab gives you a first practical pass through that model using two terminals.

---

IP Addresses And Routes

An IP address identifies a system on a network.

A route tells the system where to send packets. If two containers are on the same local network, they can usually reach each other directly. If the destination is outside the local network, traffic normally goes through a gateway.

Commands like `hostname -I` and `ip route` help you see this instead of guessing.

---

Names And DNS

Humans prefer names. Machines use addresses.

Name resolution is the process of turning a name such as `server` or `example.com` into an IP address. Linux checks local files such as `/etc/hosts` and can also ask DNS servers.

When an IP works but a name does not, the problem is often name resolution, not basic connectivity.

---

Firewalls And Services

A service can be reachable by ping but still fail over HTTP.

That is because ping tests ICMP reachability, while web traffic uses TCP ports such as 80, 8000, or 8080. A firewall can allow one kind of traffic and block another.

This is why engineers test with the right tool for the layer they care about.

---

What You Will Practice

You will find container IP addresses, inspect routes, test connectivity, configure local hostname resolution, start a small HTTP service, control access with firewall rules, and test external DNS and gateway behavior.

Takeaway:
Networking troubleshooting becomes easier when you separate address, route, name, port, firewall, and gateway problems.

---

## Task Checklist

- [ ] Discover Your Container's IP Address
- [ ] Explore Your Network Range
- [ ] Test Direct Container Communication
- [ ] Verify Bidirectional Communication
- [ ] Understand Network Subnet Calculation
- [ ] Configure Local Hostname Resolution (/etc/hosts)
- [ ] Test Hostname-Based Communication
- [ ] Compare Local vs External DNS Resolution
- [ ] Understanding iptables - Network Traffic Control
- [ ] Create HTTP Server & Allow Firewall Rule in the Server Terminal
- [ ] Reach to the server at layer 7
- [ ] Gateway & External Network Access
- [ ] External DNS Resolution with nslookup/dig

---

## Interview Questions

### 1. Explain how Docker assigns IP addresses to containers and why they can communicate with each other.

Docker creates a bridge network (typically 172.17.0.0/16) where each container gets a unique IP address from the same subnet. Since all containers are on the same network segment, they can communicate directly without needing a gateway. The Docker daemon manages IP assignment and ensures no conflicts occur.

### 2. What information does the routing table provide, and how does it help with network troubleshooting?

The routing table shows how the system decides where to send network packets. It contains local network routes (direct connections) and gateway routes (for external networks). For troubleshooting, it helps verify that proper routes exist for the destination network and identifies the correct interface and gateway to use.

### 3. Explain the difference between /etc/hosts and /etc/resolv.conf and when each is used.

/etc/hosts provides local, static hostname-to-IP mappings and is checked first during name resolution. It's perfect for container-to-container communication and development environments. /etc/resolv.conf configures DNS servers for dynamic hostname resolution of external domains. The system checks /etc/hosts first, then queries DNS servers listed in /etc/resolv.conf.

### 4. In a microservices architecture, would you use IP addresses or hostnames for service communication? Why?

Hostnames are strongly preferred in microservices architectures because: 1) IPs change when services restart/scale, 2) Hostnames are human-readable and self-documenting, 3) Service discovery systems can update hostname mappings automatically, 4) Configuration files are more maintainable with names like 'database' vs '172.17.0.45', 5) Load balancers and service meshes work better with hostnames.

### 5. Explain a scenario where ping works but curl fails, and how you would troubleshoot it.

This classic scenario usually indicates a firewall issue. Ping uses ICMP protocol while curl uses TCP/HTTP. The firewall might allow ICMP (ping) but block TCP on the HTTP port. Troubleshooting steps: 1) Confirm ping works (network connectivity OK), 2) Try curl to specific port, 3) Check iptables rules with 'iptables -L', 4) Look for rules blocking the destination port, 5) Add appropriate ACCEPT rule or remove blocking rule.

### 6. How do you differentiate between routing problems, interface issues, and firewall filtering?

Layer-by-layer testing reveals the issue type: Interface problems show up when you can't ping your own IP but loopback works. Routing problems manifest when local connectivity works but remote destinations fail, often with "Network unreachable" errors. Firewall issues typically show "connection timeout" (DROP rules) or "connection refused" (REJECT rules) for specific protocols/ports while others work.

### 7. Walk through what happens when you type 'curl http://api.example.com' from inside a container.

1) System checks /etc/hosts for 'api.example.com' (not found), 2) Queries DNS servers to resolve hostname to IP, 3) Determines IP is external (not in local 172.17.x.x range), 4) Sends packet to default gateway (172.17.0.1), 5) iptables checks if HTTP traffic allowed, 6) If allowed, gateway forwards to internet, 7) Response returns through same path. Failure points: DNS resolution, firewall rules, gateway connectivity, or external network issues.

### 8. What's the difference between local hostname resolution and external DNS resolution?

Local resolution uses /etc/hosts for direct IP mappings (server → 172.17.0.3), checked first, instant, and controlled locally. External DNS queries remote servers for internet hostnames (google.com → 142.251.46.174), involves network communication, has TTL caching, and depends on external infrastructure. Resolution order: /etc/hosts first, then DNS servers in /etc/resolv.conf.

### 9. Describe the complete network path for a container accessing an external API, including all potential failure points.

Complete path: 1) Application resolves hostname via /etc/hosts then DNS, 2) Determines destination is external via routing table, 3) iptables checks outbound rules, 4) Packet sent to default gateway, 5) Gateway routes to internet, 6) External routing to API server, 7) Response follows reverse path. Failure points: DNS resolution failure, iptables blocking, gateway unreachable, external routing issues, API server problems, firewall blocking return traffic.
