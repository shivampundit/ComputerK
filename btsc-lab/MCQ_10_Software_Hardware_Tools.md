# 🖥️ MCQ Practice — Subject 10: Software & Hardware Tools
### Lab Assistant (CSE/IT/CA) Competitive Exam
> **60 Questions | All Topics Covered | With Detailed Explanations**

---

**Q1.** In Microsoft Word, which keyboard shortcut opens the Find and Replace dialog?

- A) Ctrl+F
- B) Ctrl+H
- C) Ctrl+G
- D) Ctrl+R

**Answer: B**
**Explanation:** MS Word shortcuts: `Ctrl+H` = Find and Replace. `Ctrl+F` = Find (search only). `Ctrl+G` = Go To (jump to page/section). `Ctrl+B` = Bold, `Ctrl+I` = Italic, `Ctrl+U` = Underline. `Ctrl+Z` = Undo, `Ctrl+Y` = Redo. `Ctrl+S` = Save. `Ctrl+P` = Print. `Ctrl+A` = Select All. `Ctrl+C/X/V` = Copy/Cut/Paste. `F7` = Spell Check.

---

**Q2.** In MS Word, what does pressing `Ctrl+Enter` do?

- A) Save the document
- B) Insert a page break
- C) Create a new paragraph
- D) Open print preview

**Answer: B**
**Explanation:** `Ctrl+Enter` inserts a manual page break in MS Word. The cursor moves to the beginning of the next page. Regular `Enter` creates a new paragraph (with spacing). `Shift+Enter` creates a line break (new line without paragraph spacing). `Ctrl+Enter` is useful to force content onto a new page regardless of content length.

---

**Q3.** In Excel, which formula calculates the average of cells A1 to A10?

- A) `=AVG(A1:A10)`
- B) `=AVERAGE(A1:A10)`
- C) `=MEAN(A1:A10)`
- D) `=SUM(A1:A10)/10`

**Answer: B**
**Explanation:** Excel functions: `=AVERAGE(A1:A10)` — arithmetic mean. `=SUM(A1:A10)` — sum. `=COUNT(A1:A10)` — count numbers. `=COUNTA()` — count non-empty cells. `=MAX()/MIN()` — maximum/minimum. `=IF(condition, true_val, false_val)` — conditional. `=VLOOKUP(lookup_value, table_array, col_index, range_lookup)` — vertical lookup.

---

**Q4.** In Excel, what does pressing `F4` do when editing a formula?

- A) Formats the cell
- B) Toggles cell reference between relative (A1), absolute ($A$1), and mixed ($A1, A$1)
- C) Opens formula palette
- D) Runs macro

**Answer: B**
**Explanation:** `F4` in Excel formula bar: Cycles through reference types. `A1` (relative — changes when copied), `$A$1` (absolute — stays fixed), `$A1` (column absolute, row relative), `A$1` (row absolute, column relative). Press F4 repeatedly to cycle. Absolute references essential for formulas like VLOOKUP table arrays that shouldn't shift when copied.

---

**Q5.** In Excel, `=IF(B2>90, "A", "B")` means:

- A) If B2 is greater than 90, show grade A; otherwise show grade B
- B) If A is greater than 90, show B2
- C) Sum B2 and 90, compare to A
- D) If B2 is 90, show A and B

**Answer: A**
**Explanation:** Excel `IF` function: `=IF(logical_test, value_if_true, value_if_false)`. If B2 > 90 → display "A". Otherwise → display "B". Nested IF: `=IF(B2>90,"A",IF(B2>80,"B","C"))` for multiple grades. IFS function (Excel 2016+): `=IFS(B2>90,"A", B2>80,"B", TRUE,"C")` is cleaner for multiple conditions.

---

**Q6.** In Excel, what does `Alt+=` keyboard shortcut do?

- A) Insert absolute reference
- B) Insert AutoSum formula (SUM) for selected range
- C) Open formula editor
- D) Calculate the spreadsheet

**Answer: B**
**Explanation:** `Alt+=` (AutoSum): Inserts `=SUM()` function automatically, selecting adjacent range. Excel guesses the range — press Enter to accept. Works for column of numbers below or row of numbers to the left. Equivalent to clicking Σ (Sigma) in the toolbar. One of the most used Excel shortcuts for quickly totaling data.

---

**Q7.** What is a PivotTable in Microsoft Excel?

- A) A type of chart that rotates
- B) A data analysis tool that summarizes, counts, and reorganizes large data sets interactively
- C) A table that automatically updates from external data
- D) A table with merged cells

