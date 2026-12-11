# 16. SSH Keys Made Simple
Learn how SSH key login works: the private key stays on the client, the public key is placed on the server, and authorized_keys decides which keys can log in.
## Lab Summary
- Difficulty: beginner
- Estimated time: 30 minutes
- Tasks: 14
- Validation checks: 0
- Interview questions: 5
- Topic: linux
- Skill Hubs: hub04-linux-core-fundementals

---

## Theory Notes

SSH Keys Made Simple

Password login is easy to understand, but it is not the only way to use SSH.

SSH can also authenticate with keys. Key-based login is common in engineering because it avoids typing a password every time and works well with automation, servers, scripts, and deployment workflows.

This lab teaches what the key files are and how they fit into an SSH login.

---

The Key Pair

An SSH key pair has two parts.

The private key stays on the client. It should be protected and not shared.

The public key can be placed on servers. It is safe to share because it does not grant access by itself.

The mental model is simple: the server knows your public key, and your client proves that it owns the matching private key.

---

authorized_keys

On the server, SSH checks a file called `authorized_keys`.

This file usually lives inside the remote user's `.ssh` directory. If the user's `authorized_keys` file contains your public key, SSH can allow key-based login for that user.

This is why the public key must be added to the correct user's account. Adding it to the wrong user will not authenticate the session you are trying to open.

---

Permissions Matter

SSH is careful about file permissions.

If key files or `.ssh` folders are too open, SSH may refuse to use them. That protects users from accidentally exposing private login material.

In this lab, permissions are not just a small detail. They are part of the security model.

---

What You Will Practice

You will create a key pair, inspect the private and public key files, place the public key on the server, fix SSH file permissions, log in with the private key, inspect `known_hosts`, and explain the full key-based login path.

Takeaway:
SSH key login works because the private key stays with the client and the public key is authorized on the server.

---

## Task Checklist

- [ ] Prepare Both Terminals
- [ ] Create The Server User
- [ ] Start sshd
- [ ] Generate A Key Pair
- [ ] Inspect The Key Files
- [ ] Read The Public Key
- [ ] Create The SSH Folder
- [ ] Paste The Public Key
- [ ] Fix Key File Permissions
- [ ] Find The Server IP
- [ ] Log In With The Key
- [ ] Verify The Remote Session
- [ ] Inspect known_hosts
- [ ] Build The Key Model

---

## Interview Questions

### 1. What is the difference between a private key and a public key?

The private key stays on the client and proves identity. The public key can be copied to the server and listed in authorized_keys.

### 2. What is authorized_keys used for?

authorized_keys lists public keys that are allowed to log in as a specific Linux user.

### 3. Why should the private key not be copied to the server?

The private key is the sensitive proof of identity. If someone else gets it, they may be able to authenticate as the key owner.

### 4. Why do SSH permissions matter?

SSH may ignore key files if they are too open or owned by the wrong user because those files control login access.

### 5. What is known_hosts used for?

known_hosts remembers server identities the client has connected to before.
