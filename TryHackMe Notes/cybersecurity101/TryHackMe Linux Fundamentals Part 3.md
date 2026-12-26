# TryHackMe:Linux Fundamentals Part 3

The room covers text editors, file transfer, processes, cron jobs, APT and logs.

## 1. Text editors

- `nano file`: open or create a file. `Ctrl+O` saves, `Ctrl+X` exits, `Ctrl+W` searches.
- `vim file`: more powerful. `i` to insert, `Esc` to leave insert mode, `:wq` to save and quit, `:q!` to quit without saving.

## 2. File transfer

- `wget URL`: download a file over HTTP/HTTPS.
- `scp file.txt user@IP:/path/`: copy local to remote over SSH.
- `scp user@IP:/path/file.txt .`: copy remote to local.
- `python3 -m http.server`: share the current folder on port 8000. Stop it with `Ctrl+C`.

## 3. Processes

- A process is a running program with a unique **PID**. `systemd` is PID 1.
- `ps` shows your session's processes, `ps aux` shows all, and `top` shows them live.
- `kill PID` sends a signal:
    - `SIGTERM` (default): stop cleanly.
    - `SIGKILL` (`-9`): force kill, with no cleanup.
    - `SIGSTOP`: pause.
- `systemctl start|stop|enable|disable|status service`: manage services. `enable` means start at boot.
- `command &` or `Ctrl+Z` then `bg`: run in the background. `fg` brings it back.

## 4. Automation (cron)

- `crontab -e` edits your scheduled jobs, and `crontab -l` lists them.
- Format: `MIN HOUR DOM MON DOW command`
- `*` means every value, and `@reboot` runs at startup.
- Example: `0 */12 * * * cp -R /home/user/Documents /var/backups/` runs every 12 hours.

## 5. Package management (APT)

- `sudo apt update`: refresh package lists.
- `sudo apt upgrade`: upgrade installed packages.
- `sudo apt install pkg` / `sudo apt remove pkg`: install or remove.
- Extra repositories go in `/etc/apt/sources.list.d/`, or are added with `add-apt-repository`.
- **GPG keys** verify that packages come from a trusted source.

## 6. Logs

- Stored in `/var/log`.
- Common examples are **apache2** (web server), **fail2ban** (brute-force monitoring) and **UFW** (firewall).
- **Access logs** record requests, and **error logs** record problems.
- **Log rotation** stops logs from growing endlessly.