**Answer: B**
**Explanation:** PivotTable: Powerful interactive tool to summarize, analyze, and explore data. Drag fields to Rows, Columns, Values, Filters areas to reshape data dynamically. Automatically generates totals/subtotals. Used for: sales analysis by region/product, frequency counts, trend analysis. Doesn't modify original data. Pivot Chart = chart linked to PivotTable.

---

**Q8.** In MS PowerPoint, which key starts a slideshow from the beginning?

- A) F1
- B) F5
- C) F7
- D) Ctrl+P

**Answer: B**
**Explanation:** PowerPoint presentation shortcuts: `F5` = Start slideshow from beginning. `Shift+F5` = Start from current slide. `Esc` = End slideshow. `B` = Black screen (pause). `W` = White screen. `Ctrl+M` = New slide. `Ctrl+D` = Duplicate slide. During presentation: Arrow keys/Space/Click = next slide. `N` or `P` = next/previous slide.

---

**Q9.** In PowerPoint, what is a "Slide Master"?

- A) The first slide in a presentation
- B) A top-level slide controlling the design and layout of all slides in a presentation
- C) The master slide for printing
- D) A template for creating slides

**Answer: B**
**Explanation:** Slide Master: Edit the Slide Master (View → Slide Master) to apply consistent design to ALL slides — fonts, colors, background, logo placement. Changes to Slide Master propagate to all slides automatically. Layout Masters control specific slide layouts (Title Slide, Title+Content, etc.). Crucial for maintaining brand consistency without manually editing each slide.

---

**Q10.** In Windows Command Prompt, which command displays current IP address configuration?

- A) `ping`
- B) `netstat`
- C) `ipconfig`
- D) `ifconfig`

**Answer: C**
**Explanation:** Windows network commands: `ipconfig` = displays IP configuration (IP address, subnet mask, default gateway). `ipconfig /all` = detailed info including MAC, DNS. `ipconfig /release` + `/renew` = release/renew DHCP lease. `ipconfig /flushdns` = flush DNS cache. Linux/macOS equivalent: `ifconfig` (older) or `ip addr show` (modern).

---

**Q11.** What does the `ping` command test?

- A) Network speed
- B) Network connectivity to a host and round-trip time
- C) Open ports on a host
- D) DNS resolution only

**Answer: B**
**Explanation:** `ping hostname/IP`: Sends ICMP Echo Request packets and measures response time. Tests: Host reachability, round-trip time (latency), packet loss. `ping -t` (Windows) = continuous ping. `ping -c 4` (Linux) = 4 packets. Can fail even if host is up if ICMP is blocked by firewall. `ping 127.0.0.1` tests local network stack.

---

**Q12.** The `tracert` command in Windows (traceroute in Linux) shows:

- A) Track routing table changes
- B) Path (list of hops/routers) packets take to reach a destination
- C) Tracert is for tracing user activity
- D) List all network traces saved

**Answer: B**
**Explanation:** `tracert destination` (Windows) / `traceroute` (Linux/macOS): Shows each router (hop) the packet passes through, along with IP, hostname, and round-trip time per hop. Uses incrementing TTL values — each router returns ICMP "TTL exceeded." Used to diagnose: where packets are dropped or delayed, routing issues.

---

**Q13.** Which Windows command checks file system integrity and repairs errors?

- A) `defrag`
- B) `chkdsk`
- C) `sfc`
- D) `diskpart`

**Answer: B**
**Explanation:** `chkdsk C: /f /r`: Check disk — scans file system, fixes errors (`/f`), locates bad sectors and recovers data (`/r`). Requires restart for active drives. `sfc /scannow`: System File Checker — scans and repairs corrupted Windows system files. `defrag`: Defragments hard drive (HDD). `diskpart`: Disk partitioning utility.

---

**Q14.** What does `netstat -an` display?

- A) Network adapter statistics
- B) All active network connections and listening ports with IP addresses and port numbers (numeric)
- C) Network startup configuration
- D) DNS settings

**Answer: B**
**Explanation:** `netstat` (network statistics): `-a` = all connections (including listening). `-n` = numeric (no hostname lookup — faster). `-p` = show process using the connection. `-r` = routing table. Common use: Find what's listening on what port, check for unexpected outbound connections. `netstat -an | find ":80"` — check if something listens on port 80.

---

**Q15.** In Linux, which command lists files in the current directory?

- A) `dir`
- B) `list`
- C) `ls`
- D) `show`

**Answer: C**
**Explanation:** Linux/Unix commands: `ls` = list directory contents. `ls -l` = long listing (permissions, owner, size, date). `ls -a` = include hidden files (dotfiles). `ls -la` = both. `ls -lh` = human-readable file sizes. On Windows CMD: `dir`. Linux directory listing shows: permissions, links, owner, group, size, date, filename.

---

**Q16.** In Linux, what does `chmod 755 file.sh` mean?

