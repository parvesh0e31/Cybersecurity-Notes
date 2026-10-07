
# CTF 1 — Linux Forensics & Deleted File Recovery

## 1. Core concepts

### Disk Image

A disk image is a file containing a copy/representation of a storage device or partition.

Examples:

```text
case_disk.img
disk.dd
evidence.raw
```

Instead of examining the original disk, forensic analysis is performed on the image.

### File System

A file system organizes files and directories on storage.

Common Linux file systems:

- ext2
    
- ext3
    
- ext4
    
- XFS
    
- FAT
    
- NTFS
    

For CTFs, knowing the file-system type helps determine which forensic tools to use.

---

# 2. Basic Linux commands

## `file`

Determines the type of a file by examining its contents/signatures.

```bash
file filename
```

Example:

```bash
file case_disk.img
```

Useful because an extension can be misleading.

---

## `ls`

Lists files and directories.

```bash
ls
ls -la
```

`-l` → detailed information  
`-a` → includes hidden files

---

## `cd`

Changes the current directory.

```bash
cd directory
```

---

## `pwd`

Shows the current working directory.

```bash
pwd
```

---

## `mkdir`

Creates a directory.

```bash
mkdir recovered
```

Useful for keeping extracted forensic files organized.

---

## `cp`

Copies files.

```bash
cp source destination
```

---

## `mv`

Moves or renames files.

```bash
mv old.txt new.txt
```

---

# 3. Identifying disk information

## `blkid`

Displays block-device attributes such as:

- filesystem type
    
- UUID
    
- partition information
    

```bash
sudo blkid
```

Useful for identifying the filesystem associated with a device or image.

---

## `fdisk`

Displays partition-table information.

```bash
sudo fdisk -l disk.img
```

Important information includes:

```text
Start sector
End sector
Size
Partition type
```

### Why it matters

A disk image may contain multiple partitions.

You need to know where a partition begins before mounting or examining it.

---

# 4. Searching for hidden information

## `strings`

Extracts readable character sequences from binary files.

```bash
strings file
```

Useful for quickly searching a binary/image for:

- flags
    
- usernames
    
- passwords
    
- URLs
    
- filenames
    
- messages
    

Example:

```bash
strings case_disk.img | grep -i flag
```

### Important limitation

`strings` does **not understand the filesystem**.

It simply searches raw bytes for printable strings.

Therefore, finding nothing with `strings` does not mean the information isn't present.

---

# 5. `xxd`

Displays binary data in hexadecimal.

```bash
xxd file
```

Example:

```bash
xxd secret.txt
```

Useful when you need to inspect:

- file signatures
    
- hexadecimal bytes
    
- headers
    
- corrupted files
    
- encoded/binary data
    

A shorter output can be viewed with:

```bash
xxd file | head
```

---

# 6. `binwalk`

Used to identify embedded files and data inside another file.

```bash
binwalk file
```

It searches for known file signatures.

Example:

```bash
binwalk disk.img
```

It can help detect things such as:

```text
ZIP
PNG
JPEG
PDF
gzip
filesystem
```

Extraction can sometimes be performed with:

```bash
binwalk -e file
```

### Important idea

A file can contain another file.

For example:

```text
image.jpg
   └── ZIP archive
        └── secret.txt
```

This is common in CTFs.

---

# 7. Inodes — important for Linux forensics

An **inode** is a filesystem data structure containing metadata about a file.

It can contain information such as:

- file type
    
- permissions
    
- owner
    
- timestamps
    
- file size
    
- pointers to the file's data blocks
    

The filename itself is generally stored separately in directory structures.

Therefore:

```text
filename
   ↓
directory entry
   ↓
inode
   ↓
data blocks
```

### Why this matters in CTFs

Deleting a file does not necessarily immediately erase its data blocks.

The filesystem may mark the inode/blocks as available while remnants of the file remain.

This can make deleted-file recovery possible.

---

# 8. `debugfs`

`debugfs` is a filesystem debugging tool primarily used with ext2/ext3/ext4 filesystems.

Start it with:

```bash
sudo debugfs disk.img
```

Useful commands inside `debugfs` include:

