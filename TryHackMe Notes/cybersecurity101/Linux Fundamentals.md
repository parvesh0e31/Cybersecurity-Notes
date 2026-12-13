# Linux Fundamentals Pt 1: Quick Notes

**What Linux is**

- An open-source OS with many distributions (Ubuntu, Debian, Kali, etc.)
- Widely used on servers, in cloud systems, and in security work

**Basic commands**

|Command|What it does|
|---|---|
|`echo`|Prints text to the terminal|
|`whoami`|Shows the current user|
|`ls`|Lists files and folders|
|`cd`|Changes directory|
|`pwd`|Shows the current directory|
|`cat`|Displays a file's contents|

**Managing files**

|Command|What it does|
|---|---|
|`touch`|Creates a file|
|`mkdir`|Creates a folder|
|`cp`|Copies a file|
|`mv`|Moves or renames a file|
|`rm`|Deletes a file (`rm -r` for folders)|
|`file`|Shows a file's type|

**Searching**

- `find -name file.txt` finds a file by name
- `find -name *.txt` uses a wildcard to match all `.txt` files
- `grep "word" file.txt` searches for text inside a file

**Shell operators**

- `&` runs a command in the background
- `&&` runs the second command only if the first succeeds
- `>` sends output to a file, overwriting it
- `>>` sends output to a file, appending to it

**Tips**

- `ls -la` shows hidden files and details
- `man <command>` or `<command> --help` explains any command
- Linux is case-sensitive, so `File.txt` and `file.txt` are different files

I can also turn this into a file, or add a section with sample commands for the room's questions, if you'd like.