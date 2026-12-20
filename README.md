# My Linux BITA Challenge Journal 9-14-26 to 10-15-26
### BITA Kernel Crew · Cohort 1 · Sept 2026

## Day 9 — Networking & Firewalls

### 1. Identify listening ports

Determine which TCP ports currently have services listening on your server.

**Submit:** The port numbers and the service associated with each one.

---

### 2. Identify the owning processes

For each publicly accessible listening TCP port you found, determine which process is responsible for it.

**Submit:** Port number, process name, and process ID.

---

### 3. Examine network exposure

Determine which listening services are bound only to the local machine and which are potentially reachable through the server's network interfaces.

**Submit:** One example of each, if both exist.

---

### 4. Scan the server

Perform a port scan against the server itself.

**Submit:** Every open TCP port discovered and the service associated with each.

---

### 5. Compare two views

Compare the results of your local inspection of listening sockets with the results of your port scan.

**Submit:** Any differences you find and a brief explanation of why the two methods might produce different results.

---

### 6. Inspect the firewall

Determine whether a host-based firewall is currently active and identify its existing rules.

**Submit:** Whether it is active and a summary of its current inbound rules.

---

### 7. Protect SSH

Before modifying the firewall, establish a second SSH session to the server and keep both sessions open.

Create a copy to the server's current firewall configuration. 

Now, configure the server's firewall so that SSH remains accessible while unsolicited incoming connections to the HTTP service are blocked.

After your changes, test creating a 3rd SSH connection. Do not close either existing SSH session until you have verified that a new SSH connection can also be established successfully.

Try to be very careful with this challenge, as you can risk completely blocking access to your own server.  If you lock yourself out, you may have to destroy the server and create a new one.

Submit: The firewall rule(s) you added and evidence that a new SSH connection succeeds.

---

### 8. Verify the firewall externally

From a separate machine, attempt to access the server's web service after applying the firewall change.

**Submit:** Whether the connection succeeds or fails.

---

### 9. Restore web access

Modify the firewall configuration so that the web server is accessible again while SSH remains permitted.

**Submit:** Evidence that the website is reachable and that SSH remains allowed.

---

### 10. Security inventory

Create a short inventory of the network services currently exposed by your server.

For each exposed service, record:

* Port
* Protocol
* Service
* Process
* Whether the service is intentionally exposed

**Submit:** Your completed inventory.

##

## Day 10 — Bash Scripting & Automation

### 1. Create your first script

Create a shell script in your home directory named `day10.sh`.

When executed, it should display a short greeting containing your username.

**Submit:** The script's contents and evidence that it executes successfully.

---

### 2. Accept an argument

Modify the script so that it accepts a person's name as an argument and greets that person.

For example, supplying `Alex` should produce a greeting addressed to Alex.

**Submit:** The script and an example execution.

---

### 3. Report system information

Modify the script so that it displays:

* The current username
* The current date and time
* The server's hostname
* The current system uptime

**Submit:** Example output from executing the script.

---

### 4. Check whether a file exists

Modify the script so that it accepts a filename as an argument and reports whether that file exists.

Test it with:

1. A file that exists.
2. A filename that does not exist.

**Submit:** The output from both tests.

---

### 5. Check a directory

Extend the script so that it distinguishes between:

* An existing regular file
* An existing directory
* A path that does not exist

**Submit:** Example output demonstrating all three cases.

---

### 6. Process multiple files

Create a directory containing at least five test files.

Modify your script so that it examines every file in that directory and reports the name and size of each one.

**Submit:** The script and example output.

---

### 7. Automate log inspection

Modify the script so that it examines a system or web-server log and reports how many lines contain the word `error`, without regard to capitalization.

**Submit:** The script and resulting count.

---

### 8. Add an error condition

Modify the script so that it checks whether the log file supplied as an argument actually exists.

If it does not exist, the script should display an appropriate error message and terminate without attempting to process the nonexistent file.

**Submit:** Example output for both a valid and invalid filename.

---

### 9. Make the script executable

Configure your script so that it can be executed directly rather than explicitly invoking a shell interpreter each time.

**Submit:** The command you use to execute it and evidence that it works.

---

### 10. Combine everything

Create a script named `server-report.sh` that accepts a directory as an argument and produces a report containing:

* The directory being examined
* Whether the directory exists
* The number of regular files it contains
* The number of subdirectories it contains
* The total amount of disk space occupied by those files
* The name and size of the largest regular file

