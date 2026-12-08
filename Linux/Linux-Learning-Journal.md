# Linux Learning Journal

**Environment:** Ubuntu 26.04.1 LTS on WSL2  
**Shell:** Bash  
**Home directory:** `/home/jaideepteja`  
**Learning level at start:** Complete beginner

---

# 01. Linux and WSL Setup

## Objective
Set up a Linux environment on Windows and understand the basic terminal.

## Environment setup

- Windows 11
- Windows Subsystem for Linux (WSL2)
- Ubuntu 26.04.1 LTS

## Commands practised

| Command | Purpose |
|---|---|
| `whoami` | Displays the current username |
| `pwd` | Displays the current working directory |
| `ls` | Lists files and directories |
| `date` | Displays date and time |
| `uname -a` | Displays kernel and system information |
| `cat /etc/os-release` | Displays Linux distribution information |

## Key concepts

- Linux is an operating system kernel.
- Ubuntu is a Linux distribution.
- WSL allows Linux environments to run on Windows.
- The terminal provides a way to interact with Linux using commands.
- Bash is the shell used for command execution.

---

# 02. Linux Filesystem and Navigation

## Objective
Understand the Linux directory structure and navigate between directories.

## Important directories

| Directory | Purpose |
|---|---|
| `/` | Root of the filesystem |
| `/home` | Contains users' home directories |
| `/etc` | System configuration files |
| `/var` | Variable data, including logs |
| `/usr` | Applications and system resources |
| `/tmp` | Temporary files |
| `/mnt` | Mount points, including Windows drives in WSL |

## Important path concepts

- `/` represents the filesystem root.
- `~` represents the current user's home directory.
- `.` represents the current directory.
- `..` represents the parent directory.
- An absolute path starts from `/`.
- A relative path starts from the current directory.

## Commands practised

| Command | Purpose |
|---|---|
| `pwd` | Show current directory |
| `ls` | List directory contents |
| `ls -l` | Detailed listing |
| `ls -la` | Include hidden files |
| `cd /path` | Navigate to a directory |
| `cd ~` | Navigate to home |
| `cd ..` | Move to parent directory |
| `cd .` | Remain in current directory |

## Practical exercises

- Navigated between directories.
- Inspected the home directory.
- Explored Linux filesystem locations.
- Created a DevOps practice directory structure.
- Used absolute and relative paths.

## Mistakes and corrections

- `cd..` is incorrect because the command and argument need a space.
- Correct command: `cd ..`.
- Linux filenames are case-sensitive.

---

# 03. File and Directory Operations

## Objective
Create, inspect, modify, copy, move and delete files and directories.

## Commands practised

| Command | Purpose |
|---|---|
| `mkdir dirname` | Create a directory |
| `mkdir -p a/b/c` | Create nested directories |
| `touch file.txt` | Create an empty file |
| `cat file.txt` | Display file contents |
| `cat -n file.txt` | Display contents with line numbers |
| `echo "text"` | Print text |
| `cp source destination` | Copy files |
| `cp -r source destination` | Copy directories recursively |
| `mv old new` | Move or rename files |
| `rm file.txt` | Delete a file |
| `rm -i file.txt` | Ask before deleting |
| `rmdir dirname` | Remove an empty directory |
| `rm -r dirname` | Remove a directory and its contents |

## Redirection

### Output redirection

```bash
echo "Hello Linux" > notes.txt
```

`>` writes output to a file and replaces existing contents.

### Append redirection

```bash
echo "Learning DevOps" >> notes.txt
```

`>>` appends output without replacing existing contents.

## Practical exercises

- Created directories such as `devops`, `linux`, `logs`, `backup`, `scripts` and `files`.
- Created files using `touch`.
- Added content using `echo`.
- Viewed files using `cat`.
- Copied and moved files.
- Renamed files.
- Removed files and empty directories.
- Practised recursive directory operations.

## Important safety notes

