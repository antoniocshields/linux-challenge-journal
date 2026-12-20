# My Linux BITA Challenge Journal 9-14-26 to 10-15-26
### BITA Kernel Crew · Cohort 1 · Sept 2026

## Day 2 Assessment — Basic Navigation

### 1. Find your starting location

Determine the complete filesystem path of your current location.

**_Command used:_** `pwd`   
**The absolute path:** `/root`
##


### 2. Navigate using an absolute path

Move to the system directory that contains the server's log files.

**_Command used:_** `cd /var/log`  
**The absolute path of the directory you are now in:** `/var/log`

##

### 3. Navigate using a relative path

From the directory containing the system logs, move one level upward and then into its `log` directory again using **only a relative path**.

**_Command used:_** (move one level upward) `cd ..`, (into log directory again with relative path) `cd log`    
**The resulting absolute path:** `/var/log`

##

### 4. Return home

Without manually typing the full path to your home directory, return to your own home directory.

**_Command used:_** `cd`  
**The absolute path of your home directory:** `/root`

##

### 5. Find hidden files

Inspect your home directory and determine how many entries are hidden files or hidden directories.

**_Command used:_** `ls -a`  
**The number of hidden entries you find:** `14`

##

### 6. Identify directories

Display the contents of your home directory in a detailed listing and determine which entries are directories rather than ordinary files.

**_Command used:_** `ls -la`  
**The names of all directories in your home directory:** `., .., .cache, .cargo, .config, .local, .ssh, snap`

##

### 7. Create a directory structure

Inside your home directory, create this structure:

```text
linux-assessment/
└── day2/
    └── files/
```

**_Command sequence you used:_** (step 1): `mkdir linux-assessment`, (step 2): `cd linux-assessment`, (step 3): `mkdir day2`, (step 4): `cd day2`, (step 5): `mkdir files`  
**End result:** `/root/linux-assessment/day2/files`

##

### 8. Create and relocate a file

Create an empty file named `navigation-test` in your home directory. Then move it into the `files` directory you created in Question 7.

**_Command sequence you used:_** (step 1): `touch navigation-test`, (step 2): `mv navigation-test ./linux-assessment/day2/files`  
**Final path of the file:** `/root/linux-assessment/day2/files/navigation-test`

##

### 9. Move a directory

Create a directory named `archive` inside `linux-assessment`. Move the `files` directory into `archive`.

Your resulting structure should be:

```text
linux-assessment/
└── day2/
    └── archive/
        └── files/
            └── navigation-test
```

**_Command sequence you used:_** (step 1): `cd ./linux-assessment/day2`, (step 2): `mkdir archive`, (step 3): `mv files archive`  
**Final path of `navigation-test`:** `/root/linux-assessment/day2/archive/files/navigation-test`

##

### 10. Clean up

Remove everything you created for this assessment without deleting anything that existed in your home directory before you began.

**_Command sequence you used:_** (step 1): `rm ./linux-assessment/day2/archive/files/navigation-test`, (step 2): `rmdir ./linux-assessment/day2/archive/files`, (step 3): `rmdir ./linux-assessment/day2/archive`, (step 4): `rmdir ./linux-assessment/day2`, (step 5): `rmdir ./linux-assessment`  

**A listing demonstrating that your `linux-assessment` directory no longer exists:**   
**_Command used:_** `ls`  
**Results:** `snap` (directory remaining)

##

### Optional Challenge — Documentation

A Linux administrator does not need to memorize every command.

Without searching the web, use the documentation available on the server to determine **which command can show a concise description of another command based on a keyword or phrase**?

**The command you discovered and a one-sentence explanation of what it does:** `apropos`, `-search the manual page names and descriptions for instances of the keyword`.

##

