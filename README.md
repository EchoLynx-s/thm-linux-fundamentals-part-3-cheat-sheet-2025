# TryHackMe: Linux Fundamentals Part 3 — 2025 Cheat Sheet (EchoLynx)

_A fast, practical companion to the **Linux Fundamentals Part 3** room. Exact Q&A, step-by-step notes, and a script-ready walkthrough — updated **Nov 19, 2025**._

> **Ethical note:** This content is for lawful training environments (e.g., TryHackMe). Do not attempt unauthorized access to systems. You’re responsible for how you use this material.

---

## Table of Contents
- [TL;DR — What you’ll do](#tldr--what-youll-do)
- [Room Q&A (exact answers)](#room-qa-exact-answers)
- [Step-by-step Walkthrough (script-ready)](#step-by-step-walkthrough-script-ready)
- [Commands Quick Reference](#commands-quick-reference)
- [Mini-Glossary (2025)](#mini-glossary-2025)
- [2025 Notes & Tips](#2025-notes--tips)
- [Next Steps](#next-steps)
- [Attribution](#attribution)

---

## TL;DR — What you’ll do
- **Task 1:** Quick intro.  
- **Task 2:** Deploy target + AttackBox and log in via **SSH**.  
- **Task 3:** Use terminal text editors (**nano**, brief **vim** primer) to read/edit files.  
- **Task 4:** Move & share files with **wget**, **scp**, and a quick **Python HTTP server**.  
- **Task 5:** Understand processes (`ps`, `top`), signals (`kill`), **systemd/systemctl**, jobs (`&`, `Ctrl+Z`, `fg`).  
- **Task 6:** Automate with **cron** and `crontab -e`.  
- **Task 7:** Manage software with **APT** and repositories.  
- **Task 8:** Read logs under **/var/log** (e.g., Apache access/error).  
- **Task 9:** Wrap-up and next rooms.

---

## Room Q&A (exact answers)

### Task 1 — Introduction
- Let’s proceed! → **No answer needed**

### Task 2 — Deploy Your Linux Machine
- I’ve logged into the Linux Fundamentals Part 3 machine using SSH and have deployed the AttackBox successfully! → **No answer needed**

### Task 3 — Terminal Text Editors
- Edit `task3` in `tryhackme`’s home directory using Nano. What is the flag? → **THM{TEXT_EDITORS}**

### Task 4 — General/Useful Utilities
- Ensure you are connected… → **No answer needed**  
- Start Python 3’s HTTPServer in `tryhackme`’s home dir → **No answer needed**  
- Download `http://MACHINE_IP:8000/.flag.txt` on the AttackBox. What are the contents? → **THM{WGET_WEBSERVER}**  
- Create/download more files; stop server with `Ctrl+C` → **No answer needed**

### Task 5 — Processes 101
- If the previous PID was `300`, what is the next PID? → **301**  
- Cleanly kill a process (which signal)? → **SIGTERM**  
- Locate the special process; what flag is given? → **THM{PROCESSES}**  
- Stop `myservice` → `systemctl stop myservice`  
- Start `myservice` on boot → `systemctl enable myservice`  
- Bring backgrounded process to foreground → `fg`

### Task 6 — Maintaining Your System: Automation
- Ensure you are connected & check crontabs → **No answer needed**  
- When will the crontab run? → **@reboot**

### Task 7 — Maintaining Your System: Package Management
- Read-through only → **No answer needed**

### Task 8 — Maintaining Your System: Logs
- Look for apache2 logs on the deployed machine → **No answer needed**  
- What is the IP of the visitor? → **10.9.232.111**  
- What file did they access? → **catsanddogs.jpg**

### Task 9 — Conclusions & Summaries
- Terminate the machine from Task 2 → **No answer needed**  
- Continue your learning in other rooms → **No answer needed**

---

## Step-by-step Walkthrough (script-ready)

### Task 1 — Introduction
This finale room showcases utilities you’ll actually use day-to-day: text editors, file transfer and quick serving, processes and services, automation with cron, package management with APT, and reading logs.

### Task 2 — Deploy & SSH
1. Click **Start Machine** to deploy the target. Note the **MACHINE_IP**.  
2. Click **Start AttackBox** (or connect from your host via OpenVPN).  
3. SSH in using the provided creds:
   ```sh
   ssh tryhackme@MACHINE_IP
   # password: tryhackme  (first time: accept host fingerprint)
   ```
4. Confirm you’re on the remote box (`whoami && hostname && pwd`). Mark complete.

### Task 3 — Terminal Text Editors (nano + mini-vim)
- **nano** is fast and friendly:
  ```sh
  nano note1            # type text
  # Save: Ctrl+O, Enter   Exit: Ctrl+X
  nano task3            # open the room file to find the flag
  # Search in nano: Ctrl+W
  ```
  Copy the flag exactly and submit **THM{TEXT_EDITORS}**.
- **vim** quick basics (optional): `vim note1`, press `i` to insert, `Esc` to stop inserting, `:wq` to save & quit, `:q!` to quit without saving.

### Task 4 — General / Useful Utilities
**wget (download via HTTP):**
```sh
wget https://example.com/file.txt
```

**scp (secure copy over SSH):**
```sh
# push local -> remote
scp localfile user@remote:/home/user/newname

# pull remote -> local
scp user@remote:/path/remote.file localname
```

**Quick sharing via Python web server (from the directory to serve):**
```sh
python3 -m http.server 8000
# leave this terminal running; use a new terminal to download
```
- Hidden files start with a dot; list with `ls -la`.
- From the AttackBox, download the hidden flag:
  ```sh
  wget http://MACHINE_IP:8000/.flag.txt
  cat .flag.txt     # => THM{WGET_WEBSERVER}
  ```
- Stop the server with `Ctrl+C`.
- If you see `404`, verify the working directory, IP, port `8000`, and the leading dot in `.flag.txt`.

### Task 5 — Processes 101
- A **process** has a **PID** (increments over time). Example: after PID `300`, next is `301`.
- View processes:
  ```sh
  ps           # current shell’s processes
  ps aux       # all users + system processes
  top          # live, refreshing view (q to quit)
  ```
- Terminate:
  ```sh
  kill <PID>           # SIGTERM (graceful) by default
  kill -9 <PID>        # SIGKILL (force) – only if needed
  ```
- **systemd** manages services; use `systemctl`:
  ```sh
  systemctl start myservice
  systemctl stop myservice
  systemctl enable myservice   # start at boot
  systemctl disable myservice
  ```
- Jobs control (from your shell):
  ```sh
  long_cmd &     # run in background
  # Suspend foreground job:
  # press Ctrl+Z
  jobs           # list jobs
  fg [%n]        # bring job n to foreground (or just fg)
  ```
- Room mapping: find the THM process (`ps aux | grep THM`), submit **THM{PROCESSES}**.

### Task 6 — Automation with cron
- `crontab -e` to edit, `crontab -l` to list.
- Format: `MIN HOUR DOM MON DOW  CMD` — `*` = any.
- Examples:
  ```cron
  0 */12 * * * cp -R /home/user/Documents /var/backups/
  @reboot /var/opt/process.sh
  ```
- Room mapping: crontab runs at **@reboot**.

### Task 7 — Package Management (APT)
- Repos defined in `/etc/apt/sources.list` and `/etc/apt/sources.list.d/*.list`.
- Workflow (conceptual, since the room instance has no internet):
  ```sh
  sudo apt update
  sudo apt install <package>
  sudo add-apt-repository <repo>    # or drop a .list into sources.list.d
  sudo apt remove <package>
  sudo apt autoremove
  ```
- Third-party repos are trusted via **GPG** keys.

### Task 8 — Logs (/var/log)
- Most service logs live under `/var/log`. For Apache:
  - **access.log** — requests (client IP, method, path, status, etc.).
  - **error.log** — server-side issues.
- Rotated logs: `.1`, `.2.gz`, etc. Use `zgrep` for compressed logs.
- Room mapping (apache2):
  ```sh
  cd /var/log/apache2
  tail -n 50 access.log
  # Submit the visitor IP: 10.9.232.111
  # Submit the requested file: catsanddogs.jpg
  ```

### Task 9 — Wrap-up
Terminate machines you started in Task 2. For speed on future rooms, pair what you learned here with **Bash Scripting** and **Regular Expressions** to automate and parse effectively.

---

## Commands Quick Reference

**SSH & Transfer**
```sh
ssh tryhackme@MACHINE_IP
scp localfile user@remote:/path/newname
scp user@remote:/path/file localname
```

**Editors**
```sh
nano <file>      # Save: Ctrl+O, Enter  Exit: Ctrl+X  Search: Ctrl+W
vim <file>       # i insert, Esc stop, :wq save+quit, :q! quit no-save
```

**Quick Web Server**
```sh
python3 -m http.server 8000
wget http://MACHINE_IP:8000/.flag.txt
```

**Processes & Jobs**
```sh
ps          ps aux     top
kill <PID>  kill -9 <PID>
systemctl start|stop|enable|disable <service>
cmd &       # background
# Ctrl+Z    # suspend foreground job
jobs        # list
fg [%n]     # foreground job
```

**Cron**
```sh
crontab -e
# Example:
@reboot /var/opt/process.sh
```

**APT**
```sh
sudo apt update
sudo apt install <pkg>
sudo add-apt-repository <repo>
sudo apt remove <pkg> && sudo apt autoremove
```

**Logs**
```sh
cd /var/log/apache2
tail -n 50 access.log
zgrep -h "pattern" access.log.*.gz
```

---

## Mini-Glossary (2025)
- **Nano/Vim:** Terminal text editors for fast edits (nano) or powerful workflows (vim).  
- **PID:** Process ID, increases over time as processes start.  
- **Signal:** Message to a process (e.g., **SIGTERM** graceful, **SIGKILL** force).  
- **systemd / systemctl:** Init system and service manager on most modern distros.  
- **Job Control:** `&`, `Ctrl+Z`, `jobs`, `fg` for multitasking in your shell.  
- **Cron / Crontab:** Scheduled task runner; `@reboot` means at startup.  
- **APT:** Debian/Ubuntu package manager and repo system.  
- **Log Rotation:** Automatic rolling of logs (e.g., `.1`, `.2.gz`).

---

## 2025 Notes & Tips
- When serving files, start `http.server` **in the right directory**; verify with `pwd && ls`.
- Hidden files begin with a dot — use `ls -la` and **type the leading dot** in URLs or commands.
- Prefer **SIGTERM** first; escalate to **SIGKILL** only if needed.
- For compressed logs, use `zcat`, `zgrep`, or `zless`.
- Confirm target vs. local shell (`whoami && hostname`) before running `systemctl`.
- Habit loop: **pwd → ls → act**; when in doubt, `man <cmd>` and `<cmd> --help`.

---

## Next Steps
- Terminate the Part 3 VM.  
- Continue with: **Bash Scripting** and **Regular Expressions** rooms on TryHackMe for speed and precision.

---

## Attribution
- Room content and challenge structure © TryHackMe.  
- Cheat sheet & formatting by **EchoLynx** (2025).