- `rm` normally deletes files without sending them to the Windows Recycle Bin.
- `rm -r` removes directories recursively.
- `rm -rf` forces recursive deletion and should be used with extreme care.

---

# 04. Searching and Log Management

## Objective
Search for files and search for specific content inside files. Learn to inspect application logs.

## Searching with grep

| Command | Purpose |
|---|---|
| `grep "ERROR" file.log` | Search for ERROR |
| `grep -i "error" file.log` | Case-insensitive search |
| `grep -n "ERROR" file.log` | Display matching line numbers |

`grep` searches inside files.

## Searching with find

| Command | Purpose |
|---|---|
| `find . -name "file.txt"` | Search from current directory |
| `find . -type f` | Find files |
| `find . -type d` | Find directories |
| `find /path -name "*.log"` | Find log files |

`find` searches the filesystem for files and directories.

## Error handling

```bash
find / -name "example.txt" 2>/dev/null
```

- `2` represents standard error.
- `>` redirects output.
- `/dev/null` discards the redirected output.

This hides error messages; it does not fix the underlying permission problem.

## Log management commands

| Command | Purpose |
|---|---|
| `head file.log` | Display first 10 lines |
| `head -n 5 file.log` | Display first 5 lines |
| `tail file.log` | Display last 10 lines |
| `tail -n 5 file.log` | Display last 5 lines |
| `tail -f file.log` | Follow new log entries |
| `less file.log` | View a file interactively |

## Practical log exercise

Created and worked with an `application.log` containing entries similar to:

```text
INFO: Application started
INFO: Database is connected
WARN: High memory usage
ERROR: Database connection failed
INFO: Request processed successfully
INFO: New request received
```

Practised:
- Reading the log.
- Searching for warnings and errors.
- Displaying selected lines.
- Monitoring live log updates with `tail -f`.
- Using two terminals to observe log changes.

## Navigating less

| Key | Action |
|---|---|
| `g` | Go to beginning |
| `G` | Go to end |
| `/WARN` | Search for WARN |
| `n` | Next match |
| `N` | Previous match |
| `q` | Quit |

## Key distinction

- `grep` searches file contents.
- `find` searches filesystem entries.
- `tail -f` monitors a file as new content is appended.

---

# 05. Linux File and Directory Permissions

## Objective
Understand how Linux controls access to files and directories.

## Permission types

| Permission | File meaning | Directory meaning |
|---|---|---|
| Read (`r`) | Read file contents | List directory entries |
| Write (`w`) | Modify file contents | Create, delete or rename entries |
| Execute (`x`) | Execute a program | Enter or traverse the directory |

## Permission categories

Linux permissions apply to three categories:

- User/owner (`u`)
- Group (`g`)
- Others (`o`)

Example:

```text
-rwxr-xr--
```

Breakdown:

- `-` indicates a regular file.
- `rwx` represents owner permissions.
- `r-x` represents group permissions.
- `r--` represents others' permissions.

## Symbolic chmod

| Command | Purpose |
|---|---|
| `chmod u+x file` | Add execute permission for owner |
| `chmod g+x file` | Add execute permission for group |
| `chmod g+w file` | Add group write permission |
| `chmod o-r file` | Remove others' read permission |
| `chmod a+x file` | Add execute permission for everyone |

Practised:
- `u`, `g`, `o`, `a`
- `+`, `-`, `=`

## Numeric permissions

| Permission | Value |
|---|---:|
| Read | 4 |
| Write | 2 |
| Execute | 1 |
| No permission | 0 |

Add the values for each category.

| Numeric mode | Permissions |
|---|---|
| `755` | `rwxr-xr-x` |
| `644` | `rw-r--r--` |
| `750` | `rwxr-x---` |
| `640` | `rw-r-----` |
| `700` | `rwx------` |
| `664` | `rw-rw-r--` |

## Commands practised

```bash
chmod 755 script.sh
chmod 644 notes.txt
chmod 750 directory
chmod 640 file.txt
ls -l
ls -la
```

## Practical exercises

