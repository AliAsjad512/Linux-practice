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



# tar Backups – Practice Lab

---

## 1. Move into the prepared tar backup workspace

```bash
cd ~/xlabs-linux-core/tar-backups
```

A dedicated workspace keeps backup practice away from unrelated files.

---

## 2. View the folder structure before creating a backup

```bash
find app -type f | sort
```

A backup should be deliberate: check what will be included before packaging it.

---

## 3. Create an uncompressed tar archive of the app folder

```bash
tar -cf backups/app-backup.tar app
```

- `-c` = create
- `-f` = the next value is the archive filename

---

## 4. List what is inside the tar archive without extracting it

```bash
tar -tf backups/app-backup.tar
```

`-t` = list. Listing first is a safe habit: it shows paths before files are restored.

---

## 5. Extract the archive into the restore directory

```bash
tar -xf backups/app-backup.tar -C restore
```

- `-x` = extract
- `-C restore` = extract inside the `restore` directory, separate from the original `app` folder

---

## 6. Confirm the restored files exist

```bash
find restore -type f | sort
```

Creating a backup is only half the job; you also need to prove the files can be restored.

---

## 7. Create a gzip-compressed tar archive

```bash
tar -czf backups/app-backup.tar.gz app
```

`-z` = use gzip compression. The `.tar.gz` name shows it's a tar archive compressed with gzip.

---

## 8. Compare the uncompressed and compressed archive sizes

```bash
ls -lh backups/app-backup.tar backups/app-backup.tar.gz
```

Compression usually makes archives smaller, especially for text files, so they're easier to store and transfer.

---

## 9. List the contents of the compressed tar archive

```bash
tar -tzf backups/app-backup.tar.gz
```

`-z` tells tar to read gzip-compressed data. Inspect first, extract second.

---

## 10. Review the safe tar backup workflow

A backup that can't be restored is only a false sense of safety.

**1. Inspect source files.**

```bash
find app -type f | sort
```

**2. Create the archive.**

```bash
tar -czf backups/app-backup.tar.gz app
```

**3. List archive contents.**

```bash
tar -tzf backups/app-backup.tar.gz
```

**4. Extract into a separate restore directory.**

```bash
mkdir -p restore
tar -xzf backups/app-backup.tar.gz -C restore
```

**5. Verify restored files.**

```bash
find restore -type f | sort
diff -r app restore/app && echo "Backup verified: files match"
```

`diff -r` compares the original and restored folders. No differences means the backup is good.

---

## Quick reference

| Option | Meaning |
|---|---|
| `-c` | Create an archive |
| `-x` | Extract an archive |
| `-t` | List contents |
| `-f` | Archive filename comes next |
| `-z` | gzip compression (`.tar.gz`) |
| `-v` | Verbose: show each file |
| `-C dir` | Extract into `dir` |
