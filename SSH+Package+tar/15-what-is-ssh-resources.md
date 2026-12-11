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
