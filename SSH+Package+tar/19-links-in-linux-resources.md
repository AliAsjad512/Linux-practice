# 19. Links In Linux
Learn symbolic links, broken links, hard links, and the basic inode idea through a release-style folder example.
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

Understanding Links In Linux

Linux files can have more than one useful name or path.

Links let you point to files in different ways. They are common in system directories, configuration layouts, release folders, shared tools, and application deployments.

This lab introduces symbolic links and hard links without assuming you already know inodes or filesystem internals.

---

Symbolic Links

A symbolic link, often called a symlink, is like a pointer to another path.

If the target exists, reading the symlink takes you to the target. If the target is moved or deleted, the symlink becomes broken.

This makes symlinks useful for shortcuts, version switches, and stable paths that point to changing locations.

---

Hard Links

A hard link is different.

It is another directory entry for the same underlying file data. Two hard links can have different names, but they refer to the same inode.

That means editing one name changes what you see through the other name because both names point to the same file data.

---

Why Links Matter

Links are not just a filesystem trick.

They help engineers understand how software versions are switched, how commands appear in multiple places, why deleting one filename may not remove file data immediately, and why some paths can break when targets move.

This is especially useful when troubleshooting installations, deployment folders, and configuration references.

---

What You Will Practice

You will inspect a workspace, create a symlink, read through it, move it, observe a broken symlink, create a hard link, compare inode numbers, edit through one name, and compare the two link types.

Takeaway:
Symlinks point to paths. Hard links point to the same file data.

---

## Task Checklist

- [ ] Open The Workspace
- [ ] Inspect The Folders
- [ ] Create A Symlink
- [ ] Read Through The Symlink
- [ ] Move The Symlink
- [ ] See A Broken Symlink
- [ ] Create A Hard Link
- [ ] Compare Inodes
- [ ] Edit One Name
- [ ] Compare Link Types

---

## Interview Questions

### 1. What is a symbolic link?

A symbolic link is a path pointer to another file or directory path.

### 2. What causes a symlink to break?

A symlink breaks when the target path it points to does not exist.

### 3. What is a hard link?

A hard link is another directory entry for the same underlying file object.

### 4. What does an inode identify?

An inode identifies the underlying file object and its filesystem metadata.

### 5. Why are symlinks useful in deployments?

A stable path can point to different release folders without changing scripts or users that read the stable path.
