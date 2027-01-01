# Linux CLI Basics

## Overview
The Linux command-line interface (CLI) lets users control a Linux system by entering text commands in a terminal. It is widely used in system administration, cybersecurity, incident investigation, and security tooling.

## Filesystem Navigation

| Command | Purpose |
|---|---|
| `pwd` | Print the current working directory. |
| `ls` | List files and directories. |
| `ls -l` | Show detailed file information, including permissions, ownership, size, and modification time. |
| `ls -al` | Include hidden files (names beginning with a dot). |
| `cd <directory>` | Change to a directory. |
| `cd ..` | Move to the parent directory. |
| `find <path> -name <filename>` | Search for a file by name under a starting path. |
| `cat <file>` | Display a file's contents. |

### Useful path concepts
- `~` represents the current user's home directory.
- `.` represents the current directory.
- `..` represents the parent directory.
- Hidden files and directories usually begin with `.`; `ls -a` displays them.

### Example: Find and read a file
```bash
pwd
ls -al
find ~ -name mission_brief.txt
cd /home/ubuntu/Documents/.research/archive
cat mission_brief.txt
```

Use the actual path returned by `find` in a lab rather than assuming the example path.

## Basic System Investigation

| Command | Purpose |
|---|---|
| `whoami` | Print the current username. |
| `uname -a` | Display kernel and system architecture details. |
| `df -h` | Show filesystem disk usage in human-readable units. |
| `cat /etc/os-release` | Display Linux distribution and version information. |

### Understanding command output
- `whoami`: identifies the account running the current shell.
- `uname -a`: includes the kernel name, hostname, kernel release, and architecture details.
- `df -h`: reports filesystem size, used space, available space, and percentage used. Check the main filesystem mount (often `/`) when asked about system disk space.
- `/etc/os-release`: contains distribution details such as `PRETTY_NAME`, `VERSION_ID`, and `ID`.

## Lab Answers

### Navigation Mission
- Full path to `mission_brief.txt`: `/home/ubuntu/Documents/.research/archive/mission_brief.txt`
- File flag: `MISSION-FOUND`

### System Investigation
- Username: `ubuntu`
- Kernel version: `6.14.0-1018-aws`
- Free disk space reported: `58G`
- Message in `day1_report.txt`: `END-OF-DAY1`

## Key Takeaways
1. Use `pwd` and `ls` to orient yourself before navigating.
2. Use `find` to locate files, including those inside hidden directories.
3. Use `cat` to inspect text files.
4. Use `whoami`, `uname -a`, `df -h`, and `/etc/os-release` for a quick system inventory.
5. Read command output carefully; paths, permissions, ownership, and mount points provide useful context.

## Practice Checklist
- [ ] Print the current directory.
- [ ] List normal and hidden files.
- [ ] Navigate into a directory and return to its parent.
- [ ] Find a named file from the home directory.
- [ ] Read the file contents.
- [ ] Identify the current user.
- [ ] Check the kernel version and architecture.
- [ ] Check available disk space.
- [ ] Identify the Linux distribution.

*Notes based on the TryHackMe room “Linux CLI Basics” (Pre Security — Operating Systems Basics).*