- A) Change mode — give file 755 KB size
- B) Set permissions: owner=rwx(7), group=rx(5), others=rx(5)
- C) Change mode to compressed format 755
- D) Move file to directory 755

**Answer: B**
**Explanation:** `chmod` (change mode) sets permissions: r=4, w=2, x=1. 7=4+2+1(rwx), 5=4+1(r-x), 5=4+1(r-x). `chmod 755 file.sh` → Owner: read+write+execute, Group: read+execute, Others: read+execute. `chmod 644 file` = Owner: rw, Group: r, Others: r (typical for regular files). `chmod +x` = add execute permission for all.

---

**Q17.** In Linux, which command displays currently running processes?

- A) `ps`
- B) `ls`
- C) `proc`
- D) `run`

**Answer: A**
**Explanation:** Linux process commands: `ps aux` = all running processes (user, PID, %CPU, %MEM, command). `top` = interactive real-time process monitor (like Windows Task Manager). `htop` = enhanced top (if installed). `kill PID` = terminate process. `kill -9 PID` = force kill. `pgrep processname` = find PID by name. `pkill processname` = kill by name.

---

**Q18.** In Linux, the `grep` command is used to:

- A) Get regular expressions
- B) Search text patterns in files or command output
- C) Group files by regular expression
- D) Generate reports for files

**Answer: B**
**Explanation:** `grep "pattern" file` — searches for lines matching a pattern. Common options: `-i` (case-insensitive), `-r` (recursive search in directories), `-n` (show line numbers), `-v` (invert — lines NOT matching), `-c` (count matching lines). Pipeline: `ps aux | grep python` — find running Python processes. `grep -rn "TODO" ./src` — find all TODOs in source.

---

**Q19.** In Linux, `chmod` changes file _____, while `chown` changes file _____.

- A) Date; size
- B) Permissions; owner (user/group)
- C) Location; name
- D) Name; permissions

**Answer: B**
**Explanation:** `chmod` (change mode) = file permissions (rwx for owner/group/others). `chown` (change owner) = file ownership: `chown user:group file`. `chgrp` = change group only. `ls -l` shows: `-rwxr-xr-x 1 alice developers 1234 Jan 1 script.sh` — permissions, links, owner (alice), group (developers), size, date.

---

**Q20.** Which Linux directory stores configuration files?

- A) `/home`
- B) `/etc`
- C) `/var`
- D) `/bin`

**Answer: B**
**Explanation:** Linux directory structure: `/etc` (configuration files — nginx.conf, passwd, hosts, fstab), `/home` (user home directories), `/var` (variable data — logs, databases, spool), `/bin` (essential user binaries — ls, cp, cat), `/sbin` (system binaries — root), `/usr` (user programs), `/tmp` (temporary files), `/dev` (device files), `/proc` (process info virtual filesystem).

---

**Q21.** What does `sudo` mean in Linux?

- A) Super user do — execute command with superuser (root) privileges
- B) Switch user directory
- C) Suppress output
- D) System update and do

**Answer: A**
**Explanation:** `sudo` (superuser do): Allows permitted users to run commands as root (or another user). `sudo apt install nginx` — install with root privileges. `sudo su` — switch to root shell. More secure than logging in as root. Access controlled by `/etc/sudoers` file. Logs all sudo commands for auditing. `su username` switches to another user.

---

**Q22.** In Linux shell scripting, what is the shebang line?

- A) A comment line starting with `#!`
- B) `#!/bin/bash` — first line specifying the interpreter to use to run the script
- C) A line that imports shell libraries
- D) The variable declaration line

**Answer: B**
**Explanation:** Shebang (`#!/bin/bash`): First line of a shell script, tells the OS which interpreter to use. `#!/bin/bash` = run with Bash. `#!/usr/bin/env python3` = run with Python 3. `#!/bin/sh` = POSIX shell. Without shebang, interpreter depends on context. Make executable: `chmod +x script.sh`, then run: `./script.sh`.

---

**Q23.** In shell scripting (Bash), how do you declare a variable?

- A) `var x = 5`
- B) `int x = 5`
- C) `x=5` (no spaces around =)
- D) `$x = 5`

**Answer: C**
**Explanation:** Bash variable assignment: `x=5` — no spaces around `=`. Access: `$x` or `${x}`. String: `name="Alice"`. `echo $name` prints value. `readonly x=5` — constant. `unset x` — delete variable. Script arguments: `$1`, `$2`... `$0` = script name, `$#` = count, `$@` = all args, `$?` = last exit code, `$$` = current PID.

---

**Q24.** In Bash scripting, a `for` loop syntax is:

- A) `for i = 1 to 10 do ... done`
- B) `for i in 1 2 3; do echo $i; done`
- C) `for (i=0; i<10; i++) { ... }`
- D) `loop for i in range(10):`

