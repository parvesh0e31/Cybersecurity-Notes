

# Windows CLI Basics (TryHackMe)

## 1. What is Windows CLI?

- **CLI (Command Line Interface):** Interact with OS using text commands.
    
- **CMD (Command Prompt):** Windows command-line interpreter.
    
- Used in cybersecurity for file management, system information, troubleshooting and investigations.
    

## 2. Basic Commands

|Command|Use|
|---|---|
|`dir`|List files and folders|
|`cd`|Change directory|
|`cd ..`|Move one directory back|
|`cd \`|Go to root directory|
|`mkdir folder`|Create a directory|
|`rmdir folder`|Remove an empty directory|
|`cls`|Clear terminal|
|`echo Hello`|Print text|
|`exit`|Close CMD|

## 3. File Operations

|Command|Use|
|---|---|
|`type file.txt`|Read file contents|
|`copy file.txt D:\`|Copy file|
|`move file.txt D:\`|Move file|
|`del file.txt`|Delete file|
|`ren old.txt new.txt`|Rename file|
|`find "word" file.txt`|Search text inside file|

## 4. Search Files

|Command|Use|
|---|---|
|`dir /a`|Show all files, including hidden files|
|`dir /s`|List files recursively|
|`where notepad`|Find executable location|
|`where /r C:\ filename.txt`|Search recursively from C:|

## 5. System Information

|Command|Use|
|---|---|
|`hostname`|Display computer name|
|`whoami`|Display current user|
|`ver`|Display Windows version|
|`systeminfo`|Detailed system information|
|`date`|Display date|
|`time`|Display time|

## 6. Network Commands

|Command|Use|
|---|---|
|`ipconfig`|Display IP configuration|
|`ipconfig /all`|Detailed network information|
|`ping IP`|Test connectivity|
|`tracert IP`|Trace route to destination|
|`nslookup domain.com`|DNS lookup|
|`netstat`|Display network connections|

## 7. Important CMD Symbols

|Symbol|Meaning|
|---|---|
|`>`|Redirect output and overwrite file|
|`>>`|Append output to file|
|`\|`|Pipe output to another command|
|`&&`|Execute next command if previous succeeds|

### Examples

```
echo Hello > test.txt
```

Create a file with text (or overwrite it).

```
echo Another line >> test.txt
```

Append text to a file.

```
ipconfig | find "IPv4"
```

Filter output to show IPv4-related lines.

## 8. Cybersecurity Use

- `whoami` → Identify current user.
    
- `hostname` → Identify target machine.
    
- `ipconfig /all` → Gather network configuration.
    
- `netstat` → Inspect network connections.
    
- `dir /a` → Identify hidden files.
    
- `systeminfo` → Gather system details.
    
- `type` → Read files from the terminal.
    

**Remember:** CMD commands are useful for system reconnaissance, troubleshooting and Windows investigations.