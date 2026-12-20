# My Linux BITA Challenge Journal 9-14-26 to 10-15-26
### BITA Kernel Crew · Cohort 1 · Sept 2026

## Day 6 — Editing Text Files

### 1. Create a text file

Create a new text file in your home directory named `day6-notes.txt`.

**_Command used:_** `vim day6-notes.txt`  
**The complete path to the file:** `/home/tonelo4/day6-notes.txt`

##

### 2. Add information

Put the following three lines into the file:

```text
Linux
System Administration
Day 6
```

**Evidence that the file contains exactly those three lines:**  

<img width="655" height="78" alt="Day 6 #2 " src="https://github.com/user-attachments/assets/39ce630b-568c-4e4c-87a2-ddfe621a64fd" />


---

### 3. Modify existing content

Change the third line so that it contains the current day of the week instead of `Day 6`.

**The resulting contents of the file:**

<img width="625" height="96" alt="Day 6 #3 " src="https://github.com/user-attachments/assets/0f0dfc4f-f689-4484-9d28-760b9ac35061" />


##

### 4. Add a line

Add a fourth line containing your Linux distribution's name.

**The resulting contents:**

<img width="667" height="245" alt="Day 6 #4 " src="https://github.com/user-attachments/assets/10718d90-7638-4b85-a8e2-3eee2c4f1da8" />


##

### 5. Delete a line

Remove the line containing `System Administration`.

**_Command used:_** `dd`  

**The resulting contents:**

<img width="602" height="97" alt="Day 6 #5 " src="https://github.com/user-attachments/assets/e73aa5ab-1ae6-4144-a3b4-584c9a695581" />


##

### 6. Search within a text file

Open a suitable text file containing enough lines to make manually locating text inconvenient. Find a specific word or phrase within the file.

**_Command use:_** `vim services`, and `/server\c`

**The word or phrase you located and the line on which it appears:**  
`server` and `line 32`

<img width="1097" height="308" alt="Day 6 #6 " src="https://github.com/user-attachments/assets/aef64024-37d6-4d0a-810d-7de144b3dc6e" />


##

### 7. Make a backup

Create a backup copy of `day6-notes.txt` named `day6-notes.bak`.

**The names and locations of both files:*
`day6-notes.txt` and `day6-notes.bak`  
`/home/tonelo4/day6-notes.txt` and `home/tonelo4/day6-notes.bak`

<img width="900" height="92" alt="image" src="https://github.com/user-attachments/assets/580bdd07-9da3-4ff0-a9a7-962e353f7d8a" />


##

### 8. Compare two files

Modify `day6-notes.txt` so that it differs from `day6-notes.bak`.

Determine exactly what changed between the two files.

**A description of the difference:**  
Today's date was added to the `day6-notes.txt` file on line 4 and saved. cat was run on both the .txt file and the .bak backup to show the .txt with the added date and .bak without. ls -l was also ran to show that the file size was now larger with the .txt compared to the .bak.

<img width="597" height="247" alt="Day 6 #8 " src="https://github.com/user-attachments/assets/016005f0-c3e6-4104-a5e5-317c1bc124df" />

##

### 9. Edit a system configuration file safely

Locate a configuration file under `/etc` that is appropriate for inspection.

Make a backup of it **before making any changes**. Add a harmless comment to the configuration file, then verify that the comment was added.

**The file you selected and the location of your backup:** `crontab` and `/etc/crontab`

<img width="962" height="46" alt="Day 6 #9-1 " src="https://github.com/user-attachments/assets/4bbb58b1-78b3-4d97-846d-75d9f98a3093" />


<img width="847" height="47" alt="Day 6 #9-2" src="https://github.com/user-attachments/assets/0530f262-d5cf-43bf-b46f-92ee238572c4" />


<img width="1140" height="497" alt="Day 6 #9-3" src="https://github.com/user-attachments/assets/6f817b87-be68-4940-9db8-60f34a5641d1" />


<img width="1352" height="575" alt="Day 6 #9-4" src="https://github.com/user-attachments/assets/adae5e6e-1e9e-4e93-8691-503b22e149b4" />


<img width="1241" height="582" alt="Day 6 #9-5" src="https://github.com/user-attachments/assets/7e0fef93-df70-4c90-b810-b6503311aff4" />


<img width="857" height="42" alt="Day 6 #9-6" src="https://github.com/user-attachments/assets/a2d7a7ec-8b32-49d0-bedc-aec4bea20d6f" />  


**Important:** Do not modify an active setting or otherwise change system behavior.

##

### 10. Recover from a mistake

Using `day6-notes.txt`, deliberately make a small change and then restore the file to its previous contents using the backup you created earlier.

**Evidence that the restored file matches the backup:**

<img width="876" height="280" alt="Day 6 #10-1" src="https://github.com/user-attachments/assets/9181bc0b-9c4c-4066-b757-dff38d05e39f" />


<img width="945" height="220" alt="Day 6 #10-2" src="https://github.com/user-attachments/assets/5a50ae2e-d3b5-45a6-844c-4129753056ea" />


<img width="935" height="230" alt="Day 6 #10-3" src="https://github.com/user-attachments/assets/8e783ff6-8b09-4a8f-bcdf-f1eaa7412066" />


<img width="905" height="52" alt="Day 6 #10-4" src="https://github.com/user-attachments/assets/4640e3da-a57a-43cc-9e7e-6b82bef1e7f7" />


##

### Practical Challenge — Configuration Investigation

Choose a configuration file under `/etc` that you have permission to read.

Using a text editor and other tools available on the server:

1. Determine what the file controls.
<img width="1442" height="207" alt="Day 6 practical challenge-1" src="https://github.com/user-attachments/assets/1162833b-889b-4ed3-9ba9-7dcb9c783604" />

2. and 3. Identify three configuration settings and Identify any comments explaining those settings.
<img width="1002" height="451" alt="Day 6 practical challenge-2 and 3" src="https://github.com/user-attachments/assets/f1cf58f3-886a-4b64-8806-64e3c8f4d74b" />

4. Make a backup.
<img width="1097" height="45" alt="Day 6 practical challenge-4" src="https://github.com/user-attachments/assets/d0178444-23ae-49f1-b581-e39d786fcbf7" />

<img width="757" height="145" alt="Day 6 practical challenge-4-1" src="https://github.com/user-attachments/assets/c82e83f4-416b-459d-8d7f-3246d887a7b0" />


5., 6., and 7. Add a harmless comment identifying that you inspected the file, Save the change, and Verify that the change persisted.
<img width="1090" height="561" alt="Day 6 practical challenge-5-7" src="https://github.com/user-attachments/assets/46bc0682-3e7e-48bf-aadf-7202c857c01c" />

##

