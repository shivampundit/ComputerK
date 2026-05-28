# 🛠️ Subject 10: Software & Hardware Tools
### Lab Assistant (CSE/IT/CA) — Complete Theory Notes
> **Exam Type:** MCQ | Focus: MS Office, CLI commands, scripting, troubleshooting, networking tools

---

## 📑 Table of Contents
1. [Microsoft Office Suite](#1-microsoft-office-suite)
2. [Windows Command-Line (CMD)](#2-windows-command-line-cmd)
3. [Linux Command-Line](#3-linux-command-line)
4. [Shell Scripting Basics](#4-shell-scripting-basics)
5. [Windows Batch Scripting](#5-windows-batch-scripting)
6. [Hardware Troubleshooting](#6-hardware-troubleshooting)
7. [BIOS / UEFI](#7-bios--uefi)
8. [Operating System Installation](#8-operating-system-installation)
9. [Network Troubleshooting](#9-network-troubleshooting)
10. [Printer & Peripheral Management](#10-printer--peripheral-management)
11. [Computer Maintenance](#11-computer-maintenance)
12. [Quick-Fire MCQ Facts](#12-quick-fire-mcq-facts)

---

## 1. Microsoft Office Suite

### 1.1 Microsoft Word

| Feature | Description |
|---|---|
| **File Formats** | .docx (default), .doc (old), .pdf, .rtf, .odt |
| **Ribbon** | Tabs: Home, Insert, Design, Layout, References, Review, View |
| **Styles** | Pre-defined formatting for headings, normal text |
| **Mail Merge** | Create personalized letters using a data source |
| **Track Changes** | Record edits for review; accept or reject |
| **Table of Contents** | Auto-generated from heading styles |

### Word Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| `Ctrl + B` | Bold |
| `Ctrl + I` | Italic |
| `Ctrl + U` | Underline |
| `Ctrl + Z` | Undo |
| `Ctrl + Y` | Redo |
| `Ctrl + S` | Save |
| `Ctrl + P` | Print |
| `Ctrl + F` | Find |
| `Ctrl + H` | Find and Replace |
| `Ctrl + A` | Select All |
| `Ctrl + C/X/V` | Copy / Cut / Paste |
| `Ctrl + Home/End` | Go to beginning/end of document |
| `Ctrl + Enter` | Page break |

---

### 1.2 Microsoft Excel

| Feature | Description |
|---|---|
| **File Formats** | .xlsx (default), .xls (old), .csv |
| **Workbook** | An Excel file |
| **Worksheet (Sheet)** | Individual tab/page in workbook |
| **Cell** | Intersection of row and column (e.g., B3) |
| **Formula** | Starts with `=`; used for calculations |
| **Chart Types** | Bar, Column, Line, Pie, Scatter, Area |
| **PivotTable** | Summarize and analyze large data sets |
| **VLOOKUP** | Vertical lookup: find value in first column, return value from same row |
| **Conditional Formatting** | Highlight cells based on conditions |
| **Data Validation** | Restrict input to specified values |
| **Freeze Panes** | Keep rows/columns visible while scrolling |
| **Filter / Sort** | Organize data; filter rows by criteria |

### Common Excel Functions

| Function | Syntax | Description |
|---|---|---|
| **SUM** | `=SUM(A1:A10)` | Sum of range |
| **AVERAGE** | `=AVERAGE(A1:A10)` | Average of range |
| **MAX / MIN** | `=MAX(A1:A10)` | Maximum / Minimum value |
| **COUNT** | `=COUNT(A1:A10)` | Count of numeric cells |
| **COUNTA** | `=COUNTA(A1:A10)` | Count of non-empty cells |
| **IF** | `=IF(A1>10,"High","Low")` | Conditional logic |
| **VLOOKUP** | `=VLOOKUP(key,table,col,0)` | Find value in table (0=exact match) |
| **HLOOKUP** | `=HLOOKUP(key,table,row,0)` | Horizontal lookup |
| **CONCATENATE** | `=CONCATENATE(A1," ",B1)` | Join text; also `=A1&" "&B1` |
| **LEN** | `=LEN(A1)` | Length of text string |
| **LEFT/RIGHT/MID** | `=LEFT(A1,3)` | Extract characters |
| **TRIM** | `=TRIM(A1)` | Remove extra spaces |
| **TODAY** | `=TODAY()` | Current date |
| **NOW** | `=NOW()` | Current date and time |
| **COUNTIF** | `=COUNTIF(A1:A10,">5")` | Count cells meeting condition |
| **SUMIF** | `=SUMIF(A1:A10,">5",B1:B10)` | Sum cells meeting condition |

### Excel Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| `Ctrl + ;` | Insert current date |
| `Ctrl + Shift + ;` | Insert current time |
| `F2` | Edit selected cell |
| `F4` | Absolute reference toggle ($A$1) |
| `Ctrl + Shift + $` | Currency format |
| `Alt + =` | AutoSum |
| `Ctrl + T` | Create table |
| `Ctrl + 1` | Format cells dialog |

---

### 1.3 Microsoft PowerPoint

| Feature | Description |
|---|---|
| **File Formats** | .pptx (default), .ppt (old), .pdf |
| **Slide** | Single page of presentation |
| **Layout** | Arrangement of placeholders on slide |
| **Theme** | Consistent design template |
| **Transitions** | Animations between slides |
| **Animations** | Effects on individual objects within slide |
| **Slide Master** | Global formatting template for all slides |
| **Presenter View** | See notes + next slide while presenting |
| **Slide Sorter** | View and rearrange all slides at once |

### PowerPoint Shortcuts

| Shortcut | Action |
|---|---|
| `F5` | Start presentation from beginning |
| `Shift + F5` | Start from current slide |
| `Esc` | End presentation |
| `B` (during presentation) | Black screen (pause) |
| `W` (during presentation) | White screen |
| `Ctrl + M` | New slide |
| `Ctrl + D` | Duplicate slide |

---

## 2. Windows Command-Line (CMD)

### Navigation Commands

| Command | Description | Example |
|---|---|---|
| `dir` | List directory contents | `dir` or `dir C:\Users` |
| `cd` | Change directory | `cd Documents` |
| `cd ..` | Go up one level | `cd ..` |
| `cd \` | Go to root of drive | `cd \` |
| `C:` | Switch to C drive | `C:` |
| `D:` | Switch to D drive | `D:` |
| `cls` | Clear screen | `cls` |
| `pwd` | Print working directory (PowerShell) | `pwd` |

### File & Folder Commands

| Command | Description | Example |
|---|---|---|
| `mkdir` | Create directory | `mkdir NewFolder` |
| `rmdir` | Remove empty directory | `rmdir OldFolder` |
| `rmdir /s /q` | Remove directory and contents | `rmdir /s /q OldFolder` |
| `copy` | Copy file | `copy file.txt D:\backup\` |
| `xcopy` | Copy files and directories | `xcopy source dest /E /I` |
| `move` | Move/rename file | `move file.txt newname.txt` |
| `del` | Delete file(s) | `del file.txt` |
| `ren` | Rename file | `ren old.txt new.txt` |
| `type` | Display file contents | `type file.txt` |
| `echo` | Print text / create file | `echo Hello > file.txt` |
| `find` | Search for text in files | `find "error" log.txt` |
| `attrib` | Show/set file attributes | `attrib +h file.txt` |

### System Commands

| Command | Description |
|---|---|
| `systeminfo` | Detailed system information |
| `tasklist` | List running processes |
| `taskkill /PID 1234 /F` | Kill process by PID forcefully |
| `shutdown /s /t 0` | Shutdown immediately |
| `shutdown /r /t 0` | Restart immediately |
| `shutdown /a` | Abort scheduled shutdown |
| `sfc /scannow` | System File Checker — scan and repair Windows files |
| `chkdsk` | Check disk for errors |
| `msconfig` | System configuration |
| `regedit` | Windows Registry Editor |
| `gpupdate /force` | Force Group Policy update |
| `ipconfig /flushdns` | Clear DNS cache |
| `net user` | Manage user accounts |
| `sc` | Service control (start/stop Windows services) |

---

## 3. Linux Command-Line

### File System Navigation

| Command | Description | Example |
|---|---|---|
| `ls` | List directory contents | `ls -la` (all files + permissions) |
| `pwd` | Print working directory | `pwd` |
| `cd` | Change directory | `cd /home/user` |
| `cd ~` | Go to home directory | `cd ~` |
| `cd ..` | Go up one level | `cd ..` |
| `tree` | Show directory tree | `tree -L 2` |

### File Operations

| Command | Description | Example |
|---|---|---|
| `mkdir` | Create directory | `mkdir mydir` |
| `rmdir` | Remove empty directory | `rmdir mydir` |
| `rm` | Remove file/directory | `rm file.txt` |
| `rm -rf` | Remove directory recursively (dangerous!) | `rm -rf mydir` |
| `cp` | Copy | `cp file.txt backup/` |
| `mv` | Move/rename | `mv old.txt new.txt` |
| `touch` | Create empty file / update timestamp | `touch file.txt` |
| `cat` | Display file contents | `cat file.txt` |
| `less` | View file page by page | `less largefile.txt` |
| `head` | First 10 lines | `head -n 20 file.txt` |
| `tail` | Last 10 lines | `tail -f log.txt` (live follow) |
| `nano` | Simple text editor | `nano file.txt` |
| `vi/vim` | Advanced text editor | `vim file.txt` |
| `find` | Find files | `find / -name "*.log"` |
| `grep` | Search text in files | `grep "error" log.txt` |
| `grep -r` | Recursive search | `grep -r "error" /var/log/` |

### File Permissions

```
Permission format: -rwxrwxrwx
                   │ │  │  │
                   │ │  │  └── Others (world)
                   │ │  └───── Group
                   │ └──────── Owner/User
                   └────────── File type (- = file, d = directory, l = link)

r = read    (4)
w = write   (2)
x = execute (1)

Examples:
chmod 755 file    → Owner: rwx (7), Group: r-x (5), Others: r-x (5)
chmod 644 file    → Owner: rw- (6), Group: r-- (4), Others: r-- (4)
chmod u+x file    → Add execute permission for user
chmod g-w file    → Remove write permission for group
```

| Command | Description |
|---|---|
| `chmod` | Change file permissions |
| `chown user:group file` | Change file owner |
| `ls -l` | View permissions |
| `umask` | Default permission mask |

### Process Management

| Command | Description |
|---|---|
| `ps` | List running processes |
| `ps aux` | All processes with details |
| `top` | Live process monitor |
| `htop` | Enhanced live process monitor |
| `kill PID` | Kill process by PID |
| `kill -9 PID` | Force kill |
| `killall processname` | Kill all instances of a process |
| `bg` | Move process to background |
| `fg` | Bring process to foreground |
| `&` (at end of command) | Run command in background |
| `nohup command &` | Run in background; ignore hangup |
| `jobs` | List background jobs |

### Package Management

| Distro | Command | Description |
|---|---|---|
| **Debian/Ubuntu** | `apt-get install pkg` | Install package |
| | `apt-get update` | Update package list |
| | `apt-get upgrade` | Upgrade installed packages |
| | `apt-get remove pkg` | Remove package |
| **Red Hat/CentOS** | `yum install pkg` | Install package |
| | `dnf install pkg` | Modern Red Hat package manager |
| **Any** | `tar -xvzf file.tar.gz` | Extract archive |
| | `tar -cvzf out.tar.gz dir/` | Create archive |

### Linux Directory Structure

```
/ (root)
├── /bin        — Essential user binaries (ls, cp, cat)
├── /sbin       — System binaries (fdisk, ifconfig)
├── /etc        — Configuration files
├── /home       — User home directories (/home/username)
├── /root       — Root user home directory
├── /var        — Variable data (logs: /var/log)
├── /tmp        — Temporary files
├── /usr        — User programs and libraries
├── /dev        — Device files (hard drives, USB)
├── /mnt        — Mount points for external devices
├── /proc       — Virtual filesystem (process info)
└── /boot       — Boot loader files
```

---

## 4. Shell Scripting Basics

### What is a Shell Script?
A text file with commands executed by the shell (bash). Used for automation.

```bash
#!/bin/bash           # Shebang line — specifies interpreter

# This is a comment

# Variables
NAME="Alice"
AGE=25
echo "Hello, $NAME! You are $AGE years old."

# User input
echo "Enter your name:"
read USERNAME
echo "Hello, $USERNAME!"

# Conditional
if [ $AGE -gt 18 ]; then
    echo "Adult"
elif [ $AGE -eq 18 ]; then
    echo "Just turned 18"
else
    echo "Minor"
fi

# For loop
for i in 1 2 3 4 5; do
    echo "Number: $i"
done

# While loop
COUNT=1
while [ $COUNT -le 5 ]; do
    echo "Count: $COUNT"
    COUNT=$((COUNT + 1))
done

# Functions
greet() {
    echo "Hello, $1!"   # $1 = first argument
}
greet "Bob"

# Exit status
ls /nonexistent
echo "Exit status: $?"  # $? = exit status of last command (0 = success)
```

### Running Shell Scripts

```bash
chmod +x script.sh    # Make executable
./script.sh           # Run script
bash script.sh        # Run without making executable
```

---

## 5. Windows Batch Scripting

```batch
@ECHO OFF              :: Suppress command echoing
REM This is a comment

:: Variables
SET NAME=Alice
SET /P NAME=Enter your name: 
ECHO Hello, %NAME%!

:: Conditional
IF %AGE% GTR 18 (
    ECHO Adult
) ELSE (
    ECHO Minor
)

:: For loop
FOR /L %%i IN (1, 1, 5) DO (
    ECHO Number: %%i
)

:: Pause and exit
PAUSE                  :: Wait for keypress
EXIT /B 0              :: Exit with code 0
```

### Batch File Comparison Operators

| Operator | Meaning |
|---|---|
| `==` | Equal |
| `NEQ` | Not equal |
| `LSS` | Less than |
| `GTR` | Greater than |
| `LEQ` | Less than or equal |
| `GEQ` | Greater than or equal |

---

## 6. Hardware Troubleshooting

### POST (Power-On Self-Test)

The BIOS/UEFI performs POST during boot to check hardware:
- **Beep codes** indicate errors (e.g., 3 short beeps = RAM error)
- Checks CPU, RAM, graphics card, storage

### Hardware Troubleshooting Steps

```
General Troubleshooting Methodology:
1. Identify the problem (what doesn't work)
2. Gather information (when did it start, any changes?)
3. Establish cause (correlate symptoms)
4. Test hypothesis (isolate the component)
5. Implement solution
6. Document and verify
```

### Common Hardware Problems

| Symptom | Possible Cause | Solution |
|---|---|---|
| PC won't turn on | Power supply failure, loose power cable | Check connections; test PSU |
| PC turns on but no display | RAM issue, GPU failure, loose display cable | Reseat RAM; check cable |
| Blue Screen of Death (BSOD) | Driver issue, RAM failure, overheating | Update drivers; run memtest |
| Computer very slow | HDD failure, overheating, malware, too many startup programs | Check Task Manager; clean fans |
| Overheating | Dust, dried thermal paste, blocked vents | Clean with compressed air; reapply thermal paste |
| No sound | Driver issue, muted, speaker failure | Check device manager; update audio driver |
| USB not detected | Driver issue, hardware fault | Device Manager; try another port |
| Hard drive not detected | Loose SATA cable, drive failure | Check connections; BIOS settings |
| Internet not working | NIC driver, IP configuration, cable | Check network settings; ping gateway |
| Printer not printing | Driver, spooler service, offline mode | Restart spooler; check printer queue |

### Diagnostic Tools

| Tool | Platform | Purpose |
|---|---|---|
| **Device Manager** | Windows | Check/update drivers; view hardware status |
| **Task Manager** | Windows | Monitor CPU/RAM/disk usage; kill processes |
| **Event Viewer** | Windows | View system error logs |
| **Disk Management** | Windows | Manage partitions |
| **memtest86** | Bootable | Test RAM for errors |
| **CrystalDiskInfo** | Windows | HDD/SSD health (S.M.A.R.T.) |
| **HWiNFO / CPU-Z** | Windows | Hardware information |
| **dmesg` | Linux | View kernel messages including hardware errors |
| `lshw` | Linux | List hardware details |
| `lscpu` | Linux | CPU information |
| `lsblk` | Linux | Block devices (disks, partitions) |
| `fdisk -l` | Linux | Disk partition table |

---

## 7. BIOS / UEFI

### BIOS (Basic Input Output System)

| Feature | Description |
|---|---|
| **Purpose** | Initialize hardware at startup; load bootloader |
| **Storage** | ROM chip on motherboard |
| **Interface** | Text-based |
| **Access** | Del, F2, F10 (varies by manufacturer) |
| **Supports** | MBR (Master Boot Record) partition table |
| **Limitation** | 16-bit; max 2TB drive support |

### UEFI (Unified Extensible Firmware Interface)

| Feature | Description |
|---|---|
| **Purpose** | Modern replacement for BIOS |
| **Interface** | Graphical (mouse support) |
| **Supports** | GPT (GUID Partition Table); drives > 2TB |
| **Boot** | Faster boot times |
| **Security** | Secure Boot (prevents unauthorized bootloaders) |
| **Max Drive Size** | Up to 9.4 ZB (GPT) |

### BIOS/UEFI Settings

| Setting | Description |
|---|---|
| **Boot Order** | Which device to boot from first (HDD, USB, DVD) |
| **Secure Boot** | Only allow signed bootloaders |
| **Virtualization** | Enable/disable hardware virtualization (VT-x, AMD-V) |
| **XMP Profile** | Enable RAM at rated speed |
| **AHCI/IDE Mode** | Storage controller mode (AHCI recommended for SATA) |
| **TPM** | Trusted Platform Module (required for Windows 11) |

---

## 8. Operating System Installation

### Windows Installation Steps

```
1. Create bootable USB (Rufus tool → select Windows ISO)
2. Set USB as first boot device in BIOS
3. Boot from USB
4. Select language, time, keyboard
5. Click "Install Now"
6. Enter product key (or skip)
7. Choose edition (Home/Pro)
8. Accept license agreement
9. Choose installation type:
   - Upgrade: Keep files
   - Custom: Clean install
10. Select partition (or create new)
11. Installation begins automatically
12. System restarts; complete setup
13. Install drivers (graphics, chipset, network)
14. Activate Windows
```

### Linux Installation Steps (Ubuntu example)

```
1. Download Ubuntu ISO
2. Create bootable USB (Balena Etcher / dd command)
3. Boot from USB
4. Choose "Try Ubuntu" or "Install Ubuntu"
5. Select language, keyboard
6. Connect to Wi-Fi
7. Choose installation type:
   - Normal installation
   - Alongside Windows (dual boot)
   - Erase disk
8. Select timezone, create user account
9. Installation completes; restart
10. Remove USB when prompted
```

### Partitioning Concepts

| Term | Description |
|---|---|
| **MBR** | Master Boot Record; up to 4 primary partitions; max 2TB |
| **GPT** | GUID Partition Table; up to 128 partitions; max 9.4ZB; requires UEFI |
| **Primary Partition** | Bootable partition (max 4 in MBR) |
| **Extended Partition** | Container for logical partitions (MBR only) |
| **Logical Partition** | Inside extended partition; not directly bootable |
| **Swap Partition** | Linux virtual memory on disk (like Windows paging file) |
| **Formatting** | Applying file system (NTFS, FAT32, ext4) to partition |

### File Systems

| File System | OS | Max File Size | Max Partition |
|---|---|---|---|
| **FAT32** | All (USB sticks) | 4 GB | 2 TB |
| **NTFS** | Windows | 16 EB | 256 TB |
| **exFAT** | All (flash drives) | 16 EB | 128 PB |
| **ext4** | Linux | 16 TB | 1 EB |
| **APFS** | macOS | No practical limit | — |

---

## 9. Network Troubleshooting

### Network Troubleshooting Commands

| Command | OS | Description | Example |
|---|---|---|---|
| `ipconfig` | Windows | View IP configuration | `ipconfig /all` |
| `ifconfig` | Linux | View network interfaces | `ifconfig` |
| `ip addr` | Linux | Modern network info | `ip addr show` |
| `ping` | Both | Test connectivity to host | `ping google.com` |
| `tracert` | Windows | Trace route to destination | `tracert google.com` |
| `traceroute` | Linux | Trace route | `traceroute google.com` |
| `nslookup` | Both | DNS lookup | `nslookup google.com` |
| `dig` | Linux | DNS query tool | `dig google.com` |
| `netstat` | Both | Network connections | `netstat -an` |
| `ss` | Linux | Modern netstat replacement | `ss -tuln` |
| `nmap` | Both | Network port scanner | `nmap 192.168.1.1` |
| `arp -a` | Both | ARP cache (IP-to-MAC) | `arp -a` |
| `route print` | Windows | View routing table | `route print` |
| `ipconfig /flushdns` | Windows | Clear DNS cache | — |
| `ipconfig /release` | Windows | Release DHCP lease | — |
| `ipconfig /renew` | Windows | Renew DHCP lease | — |
| `netsh` | Windows | Advanced network config | `netsh interface show interface` |

### Network Troubleshooting Process

```
Step 1: Is the physical connection OK?
         Check cables, LEDs, Wi-Fi signal

Step 2: Do you have an IP address?
         ipconfig (Windows) / ifconfig (Linux)
         If no IP → DHCP issue

Step 3: Can you ping the gateway?
         ping 192.168.1.1 (your router)
         If fails → LAN problem

Step 4: Can you ping a public IP?
         ping 8.8.8.8 (Google DNS)
         If fails → WAN/ISP problem

Step 5: Can you ping by domain name?
         ping google.com
         If fails (but step 4 works) → DNS problem

Step 6: Trace the route
         tracert google.com
         See where packets stop
```

### Common Network Issues

| Issue | Cause | Solution |
|---|---|---|
| No internet, has IP | DNS resolution failing | `ipconfig /flushdns`; change DNS to 8.8.8.8 |
| 169.254.x.x IP address | APIPA; DHCP server unreachable | Check DHCP server; restart router |
| Slow internet | Congestion, ISP issue, malware | Speed test; scan for malware; contact ISP |
| Can't connect to Wi-Fi | Wrong password, driver issue | Forget and reconnect; update driver |
| Packet loss | Network congestion, hardware issue | Use `ping -t` to monitor continuously |

---

## 10. Printer & Peripheral Management

### Printer Types

| Type | Mechanism | Use |
|---|---|---|
| **Inkjet** | Spray liquid ink | Home/photo printing |
| **Laser** | Toner + heat | Office documents (fast, cheap per page) |
| **Dot Matrix** | Impact printing | Receipts, carbon copies |
| **Thermal** | Heat on special paper | POS receipts, labels |
| **3D Printer** | Layer-by-layer material | Prototyping, manufacturing |

### Adding a Printer (Windows)

```
Settings → Devices → Printers & Scanners → Add a printer
OR
Control Panel → Devices and Printers → Add a Printer

Steps:
1. Connect printer via USB or network
2. Install driver (auto-detect or manual)
3. Set as default printer if needed
4. Print test page to verify
```

### Printer Troubleshooting

| Issue | Solution |
|---|---|
| Printer offline | Right-click → "See what's printing" → Printer → Uncheck "Use Printer Offline" |
| Print queue stuck | Services.msc → Print Spooler → Stop → Delete files in `C:\Windows\System32\spool\PRINTERS` → Start |
| Document not printing | Check queue; cancel and reprint |
| Poor print quality | Clean print heads; replace cartridge |
| Printer not found | Check USB/network; reinstall driver |

### Scanner Basics

- **Flatbed scanner**: Place document face-down on glass
- **ADF (Automatic Document Feeder)**: Stack pages; auto-feeds through
- **DPI**: Dots Per Inch — resolution; higher DPI = better quality
- **Common formats**: PDF, JPEG, PNG, TIFF

### Other Peripherals

| Device | Connection Type | Notes |
|---|---|---|
| **USB Hub** | USB | Expands USB ports; powered or unpowered |
| **External HDD/SSD** | USB 3.0/USB-C | Fast data transfer; portable storage |
| **Webcam** | USB | Check in Device Manager if not working |
| **Monitor** | HDMI/DisplayPort/VGA/DVI | Multiple monitors via Display Settings |
| **Keyboard/Mouse** | USB/Bluetooth | Check Bluetooth settings; replace batteries |
| **Projector** | HDMI/VGA | Windows key + P → Extend/Duplicate |

---

## 11. Computer Maintenance

### Physical Maintenance

| Task | How Often | Description |
|---|---|---|
| **Clean dust** | Every 3-6 months | Compressed air; clean fans, vents, filters |
| **Check connections** | Annually | Reseat RAM, GPU, cables |
| **Thermal paste** | Every 3-5 years | Replace CPU thermal paste |
| **Check PSU** | As needed | Dust; check fan operation |

### Software Maintenance

| Task | Description | Tool |
|---|---|---|
| **Windows Update** | Keep OS patched | Settings → Windows Update |
| **Driver Updates** | Graphics, audio, network drivers | Device Manager; manufacturer sites |
| **Antivirus Scan** | Remove malware | Windows Defender, Malwarebytes |
| **Disk Cleanup** | Remove temp files | `cleanmgr.exe` |
| **Defragmentation** | Reorganize HDD (not SSD!) | Defragment and Optimize Drives |
| **Check Disk** | Find and fix disk errors | `chkdsk /f /r` |
| **Uninstall unused software** | Free space | Control Panel → Programs |
| **Manage startup programs** | Speed up boot | Task Manager → Startup tab |

### Data Backup

| Method | Description |
|---|---|
| **Full Backup** | Copy ALL data; slow but complete |
| **Incremental Backup** | Only changes since last backup; fast; needs all backups to restore |
| **Differential Backup** | Changes since last FULL backup; faster restore than incremental |
| **3-2-1 Rule** | 3 copies, 2 different media, 1 offsite |
| **Cloud Backup** | Google Drive, OneDrive, Backblaze |

---

## 12. Quick-Fire MCQ Facts

| # | Fact |
|---|---|
| 1 | MS Word: Ctrl+B = Bold; Ctrl+H = Find & Replace; Ctrl+Enter = Page Break |
| 2 | MS Excel: Formulas start with `=`; F4 toggles absolute reference ($A$1) |
| 3 | VLOOKUP searches vertically in first column; HLOOKUP searches horizontally |
| 4 | `=IF(condition, true_value, false_value)` — Excel conditional function |
| 5 | `Alt + =` in Excel = AutoSum shortcut |
| 6 | Windows CMD: `ipconfig` shows IP; `ping` tests connectivity; `tracert` traces route |
| 7 | `ipconfig /flushdns` clears DNS cache in Windows |
| 8 | Linux: `ls -la` lists all files with permissions; `chmod 755` = rwxr-xr-x |
| 9 | Linux file permissions: r=4, w=2, x=1; 755 = owner all, group/others r+x |
| 10 | `grep "text" file` searches for text in files (Linux) |
| 11 | `rm -rf` recursively deletes directory and contents — use with extreme caution |
| 12 | `/etc` = config files; `/var/log` = log files; `/home` = user directories (Linux) |
| 13 | BIOS = Basic Input Output System; UEFI = modern replacement; Secure Boot in UEFI |
| 14 | POST = Power-On Self-Test; beep codes indicate hardware errors |
| 15 | MBR: max 4 primary partitions, 2TB limit; GPT: 128 partitions, 9.4ZB limit |
| 16 | FAT32: max 4GB file size; NTFS: Windows primary filesystem; ext4: Linux |
| 17 | 169.254.x.x (APIPA) means DHCP server not found |
| 18 | `nslookup` looks up DNS records; `arp -a` shows ARP cache (IP to MAC) |
| 19 | Laser printer uses toner + heat; Inkjet uses liquid ink |
| 20 | Print Spooler service manages print queue in Windows |
| 21 | 3-2-1 backup rule: 3 copies, 2 different media, 1 offsite |
| 22 | Defragmentation is for HDDs only — NOT SSDs (degrades SSD life) |
| 23 | `sfc /scannow` scans and repairs Windows system files |
| 24 | `chkdsk /f /r` checks disk for errors and bad sectors |
| 25 | Task Manager Startup tab: manage programs that run at Windows startup |

---

*Subject 10 Complete | All 10 Subjects Finished!*

---

## 📚 Full Syllabus Summary

| # | Subject | File |
|---|---|---|
| 1 | Computer Fundamentals | `01_Computer_Fundamentals.md` |
| 2 | Operating Systems | `02_Operating_Systems.md` |
| 3 | Data Structures & Algorithms | `03_Data_Structures_Algorithms.md` |
| 4 | DBMS | `04_DBMS.md` |
| 5 | Networking & Internet | `05_Networking_Internet.md` |
| 6 | Cyber Security | `06_Cyber_Security.md` |
| 7 | Programming Fundamentals | `07_Programming_Fundamentals.md` |
| 8 | Software Engineering | `08_Software_Engineering.md` |
| 9 | Web Development | `09_Web_Development.md` |
| 10 | Software & Hardware Tools | `10_Software_Hardware_Tools.md` |

**Best of luck for your exam!**
