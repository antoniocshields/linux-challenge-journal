# My Linux BITA Challenge Journal 9-14-26 to 10-15-26
### BITA Kernel Crew · Cohort 1 · Sept 2026

## Day 10(b) — Bash Scripting & Automation

### 1. Schedule a one-time job.

Use 'at' to write a timestamp to a test file one minute from now.

**Submit:** The job appears in atq before it runs. After it runs, the file contains the timestamp and the job is gone from the queue.

---

### 2. Run a recurring job.

Use your user crontab to append a timestamp to a test log every minute.

**Submit:** 'crontab -l' shows the entry and the log contains timestamps from at least two separate runs.

---

### 3. Write cron expressions.

Write schedules for every 15 minutes, weekdays at 8:30 a.m., and Mondays and Fridays at 6 p.m.

**Submit:** You can explain all five fields and identify the next two run times for each expression from a reference time you choose.

---

### 4. Remove a single job.

Use 'crontab -e' to remove the every-minute test entry from task 2.

**Submit:** The entry is gone from 'crontab -l' and the log stops growing. Any other entries are still present.

---

### 5. Create and inspect a backup.

Use 'tar' to make a compressed archive of your sample files. Include the date in the archive name.

**Submit:** The archive has the expected date in its filename and 'tar -tzf' lists the files you intended to back up.

---

### 6. Schedule the backup.

Add a daily 5 a.m. cron job for your test backup. Temporarily set it to run at an upcoming minute so you can verify it.

**Submit:** Cron creates the archive, you can list its contents, and your final crontab shows the daily schedule restored.

---

### 7. 	Preview backup retention.

Create an eight-day-old test archive, a recent archive, and an old file with an unrelated name. Use 'find' to print the archives that match your cleanup rule.

**Submit:** The preview lists only the old test archive. You can explain how the filename pattern and modification time narrow the matches.

---

### 8. 	Schedule cleanup after the backup.

In your test directory, schedule the cleanup for 5:30 a.m. Test it at an upcoming minute.

**Submit:** The old test archive disappears, while the recent archive and unrelated file remain. You can explain why you scheduled cleanup after the backup.

---

### 9. Compare user and system crontabs.

Read '/etc/crontab' and compare its format with 'crontab -l'.

**Submit:** You can identify where a system crontab entry specifies the account that runs the command and explain how a user crontab determines that account.

---

### 10. Inspect systemd timers.

Run 'systemctl list-timers --all' on your lab server and pick one timer.

**Submit:** You can name the service it activates, report its next run if one is listed, and explain one difference between a systemd timer and a cron entry.

##