**Answer: B**
**Explanation:** Bash `for` loop: `for var in list; do commands; done`. `for i in 1 2 3 4 5; do echo $i; done`. `for i in $(seq 1 10); do ...; done`. `for file in *.txt; do process "$file"; done`. C-style: `for ((i=0; i<10; i++)); do ...; done`. `while` loop: `while [ condition ]; do ...; done`. `until` loop: opposite of while.

---

**Q25.** In a Windows Batch file, `@ECHO OFF` at the beginning:

- A) Turns off the computer echo
- B) Prevents commands from being displayed (echoed) in the terminal as they execute
- C) Disables error messages
- D) Disables the ECHO command

**Answer: B**
**Explanation:** `@ECHO OFF`: `@` = don't echo this line itself. `ECHO OFF` = don't display subsequent commands. Without it, every command shows in the console before running. `ECHO ON` re-enables. Batch file variables: `SET var=value`, access with `%var%`. `PAUSE` = wait for keypress. `REM` = comment. `IF %1==yes GOTO label`. `%ERRORLEVEL%` = last exit code.

---

**Q26.** What is BIOS?

- A) Basic Input Output Software
- B) Basic Input Output System — firmware that initializes hardware and loads the OS bootloader
- C) Binary Input Operating System
- D) Built-In Operating System

**Answer: B**
**Explanation:** BIOS (Basic Input Output System): Firmware stored in ROM/flash chip on motherboard. Executed first when computer powers on. Functions: POST (Power-On Self-Test — checks hardware), hardware initialization, locates and loads the OS bootloader from storage. BIOS setup: F2/Delete key to enter. Settings: Boot order, clock, hardware config.

---

**Q27.** What is the difference between BIOS and UEFI?

- A) BIOS is for Windows; UEFI is for Linux
- B) UEFI is newer firmware replacing BIOS with GUI interface, faster boot, Secure Boot, GPT support, drives >2TB
- C) UEFI is software; BIOS is hardware
- D) BIOS supports more hardware than UEFI

**Answer: B**
**Explanation:** UEFI (Unified Extensible Firmware Interface): Modern replacement for BIOS. Advantages: GUI interface, mouse support, faster boot (parallel initialization), Secure Boot (prevent unsigned OS), supports GPT partitions (drives >2TB, >4 partitions), 64-bit mode, network pre-boot. BIOS limitations: MBR only (2TB max, 4 primary partitions max), 16-bit.

---

**Q28.** What is POST (in context of computer hardware)?

- A) Power-On Self-Test — diagnostics run by BIOS/UEFI at startup to verify hardware
- B) Power Output System Test
- C) Physical Operating System Test
- D) POST request in HTTP

**Answer: A**
**Explanation:** POST (Power-On Self-Test): Diagnostic process run by BIOS/UEFI immediately when computer powers on. Tests: CPU, RAM, video card, keyboard, storage. If hardware fails: Beep codes (different codes for different failures) or error messages. POST passes → BIOS loads bootloader from storage → OS starts. No POST = hardware failure.

---

**Q29.** What does BSOD (Blue Screen of Death) indicate?

- A) Blue screen theme preference
- B) Fatal Windows system error causing the OS to halt to prevent further damage
- C) Network connection lost
- D) RAM upgrade required

**Answer: B**
**Explanation:** BSOD (Blue Screen of Death): Windows critical system error (kernel panic). Causes: Faulty hardware (RAM, HDD), driver issues, corrupted system files, overheating. Displays error code (STOP code) and sometimes a module name. Actions: Note the error code, run memory diagnostics, check event log, update/rollback drivers, run sfc /scannow, check disk.

---

**Q30.** What is the difference between MBR and GPT partitioning?

- A) MBR is newer; GPT is older
- B) MBR (older): max 4 primary partitions, 2TB max. GPT (newer): up to 128 partitions, 9.4ZB max, required for UEFI Secure Boot
- C) GPT only works on SSDs; MBR only on HDDs
- D) Both are identical in modern systems

**Answer: B**
**Explanation:** MBR (Master Boot Record): Older partition scheme. Limitations: Max 2TB per disk, max 4 primary partitions (or 3 + 1 extended with logical drives). Used with legacy BIOS. GPT (GUID Partition Table): Modern scheme, used with UEFI. Supports up to 128 partitions (Windows), drives up to 9.4 ZB, redundant partition table stored at beginning AND end for recovery.

---

**Q31.** In Linux, what does `find / -name "*.log"` do?

- A) Find log files only in home directory
- B) Search the entire filesystem (`/`) for files ending in `.log`
- C) Find files larger than log size
- D) Open all log files