```text
ls
stat <inode>
cat <inode>
dump <inode> output_file
```

---

## `ls`

Lists directory contents.

```text
debugfs: ls
```

---

## `stat`

Displays inode metadata.

```text
debugfs: stat <23>
```

It can show information such as:

- inode number
    
- file type
    
- permissions
    
- size
    
- timestamps
    
- block information
    

---

## `cat`

Displays the contents associated with an inode.

```text
debugfs: cat <23>
```

Useful for examining a file when you know its inode.

---

## `dump`

Copies an inode's contents to a normal file.

```text
debugfs: dump <23> recovered.txt
```

This is particularly useful for recovering deleted files.

Conceptually:

```text
Deleted inode
     ↓
debugfs
     ↓
dump inode
     ↓
recovered file
```

---

# 9. Deleted files

Deleting a file does not always mean its underlying data disappears immediately.

Simplified process:

```text
File exists
   ↓
Directory points to inode
   ↓
File is deleted
   ↓
Directory reference removed
   ↓
Space marked available
   ↓
Data may remain until overwritten
```

Therefore, forensic tools can sometimes recover deleted data.

This is one of the most important concepts in disk-forensics CTFs.

---

# 10. File signatures / Magic Bytes

Files often begin with characteristic bytes called **magic bytes**.

Examples:

```text
PNG  → 89 50 4E 47
ZIP  → 50 4B 03 04
PDF  → 25 50 44 46
JPEG → FF D8 FF
```

This is why:

```bash
file recovered.txt
```

may tell you that something named `recovered.txt` is actually a ZIP archive.

### Important lesson

Never trust the filename or extension.

```text
secret.txt
```

could actually be:

```text
ZIP
PNG
PDF
ELF
```

---

# 11. ZIP analysis

List contents without extracting:

```bash
unzip -l archive.zip
```

Extract:

```bash
unzip archive.zip
```

Extract into a specific directory:

```bash
unzip archive.zip -d extracted/
```

Useful when a recovered file turns out to be an archive.

---

# 12. `grep`

Searches text for a pattern.

```bash
grep "flag" file.txt
```

Case-insensitive:

```bash
grep -i "flag" file.txt
```

Recursive search:

```bash
grep -R "flag" directory/
```

Useful for quickly searching extracted CTF files.

---

# 13. Useful forensic workflow

A general disk-image CTF workflow is:

```text
Disk image
    ↓
file
    ↓
Identify filesystem
    ↓
fdisk / blkid
    ↓
Search obvious information
    ↓
strings / grep
    ↓
Inspect filesystem
    ↓
debugfs
    ↓
Investigate inodes
    ↓
Recover deleted file
    ↓
file recovered_file
    ↓
Identify actual format
    ↓
unzip / appropriate extraction tool
    ↓
Inspect recovered contents
```

---

# 14. Most important commands to remember

|Command|Main purpose|
|---|---|
|`file`|Identify file type|
|`ls`|List files|
|`pwd`|Show current directory|
|`strings`|Extract printable strings|
|`grep`|Search text/patterns|
|`xxd`|Hexadecimal inspection|
|`blkid`|Identify filesystem/device information|
|`fdisk`|Inspect partition tables|
|`binwalk`|Find embedded files/data|
|`debugfs`|Examine ext filesystems|
|`stat`|View inode metadata|
|`cat`|Read inode/file contents|
|`dump`|Recover inode contents|
|`unzip -l`|List ZIP contents|
|`unzip`|Extract ZIP files|

# 15. Key mindset

For a forensic CTF, don't immediately think:

> "Where is the flag?"

Think:

```text
What is this file?
        ↓
What format is it?
        ↓
What filesystem does it contain?
        ↓
What files/directories exist?
        ↓
Are there deleted files?
        ↓
Can their inodes/data be recovered?
        ↓
What is the recovered file's REAL format?
        ↓
Does it contain another layer?
```

The most reusable lessons from this CTF were:

**1. Don't trust filenames.**  
**2. Identify formats before opening files.**  
**3. Understand filesystems and inodes.**  
**4. Deleted does not always mean unrecoverable.**  
**5. Examine files layer-by-layer.**