If the supplied path does not exist or is not a directory, produce an appropriate error message instead.

**Submit:** The script and output from running it against a real directory on your server.

## Practical Challenge — Automated Server Check

Create a script that performs a basic health check of your server.

It should independently determine:

1. Whether the server has been running.
2. Whether the filesystem containing `/` has available space.
3. Whether the web server is running.
4. Whether the expected website is responding.
5. Whether the web-server log contains recent errors.

The script should produce a concise human-readable report and return a **successful exit status only when all checks pass**.

##

## Day 11 — Finding Things

### 1. Locate a known file

Find the system's SSH server configuration file.

**Submit:** The complete path to the file.

---

### 2. Search for recently modified files

Create three files in your home directory:

* `day11-old.txt`
* `day11-recent.txt`
* `day11-newest.txt`

Then modify `day11-old.txt` so that its modification time is more than **3 days in the past**. Leave the other two files with their current timestamps.

Search your home directory for files modified within the **last 3 days**.

**Submit:** The files returned by your search.

---

### 3. Find by filename pattern

Create the following files inside `~/day11-test/`:

```text
report.txt
report.old
report.txt.bak
notes.txt
```

Find all files whose names end in `.txt`.

**Submit:** The complete paths of the matching files.

---

### 4. Find by size

Inside `~/day11-test/`, create:

* One file smaller than 1 KB
* One file between 1 KB and 10 KB
* One file larger than 10 KB

Find the file larger than 10 KB without explicitly specifying its filename.

**Submit:** Its path and size.

---

### 5. Find files containing specific text

Create these three files:

```text
~/day11-test/server1.txt
~/day11-test/server2.txt
~/day11-test/server3.txt
```

Put the word `Permission` into `server1.txt` and `server3.txt`, but not `server2.txt`.

Search the directory tree to determine which files contain the word `Permission`.

**Submit:** The matching filenames.

---

### 6. Search configuration files recursively

Find where the SSH configuration specifies the setting controlling whether root is permitted to log in directly.

**Submit:**

* The configuration file containing the setting
* The exact configuration line

Do not assume the location of the configuration file beforehand.

---

### 7. Case-insensitive recursive search

Modify the three test files from Question 5 so that they contain different capitalization of the word `Permission`:

* One contains `Permission`
* One contains `permission`
* One contains `PERMISSION`

Perform a single recursive search that finds all three.

**Submit:** The three matching files.

---

### 8. Deal with permission errors

Search the `/var` directory for files named `access.log`.

Perform the search as your normal user.

If permission-denied messages appear, repeat the search while ensuring those messages do not obscure the actual search results.

**Submit:** The paths of all matching files and a brief explanation of how you dealt with the unwanted error output.

---

### 9. Identify command locations

Determine where the system is finding each of these commands:

* `grep`
* `vi`
* `service`
* `reboot`

**Submit:** The complete path returned for each command.

Then determine which directories containing those executables are included in your current command-search path.

---

### 10. Find the required files

The Day 11 lesson's practical task is to **find all files containing the word `Permission`**. ([Linux Upskill Challenge][1])

To make this reproducible on a fresh server, first create the following test environment:

```text
~/day11-permissions/
├── config/
│   ├── server.conf
│   └── database.conf
├── logs/
│   ├── access.log
│   └── errors.log
└── notes/
    └── notes.txt
```

Put the word `Permission` into exactly **four** of these files, with different capitalization in at least two of them.

Now search the entire `day11-permissions` directory tree for files containing the word, regardless of capitalization.

**Submit:**

* The four matching files
* The matching lines from each file
* The search operation you used

##

## Day 12 — Transferring Files

### 1. Establish an SFTP connection

From your own computer, establish an SFTP connection to your Linux server using the same account you normally use for SSH.

**Submit:** Evidence that you successfully connected and the username of the remote account.

---

### 2. Explore the remote filesystem

Using your SFTP client, navigate through the server's filesystem.

Locate:

* Your home directory
* `/etc`
* `/var/log`

**Submit:** The complete paths of all three locations.

---

### 3. Download a file from your server

Using your SFTP client, download the following file from the server to your local computer:

```text
/etc/hostname
```

Open the downloaded file locally.

**Submit:** The contents of the downloaded file.

---

### 4. Download a log file

Using your SFTP client, navigate to `/var/log` and download one ordinary text-based log file to your local computer.