**Answer: B**
**Explanation:** `find path options`: Powerful file search. `find / -name "*.log"` — search from root, by name pattern. `find . -type f -name "*.txt"` — find files (not directories). `find /var/log -mtime -7` — modified in last 7 days. `find . -size +100M` — files larger than 100MB. `find . -type d` — directories only. `find . -name "file" -exec rm {} \;` — delete found files.

---

**Q32.** What does `top` command show in Linux?

- A) Files at the top of directory listing
- B) Real-time display of system processes, CPU/memory usage, load average
- C) Top 10 largest files
- D) Network top bandwidth users

**Answer: B**
**Explanation:** `top`: Real-time system monitor. Shows: load average (1, 5, 15 min averages), CPU usage (us, sy, id, wa), memory/swap usage, per-process: PID, USER, %CPU, %MEM, command. Press `q` to quit, `k` to kill a process, `M` sort by memory, `P` sort by CPU. `htop` is an enhanced, more user-friendly alternative.

---

**Q33.** What does `kill -9 PID` do in Linux?

- A) Kill 9 processes simultaneously
- B) Force-terminate a process (SIGKILL) immediately with no cleanup
- C) Kill process slowly over 9 seconds
- D) Reduce process priority by 9

**Answer: B**
**Explanation:** Linux signals: `kill PID` or `kill -15 PID` = SIGTERM (polite — process can cleanup). `kill -9 PID` = SIGKILL (force kill — OS immediately terminates, no cleanup). Use SIGTERM first; SIGKILL only if process doesn't respond. `killall processname` = kill all processes with that name. `kill -HUP PID` = SIGHUP (reload configuration).

---

**Q34.** In Linux, what is a "pipe" (`|`) used for?

- A) Create a pipeline for data storage
- B) Send the output of one command as the input to the next command
- C) Separate multiple commands on one line
- D) Redirect output to a file

**Answer: B**
**Explanation:** Pipe `|`: Connects stdout of one command to stdin of the next. `ps aux | grep nginx` — list processes, then filter for "nginx". `cat file.txt | sort | uniq | wc -l` — sort, deduplicate, count unique lines. `>` redirects to file (overwrite). `>>` appends to file. `<` redirects file to stdin. `2>` redirects stderr.

---

**Q35.** In Windows, `Task Manager` can be opened with:

- A) Ctrl+Alt+Delete (then select Task Manager)
- B) Ctrl+Shift+Esc (directly opens Task Manager)
- C) Right-click taskbar → Task Manager
- D) All of the above

**Answer: D**
**Explanation:** Task Manager access: `Ctrl+Shift+Esc` (fastest, direct). `Ctrl+Alt+Delete` → Task Manager (via Windows Security screen). Right-click taskbar → Task Manager. `taskmgr` in Run dialog. Shows: running apps/processes, CPU/RAM/disk/network usage, startup programs, performance graphs. Windows equivalent of Linux `top`.

---

**Q36.** What is the Windows `%PATH%` environment variable?

- A) The current directory path
- B) List of directories that Windows searches to find executable files when commands are typed
- C) Path to the Windows installation directory
- D) Password storage path

**Answer: B**
**Explanation:** PATH environment variable: Semicolon-separated list of directories. When you type `python` in CMD, Windows searches PATH directories for `python.exe`. If not found → "not recognized as internal command." View: `echo %PATH%` (Windows) or `echo $PATH` (Linux). Edit: System Properties → Environment Variables. Adding to PATH makes programs available from any directory.

---

**Q37.** What is the difference between an HDD and SSD?

- A) HDD is larger in physical size; SSD is smaller only
- B) HDD uses magnetic platters (slower, cheaper per GB); SSD uses flash memory (faster, more expensive per GB, no moving parts)
- C) SSD is for OS storage only; HDD for user data
- D) Both use the same technology with different firmware

**Answer: B**
**Explanation:** HDD (Hard Disk Drive): Mechanical — rotating magnetic platters + read/write heads. Slower (seek time), fragmentation degrades performance, noise, vibration sensitive. SSD (Solid State Drive): Flash memory chips, no moving parts. 5-10x faster (read/write speeds), silent, shock-resistant, lighter. More expensive per GB. NVMe SSDs (PCIe) are even faster than SATA SSDs.

---

**Q38.** What does RAM stand for and what is its role?

- A) Random Access Memory — temporary, fast storage for currently running programs and data
- B) Read Access Memory — stores read-only data
- C) Random Allocation Memory — allocates memory to processes
- D) Remote Access Module — allows remote computer access

**Answer: A**
**Explanation:** RAM (Random Access Memory): Volatile (data lost when power off), fast temporary storage for currently active programs and data. CPU reads/writes from RAM much faster than storage (SSD/HDD). More RAM = can run more applications simultaneously without swapping to disk (paging). Types: DDR4, DDR5. Not permanent storage (use SSD/HDD for that).

