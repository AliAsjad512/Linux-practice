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



# SSH Key-Based Login – Practice Lab

> **Terminal 1** = server (runs `sshd`)
> **Terminal 2** = client (runs `ssh` and `ssh-keygen`)

---

## 1. Install SSH tools on both terminals and confirm which terminal is the server and client

```bash
apt-get update
apt-get install -y openssh-server openssh-client iproute2
hostname
```

Key login uses the same client/server model as password login. The hostname check stops you from running commands on the wrong machine.

---

## 2. On Terminal 1, create labuser if it does not already exist

```bash
id labuser || useradd -m -s /bin/bash labuser
```

SSH keys don't replace Linux users. The key only proves the client may log in **as a user that exists on the server**.

---

## 3. On Terminal 1, start the SSH server process

```bash
mkdir -p /run/sshd
pgrep -x sshd || /usr/sbin/sshd
```

`/run/sshd` is the folder sshd needs in minimal containers. The second line starts sshd only if it isn't already running.

---

## 4. On Terminal 2, generate a new SSH key pair for this lab

```bash
ssh-keygen -t ed25519 -f ~/.ssh/xlabs_key -N ""
```

Creates `~/.ssh/xlabs_key` (**private**, stays on the client) and `~/.ssh/xlabs_key.pub` (**public**, goes to the server). `-N ""` = no passphrase.

---

## 5. On Terminal 2, list the key files without printing the private key content

```bash
ls -l ~/.ssh/xlabs_key ~/.ssh/xlabs_key.pub
```

The public key ends with `.pub`; the private key doesn't. Listing the filename is safe; printing the private key content is not.

---

## 6. On Terminal 2, display only the public key so it can be copied to the server

```bash
cat ~/.ssh/xlabs_key.pub
```

The public key is one long line. That line goes into `authorized_keys` on the server.

---

## 7. On Terminal 1, create labuser's .ssh folder with safe ownership and permissions

```bash
mkdir -p /home/labuser/.ssh
chown labuser:labuser /home/labuser/.ssh
chmod 700 /home/labuser/.ssh
```

`700` = only labuser can read, write and enter the folder. If others could write to it, they could change who is allowed to log in.

---

## 8. On Terminal 1, add the public key from Terminal 2 to labuser's authorized_keys file

```bash
cat > /home/labuser/.ssh/authorized_keys <<'EOF'
PASTE_PUBLIC_KEY_HERE
EOF
```

Replace `PASTE_PUBLIC_KEY_HERE` with the line from step 6. `authorized_keys` is the allowlist for key login. Paste the **public** key only, never the private key.

---

## 9. On Terminal 1, set safe ownership and permissions for authorized_keys

```bash
chown labuser:labuser /home/labuser/.ssh/authorized_keys
chmod 600 /home/labuser/.ssh/authorized_keys
```

`600` = only labuser can read and write. SSH may **ignore** this file if it's too open or owned by the wrong user.

---

## 10. On Terminal 1, print the server IP address for the SSH client

```bash
hostname -I
```

Keys change how you prove identity, but the client still needs the server's address.

---

## 11. On Terminal 2, connect to Terminal 1 using the private key

```bash
ssh -i ~/.ssh/xlabs_key labuser@SERVER_IP
```

`-i` tells ssh which private key to use. No password should be needed. On the first connection, type `yes` to trust the server fingerprint.

---

## 12. Inside the SSH session, confirm the remote user and machine

```bash
whoami
hostname
pwd
```

`whoami` should show `labuser`, and `hostname` should show the **server**. Always check before running anything.

---

## 13. On Terminal 2, leave the SSH session and inspect the known_hosts file

```bash
exit
cat ~/.ssh/known_hosts
```

`known_hosts` lives on the client and remembers which servers you've connected to.
`authorized_keys` (server) controls **who may log in**; `known_hosts` (client) remembers **which server you trust**.

---

## 14. Review the full SSH key login flow

SSH key problems are common. Most beginner issues come from copying the wrong key, using the wrong user, or setting unsafe permissions.

The basic checklist is simple:

- private key on the client
- public key on the server
- public key stored in the correct user's authorized_keys file
- correct ownership and permissions
- sshd running on the server
- client connecting to the correct server IP

Keep the private key private. Put only the public key on the server.




# Package Management with apt – Practice Lab

> Commands are for Ubuntu/Debian (`apt`). In the lab you're root, so no `sudo` is needed; on a normal server, add `sudo`.

---

## 1. Check which user is running commands in the lab terminal

```bash
whoami
```

Installing software needs root, so confirm who you are first.

---

## 2. Read the operating system information

```bash
cat /etc/os-release
```

Tells you the distribution (Ubuntu, RHEL…), which decides the package manager: `apt` or `dnf`.

---

## 3. Refresh apt's package list

```bash
apt update
```

Downloads the latest list of available packages. It doesn't install or upgrade anything.

---

## 4. Search for the tree package

```bash
apt search tree
```

Finds packages whose name or description matches `tree`.

---

## 5. Show package details before installing

```bash
apt show tree
```

Shows the version, size, description and dependencies, so you know what you're installing.

---

## 6. Install the tree package

```bash
apt install -y tree
```

`-y` answers "yes" to the confirmation prompt automatically.

---

## 7. Confirm that the installed command exists and works

```bash
which tree
tree --version
```

`which` shows where the command was installed; `--version` proves it runs.

---

## 8. Create a small folder structure and view it with tree

```bash
mkdir -p /tmp/treedemo/{app,logs,config}
touch /tmp/treedemo/app/main.py /tmp/treedemo/config/settings.conf
tree /tmp/treedemo
```

`tree` shows folders and files as a visual tree.

---

## 9. Remove the tree package after testing it

```bash
apt remove -y tree
which tree
```

`which` printing nothing confirms it's gone. To also delete its config files: `apt purge -y tree`.

---

## 10. Review how apt, yum, and dnf relate to each other

| Distribution family | Package format | Package manager |
|---|---|---|
| Ubuntu / Debian | `.deb` | `apt` |
| RHEL / CentOS 7 (older) | `.rpm` | `yum` |
| RHEL 8+ / Rocky / Fedora | `.rpm` | `dnf` (replaced `yum`) |

The same tasks in each:

| Task | apt | dnf (yum) |
|---|---|---|
| Refresh list | `apt update` | `dnf makecache` |
| Search | `apt search tree` | `dnf search tree` |
| Details | `apt show tree` | `dnf info tree` |
| Install | `apt install tree` | `dnf install tree` |
| Remove | `apt remove tree` | `dnf remove tree` |

For the RHCSA exam, use `dnf`.