Do **not** modify or delete the original server file.

**Submit:**

* The name of the log file
* Its size on the server
* Its size on your local computer

---

### 5. Create a local file

On your **local computer**, create a text file named:

```text
day12-upload.txt
```

Put the following information into it:

```text
Linux Upskill Challenge
Day 12
File Transfer Test
```

**Submit:** The contents of the local file.

---

### 6. Upload a file

Using your SFTP client, upload `day12-upload.txt` into your home directory on the server.

Then use your SSH connection to verify that the file arrived.

**Submit:** The complete path of the uploaded file and its contents.

---

### 7. Create a remote directory

Using your SFTP client, create a directory named:

```text
day12-images
```

inside your home directory.

**Submit:** The complete path of the new directory.

---

### 8. Upload multiple files

On your local computer, create two additional files:

```text
image-1.txt
image-2.txt
```

Put different text into each file so that you can distinguish them.

Upload both files into `day12-images`.

**Submit:** A listing showing both files on the server.

---

### 9. Test permissions

Using your SFTP client, navigate to the root directory `/`.

Attempt to create a directory named:

```text
day12-test
```

**Submit:** What happened and why you were or were not permitted to create it.

Do **not** use administrative privileges for this operation.

The lesson specifically uses this exercise to demonstrate that an ordinary user can manage files in their own home directory but cannot create arbitrary directories at the filesystem root. ([Linux Upskill Challenge][1])

---

### 10. Synchronize a backup

Create a directory on your local computer named:

```text
day12-backup
```

Using a file-transfer/synchronization tool covered by the lesson, synchronize the contents of your server's `day12-images` directory into the local `day12-backup` directory.

Then:

1. Add a third file to `day12-images` on the server.
2. Run the synchronization again.
3. Verify that the new file appears in the local backup.
4. Delete the third file from the server.
5. Synchronize again.
6. Verify that the local backup reflects the deletion.

**Submit:**

* The final contents of the server directory.
* The final contents of the local backup.
* A brief explanation of what synchronization accomplished.

---

## Practical Challenge — Round-Trip Transfer

Starting with the fresh server and your local computer:

1. Create a text file locally.
2. Upload it to the server.
3. Modify the server copy.
4. Download the modified copy under a different local filename.
5. Compare the original and modified versions locally.
6. Create a second server directory containing both versions.
7. Synchronize that directory back to your local computer.

**Submit:**

* The original local file.
* The modified downloaded file.
* The final server directory structure.
* The final local backup structure.

### Assessment emphasis

This assessment deliberately avoids requiring students to install an additional file-transfer service. The course specifically teaches **SFTP over SSH**, noting that it requires no additional server setup and allows remote directory browsing, file transfers, and directory creation. ([Linux Upskill Challenge][1])

For Windows students, the course's Day 12 resources identify **WinSCP or FileZilla** as suitable clients; macOS users can use **Cyberduck or FileZilla**, while Linux users have SFTP support available directly. ([Linux Upskill Challenge][1])

[1]: https://linuxupskillchallenge.org/12/?utm_source=chatgpt.com "Day 12 - Transferring files - Linux Upskill Challenge"

##

# Day 13 — Users and Groups Assessment

### 1. Create a new user

Create a new account named `helptest`.

Give the account a password and ensure that it receives its own home directory.

**Submit:** The username and the complete path to its home directory.

---

### 2. Inspect the user database

Determine where Linux stores its ordinary user-account information.

Locate the record belonging to `helptest`.

**Submit:** The file containing the record and the complete record for `helptest`.

---

### 3. Inspect group membership

Determine which groups `helptest` currently belongs to.

**Submit:** The complete list of groups.

---

### 4. Create a group

Create a group named `developers`.

**Submit:** Evidence that the group now exists and its group ID.

---

### 5. Create a user directly in a group

Create another user named `devtest`.

Configure the account so that `developers` is one of its groups from the time the account is created.

**Submit:** The username and the complete list of groups to which `devtest` belongs.

---

### 6. Add an existing user to a group

Add `helptest` to the `developers` group without removing any groups it already belongs to.

**Submit:** The complete group membership of `helptest` after the change.

---

### 7. Test ordinary-user privileges

Switch into the `helptest` account.

While operating as that user, attempt to perform an administrative operation such as restarting the server.

**Submit:** The result and an explanation of why the operation did or did not succeed.

