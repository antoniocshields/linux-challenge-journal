# My Linux BITA Challenge Journal 9-14-26 to 10-15-26
### BITA Kernel Crew · Cohort 1 · Sept 2026

## Day 3 — Power Trip! Assessment

### 1. Identify running processes

Determine which processes are currently running on your server.

**_Command used:_** `ps`

**The process ID and name of the process associated with your current shell:**   
| PID  | CMD  |
| ---- | ---- |
| 1069 | bash |
| 1208 | ps   |

##

### 2. Find the most resource-intensive process

Determine which currently running process is consuming the most CPU resources.

**_Command used:_** `top`

**Its process ID, name, and current CPU percentage:**
| PID  | Name | %CPU |
|:----:|:----:|:----:|
| 1321 | top  | 0.3  |

##

### 3. Investigate a process

Choose a running process other than your current shell and determine:

* Which user owns it
* Its process ID
* Its parent process ID

**All three values:* `root`, `1178`, `2` 

##

### 4. Find your shell's parent

Determine which process launched your current shell.

**The parent process's name and process ID:** `sshd`, `1068`

##

### 5. Run a command in the background

Start a command that will continue running for at least 30 seconds **without blocking your ability to enter additional commands**.

**_Command used:_** `sleep 10m &`

**The process ID assigned to the background process:** `2105`

##

### 6. Locate your background process

After starting the background process from Question 5, find it among the currently running processes.

**_Command used:_** `ps aux`  
**The process ID and current status:** `sleep`

##

### 7. Stop a process

Terminate the background process you created in Question 5.

**_Command used:_**  `kill 2105`  
**Evidence that the process is no longer running:** Ran `ps aux` and at the bottom is says `sleep 10m Terminated`

##

### 8. Find a process by name

Determine whether there are currently any processes running that belong to the SSH service.

**_Command used:_** pgrep -a ssh
**The process ID(s) and process name(s), if present:**
|  PID  | Process Name |
|:-----:|:------------:|
| 957   | sshd         |
| 958   | sshd         |
| 1068  | sshd         |

##

### 9. Monitor the system

Open a live view of the processes running on the server. Identify the process currently consuming the most memory.

**_Command used:_** `top`

**Its process ID, name, and memory percentage:** 
| PID  | Process Name | %Mem |
|:----:|:------------:|:----:|
|   1  | systemd      | 2.8  |

##

### 10. Become another user

Switch from your normal account to the administrative account available on your training server.

Once switched, verify that your identity has changed.

**_Commands used:_** `sudo -i`, `whoami`, and `exit`

**The username of the account you switched to, then return to your original account:** 
```
(Step 1) Switched from user tonelo4 to root user using the sudo -i command.  
(Step 2) Verified using the whoami command.  
(Step 3) Used the exit command to exit root user and returned to user tonelo4.  
(Step 4) Verified again using the whoami command.
```

##

### Practical Challenge

You accidentally start a command that continues running and appears to have taken control of your terminal.

**Without closing your SSH connection**, regain control of the terminal while leaving the command available to be resumed later.

**Describe what you did and whether the command is still running afterward:**
```
(Step 1): Used a bash command to run test.sh which created a counter by ones.
(Step 2): Since this was running on the foreground, I just hit 'CTRL-z' to stop the process.
(Step 3): Used 'bg %1' to resume the bash test.sh (the '1' is the job number) from where it left off, but this time 'CTRL-z' was ineffective for background processes.
(Step 4): Used 'ps aux' to retrieve the PID or just use 'kill %1' to terminate the process without closing the SSH connection.
```

This is particularly useful because it tests whether students understand **foreground vs. background processes and job control**, rather than merely memorizing process-management commands.

##

