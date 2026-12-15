# 18. Creating Backups With tar
Learn how tar creates archives, how compression changes archive size, and how to safely list and extract backup files without losing track of paths.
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

Creating Backups With tar

A backup is only useful if you can understand it and restore from it.

Linux engineers often use `tar` to collect files and directories into one archive. That archive can be moved, stored, compressed, inspected, and extracted later.

This lab teaches the backup model using small files so the workflow is easy to see.

---

What tar Does

`tar` creates archives.

An archive is a single file that contains other files and folders. By itself, a tar archive is mainly packaging. Compression is a separate step that can make the archive smaller.

That is why you may see `.tar` for an archive and `.tar.gz` for a compressed archive.

---

Backup And Restore Are Different

Creating an archive is only half the story.

A real backup workflow also needs a restore check. If you cannot list the archive contents or extract the files safely, you do not really know whether the backup is usable.

This is the habit to build early: backup protects the past, restore proves you can use it.

---

Extract Safely

When practicing restore, do not extract over important files.

Use a separate restore directory first. That lets you verify what the archive contains without damaging the original workspace.

This simple habit matters in real operations. A careless restore can overwrite good data with old data.

---

What You Will Practice

You will inspect files, create a tar archive, list archive contents, extract into a safe location, verify the restored files, create a compressed archive, compare archive sizes, and explain the backup workflow.

Takeaway:
Good backups are not just created. They are inspected and restored safely.

---

## Task Checklist

- [ ] Open The Workspace
- [ ] Inspect The Files
- [ ] Create A tar Archive
- [ ] List Archive Contents
- [ ] Extract Safely
- [ ] Verify The Restore
- [ ] Create A Compressed Archive
- [ ] Compare Archive Sizes
- [ ] List The Compressed Archive
- [ ] Build The Backup Model

---

## Interview Questions

### 1. What is the difference between an archive and compression?

An archive groups files together. Compression tries to make data smaller.

### 2. What does tar -cf do?

It creates a tar archive file.

### 3. Why should you list archive contents before extracting?

Listing shows the paths inside the archive so you can extract safely.

### 4. What does tar -czf create?

It creates a gzip-compressed tar archive, commonly named .tar.gz.

### 5. Why extract into a separate restore directory?

It avoids mixing restored files with existing files and makes verification easier.
