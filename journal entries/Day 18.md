# My Linux BITA Challenge Journal 9-14-26 to 10-15-26
### BITA Kernel Crew · Cohort 1 · Sept 2026

# Day 18 — Log Rotation

## Preparation: Set up the test environment

These instructions assume a fresh Ubuntu server. They install Apache and the log-rotation utility, then generate actual web-server activity and missing-page errors for the assessment.

Run the following setup instructions before starting the questions:

```terminal commands begin
sudo apt update
sudo apt install -y apache2 logrotate curl
sudo systemctl enable --now apache2

mkdir -p "$HOME/day18-lab"

for path in / /day18-missing-alpha /day18-missing-beta /day18-missing-gamma; do
    curl -sS -o /dev/null "http://127.0.0.1${path}"
done

```
This creates real entries in Apache's logs without relying on pre-existing log files or compressed archives. The missing-page requests should generate HTTP 404 responses and normally produce corresponding entries in Apache's error log.

## Assessment questions

### 1. Locate the Apache logs

Determine where Apache stores its access and error logs.

Submit: The complete paths of both active log files and their current sizes.

---

### 2. Investigate error-severity events

Examine Apache's error log and find entries associated with the missing-page requests generated during preparation.

Submit: The timestamp and message from two relevant entries, if present. Explain what each entry indicates.

Also determine whether the Apache service's system journal contains any priority-3 (error) messages. Distinguish between messages in the system journal and entries in Apache's own error log.

---

### 3. Investigate existing log rotation

Examine the Apache log directory and the general system log directory.

Submit: The active log files, any rotated logs, and any compressed historical logs you find. Do not assume that older compressed logs already exist; record their absence if none are present.

---

### 4. Discover how rotation is scheduled

Determine how the server automatically runs its log-rotation process.

Submit: The relevant scheduled task or timer, its location, and when it is configured to run.


---

### 5. Understand the global configuration

Inspect the system's main log-rotation configuration.

Submit: The current global defaults governing rotation frequency, retention, compression, and inclusion of additional configuration files.

---

### 6. Inspect Apache's rotation policy

Find the Apache-specific log-rotation configuration.

Submit: The log-file pattern it manages and the configured values for rotation frequency, number of retained copies, compression, delayed compression, and permissions on newly created logs.

Explain what each of these settings accomplishes.

---

### 7. Change Apache to rotate daily

Back up the existing Apache-specific rotation configuration. Modify its policy so that Apache logs rotate daily, with 30 rotated copies retained.

Preserve the existing compression and log-file creation settings.

Submit: The updated configuration and the location of your backup.

---

### 8. Validate the updated configuration

Check the updated policy for syntax errors without actually rotating the logs.

Submit: Evidence that the configuration can be parsed successfully and a brief explanation of why testing a configuration before applying it is useful.

---

### 9. Generate rotated and compressed logs

Perform the following steps:

1. Generate at least five HTTP requests to your local Apache server, including requests for a unique nonexistent path such as `/day18-rotation-pass-one`.
2. Force a rotation using Apache's specific rotation policy.
3. Generate at least five more requests, including a different path such as `/day18-rotation-pass-two`.
4. Force a second rotation using the same policy.

Submit: The names of the active log files, the newest rotated logs, and at least one compressed historical log produced by these operations.

Do not delete existing logs to make the results appear cleaner.

---

### 10. Verify the rotation results

Inspect the rotated files produced in Question 9.

Submit:

- Evidence that the first batch of requests is present in a rotated log.
- Evidence that the second batch is present in a different rotated log.
- The name and size of a compressed historical log.
- An explanation of how delayed compression affects which rotated file remains uncompressed immediately after rotation.

---

## Practical Challenge — Review and Improve Log Management

An administrator discovers that Apache logs are growing too large and that historical records are difficult to manage.

Using your test server:

1. Document the current Apache log-rotation policy.
2. Configure daily rotation and retention of 30 rotated copies.
3. Verify the configuration before applying it.
4. Generate enough traffic to create identifiable log records.
5. Force two rotations and verify the rotated and compressed files.
6. Confirm that Apache continues to respond to HTTP requests after rotation.
7. Explain how the automatic scheduler will apply the updated policy during its next scheduled run.

Submit: The before-and-after configuration, evidence of successful rotations, and a short operational report.

##
