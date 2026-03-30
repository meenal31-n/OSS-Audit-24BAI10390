# OSS Audit Report — 24BAI10390

> **Open Source Software Audit** | Project VITyarthi | OSS NGMC Course

---

##  Student Details

| Field | Information |
|---|---|
| **Name** | Meenal Nanagwal |
| **Registration Number** | 24BAI10390 |
| **Slot** | B22 |
| **Submission Date** | 30 March 2026 |

---

##  Selected Open Source Software — Python

Python is a widely used, high-level programming language known for its simplicity and readability. It supports multiple programming paradigms and is extensively used in areas like web development, data science, automation, and artificial intelligence.

---

##  Project Directory Layout

```
oss-audit-24BAI10390/
│── README.md
│── script1.sh
│── script2.sh
│── script3.sh
│── script4.sh
│── script5.sh
```

---

##  Description of Scripts

### Script 1 — System Overview Generator

**Filename:** `script1.sh`

This script generates a summary of the system environment. It displays key details such as the OS name, kernel version, current user, home directory, uptime, and system date/time. It also highlights the open-source nature of the operating system.

**Key Concepts Used:**
- Shell variables
- Command substitution (`$()`)
- Output formatting using `echo`

---

### Script 2 — Package Information Checker

**Filename:** `script2.sh`

This script verifies whether Python is installed on the system. It retrieves version details and package metadata using system package managers. Additionally, it includes a conditional structure to display contextual information about the software.

**Key Concepts Used:**
- Conditional statements (`if-else`)
- `case` statements
- Package management tools (`dpkg`, `rpm`)
- Filtering output with `grep`

---

### Script 3 — Storage & Permission Analyzer

**Filename:** `script3.sh`

This script examines key system directories and reports their storage usage along with permission details. It also checks Python-related directories to ensure proper installation and access.

**Key Concepts Used:**
- Iteration using `for` loop
- Disk usage commands (`du`, `df`)
- Permission inspection (`ls -ld`)
- Text processing (`awk`, `cut`)

---

### Script 4 — Log Monitoring Tool

**Filename:** `script4.sh`

This script processes a given log file and searches for a specified keyword (default: `error`). It counts occurrences and displays relevant log entries, helping in basic troubleshooting.

**Key Concepts Used:**
- File reading with `while` loop
- Command-line arguments (`$1`, `$2`)
- Conditional checks
- Counters and pattern matching

---

### Script 5 — Open Source Statement Creator

**Filename:** `script5.sh`

This interactive script collects user input through prompts and generates a personalized open-source philosophy statement. The output is saved as a text file named after the user.

**Key Concepts Used:**
- User input (`read`)
- String handling
- File operations (`>`, `>>`)
- `date` command for timestamp

---

##  Execution Guide

###  Requirements

- Linux-based operating system (Ubuntu, Debian, etc.)
- Bash shell environment
- Python installed (for validation in Script 2)

### Step 1 — Clone Repository

```bash
git clone https://github.com/meenal31-n/OSS-Audit-24BAI10390.git
cd oss-audit-24BAI10390
```

### Step 2 — Grant Execution Permission

```bash
chmod +x *.sh
```

### Step 3 — Run Scripts

**Run Script 1**
```bash
./script1.sh
```

**Run Script 2**
```bash
./script2.sh
```

**Run Script 3**
```bash
./script3.sh
```

**Run Script 4**
```bash
./script4.sh /var/log/syslog
```

With custom keyword:
```bash
./script4.sh /var/log/syslog warning
```

**Run Script 5**
```bash
./script5.sh
```

---

##  Dependencies Overview

| Script | Tools Required | Notes |
|---|---|---|
| `script1.sh` | `uname`, `uptime`, `whoami` | Default Linux utilities |
| `script2.sh` | `dpkg`/`rpm`, `grep` | Package inspection |
| `script3.sh` | `du`, `ls`, `awk`, `cut` | Disk & permission analysis |
| `script4.sh` | `grep`, `tail` | Log processing |
| `script5.sh` | `date` | File generation |

---

##  License

This project was submitted as part of the **Open Source Software (OSS NGMC)** course at VIT. All shell scripts and written content are original work by the student listed above.

---

*Submitted via the VITyarthi portal as part of The Open Source Audit Capstone Project.*
