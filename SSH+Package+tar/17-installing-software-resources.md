# 17. Installing Software 
Learn how Linux installs software through package managers, why sudo is used, what apt update means, and how apt compares conceptually with yum and dnf.
## Lab Summary
- Difficulty: beginner
- Estimated time: 30 minutes
- Tasks: 10
- Validation checks: 0
- Interview questions: 5
- Topic: linux
- Skill Hubs: hub04-linux-core-fundementals

---

## Theory Notes

Installing Software With Package Managers

Linux systems do not usually install software by downloading random files from the internet.

They use package managers. A package manager knows where trusted software comes from, what dependencies are needed, what files are installed, and how to remove or upgrade that software later.

This lab introduces package management in a beginner-safe way.

---

What A Package Manager Does

A package manager installs, removes, updates, and searches software packages.

On Ubuntu and Debian systems, the common tool is `apt`. On Red Hat style systems, you may see `yum` or `dnf`. The commands differ, but the goal is similar: install software from configured repositories in a controlled way.

This is much safer than copying binaries around by hand.

---

Metadata Comes First

Before installing software, package managers usually need current package metadata.

That metadata tells the system which packages are available, where to download them from, and which versions exist. On Ubuntu, `apt-get update` refreshes this information.

It does not install upgrades by itself. It updates the local package index so later install or search commands have fresh information.

---

Why sudo And Root Matter

Installing software changes the system.

That usually requires administrative permission. In normal Linux work, you often use `sudo` to run one command with elevated privileges. In many lab containers, you may already be the root user, so `sudo` may not be needed.

The important idea is not the exact command. The important idea is that software installation is a privileged system change.

---

What You Will Practice

You will check your current user, identify the OS family, refresh package metadata, search for a package, inspect package details, install a command, verify it, use it, remove it, and compare package manager families.

Takeaway:
Package managers make software installation repeatable, traceable, and easier to maintain.

---

## Task Checklist

- [ ] Check Your User
- [ ] Confirm The OS Family
- [ ] Refresh Package Metadata
- [ ] Search For A Package
- [ ] Inspect Package Details
- [ ] Install The Package
- [ ] Verify The Command
- [ ] Use The New Command
- [ ] Remove The Package
- [ ] Compare Package Managers

---

## Interview Questions

### 1. What does a package manager do?

It installs, removes, searches, and tracks software packages from configured repositories.

### 2. What is a repository?

A repository is a configured software source that the package manager uses to find packages.

### 3. What does apt update do?

It refreshes local package metadata from configured repositories.

### 4. Why is sudo commonly used with package installation?

Installing system software changes protected system directories, so elevated privileges are usually required.

### 5. What is the difference between apt, yum, and dnf?

They are package managers used by different Linux distribution families.