- Changed file permissions using symbolic notation.
- Changed permissions using numeric notation.
- Checked the resulting permission strings using `ls -l`.
- Practised identifying owner, group and others permissions.
- Corrected permissions after accidentally removing directory execute permission.

## Important learning

Directory execute permission is required to enter or traverse a directory.

Removing execute permission from a directory can prevent access even if read permission remains.

---

# 06. Ownership and User/Group Management

## Objective
Understand Linux file ownership, groups, users and group membership.

## Ownership commands

| Command | Purpose |
|---|---|
| `chown user file` | Change file owner |
| `chgrp group file` | Change group ownership |
| `chown :group file` | Change group ownership |
| `chown user:group file` | Change owner and group |
| `chown -R user:group dir` | Change ownership recursively |

Used `sudo` when administrative permissions were required.

## User and group commands

| Command | Purpose |
|---|---|
| `whoami` | Show current username |
| `id` | Show current process user and groups |
| `id username` | Show account UID and group membership |
| `groups username` | Show a user's groups |
| `groupadd groupname` | Create a group |
| `getent group groupname` | Look up a group |
| `gpasswd -a USER GROUP` | Add user to a supplementary group |
| `gpasswd -d USER GROUP` | Remove user from a supplementary group |
| `usermod -aG GROUP USER` | Append supplementary group membership |
| `usermod -G GROUP USER` | Replace supplementary group membership |
| `usermod -g GROUP USER` | Change primary group |

## Important distinction: Primary and supplementary groups

- A primary group is the account's main group.
- Supplementary groups provide additional group membership.
- `id` displays the current shell's group information.
- `id username` checks the configured account membership.

Group membership changes may not immediately appear in an already-running shell. A new login session or group refresh may be needed.

## Important command difference

```bash
sudo usermod -aG devops_team jaideepteja
```

The `-aG` option appends a supplementary group while preserving existing supplementary memberships.

Without `-a`, `-G` replaces the supplementary group list.

## Practical exercises

Created and worked with groups including:

- `devops_team`
- `devops_practice`
- `qa_team`

Practised:
- Creating groups.
- Checking group records.
- Adding and removing group memberships.
- Changing primary groups.
- Checking user IDs and group memberships.
- Changing file and directory ownership.
- Recursive ownership changes.

## User administration

Practised creating a test account named `tester1`.

Commands covered:

```bash
sudo adduser tester1
su - tester1
whoami
pwd
exit
```

Also discussed user removal:

```bash
sudo deluser tester1
sudo deluser --remove-home tester1
```

The second command also removes the user's home directory.

## Understanding shared directories

Created a shared directory outside the user's home directory:

```text
/shared/devops
```

Configured it with group ownership and permissions so members of `devops_team` could access it.

Final directory permissions were:

```text
drwxrwsr-x root devops_team /shared/devops
```

Practised:
- Creating shared directories with administrative privileges.
- Changing group ownership.
- Setting directory permissions.
- Testing access as another user.
- Understanding why every parent directory needs execute permission for traversal.

## Important distinction

`ls -l directory` lists the contents of a directory.

`ls -ld directory` displays information about the directory itself.

---

# 07. Umask

## Objective
Understand how Linux determines the default permissions of newly created files and directories.

## Concept

Umask controls which permission bits are removed from the default permissions when new files and directories are created.

Typical starting permissions:

- Regular files: `666`
- Directories: `777`

The umask removes selected permission bits.

## Commands practised

```bash
umask
umask -S
umask 0027
```

- `umask` displays the current mask.
- `umask -S` displays symbolic permissions.
- `umask 0027` changes the current shell's umask.

## Examples

| Umask | New regular file | New directory |
|---|---|---|
| `0022` | `644` | `755` |
| `0027` | `640` | `750` |
| `0007` | `660` | `770` |
| `0002` | `664` | `775` |
| `0077` | `600` | `700` |

These examples assume normal Linux defaults without additional ACL or application-specific permission changes.

## Practical exercise

Created test files and directories and checked their permissions.

