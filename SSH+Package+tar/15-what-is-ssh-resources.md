# 15. What Is SSH? 
Learn SSH as a beginner: one Linux machine runs the SSH server, another Linux machine runs the SSH client, and a user logs in remotely over TCP port 22.
## Lab Summary
- Difficulty: beginner
- Estimated time: 30 minutes
- Tasks: 12
- Validation checks: 0
- Interview questions: 5
- Topic: linux
- Skill Hubs: hub04-linux-core-fundementals

---

## Theory Notes

What SSH Really Means

SSH stands for Secure Shell, but the simpler idea is this: SSH lets you open a command line on another Linux machine over the network.

When engineers say "SSH into the server", they are usually doing three things at once. They are using an SSH client, connecting to an SSH server, and logging in as a Linux user on that server.

This lab teaches that model slowly, using two terminals so you can see both sides.

---

Client And Server

SSH always has two sides.

The client is where you type the `ssh` command. The server is the machine that accepts the connection. On Linux, the SSH server process is usually called `sshd`.

In this lab, Terminal 1 acts as the SSH server and Terminal 2 acts as the SSH client.

That separation matters. Server setup commands belong on the server. Connection commands belong on the client. If you mix those up, SSH becomes confusing very quickly.

---

SSH Logs In As A Linux User

SSH does not log in to a machine in a vague way.

It logs in as a specific Linux user on the server. If you connect as `labuser`, the remote shell runs with `labuser` permissions.

This means Linux ownership and permissions still matter after the SSH connection is open. SSH is the door. The Linux user account decides what you can do after you enter.

---

SSH Uses The Network

SSH normally listens on TCP port 22.

For SSH to work, the server must be running `sshd`, the client must know the server address, the client must reach port 22, and authentication must succeed.

If any one of those pieces is missing, the connection can fail.

---

What You Will Practice

You will identify the two terminals, install SSH tools, create a remote user, start the SSH server, confirm port 22 is listening, find the server IP address, connect from the client, and prove that the shell is remote.

Takeaway:
SSH is remote login. The client starts the connection, the server accepts it, and a Linux user receives the shell.

---

## Task Checklist

- [ ] Identify Both Terminals
- [ ] Install SSH Tools
- [ ] Create The Remote User
- [ ] Set The User Password
- [ ] Start The SSH Server
- [ ] Confirm Port 22
- [ ] Find The Server IP
- [ ] Test The SSH Port
- [ ] SSH Into The Server
- [ ] Prove It Is Remote
- [ ] Leave The SSH Session
- [ ] Build The SSH Mental Model

---

## Interview Questions

### 1. What is SSH used for?

SSH is used to securely log in to a remote machine and run commands through an encrypted shell session.

### 2. What is the difference between ssh and sshd?

ssh is the client command that starts a connection. sshd is the server daemon that listens for incoming SSH connections.

### 3. Why does SSH need a Linux user account?

SSH logs in as a specific Linux user on the server. The remote shell then uses that user's permissions.

### 4. Why is TCP port 22 important?

SSH commonly listens on TCP port 22. The client must be able to reach that port on the server before login can work.

### 5. What should you check first when SSH fails?

Check the basics: correct server address, sshd running, port 22 reachable, the user exists, and the authentication method is correct.

# SSH Between Two Terminals – Practice Lab

> **Terminal 1** = the SSH **server** (the machine you log in to)
> **Terminal 2** = the SSH **client** (the machine you log in from)
> Replace `<SERVER-IP>` with the IP from step 7.

---

## 1. Run a hostname check on both terminals so you know which machine you are using

```bash
hostname
```

Each terminal shows a different name, so you always know which machine you're on.

---

## 2. Install the SSH client, SSH server, and simple network tools on both terminals

```bash
apt update && apt install -y openssh-client openssh-server iproute2 netcat-openbsd
```

- `openssh-client` = the `ssh` command (to connect)
- `openssh-server` = `sshd` (to accept connections)
- `iproute2` = `ip` and `ss`; `netcat-openbsd` = `nc` (to test ports)

---

## 3. On Terminal 1, create the Linux user that the SSH client will log in as

```bash
useradd -m -s /bin/bash labuser
```

`-m` creates a home directory; `-s /bin/bash` gives the user a normal shell.

---

## 4. On Terminal 1, set a simple lab password for labuser

```bash
echo 'labuser:labpass123' | chpasswd
```

Or interactively: `passwd labuser`. Use simple passwords only in labs.

---

## 5. On Terminal 1, prepare the runtime directory and start sshd

```bash
mkdir -p /run/sshd
/usr/sbin/sshd
```

`sshd` needs `/run/sshd` to exist before it starts. On a normal server you'd use `systemctl start ssh` instead.

---

## 6. On Terminal 1, check that sshd is listening on TCP port 22

```bash
ss -tlnp | grep :22
```

You should see `sshd` with `LISTEN` on `0.0.0.0:22`.

---

## 7. On Terminal 1, print the server IP address that Terminal 2 will connect to

```bash
hostname -I
```

Or: `ip -4 addr`. Note this IP; it's `<SERVER-IP>` below.

---

## 8. On Terminal 2, test whether TCP port 22 is reachable on Terminal 1

```bash
nc -zv <SERVER-IP> 22
```

`succeeded` / `open` means the network path and sshd are both working.

---

## 9. On Terminal 2, log in to Terminal 1 as labuser

```bash
ssh labuser@<SERVER-IP>
```

Type `yes` to trust the server the first time, then enter the password.

---

## 10. Inside the SSH session, run a few read-only commands to prove where you are

```bash
hostname
whoami
pwd
```

`hostname` now shows **Terminal 1's** name, and `whoami` shows `labuser`.

---

## 11. Exit the remote SSH session and return to Terminal 2

```bash
exit
```

Run `hostname` again: you're back on Terminal 2.

---

## 12. Review the full path from client command to remote shell

```
Terminal 2: ssh labuser@<SERVER-IP>
   → network → TCP port 22 on Terminal 1
   → sshd accepts the connection
   → checks labuser's password
   → starts a bash shell as labuser
   → you type commands on Terminal 1 remotely
```

If SSH fails, check each step in order: is sshd running (step 6), is the port reachable (step 8), does the user exist and is the password right (steps 3–4)?