Return to your normal administrative account afterward.

---

### 8. Grant full sudo access

Configure `helptest` so that it has the same broad administrative capability as your original administrative account.

Switch into `helptest` and verify that it can successfully perform an administrative operation.

**Submit:** Evidence of the successful administrative operation.

---

### 9. Create a restricted administrator

Create a third user named `reboottest`.

Configure its privileges so that it **may execute the system's reboot operation with elevated privileges, but does not receive general sudo access**.

Verify both conditions:

1. `reboottest` can reboot the server using its permitted elevated operation.
2. `reboottest` cannot use elevated privileges to perform an unrelated administrative operation.

**Submit:** The relevant sudo configuration and the results of both tests.

Use the system's validated sudoers-editing mechanism rather than directly editing the sudoers file; the lesson specifically introduces this safeguard because an invalid sudoers configuration can lock administrators out. ([Linux Upskill Challenge][1])

---

### 10. Inspect the credential databases

Investigate the three standard text databases used for Linux users, groups, and password information.

For each, determine:

* Its filename
* What information it contains
* Whether an ordinary user can read it
* Whether elevated privileges are required

**Submit:** Your findings for all three.

The Day 13 lesson explicitly introduces `/etc/passwd`, `/etc/group`, and `/etc/shadow` and uses their permissions to illustrate the distinction. ([Linux Upskill Challenge][1])

## Practical Challenge — Help-Desk User

Create a new user named `helper`.

Configure `helper` to represent a help-desk employee who should be able to:

* Check whether the server is running.
* Check available disk space.
* Reboot the server.

`helper` **must not** receive unrestricted administrative access.

Test each permitted operation while logged in as `helper`, then attempt at least one unrelated administrative operation that should be denied.

**Submit:**

* `helper`'s group membership.
* The sudo configuration that grants the required privilege.
* Evidence that each permitted operation works.
* Evidence that an unrelated administrative operation is denied.
* A brief explanation of why this configuration grants less authority than membership in the normal administrative/sudo group.

This mirrors the Day 13 lesson's central exercise: creating a trusted helper account while using **groups and narrowly scoped sudo rules rather than automatically granting full root privileges**. ([Linux Upskill Challenge][1])

[1]: https://linuxupskillchallenge.org/13/?utm_source=chatgpt.com "Day 13 - Users and Groups - Linux Upskill Challenge"

##

# Day 14 — Who Has Permission?

### 1. Inspect ownership

Create a text file named `day14-test.txt` in your home directory and put at least one line of text in it.

Determine:

* The file's owner
* The file's group owner
* Its complete permission string

**Submit:** All three values.

---

### 2. Change the owner to root

Using `day14-test.txt`, change its **user ownership to `root`** while leaving its group ownership unchanged.

Verify the result.

**Submit:** The file's owner and group after the change.

---

### 3. Change the group owner

Create a new group named `day14group`.

Change `day14-test.txt` so that `day14group` becomes its group owner while `root` remains its user owner.

**Submit:** The resulting owner and group.

---

### 4. Interpret UGO permissions

Set `day14-test.txt` so that its permissions are exactly:

```text
-rw-r-----
```

Without changing ownership, explain what access is granted to:

* The user owner
* Members of the group owner
* Everyone else

**Submit:** Your interpretation of all three permission categories.

---

### 5. Test read access

Create a second user named `day14user`.

Using `day14-test.txt` with the permissions from Question 4, determine whether `day14user` can:

* Read the file
* Modify the file

**Submit:** The result of each test and an explanation based on the file's UGO permissions.

---

### 6. Give the group write access

Change the permissions on `day14-test.txt` so that:

* The owner can read and write.
* Members of `day14group` can read and write.
* Others can only read.

Verify the resulting permission string.

**Submit:** The permission string.

---

### 7. Remove write permission

Change `day14-test.txt` so that **neither the owner nor the group can write to it**, while the owner and group can still read it.

Others should have no permissions.

**Submit:** The resulting permission string and the result when you attempt to modify and save the file as its owner.

This reproduces the lesson's demonstration that a file can appear editable in an editor while the save operation is rejected because the file is not writable. ([Linux Upskill Challenge][1])

---

### 8. Restore owner write access

Restore only the owner's write permission to `day14-test.txt`.

Do not give write permission back to the group or others.

**Submit:** The resulting permission string.

---

