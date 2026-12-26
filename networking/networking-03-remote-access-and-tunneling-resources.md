# Networking 03 - Remote Access and Tunneling
Learn what SSH is, how it works between two Linux systems, what network conditions must be true before SSH can connect, and how to use password authentication, key authentication, known_hosts, and local SSH tunnels.
## Lab Summary
- Difficulty: intermediate
- Estimated time: 60 minutes
- Tasks: 27
- Validation checks: 0
- Interview questions: 5
- Topic: networking
- Skill Hubs: hub04-linux-gold

---

## Theory Notes

SSH Remote Access And Tunneling

SSH is commonly used for remote Linux access, but it can also carry traffic through an encrypted connection.

This lab starts with the normal SSH model, then extends it into tunneling. The goal is not to memorize one long command. The goal is to understand what is moving through the connection and why.

---

Remote Access First

Before tunneling makes sense, basic SSH must work.

The server needs `sshd` running, a Linux user must exist, authentication must be allowed, and the client must reach the server on the SSH port. Password login is useful for learning. Key-based login is better for repeatable engineering work.

If remote login is broken, tunneling will not work either.

---

What A Tunnel Does

An SSH tunnel forwards traffic through an SSH session.

One common pattern is local port forwarding. Your client listens on a local port, sends that traffic through SSH, and the server side forwards it to another service. This is useful when a service is private and should not be exposed directly.

The tunnel does not remove the need to understand ports. It makes the path more controlled.

---

Why Engineers Use It

SSH tunneling is useful for temporary access, diagnostics, private admin tools, database access, and debugging systems that should not be open to the whole network.

It should still be used carefully. A tunnel can bypass normal access paths if teams do not understand what it exposes.

---

What You Will Practice

You will prepare SSH, create a remote user, configure password and key access, start a private web service, verify reachability, connect with SSH, create an SSH key, test a tunnel, and explain the full path.

Takeaway:
SSH gives you remote login. SSH tunneling lets selected traffic travel through that login path.

---

## Task Checklist

- [ ] Install SSH and Networking Tools
- [ ] Identify the Client and Server
- [ ] Create the SSH User on the Server
- [ ] Set a Password for labuser
- [ ] Prepare the SSH Runtime Directory
- [ ] Enable Password Authentication
- [ ] Enable Public Key Authentication
- [ ] Enable SSH Tunneling
- [ ] Disable PAM for This Container Lab
- [ ] Start the SSH Server
- [ ] Create a Private Web Directory
- [ ] Create a Private Web Page
- [ ] Start the Private Web Service
- [ ] Find the Server IP Address
- [ ] Test Basic Network Reachability
- [ ] Check SSH Port Reachability
- [ ] Add a Simple Hostname Mapping
- [ ] Connect with Username and Password
- [ ] Create an SSH Key Pair
- [ ] View the Public Key
- [ ] Copy the Public Key to the Server
- [ ] Connect with the SSH Key
- [ ] Inspect known_hosts
- [ ] Create a Local SSH Tunnel
- [ ] Test the SSH Tunnel
- [ ] Explain the Full SSH Path
- [ ] Read SSH Verbose Output

---

## Interview Questions

### 1. What is SSH?

SSH is a secure remote login protocol. It creates an encrypted connection between a client and a server so a user can run commands, copy files, or forward network traffic safely over an untrusted network.

### 2. What network prerequisites must be true before SSH can connect?

The client must resolve the server name or know its IP, routing must work between the systems, the server must listen on TCP port 22 or another configured SSH port, and firewalls must allow the TCP connection.

### 3. Why are SSH keys usually better than passwords?

SSH keys use asymmetric cryptography. The private key stays on the client, the public key is installed on the server, and authentication happens without sending a reusable password over the network.

### 4. What does known_hosts protect you from?

known_hosts stores trusted server host keys. If a server's key changes unexpectedly, SSH warns the user because the remote identity may have changed or traffic may be intercepted.

### 5. What is an SSH tunnel?

An SSH tunnel forwards a local or remote port through the encrypted SSH session. It can safely expose a private service to the client without opening that service directly on the network.
