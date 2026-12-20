# My Linux BITA Challenge Journal 9-14-26 to 10-15-26
### BITA Kernel Crew · Cohort 1 · Sept 2026

## Day 5 — More or Less

### 1. Determine file size

Find a file in `/var/log` that is larger than 1 KB.

**_Command used:_** `ls -lh`  
**The file's complete path and its size:** `/var/log/syslog.1` and file size is `1.5M`

##


### 2. Compare file sizes

Identify the three largest regular files in a directory of your choice under `/var/log`.

**_Command used:_** `ls -lhS`
**Their paths and sizes, ordered from largest to smallest:**   
`/var/log/syslog.1` and file size is `1.5M`  
`/var/log/cloud-init.log.1` and file size is `1.2M`  
`/var/log/syslog` and file size is `833K`  

##

### 3. Count lines

Choose a text-based log file under `/var/log` and determine how many lines it contains.

**_Command used:_** `sudo wc -l syslog`  
**The filename and number of lines:** `syslog` and `6115`

##

### 4. Count words

Using the same log file, determine how many words it contains.

**_Command used:_** `sudo wc -w syslog`
**The filename and word count:** `syslog` and `63545`

##

### 5. Count characters

Determine the number of characters contained in the same log file.

**_Command used:_** `sudo wc -m syslog`
**The filename and character count:** `syslog` and `854620`

##

### 6. Examine a large file safely

Choose a log file containing enough text that displaying its entire contents would produce a substantial amount of terminal output.

Determine:

* What the first 10 lines contain
* What the last 10 lines contain

**A brief description of each section:** Used the command: `sudo head syslog.1` to show the first 10 lines of the syslog.1 file.  
Used the command: `sudo tail syslog.1` to show the last 10 lines of the syslog.1 file.

##

### 7. Search within a file

Choose a system log containing multiple entries and locate all entries containing a word of your choice that appears at least five times.

**_Command used:_** `grep "nano" dpkg.log`  
**The search term and number of matching lines:** search of the word `nano` came back with 12 matching lines results.

##

### 8. Search case-insensitively

Find occurrences of the word **error** in a suitable log file, treating `error`, `Error`, `ERROR`, etc. as equivalent.  
**_Command used:_** `sudo grep -i --color=auto error syslog.1` (to see the actual results)   
`sudo grep -ic --color=auto error syslog.1` (for the number of matching lines)

**The number of matching lines:** `15`

##

### 9. Combine filtering and counting

Find how many lines in a suitable log file contain the word **warning** (case-insensitive).  

**_Command used:_** `sudo grep -ic error syslog.1`  

**The number of matching lines and the filename examined:** `8` and `syslog.1`

##

### 10. Inspect output one screen at a time

Choose a sufficiently large text file and examine its contents without allowing the entire file to scroll past the terminal at once.

While examining it, locate a particular piece of information near the middle of the file.

**The information you found and describe how you navigated through the file:**  
I used the command `sudo more /var/log/auth.log` to access the auth.log file. I used `more` instead of `less` because `more` gives you the percentage of the document you've gone through so far. I used the down arrow key to go down the document, which got me to 47% and from there I used the Enter key to get down the 50%. In the auth.log file, I see the session open and session closed from where I used the sudo command to gain root access at the time stamp provided.

##

### Practical Challenge — Investigate a Log

Choose one substantial log file under `/var/log`.

**_File used:_** `syslog.1`

Without opening it in a graphical editor, determine:
1. Its size. **_Command used:_** `ls -lh syslog.1`  
**_Results:_** `846K` 
2. Its number of lines. **_Command used:_** `sudo wc -l syslog.1`  
**_Results:_** `6202`
3. The first line. **_Command used:_** `sudo head -1 syslog.1`  
**_Results:_** `2026-09-20T15:59:29.471951+00:00 Tone-the-Server-September2026 systemd-modules-load[297]: Module 'i2c_dev' is built in`
4. The last line. **_Command used:_** `sudo head -1 syslog.1`  
**_Results:_** `2026-09-21T22:27:07.966551-04:00 Tone-the-Server-September2026 systemd[1]: Stopped snapd.seeded.service - Wait until snapd is fully seeded.`
5. The three most common-looking message types or keywords you can identify. **_Command used:_** `sudo less syslog.1`  
**_Results:_** Three most common keywords identified: `Finished`, `Starting`, and `Listening`
6. How many lines contain `error` or `warning`, ignoring capitalization. **_Command used:_** `sudo grep -ic error syslog.1` and `sudo grep -ic error syslog.1`  
**_Results:_** `15` and `8` 

##