### 9. Create a completely private file

Create a second file named `secret.txt`.

Configure it so that **the owner has no permissions at all**, and neither the group nor others have any permissions.

**Submit:** The complete permission string and an explanation of what access each category now has.

The Day 14 lesson specifically asks students to experiment with a file from which all permissions have been removed. ([Linux Upskill Challenge][1])

---

### 10. Ownership and permissions investigation

Create three files:

```text
day14-a.txt
day14-b.txt
day14-c.txt
```

Configure them as follows:

| File          | Owner  | Group        | Permissions                                                          |
| ------------- | ------ | ------------ | -------------------------------------------------------------------- |
| `day14-a.txt` | `root` | `day14group` | Owner: read/write; Group: read; Others: none                         |
| `day14-b.txt` | `root` | `day14group` | Owner: read/write; Group: read/write; Others: read                   |
| `day14-c.txt` | `root` | `day14group` | Owner: read/write/execute; Group: read/execute; Others: read/execute |

**Submit:** A listing showing all three files and their resulting ownership and permission information.

## Practical Challenge — Permission Troubleshooting

Create a directory named `day14-lab` and place two text files inside it:

```text
day14-lab/
├── public.txt
└── private.txt
```

Configure the files so that:

`public.txt` can be read by its owner, its group, and everyone else, but only its owner can modify it.

`private.txt` can be read and modified only by its owner.

Then use `day14user` to test access to both files.

**Submit:**

* Owner and group of each file
* Permission string of each file
* Whether `day14user` can read each file
* Whether `day14user` can modify each file
* An explanation connecting each result to the **user/group/other** permission bits

### Optional Extension

The official Day 14 lesson places **ACLs, SELinux, and AppArmor** in the extension material rather than the core lesson. They would therefore be better treated as optional bonus questions rather than required assessment items. ([Linux Upskill Challenge][1])

[1]: https://linuxupskillchallenge.org/14/ "Day 14 - Who has permission? - Linux Upskill Challenge"

##

## Day 15 — Deeper into Repositories

**Recommended assessment environment:** Ubuntu Server 24.04 LTS, matching the repository examples used throughout the current Day 15 lesson. This also makes the `netperf`/Multiverse exercises deterministic; on newer Ubuntu releases, `netperf` has moved to Universe. ([Linux Upskill Challenge][1])

### 1. Inspect your configured repositories

Determine which package repositories and repository components are currently configured on the server.

**Submit:**

* The repository addresses currently configured.
* The Ubuntu release/suite they correspond to.
* The components currently enabled.

---

### 2. Count available packages

Determine approximately how many packages are currently available through your configured repositories.

**Submit:** The number you obtained and a brief description of how you determined it.

---

### 3. Identify an additional repository component

Determine whether the **Multiverse** component is currently enabled.

If it is **not** enabled, enable it.

If it is already enabled on your fresh server, document that fact and proceed.

**Submit:** The components enabled before and after this task.

---

### 4. Refresh the package information

After changing the repository configuration, update the server's local information about available packages.

**Submit:** Evidence that the package information was successfully refreshed.

---

### 5. Find a package

Using the package-management tools, investigate the package named **`netperf`**.

Determine:

* Whether it is available.
* Its candidate version.
* Which repository/component provides it.

**Submit:** All three values.

`netperf` is specifically used by the Day 15 lesson as an example of a package provided by an additional Ubuntu repository component. ([Linux Upskill Challenge][1])

---

### 6. Determine where a package comes from

Before installing `netperf`, investigate the package information far enough to determine **which configured repository would supply the install candidate**.

**Submit:** The repository location, suite, component, and candidate version.

---

### 7. Install the repository package

Install `netperf` using the normal high-level package-management system.

After installation, verify that the package is installed.

**Submit:** The installed version.

---

### 8. Remove the additional repository component

Remove/disable the additional repository component you enabled in Question 3.

Then refresh the package information again.

**Do not uninstall `netperf`.**

Verify whether the already-installed package remains installed.

**Submit:**

* The repository configuration after removal.
* Whether `netperf` remains installed.
* An explanation of the difference between an installed package and the repository from which it was obtained.

---

### 9. Install a `.deb` without using the normal repository installation workflow

You will need a `.deb` file for this task.

**Fresh-server setup:**

1. Open the official Ubuntu package page for `netperf`:
   `https://packages.ubuntu.com/noble/amd64/netperf`
