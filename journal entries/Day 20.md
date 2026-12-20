# My Linux BITA Challenge Journal 9-14-26 to 10-15-26
### BITA Kernel Crew · Cohort 1 · Sept 2026

## Day 20 — Shell Scripting

### Preparation: Generate the test data

A fresh server may not have `/var/log/auth.log` or any failed-login entries. Generate a dedicated test log rather than relying on real authentication events.

Run this setup on your server:

```terminal commands begin
mkdir -p "$HOME/day20-lab"

cat > "$HOME/day20-lab/auth.log" <<'EOF'
Oct 22 17:00:04 day20-test sshd[1001]: Disconnected from authenticating user root 203.0.113.10 port 41001 [preauth]
Oct 22 17:00:12 day20-test sshd[1002]: Failed password for invalid user admin from 198.51.100.25 port 41002 ssh2
Oct 22 17:01:09 day20-test sshd[1003]: Disconnected from authenticating user root 198.51.100.25 port 41003 [preauth]
Oct 22 17:02:18 day20-test sshd[1004]: Disconnected from authenticating user root 203.0.113.10 port 41004 [preauth]
Oct 22 17:03:21 day20-test sshd[1005]: Disconnected from authenticating user root 192.0.2.44 port 41005 [preauth]
Oct 22 17:03:35 day20-test sshd[1006]: Accepted publickey for training from 192.0.2.75 port 41006 ssh2
Oct 22 17:04:31 day20-test sshd[1007]: Disconnected from authenticating user root 203.0.113.10 port 41007 [preauth]
Oct 22 17:05:40 day20-test sshd[1008]: Disconnected from authenticating user root 198.51.100.25 port 41008 [preauth]
Oct 22 17:06:03 day20-test sshd[1009]: Disconnected from authenticating user root 203.0.113.10 port 41009 [preauth]
Oct 22 17:07:17 day20-test sshd[1010]: Disconnected from authenticating user root 192.0.2.44 port 41010 [preauth]
Oct 22 17:08:22 day20-test sshd[1011]: Disconnected from authenticating user root 198.51.100.25 port 41011 [preauth]
Oct 22 17:09:51 day20-test sshd[1012]: Disconnected from authenticating user root 203.0.113.10 port 41012 [preauth]
EOF

```

The log uses reserved documentation IP addresses. All tasks below use this generated file, not real authentication records.

---

### 1. Create your first script

Create a Bash script named `day20-hello` that displays a short greeting and the server's hostname.

Submit: The script's contents and its output.

---

### 2. Make the script executable

Configure the script so that it can run as a program. Execute it from your current directory without relying on the shell's command-search path.

Submit: Evidence that it runs and an explanation of why the current directory is not automatically searched by name.

---

### 3. Identify the latest login event

Create a script named `attacker` that reports the source IP address associated with the most recent root-authentication disconnection in the prepared log.

Submit: The script and its output.

---

### 4. Add professional documentation

Improve your script with a descriptive header explaining its purpose and expected input. Ensure the interpreter declaration appears in the appropriate location.

Submit: The revised script.

---

### 5. Rank the most frequent sources

Create a script named `topattack` that accepts a number and lists that many source IP addresses, ranked by the frequency of matching root-authentication disconnections.

Display the attempt count alongside each address.

Submit: The script and results when requesting three addresses.

---

### 6. Validate script arguments

Test `topattack` with no argument, a word, zero, and a negative number.

The script should explain its expected usage instead of producing misleading results.

Submit: The output from each test.

---

### 7. Handle missing log files

Modify the script so that it detects when its input file is missing or unreadable and displays a meaningful error.

Test this safely by temporarily renaming the generated lab file, then restore its original name.

Submit: The error message and evidence that the restored file works.

---

### 8. Prevent accidental sourcing

Configure your script to detect when someone attempts to load it into the current shell instead of executing it as a separate program.

It should warn the user and leave the interactive shell usable.

Submit: Evidence that the warning appears and the shell remains functional.

---

### 9. Install your script system-wide

Install `topattack` in an appropriate directory on the shell's command-search path, using a unique name that will not overwrite an existing system program.

Run it by name from a different working directory.

Submit: Its installed path and successful output.

---

### 10. Automate the investigation

Run your installed script to produce rankings for the top one, three, and five source addresses. Verify the results against the prepared log.

Submit: All three results and a brief explanation of how the script saves work compared with repeating the investigation manually.

---

## Practical Challenge — Reliable Login Report

Extend your script into a reusable reporting tool that accepts a positive integer, validates its input, checks that the log is accessible, and prints the requested number of most frequent source addresses.

The report must include a descriptive heading, attempt counts, and source addresses in descending order of frequency.

Submit: The script, its output for three addresses, and evidence that invalid arguments and a missing log are handled safely.

##