---

**Q39.** What is an Inkjet printer?

- A) A printer that uses ink cartridges to spray tiny droplets of liquid ink onto paper
- B) A printer that uses heat to melt toner powder onto paper
- C) A printer that uses impact to press ink ribbon onto paper
- D) A printer that uses UV laser to cure ink

**Answer: A**
**Explanation:** Printer types: **Inkjet**: Sprays tiny ink droplets. Good for photos, color. Slower, ink expensive per page. **Laser**: Uses static electricity and heat (fuser) to bond toner powder. Fast, cheap per page for text. Better for high-volume. **Thermal**: Heat-sensitive paper, no ink cartridge. Used in receipt/barcode printers. **Dot matrix/Impact**: Physical pins hit ribbon, multipart forms.

---

**Q40.** What is the "print spooler" in Windows?

- A) A printer cable connecting to the computer
- B) Windows service that manages print jobs — queues, processes, and sends them to the printer
- C) A program for printing spooled (rolled) paper
- D) An old printing technology replaced by wireless printing

**Answer: B**
**Explanation:** Print Spooler: Windows service (`spoolsv.exe`) that manages print jobs. Accepts jobs from applications, stores in queue (spool), sends to printer in order. If spooler crashes: `services.msc` → Print Spooler → Restart, or `net stop spooler` / `net start spooler`. Spool files: `C:\Windows\System32\spool\PRINTERS`. Corrupted spool files cause printing issues.

---

**Q41.** In Linux, what does `df -h` command show?

- A) Disk file details in hexadecimal
- B) Disk space usage of filesystems in human-readable format
- C) Directory files and their hashes
- D) Default font settings

**Answer: B**
**Explanation:** `df` (disk free): Shows disk space usage for mounted filesystems. `-h` = human-readable (KB/MB/GB). Shows: Filesystem, Size, Used, Available, Use%, Mounted on. `du -sh *` = disk usage of current directory contents. `du -sh /var/log` = size of /var/log directory. `df -h /` = space on root filesystem.

---

**Q42.** What is a "full backup" in terms of backup strategies?

- A) Backup that includes only changed files
- B) Complete copy of all selected data
- C) Backup that uses full compression
- D) Backup of all system files except user data

**Answer: B**
**Explanation:** Backup types: **Full**: Complete copy of all data. Slowest to create, fastest to restore (single set). **Incremental**: Only data changed since LAST backup (full or incremental). Fast to create, slowest to restore (need full + all incrementals). **Differential**: Only data changed since LAST FULL backup. Medium speed both ways. **3-2-1 Rule**: 3 copies, 2 media types, 1 offsite.

---

**Q43.** The 3-2-1 backup rule states:

- A) Back up every 3 days, 2 full backups, 1 weekly archive
- B) Keep 3 copies of data on 2 different media types with 1 copy offsite
- C) 3 backup programs, 2 locations, 1 restore test per month
- D) 3 incremental, 2 differential, 1 full backup per week

**Answer: B**
**Explanation:** 3-2-1 backup strategy: **3** copies of data (original + 2 backups). **2** different storage media (e.g., external HDD + cloud). **1** copy offsite (off-premises, protects against fire, theft, natural disaster). Widely recommended by security professionals. Modern variant: 3-2-1-1-0 (1 copy offline/immutable + 0 errors verified).

---

**Q44.** What does `nslookup` command do?

- A) Test network speed
- B) Query DNS to resolve hostnames to IP addresses or IP to hostnames
- C) Check network link status
- D) List all network shares

**Answer: B**
**Explanation:** `nslookup hostname`: Queries DNS server. Returns: hostname → IP address (forward lookup) or IP → hostname (reverse lookup). Can specify DNS server: `nslookup google.com 8.8.8.8`. Find mail servers: `nslookup -type=MX gmail.com`. Interactive mode: Type `nslookup`, then queries. Useful for troubleshooting DNS issues.

---

**Q45.** What does `tasklist` command show in Windows?

- A) List of scheduled tasks
- B) List of all running processes with their PID, memory usage, and status
- C) List of installed applications
- D) List of startup programs

**Answer: B**
**Explanation:** `tasklist`: Shows all running processes (like Task Manager from command line). Columns: Image Name, PID, Session, Mem Usage. `tasklist | findstr "notepad"` — find specific process. `taskkill /PID 1234 /F` — force-terminate process. `taskkill /IM notepad.exe /F` — kill by name. Linux equivalent: `ps aux` and `kill PID`.

---

**Q46.** What is the function of the `sfc /scannow` command in Windows?

