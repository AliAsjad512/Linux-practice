# Networking 02 - Foundations
Understand networking through OSI layers with ping, curl, DNS, and netcat. Learn how two systems communicate from basic connectivity to application protocols.
## Lab Summary
- Difficulty: intermediate
- Estimated time: 45 minutes
- Tasks: 14
- Validation checks: 0
- Interview questions: 5
- Topic: networking
- Skill Hubs: hub04-linux-gold

---

## Theory Notes

Gateway To Networking

This lab connects basic Linux commands to real network thinking.

You will use two terminals as two different systems. One side acts like a service host, and the other side acts like a client. That setup is small, but the ideas are the same ones used in real environments.

---

Layer By Layer Thinking

When network access fails, do not jump straight to the application.

Start with the lower layers. Does the machine have an IP address? Does it have a route? Can the client reach the server IP? Is the service actually listening on a port? Can the client resolve the name?

This order keeps troubleshooting calm.

---

Clients, Servers, And Ports

A client starts a connection. A server waits for connections.

For a web request, the client needs a destination address and port. The server must have a process listening on that port. If the server is not listening, the network can be fine and the request will still fail.

Tools like `ping`, `curl`, `ss`, and `nc` help you test different parts of the path.

---

Name Resolution

Names are useful because people remember names better than IP addresses.

But the system still has to translate a name into an address before it can connect. In small lab networks, `/etc/hosts` is a simple way to create that mapping. In larger environments, DNS usually handles it.

---

What You Will Practice

You will inspect addresses and routes, install networking tools, test connectivity, start an HTTP service, inspect listening ports, test DNS resolution, transfer files, and diagnose which network service is actually listening.

Takeaway:
Good networking work is not magic. It is a sequence of small checks that prove where the path works and where it breaks.

---

## Task Checklist

- [ ] Discover Your Network (Layer 3)
- [ ] Set Server IP Environment Variable
- [ ] Configure DNS with /etc/hosts
- [ ] Install Networking Tools on Server
- [ ] Install Networking Tools on Client
- [ ] Test Connectivity with Ping
- [ ] Start HTTP Server (Layer 4)
- [ ] Make HTTP Request with CURL
- [ ] Check Network Interfaces
- [ ] Test DNS Resolution
- [ ] Start a Chat Server
- [ ] Connect as a Chat Client
- [ ] Transfer Files Between Systems
- [ ] Diagnose Network Services - Who's Listening?

---

## Interview Questions

### 1. What is the difference between Layer 3 and Layer 4 in networking?

Layer 3 (Network) handles logical addressing using IP addresses and routing between networks. Layer 4 (Transport) adds port numbers to identify specific services and provides reliable delivery (TCP) or fast delivery (UDP).

### 2. Why does ping work even when no services are running?

Ping uses ICMP which operates at Layer 3 (Network Layer). It doesn't require any application services or open ports - it only needs the network stack to be functioning and IP connectivity between hosts.

### 3. What's the difference between using an IP address and a hostname?

An IP address is the actual network address (like 172.17.0.2), while a hostname is a human-readable name (like container1). DNS translates hostnames to IP addresses. Hostnames are easier to remember and can stay the same even if IPs change.

### 4. What HTTP methods did you learn and what are they used for?

GET retrieves data, POST sends data to create resources, PUT updates/replaces resources, DELETE removes resources. These are RESTful operations that define how clients interact with web services.

### 5. How is netcat different from curl?

Curl is an application-layer tool specifically for HTTP/HTTPS protocols. Netcat operates at the transport layer, providing raw TCP/UDP communication without any application protocol. Netcat is more flexible but requires manual protocol implementation.