2. Download the `.deb` file appropriate for **Ubuntu 24.04 / Noble / your server's architecture**.
3. Save it in `~/day15-lab/`.

The official package archive provides the downloadable package and identifies `netperf` as a Multiverse package for Noble. ([Ubuntu Packages][2])

Now remove the installed `netperf` package.

Install the downloaded `.deb` **without using the normal repository-based installation operation**.

**Submit:**

* The filename of the downloaded package.
* The installed version.
* Evidence that the package is now installed.

---

### 10. Investigate the consequences of repository choices

Using the package information available on the server, compare these two situations:

**A.** Installing a package from an enabled official repository.

**B.** Installing a downloaded `.deb` directly.

Determine what information the high-level package manager provides about dependencies and repository availability in each case.

**Submit:** A short comparison based on your actual observations.

## Practical Challenge — Repository Administrator

Starting from the fresh server:

1. Record the current repository configuration.
2. Enable an additional official Ubuntu repository component.
3. Refresh the package database.
4. Find `netperf`.
5. Determine its candidate version and source.
6. Install it normally.
7. Remove the additional repository component.
8. Verify that the installed package remains present.
9. Remove the package.
10. Download the corresponding `.deb` from the official Ubuntu package archive.
11. Install the `.deb` directly using the lower-level Debian package mechanism.
12. Verify the resulting installation.

**Submit:**

* Before-and-after repository configuration.
* Package source and candidate version.
* Evidence of both installation methods.
* A brief explanation of why a system administrator might prefer an official repository over manually installed packages.

This closely follows the actual Day 15 progression: **understand repository configuration → enable additional sources → locate packages → understand where packages originate → distinguish APT from `dpkg` → understand the risks and tradeoffs of packages outside the normal repository system.** ([linuxupskillchallenge.org][1])

[1]: https://linuxupskillchallenge.org/15/ "Day 15 - Deeper into repositories - Linux Upskill Challenge"
[2]: https://packages.ubuntu.com/netperf?utm_source=chatgpt.com "Ubuntu – Package Search Results -- netperf"

##

# Day 16 — Archiving and Compressing

## Preparation: Create the test files

Before beginning the assessment, run the following setup instructions on your server. These create the practice files and directories; they do not perform any archiving or compression.


```terminal commands begin
mkdir -p "$HOME/day16-lab/source/reports" \
  "$HOME/day16-lab/source/config" \
  "$HOME/day16-lab/extracted-tar" \
  "$HOME/day16-lab/extracted-tarball"

cat > "$HOME/day16-lab/source/README.txt" <<'EOF'
Linux Upskill Challenge - Day 16
Sample data for archiving and compression practice.
These are test files, not production system files.
EOF

cat > "$HOME/day16-lab/source/config/app.conf" <<'EOF'
environment=training
retention_days=7
status=enabled
EOF

: > "$HOME/day16-lab/source/reports/daily-report.txt"
for i in $(seq 1 100); do
  printf 'Linux Upskill Challenge Day 16: repeated sample data for compression practice.\n' \
    >> "$HOME/day16-lab/source/reports/daily-report.txt"
done
(terminal commands end)
```


This creates three files in a nested directory structure, including a repetitive text file that should compress effectively.

## Assessment questions

### 1. Inspect the source files

Examine the contents of `~/day16-lab/source/`.

Submit: The directory structure, names of all three files, and the size of each file.
##

### 2. Compress an individual file

Compress `daily-report.txt` using a Linux compression utility. Preserve the original uncompressed file.

Submit: The names of the original and compressed files, and evidence that both exist.
##

### 3. Measure compression effectiveness

Compare the original report's size with the size of its compressed version.

Calculate the percentage reduction in size.

Submit: Both sizes and the percentage reduction. Briefly explain why the repetitive text is suitable for compression.
##

### 4. Restore a compressed file

Restore the compressed report to its original, uncompressed form in a separate location without overwriting the original report.

Submit: The restored file's path and evidence that its contents match the original.
##

### 5. Create an uncompressed archive

Package the entire `source` directory into a single archive named `day16-source.tar`. Preserve the directory hierarchy, and save the archive outside the `source` directory.

Submit: The archive's path and size.
##

### 6. Inspect an archive before extraction

Examine `day16-source.tar` without extracting it.

Submit: The list of archived files and their directory paths. Identify whether the archive preserves the original directory structure.
##

