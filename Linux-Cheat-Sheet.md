# Linux Commands Cheat Sheet
### ApexPlanet Cybersecurity & Ethical Hacking Internship

A collection of commonly used Linux commands for system navigation, file management, permissions, networking, and basic system administration.

## 1. Basic Linux Commands

| Command | Description |
|---|---|
| `pwd` | Display current working directory |
| `whoami` | Display current logged-in user |
| `hostname` | Display system hostname |
| `uname -a` | Display system and kernel information |
| `date` | Display current date and time |
| `clear` | Clear terminal screen |
| `history` | Display previously executed commands |
| `man command` | Open the manual for a command |

## 2. File and Directory Management

| Command | Description |
|---|---|
| `ls` | List files and directories |
| `ls -la` | List all files with detailed information |
| `cd directory` | Change directory |
| `cd ..` | Move to parent directory |
| `mkdir folder` | Create a new directory |
| `rmdir folder` | Remove an empty directory |
| `touch file.txt` | Create an empty file |
| `cat file.txt` | Display file contents |
| `less file.txt` | View file contents page by page |
| `cp file1 file2` | Copy a file |
| `mv file1 file2` | Move or rename a file |
| `rm file.txt` | Delete a file |
| `find /path -name file.txt` | Search for a file by name |

## 3. File Permissions

| Command | Description |
|---|---|
| `ls -l` | View file permissions |
| `chmod 755 file.sh` | Set permissions for owner, group and others |
| `chmod +x file.sh` | Make a file executable |
| `chown user file.txt` | Change file ownership |
| `umask` | Display default permission mask |

**Permission Reference:**

- `r` – Read permission
- `w` – Write permission
- `x` – Execute permission

## 4. User and System Management

| Command | Description |
|---|---|
| `id` | Display user and group IDs |
| `who` | Show logged-in users |
| `groups` | Display user groups |
| `sudo command` | Execute a command with elevated privileges |
| `passwd` | Change user password |
| `ps aux` | Display running processes |
| `top` | Monitor system processes |
| `free -h` | Display memory usage |
| `df -h` | Display disk space usage |
| `uptime` | Display system running time |
| `systemctl status service` | Check service status |

## 5. Networking Commands

| Command | Description |
|---|---|
| `ip addr` | Display network interfaces and IP addresses |
| `ip route` | Display routing information |
| `ping example.com` | Test network connectivity |
| `ss -tuln` | Display listening TCP/UDP ports |
| `ip link` | Display network interfaces |
| `hostname -I` | Display assigned IP addresses |
| `traceroute example.com` | Trace the network route |
| `nslookup example.com` | Query DNS information |
| `dig example.com` | Perform DNS lookup |
| `curl example.com` | Make an HTTP request |
| `wget URL` | Download a file from a URL |

## 6. Package Management (Kali Linux)

| Command | Description |
|---|---|
| `sudo apt update` | Refresh package lists |
| `sudo apt upgrade` | Upgrade installed packages |
| `sudo apt install package` | Install a package |
| `sudo apt remove package` | Remove a package |
| `sudo apt autoremove` | Remove unnecessary packages |
| `apt search package` | Search available packages |
| `dpkg -l` | List installed packages |

## 7. Useful Text Processing Commands

| Command | Description |
|---|---|
| `grep "word" file.txt` | Search for text in a file |
| `sort file.txt` | Sort lines alphabetically |
| `uniq file.txt` | Remove adjacent duplicate lines |
| `wc -l file.txt` | Count lines |
| `head file.txt` | Display first 10 lines |
| `tail file.txt` | Display last 10 lines |
| `cut -d: -f1 file.txt` | Extract selected fields |
| `echo "Hello"` | Print text in terminal |

## 8. Useful Cybersecurity and Network Tools

| Tool / Command | Description |
|---|---|
| `nmap --version` | Check Nmap installation |
| `nmap 127.0.0.1` | Scan the local machine |
| `wireshark` | Open Wireshark |
| `burpsuite` | Launch Burp Suite |
| `nc -h` | Display Netcat help |
| `openssl version` | Check OpenSSL version |
| `tcpdump --version` | Check tcpdump version |
| `ss -tuln` | Inspect listening network ports |

## 9. Important Linux Shortcuts

| Shortcut | Function |
|---|---|
| `Ctrl + C` | Stop the current foreground process |
| `Ctrl + Z` | Suspend the foreground process |
| `Ctrl + L` | Clear terminal screen |
| `Ctrl + D` | Exit terminal session or send EOF |
| `Tab` | Auto-complete commands and filenames |
| `↑ / ↓` | Navigate command history |
| `Ctrl + Shift + T` | Open a new terminal tab |

## 10. Important Notes

- Use `man command` to understand command options.
- Use `sudo` carefully because it provides elevated privileges.
- Verify file paths before deleting or modifying files.
- Keep Linux packages and security tools updated.
- Practice commands in your own system or authorized lab environment.

## Conclusion

This cheat sheet provides a quick reference to commonly used Linux commands. These commands are useful for everyday Linux administration, networking, troubleshooting, and cybersecurity lab activities.

**Prepared as part of the ApexPlanet Cybersecurity and Ethical Hacking Internship.**
