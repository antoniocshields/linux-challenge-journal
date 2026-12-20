# My Linux BITA Challenge Journal 9-14-26 to 10-15-26
### BITA Kernel Crew · Cohort 1 · Sept 2026

## Day 19 — Inodes, Symlinks and Other Shortcuts

### Preparation: Create the test environment

Run these instructions on your server before beginning. They create all files and directories required for the assessment; no additional packages are needed.

```terminal commands begin
mkdir -p "$HOME/day19-lab/sample-directory" \
  "$HOME/day19-lab/versions"

printf 'Day 19 link lab\nOriginal content line\n' \
  > "$HOME/day19-lab/original.txt"

printf 'This file is inside the sample directory.\n' \
  > "$HOME/day19-lab/sample-directory/other.txt"

printf 'Application version 1\n' \
  > "$HOME/day19-lab/versions/app-v1.txt"

printf 'Application version 2\n' \
  > "$HOME/day19-lab/versions/app-v2.txt"

```
---

### 1. Investigate file metadata

Examine `~/day19-lab/original.txt`.

Submit: Its inode number, link count, file size, owner, group, and permissions.

---

### 2. Create a hard link

Create a second filename, `hard-link.txt`, referring to the same underlying file as `original.txt`. Place it in `~/day19-lab/`.

Submit: Evidence that both filenames share the same inode and that the link count has changed.

---

### 3. Create a symbolic link

Create a symbolic link named `symbolic-link.txt` pointing to `original.txt`.

Submit: The link's target path, its inode number, and the inode number of the file it references.

---

### 4. Compare the links

Compare `original.txt`, `hard-link.txt`, and `symbolic-link.txt`.

Submit: Their displayed sizes, inode numbers, permissions, and contents. Explain the significant differences.

---

### 5. Modify a file through a link

Modify the contents of `hard-link.txt` by adding the line `Modified through hard link`.

Submit: Evidence that the change is visible when reading `original.txt` and through the symbolic link.

---

### 6. Rename the original filename

Rename `original.txt` to `original-renamed.txt`.

Determine whether `hard-link.txt` still provides access to the file and whether `symbolic-link.txt` still works.

Submit: The results and an explanation. Restore the original filename before proceeding.

---

### 7. Remove a filename

Delete `original.txt`, taking care to operate only inside your test directory.

Determine whether `hard-link.txt` still provides access to the contents and whether `symbolic-link.txt` still resolves.

Restore `original.txt` by creating another hard link to the surviving file.

Submit: The inode numbers and link counts before and after the operations, plus evidence that the symbolic link works again.

---

### 8. Link to a directory

Create a symbolic link named `sample-shortcut` pointing to `sample-directory`.

Verify that you can access `other.txt` through the new link. Then attempt to create a hard link to the directory itself.

Submit: The results and an explanation of why the two link types behave differently.

---

### 9. Create a shell alias

Create a shell alias named `day19lab` that takes you directly to `~/day19-lab` when entered.

Make it available both in your current interactive Bash session and in future sessions.

Submit: Evidence that it works now and after opening a new SSH session.

---

### 10. Investigate a system symlink

Find a symbolic link in a standard system directory without modifying it.

Submit: The link's path, its target, and an explanation of what would happen to the link if the target were moved or removed.

---

## Practical Challenge — Switchable Application Versions

The preparation created two versions of an application file in `~/day19-lab/versions/`.

Create a symbolic link named `current-app` in `~/day19-lab/` that points to version 1. Verify the contents accessed through the link.

Then change the link so it points to version 2, without modifying either version file.

Submit: The link target and the contents displayed before and after switching versions. Explain why this approach is useful when maintaining multiple versions of a program.

##
