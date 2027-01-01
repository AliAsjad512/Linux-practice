# Troubleshooting - Broken Network Environment
Test yourself. A production web service should be reachable from the client terminal, but the server is not healthy and the client cannot resolve the service name. Diagnose the issue across application config, filesystem pressure, and hostname resolution.
## Lab Summary
- Difficulty: expert
- Estimated time: 45 minutes
- Tasks: 7
- Validation checks: 5
- Interview questions: 2
- Topic: networking
- Skill Hubs: hub04-linux-gold

---

## Theory Notes

## Troubleshooting a Broken Network Environment

A client cannot reach a web service. That sounds like a network problem, but the cause may be an application that never started, an invalid configuration, or a name that cannot be resolved. Your job is to collect evidence, repair each failing layer, and verify recovery.

This is an investigation lab. Step-by-step solutions are intentionally withheld, but each task provides background, tools to consider, and a hint. You do not need to guess: use the files and logs provided.

### Understand your two terminals

- **Terminal 1 — server:** Runs the web application. Its files are in `/opt/prod-web`; its data directory is `/mnt/labdisk`.
- **Terminal 2 — client:** Represents a user trying to reach `http://server:8080`.
- **Hostname:** A readable machine name, such as `server`.
- **IP address:** The network address used to contact that machine.
- **Port:** A numbered endpoint where a service accepts connections. This application uses port `8080`.

A command runs on the machine represented by its terminal. Before editing a file or running a check, confirm whether the task asks for the server or the client.

### What happens when the client makes a request?

`server → server IP address → TCP port 8080 → HTTP response`

First, the client resolves the name `server` to an IP address. It then connects to port 8080 at that address. A listening application must accept the connection and return a response. Failure at any step can prevent the page from loading.

`127.0.0.1` is the loopback address: it always means the machine where the command runs. A request to `127.0.0.1` on the client does not test the server.

### Follow a repeatable investigation sequence

1. **Observe:** Identify the machines and read the incident notes in `/opt/prod-web/README.txt`.
2. **Reproduce:** Attempt the operation that fails, then inspect the latest log entries.
3. **Locate the failing layer:** Check configuration, directory usage, the application process, listening ports, and name resolution.
4. **Make one targeted change:** Keep a note of what you changed and why.
5. **Retest:** Repeat the failing check. A different error may mean you have uncovered the next issue.
6. **Verify from the client:** Finish with the same hostname and port that the user needs.

### Understand the failures in this lab

**Configuration drift** means the configuration no longer matches the intended environment. Compare the app configuration with the incident notes and log messages instead of inventing replacement values. The startup script checks configuration before it starts the web server.

**Filesystem pressure** here is simulated using a size limit for `/mnt/labdisk`. It does not necessarily mean the container's whole disk is full. `du` measures directory usage; `df` reports filesystem capacity. Investigate the directory named in the error. Remove only logs identified as safe and older than the stated retention period; preserve current data and do not raise the limit to bypass the exercise.

**Hostname resolution** translates a name into an address. `/etc/hostname` identifies the local machine; `/etc/hosts` contains local name-to-address mappings. Resolution order depends on the system's resolver configuration. `getent hosts server` checks the client's configured lookup mechanism.

### Tools and the evidence they provide

- `hostname` and `ip addr`: Identify the machine and its network addresses. Distinguish the network interface address from loopback.
- `cat`, `less`, and `tail`: Read configuration, incident notes, and logs. Prefer recent entries when checking a new startup attempt.
- `du`, `ls`, and `find`: Inspect directory sizes, file details, and file age. List cleanup candidates before deleting anything.
- `ss` or `netstat`: Check whether a process is listening on the expected port.
- `curl`: Make an HTTP request and inspect the response or connection error.
- `getent`: Check hostname lookup through the system resolver.

### What counts as recovery?

A startup message alone is not proof. Confirm that the server listens on port 8080 and responds locally. Then confirm that the client resolves `server` to the intended server address and receives `production-web-ok` from `http://server:8080`.

The useful habit is to explain each change using evidence, then prove the result from the user's side of the connection.

---

## Task Checklist

- [ ] Identify the Server and Client Roles
- [ ] Reproduce the Server Startup Failure
- [ ] Fix Production Configuration Drift
- [ ] Investigate Filesystem Pressure
- [ ] Restore the Server on Port 8080
- [ ] Fix Client Hostname Resolution
- [ ] Verify End-to-End Recovery

---

## Interview Questions

### 1. How do you separate server-side service failure from client-side name resolution failure?

First test locally on the server using the loopback address and service port. If that works, test from the client by IP address. If IP works but hostname fails, the remaining problem is name resolution, not the service itself.

### 2. Why is deleting random files during disk pressure dangerous?

Random deletion can remove active application data, corrupt running services, or destroy evidence needed for root cause analysis. Safer cleanup starts with measuring usage, finding old rotated logs or caches, and deleting only data that policy or logs identify as safe.