### 7. Extract an archive safely

Extract `day16-source.tar` into `~/day16-lab/extracted-tar/`.

Submit: The resulting directory tree and evidence that all three files were recovered.
##

### 8. Create a compressed tarball

Package the complete `source` directory into a single gzip-compressed tar archive named `day16-source.tar.gz`.

Perform the archiving and compression as one operation, rather than creating an uncompressed archive and compressing it in a separate step.

Submit: The resulting filename, size, and evidence that it contains the expected files.
##

### 9. Extract and verify a compressed tarball

Before extracting `day16-source.tar.gz`, inspect its contents to ensure the archived paths are appropriate.

Then extract it into `~/day16-lab/extracted-tarball/`.

Submit: The resulting directory tree and evidence that the extracted files match the original source files.
##

### 10. Distinguish archiving from compression

Compare these three items:

- `daily-report.txt`
- `day16-source.tar`
- `day16-source.tar.gz`

Submit:

1. The size of each item.
2. Which item contains multiple files packaged together.
3. Which item uses compression to reduce storage requirements.
4. An explanation of why creating an archive alone does not necessarily reduce the total amount of stored data.
##

## Practical challenge — Create and verify a backup

Using the supplied `source` directory, create a compressed backup suitable for transferring to another server.

The backup must preserve the nested directory structure and the contents of all three files.

Before extracting the backup, inspect its contents. Then extract it into a new destination directory and verify that the restored files match the originals.

Submit: The backup's filename and size, its contents listing, and evidence that the restored files match the source.
##

# Day 17 — Build from the Source

## Preparation

Use your own training server. No pre-existing source archives or generated files are required.

For any downloads, use the official Nmap project website: [Nmap Download Page](https://nmap.org/download.html?utm_source=chatgpt.com). Its source-code section provides the current source archive and installation documentation.


## Assessment questions

### 1. Establish a baseline

Determine whether Nmap is installed on your server.

If it is not installed, obtain the distribution-provided version using the normal package-management system.

Submit: The installed version and the complete path of the executable being used.

##

### 2. Prepare the build environment

Determine whether your server has the compiler and other basic tools needed to build software from source.

Install any missing prerequisites using the distribution's package-management system.

Submit: The build tools you needed and evidence that they are available.

##

### 3. Obtain the source code

Visit the official Nmap download page. Find the current stable source-code archive for Linux and download it into your home directory using a command-line download utility.

Submit: The archive's filename, version, size, and download location.

##

### 4. Extract the source archive

Extract the downloaded archive into your home directory.

Submit: The name of the resulting source directory and the names of three files or directories inside it.

##

### 5. Read the installation documentation

Inspect the documentation supplied with the source code.

Determine the intended sequence of steps for preparing, compiling, and installing the software.

Submit: The names of the relevant documentation files and a brief description of each build stage.

##

### 6. Prepare the source for compilation

Run the project's configuration procedure for your server's environment.

Submit: Evidence that configuration completed, along with any significant warnings or missing dependencies reported.

##

### 7. Compile Nmap

Build the software from the extracted source.

Submit: Evidence that compilation completed successfully and the version reported by the newly built executable.

##

### 8. Install the compiled software

Install the source-built version so that it is available system-wide. Use administrative privileges only where necessary.

Submit: The installed executable's complete path and its reported version.

##

### 9. Locate and compare both versions

Determine whether the repository-installed and source-installed versions of Nmap both exist.

If the server's filename-indexing utility is not installed, install it before using it for this exercise.

Update its index so that recently installed files can be found. Then locate the Nmap executables and determine which version is selected when you invoke Nmap by name.

Submit: The paths and versions of both executables, and an explanation of why the default version is selected.

##

### 10. Investigate maintenance implications

Determine whether the source-installed version is tracked by the normal package manager.

Explain what you would need to do to keep this version secure and up to date.

Submit: Evidence of its package-management status and a brief explanation of the ongoing maintenance responsibilities.

##

## Practical Challenge — Two Versions, One Server

Using the source-built and repository-installed versions of Nmap:

1. Identify both installations.
2. Compare their versions.
3. Determine which executable your shell selects by default.
4. Demonstrate how to run each version independently.
5. Explain what happens to the source-installed version when the distribution's package database is refreshed.
6. Describe one reason to install software from source and one reason to prefer a distribution package.

Submit: The executable paths, version information, and a short technical report.
##