- A) Scan firewall configuration
- B) System File Checker — scans and repairs corrupted Windows protected system files
- C) Scan for viruses
- D) Show file count

**Answer: B**
**Explanation:** `sfc /scannow` (System File Checker): Runs as Administrator. Scans all protected Windows system files. If corrupted/missing: Replaces from cached copy in `C:\Windows\System32\dllcache` or Windows installation. Results logged in `C:\Windows\Logs\CBS\CBS.log`. Use after malware removal, system crashes, or missing DLL errors.

---

**Q47.** In MS Excel, `VLOOKUP(lookup_value, table_array, col_index, range_lookup)` — what does `FALSE` in range_lookup mean?

- A) Approximate match
- B) Exact match
- C) Disable lookup
- D) Search from right to left

**Answer: B**
**Explanation:** VLOOKUP range_lookup: `FALSE` (or 0) = EXACT match. `TRUE` (or 1) = APPROXIMATE match (requires sorted data, finds largest value ≤ lookup). Best practice: Almost always use `FALSE` for exact match to avoid wrong results. VLOOKUP searches leftmost column of table_array for lookup_value, returns value from col_index column.

---

**Q48.** In Linux, `&&` between two commands means:

- A) Run both commands simultaneously
- B) Run the second command only if the first command succeeded (exit code 0)
- C) Combine both commands into one
- D) Alternative for pipe operator

**Answer: B**
**Explanation:** Linux command chaining: `cmd1 && cmd2` = run cmd2 only if cmd1 succeeds (exit code 0). `cmd1 || cmd2` = run cmd2 only if cmd1 fails. `cmd1 ; cmd2` = run cmd2 regardless of cmd1 result. Example: `make && make install` — only install if build succeeded. `mkdir mydir && cd mydir` — only cd if mkdir succeeded.

---

**Q49.** What is a network share in Windows?

- A) Sharing network passwords
- B) A folder/resource on one computer made accessible to other computers on the network
- C) Sharing bandwidth with other devices
- D) A shared internet connection

**Answer: B**
**Explanation:** Network share: Folder (or printer/device) on a computer made accessible to other network users. Access via: `\\ComputerName\ShareName`. Windows: Right-click folder → Properties → Sharing tab. `net share ShareName=C:\path` command. UNC path format. Permissions control who can read/write. SMB (Server Message Block) protocol handles Windows file sharing.

---

**Q50.** Which keyboard shortcut opens the Run dialog in Windows?

- A) Ctrl+R
- B) Win+R
- C) Alt+R
- D) Ctrl+Alt+R

**Answer: B**
**Explanation:** `Win+R` opens Run dialog — type commands to launch programs quickly. Common Run commands: `cmd` (Command Prompt), `calc` (Calculator), `notepad`, `mspaint`, `regedit` (Registry Editor), `msconfig` (System Configuration), `services.msc`, `devmgmt.msc` (Device Manager), `eventvwr.msc` (Event Viewer), `gpedit.msc` (Group Policy Editor).

---

**Q51.** What is overheating in computers and what are its symptoms?

- A) When CPU temperature exceeds recommended thresholds, causing slowdowns, crashes, or hardware damage
- B) When a computer runs too many programs
- C) When internet bandwidth overheats the network
- D) When battery overcharges

**Answer: A**
**Explanation:** Overheating: CPU/GPU temperatures exceed safe thresholds (usually 90°C+ for CPU). Causes: Dust-clogged fans/vents, poor thermal paste, high ambient temp, inadequate cooling. Symptoms: Sudden shutdowns, BSOD, performance throttling (thermal throttling — CPU reduces speed to cool down), fan noise, system sluggishness. Solutions: Clean dust, reapply thermal paste, improve airflow.

---

**Q52.** In Excel, what does `=COUNTIF(A1:A10, ">50")` do?

- A) Count cells in A1:A10 that contain the text ">50"
- B) Count cells in A1:A10 with values greater than 50
- C) Count all 50 values in the range
- D) Count cells greater than A50

**Answer: B**
**Explanation:** `COUNTIF(range, criteria)`: Counts cells in range meeting the criteria. `=COUNTIF(A1:A10, ">50")` = count cells with value > 50. `=COUNTIF(A1:A10, "Apple")` = count cells containing "Apple". `=COUNTIF(A1:A10, A2)` = count cells equal to A2 value. `COUNTIFS` handles multiple criteria. `SUMIF` sums instead of counts.

---

**Q53.** What does `Alt+F4` do in Windows?

- A) Open File menu
- B) Close the currently active application/window
- C) Switch between open applications
- D) Force restart Windows

