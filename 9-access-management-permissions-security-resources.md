# 9. Access Management - Permissions & Security
Master Linux file permissions, ownership, and access control mechanisms. Learn to secure files and directories, manage user access, understand special permissions, and implement security best practices. Critical skills for maintaining secure systems and controlling resource access in multi-user environments.
## Lab Summary
- Difficulty: intermediate
- Estimated time: 45 minutes
- Tasks: 24
- Validation checks: 0
- Interview questions: 5
- Topic: linux
- Skill Hubs: hub02-linux-management

---

## Theory Notes

Linux Permissions And Security

Linux permissions decide who can read, write, and execute files.

This is one of the most important Linux skills because permissions affect security, troubleshooting, scripts, application files, logs, and shared team directories.

If permissions are too strict, legitimate work fails. If they are too loose, users or services may access things they should not.

---

The Permission Mental Model

Every file and directory has an owner, a group, and permissions.

Permissions are usually shown for three audiences: the user owner, the group, and everyone else. Each audience can have read, write, and execute permissions.

For files, read means viewing content, write means changing content, and execute means running it as a program or script.

For directories, execute means you can enter or traverse the directory. That detail surprises many beginners.

---

Reading Permission Output

When you run `ls -l`, Linux shows a permission string.

The first character tells you the file type, such as a regular file or directory. The next characters describe permissions for user, group, and others.

Learning to read this output helps you understand why a script will not run, why a file cannot be edited, or why a user cannot enter a directory.

---

Changing Permissions

`chmod` changes permissions.

You can use symbolic permissions, such as adding execute permission for a user, or numeric permissions, such as `755` and `644`.

Numeric permissions are common in DevOps work, but they should not become magic numbers. You should know what they mean before using them.

---

Changing Ownership

`chown` changes file ownership, and `chgrp` changes group ownership.

Ownership matters when files are shared between users or when services need access to application directories. For example, a service running as a specific user may fail if files are owned by root and not readable by that service.

---

Security Habits

Avoid using broad permissions like `777` as a quick fix.

It may make an error disappear, but it also gives everyone read, write, and execute access. That is rarely the right answer.

The safer habit is to ask who needs access, what access they need, and which user or group should receive it.

---

What You Will Practice

In this lab, you will inspect permissions, understand owners and groups, change permissions safely, make scripts executable, and connect permission output to real access behavior.

Takeaway:
Permissions are Linux safety controls. The goal is not to make everything accessible; the goal is to give the right access to the right identity.

---

## Task Checklist

- [ ] Setting up Lab Environment
- [ ] Check File Permissions
- [ ] Restrict File Access
- [ ] Add some content to files and ristrict root_file
- [ ] Add Content to Script Files
- [ ] Execute Script Without Permission
- [ ] Make Script Executable and Run It
- [ ] Create a new User
- [ ] Change File Ownership
- [ ] Switch user
- [ ] Execute root_file from the newly created user
- [ ] Try Modifying Other Users Resource Without Permission
- [ ] Demonstrate Umask Effect as user1
- [ ] Demonstrate Umask Effect as root
- [ ] Install Advanced Permission Tools
- [ ] Create Shared Directory with SGID
- [ ] Test SGID Effect
- [ ] Create Sticky Bit Directory
- [ ] Create Root File in Sticky Directory
- [ ] Test Sticky Bit Protection
- [ ] Create and Test SUID Script
- [ ] Test SUID Script Elevation
- [ ] Configure Extended ACL Permissions
- [ ] Test ACL Access Override

---

## Interview Questions

### 1. A sensitive file was accessed by an unknown user. How would you investigate which user accessed it and determine if it was authorized or not?

The first step is to establish whether the access actually happened and when it occurred. I would start by checking system logs and audit trails to identify which user or process accessed the file. Next, I would verify the ownership and permission settings of the file to understand who is supposed to have access. If the access came from a user outside the expected scope, I would investigate how that user gained access.

This could involve checking group memberships, inherited permissions, or whether the file was world-readable. I would also validate whether any automation, service account, or scheduled job could have accessed the file instead of a human user.
Finally, I would correlate timestamps, user activity, and system logs to confirm whether the access was legitimate or a potential security issue.

### 2. An application is failing because it cannot read or write to a required file. How would you identify and fix permission issues without overexposing access?


I would start by identifying the ownership and current permission settings of the file to understand why the application cannot access it and determine which user or service is attempting the operation. The goal is to restore functionality while maintaining security, so I would identify the exact level of access required such as read, write, or execute. Instead of broadly opening permissions, I would follow the principle of least privilege and grant only the minimum required access to the relevant user or group. If multiple entities require access, I would prefer group-based permission management for better control. After making the changes, I would validate that the application works correctly and ensure that no unnecessary access has been introduced.

### 3. How would you detect if a user has unintended sudo or elevated privileges that could lead to privilege escalation on a system?


I would begin by reviewing all users with elevated privileges, especially those with administrative or sudo-level access, and verify whether those privileges are justified based on their roles. I would examine how privileges are assigned through group memberships, role configurations, or direct assignments to ensure there are no overly broad permissions. I would pay particular attention to configurations that allow unrestricted command execution or password-less privilege escalation. Additionally, I would assess system-level risks such as writable scripts, binaries, or insecure paths that could be exploited for privilege escalation. The objective is to identify and eliminate unnecessary privilege escalation paths while ensuring proper access control and auditing.

### 4. A user is unable to access a shared directory that others in the team can. How would you troubleshoot group membership and permission-related issues?


I would first verify whether the user is part of the correct group that is supposed to have access to the shared directory, as missing group membership is a common cause of access issues. If the user is part of the group, I would then review the directory and file permissions to ensure that group access is properly configured. I would also check whether permissions are consistently applied across all subdirectories and files, as inconsistencies can lead to unexpected failures. Another important factor is whether the user session reflects recent group changes, since users may need to re-authenticate for updates to take effect. The goal is to trace access from user to group to resource and identify where the breakdown occurs.

### 5. How would you ensure that sensitive configuration files like credentials or keys are properly secured on a Linux system while still allowing required services to function?


I would ensure that sensitive files are owned by the appropriate user or service account and have restrictive permissions so that only the required processes can access them while preventing access from other users. Access should be granted based on roles or service accounts rather than broad user permissions to maintain control and security. I would also ensure that these files are not exposed through logs, backups, or version control systems, as these are common sources of leakage. In addition, I would implement auditing and monitoring to track access attempts and detect unauthorized usage. The overall approach is to minimize exposure of sensitive data while still allowing the application or service to function correctly.