```bash
touch umask_test_file.txt
mkdir umask_test_dir

ls -l umask_test_file.txt
ls -ld umask_test_dir
```

Verified that the umask affected the permissions assigned at creation.

Also inspected the shell profile and practised setting a umask in the profile.

---

# 08. Special Permissions

## Objective
Understand SUID, SGID and the sticky bit.

## 8.1 SUID — Set User ID

SUID has numeric value `4`.

When the relevant conditions are met, an executable with SUID runs with the permissions of the executable file's owner.

Example:

```text
-rwsr-xr-x root root /usr/bin/passwd
```

The `s` in the owner's execute position indicates SUID.

### Practical learning

Inspected the `passwd` executable and learned:

- The executable is owned by root.
- Ordinary users can run it.
- SUID allows it to perform privileged password updates.
- `/etc/shadow` stores password hashes and is protected.
- SUID does not automatically make the person running the program root.

Also discussed the security risk of poorly designed privileged executables.

## 8.2 SGID — Set Group ID

SGID has numeric value `2`.

On directories, SGID causes new files and subdirectories to inherit the directory's group ownership.

### Commands practised

```bash
sudo chgrp devops_team shared_devops
chmod g+s shared_devops
```

Alternative numeric mode:

```bash
chmod 2775 shared_devops
```

### Verification

```bash
ls -ld shared_devops
```

Expected permission pattern:

```text
drwxrwsr-x
```

The `s` in the group execute position indicates SGID.

### Practical exercise

Created a shared directory with `devops_team` group ownership.

Created files inside it and verified that their group ownership was inherited.

Example:

```text
-rw-r----- jaideepteja devops_team developer_notes.txt
```

Learned that:

- The file owner remains the user who created it.
- The group is inherited from the SGID directory.
- SGID does not automatically guarantee group-write permissions; file permissions and umask still matter.

### Troubleshooting

Accidentally removed directory execute permission using:

```bash
chmod 660 shared_devops
```

This made the directory inaccessible.

Restored suitable directory permissions and enabled SGID again.

## 8.3 Sticky Bit

Sticky bit has numeric value `1`.

It is commonly used on shared directories such as `/tmp`.

It prevents ordinary users from deleting or renaming files owned by other users within a sticky directory, even when directory permissions otherwise allow those operations.

### Commands practised

```bash
chmod +t directory
chmod -t directory
chmod 1777 directory
```

### Practical exercise

Created a sticky-bit test directory inside `/shared/devops`.

Used:

```bash
chmod 1777 sticky_lab
```

Observed permissions similar to:

```text
drwxrwsrwt
```

The `t` indicates the sticky bit. The `s` was also present because SGID had been inherited from the parent directory.

Created a file and tested deletion using another user.

The other user received:

```text
Operation not permitted
```

This verified that the sticky bit was working.

## Special permissions summary

| Permission | Numeric value | Main purpose |
|---|---:|---|
| SUID | 4 | Executable uses its owner's permissions |
| SGID | 2 | Executable uses its group's permissions; directories inherit group |
| Sticky bit | 1 | Restricts deletion and renaming in shared directories |

---

# 09. Linux Process Management

## Objective
Understand running processes, monitor resource usage and manage processes.

## Programs and processes

- A program is an executable file containing instructions.
- A process is a running instance of a program.

For example, `sleep` is a program. Running `sleep 100` creates a process.

## Foreground processes

Practised:

```bash
sleep 100
```

The terminal waits while the command runs.

Used:

```text
Ctrl + C
```

to interrupt a foreground process.

## Background processes

Practised:

```bash
sleep 100 &
```

The `&` starts the process in the background so the terminal can accept further commands.

## Process inspection

```bash
ps
ps -p PID
ps -o pid,stat,cmd -p PID
```

Important columns:

| Column | Meaning |
|---|---|
| PID | Process ID |
| STAT | Process state |
| CMD | Command |
| PPID | Parent process ID |
| TIME | CPU time used |