**Answer: B**
**Explanation:** `Alt+F4`: Close the active application window. If all windows are closed or desktop is active, prompts to shut down/restart/sign out. `Win+D` = show desktop. `Alt+Tab` = switch between apps. `Win+Tab` = Task View. `Ctrl+W` = close current tab (in browsers/Office). `Ctrl+Alt+Delete` = security options/Task Manager.

---

**Q54.** In Linux, `cat filename` does what?

- A) Catalog all files in directory
- B) Display (concatenate) contents of a file to stdout
- C) Copy a file
- D) Create and edit a file

**Answer: B**
**Explanation:** `cat` (concatenate): Displays file contents. `cat file.txt` — display file. `cat file1.txt file2.txt > combined.txt` — concatenate two files. `cat -n file.txt` — show line numbers. For large files: `less file.txt` (paginated navigation), `more file.txt` (forward only), `head -20 file.txt` (first 20 lines), `tail -20 file.txt` (last 20 lines), `tail -f` (follow live log files).

---

**Q55.** What does the Windows Registry store?

- A) List of registered users
- B) Hierarchical database storing configuration settings for Windows OS, hardware, and applications
- C) Windows activation codes
- D) Log of all registered software license keys

**Answer: B**
**Explanation:** Windows Registry: Hierarchical database of configuration information. Keys (HKEY_LOCAL_MACHINE, HKEY_CURRENT_USER, etc.) → Subkeys → Values (String, DWORD, Binary). Stores: OS settings, hardware configuration, user preferences, installed software info. Edit: `regedit`. Backup before editing — corrupted registry can make Windows unbootable.

---

**Q56.** In Linux, `cron` is used for:

- A) Kernel compilation
- B) Scheduling and automating repetitive tasks at specified times
- C) CPU monitoring
- D) Creating Linux containers

**Answer: B**
**Explanation:** `cron`: Job scheduler daemon. `crontab -e` edits user's crontab. Format: `minute hour day month weekday command`. Example: `0 2 * * * /home/user/backup.sh` — run at 2:00 AM daily. `* * * * *` = every minute. `0 0 * * 0` = every Sunday midnight. System crontab: `/etc/cron.d/`. `anacron` handles missed jobs (for non-always-on machines).

---

**Q57.** In MS Word, what is a "mail merge" used for?

- A) Merging multiple Word documents into one
- B) Creating personalized letters/emails by combining a document template with a data source (spreadsheet/database)
- C) Sending emails directly from Word
- D) Merging email attachments

**Answer: B**
**Explanation:** Mail Merge: Produces personalized documents at scale. Template in Word has placeholders (<<Name>>, <<Address>>). Data source (Excel spreadsheet, CSV, database) provides the data. Merge → creates individual documents for each row. Uses: Personalized letters, address labels, email campaigns, form letters, certificates.

---

**Q58.** What does `ipconfig /flushdns` do?

- A) Flushes network traffic
- B) Clears the DNS resolver cache so future DNS queries get fresh results
- C) Releases IP address back to DHCP
- D) Flushes network adapter settings

**Answer: B**
**Explanation:** DNS cache stores recent DNS lookups to speed up browsing. Stale or corrupted cache can cause connection issues. `ipconfig /flushdns` clears this cache — Windows will perform fresh DNS lookups for next requests. Useful when: website moved to new IP, DNS changes aren't reflected, experiencing DNS-related errors. Linux: `sudo systemd-resolve --flush-caches` or `sudo service dns-clean start`.

---

**Q59.** What is the purpose of Device Manager in Windows?

- A) Manage user accounts and permissions
- B) View, configure, update, and troubleshoot hardware devices and their drivers
- C) Manage disk partitions
- D) Monitor network device performance

**Answer: B**
**Explanation:** Device Manager (`devmgmt.msc`): Shows all hardware devices and their driver status. Yellow exclamation mark = driver issue. Red X = device disabled. Right-click device: Update driver, Disable/Enable, Uninstall, Properties (driver info, resources). Used to: install missing drivers, resolve hardware conflicts, disable devices, check IRQ assignments.

---

**Q60.** In Bash, what does `>` vs `>>` redirect operator do?

- A) `>` compares values; `>>` is greater than or equal
- B) `>` redirects output to a file (overwrites); `>>` appends to existing file
- C) `>>` is faster than `>`
- D) Both redirect but `>>` redirects stderr

**Answer: B**
**Explanation:** Output redirection: `command > file` — redirects stdout to file, OVERWRITES existing content. `command >> file` — redirects stdout, APPENDS to existing file. `command 2> error.log` — redirect stderr. `command 2>&1` — merge stderr into stdout. `command > file 2>&1` — all output to file. `command &> file` — both stdout and stderr to file (Bash shorthand).

---
*End of MCQ Set — Software & Hardware Tools | 60 Questions*
