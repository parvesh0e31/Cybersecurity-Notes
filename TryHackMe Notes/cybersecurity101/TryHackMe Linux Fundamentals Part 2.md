# TryHackMe: Linux Fundamentals Part 2

The room covers SSH access, command options, the filesystem, permissions and core directories.

## 1. SSH (Secure Shell)

- Encrypted remote login to another machine.
- `ssh username@MACHINE_IP`
- The password stays invisible while you type it.

## 2. Flags and switches

- Options that change how a command behaves, such as `-a` or `--help`.
- `ls -a`: show all files, including hidden ones (names starting with `.`).
- `ls -lh`: detailed list with readable sizes.
- `man ls` opens the manual (`q` to quit), and `ls --help` gives quick help.

## 3. Working with files

|Command|Use|
|---|---|
|`touch file`|Create an empty file|
|`mkdir dir`|Create a folder|
|`cp source dest`|Copy (`-r` for folders)|
|`mv source dest`|Move or rename|
|`rm file`|Delete a file|
|`rm -R dir`|Delete a folder and its contents|
|`file name`|Show the file type|

Deleting with `rm` doesn't use a recycle bin, so check the path first.

## 4. Permissions

- Actions: **r** (read), **w** (write), **x** (execute).
- Applied to: **owner**, **group** and **others**.
- Example: `-rwxr-xr--`
    - The first `-` means a file (`d` means a directory).
    - The owner has `rwx`, the group `r-x` and others `r--`.
- Numbers: r=4, w=2, x=1, so `rwxr-xr-x` is **755**.
- `chmod 755 file` changes permissions, and `chown user:group file` changes ownership (usually needs `sudo`).

## 5. Switching users

- `su user2`: switch user (needs that user's password).
- `su -l user2`: full login, with that user's environment and home directory.

## 6. Common directories

|Directory|Contents|
|---|---|
|`/etc`|System configuration, including `passwd`, `shadow` and `sudoers`|
|`/var`|Changing data such as logs (`/var/log`) and databases|
|`/root`|Home directory of the root user|
|`/tmp`|Temporary files, writable by all users and usually cleared on reboot|