## Process termination

```bash
kill PID
```

Sends a normal termination request (SIGTERM).

```bash
kill -9 PID
```

Sends SIGKILL, which forcefully terminates the process.

SIGKILL should not be the first choice because the process cannot perform normal cleanup.

## Process states

| State | Meaning |
|---|---|
| R | Running or ready to run |
| S | Sleeping |
| T | Stopped |
| Z | Zombie |
| D | Uninterruptible sleep |

Practised checking process states using `ps`.

## Job control

Practised:

| Command / Key | Purpose |
|---|---|
| `Ctrl + Z` | Stop foreground job |
| `bg` | Resume stopped job in background |
| `fg` | Resume job in foreground |
| `kill -STOP PID` | Stop a process |
| `kill -CONT PID` | Continue a stopped process |

Understood that `bg` and `fg` manage shell jobs, while STOP and CONT signals operate on processes.

## Live process monitoring with top

Practised:

```bash
top
```

Useful keys:

| Key | Purpose |
|---|---|
| `q` | Quit |
| `P` | Sort by CPU usage |
| `M` | Sort by memory usage |
| `1` | Display individual CPU usage |

Important columns:

| Column | Meaning |
|---|---|
| PID | Process ID |
| USER | Process owner |
| PR | Scheduling priority |
| NI | Nice value |
| VIRT | Virtual memory |
| RES | Physical RAM currently occupied |
| SHR | Shared memory |
| S | Process state |
| %CPU | CPU usage |
| %MEM | Memory usage |
| TIME+ | Cumulative CPU time |

## Practical CPU exercise

Started a CPU-intensive process:

```bash
yes > /dev/null &
```

Observed high CPU usage using `top`.

Terminated the process using:

```bash
kill PID
```

Verified that it had stopped using `ps`.

Learned that high CPU usage is not automatically a fault. It needs investigation before taking action.

## Process parent and child relationships

A parent process can start child processes.

The child process has the parent's PID recorded as its PPID.

Checked the current Bash PID:

```bash
echo $$
```

Observed Bash PID `318`.

Started a background process:

```bash
sleep 100 &
```

Observed sleep PID `2198`.

Verified:

```bash
ps -o pid,ppid,stat,cmd -C sleep
```

Observed the relationship:

```text
PID   PPID   STAT   CMD
2198  318    S      sleep 100
```

This confirmed that Bash was the parent and sleep was its child.

Started additional sleep processes and inspected their PPIDs.

## Process tree

Practised:

```bash
pstree -p $$
```

Observed a process tree similar to:

```text
bash(318)
 ├─pstree(2264)
 └─sleep(2230)
```

Learned how a parent process can have multiple child processes.

## Orphan processes — In progress

An orphan process is a process that continues running after its parent terminates.

Linux reassigns the orphan to an appropriate system process, typically PID 1 or a subreaper.

The practical exercise to create and verify an orphan process is still pending verification.

---

# 10. Overall Linux Learning Outcomes

Through this training, I practised:

- Navigating the Linux filesystem.
- Managing files and directories.
- Searching files and their contents.
- Reading and monitoring application logs.
- Understanding Linux file and directory permissions.
- Changing permissions using symbolic and numeric modes.
- Managing ownership and group permissions.
- Creating users and groups.
- Managing primary and supplementary group memberships.
- Understanding umask and default permissions.
- Configuring shared directories using SGID.
- Protecting shared directories using the sticky bit.
- Understanding SUID and privileged executables.
- Starting, inspecting, stopping and terminating processes.
- Monitoring CPU and memory usage.
- Understanding parent and child processes.

## Current Progress

**Completed:** Linux fundamentals, filesystem management, permissions, ownership, user/group administration, umask and special permissions.

**In progress:** Process management, particularly orphan-process verification and remaining process concepts.

**Next Linux areas:** Service management, networking, package/system administration and shell scripting.

---

*This journal records practical learning and exercises completed during my DevOps training. Topics marked in progress are not claimed as completed.*
