# Unix Lab Notes (BCA 6th Semester)

This README is a Markdown version of the content from `Unix_Lab.html`.

## Unix Commands

Each command includes: **Use**, **Syntax**, **Example**, and **Output**.

### 1) `pwd` (Print Working Directory)
- Use: Shows the full path of the current directory.
- Syntax: `pwd`
- Example: `$ pwd`
- Output: `/home/Ubuntu`

### 2) `ls` (List Files)
- Use: Displays files and folders in the current directory.
- Syntax: `ls`
- Example: `$ ls`
- Output:
```text
Desktop  Documents  Downloads  Music  Pictures
file1.txt  file2.txt  tridib.txt  tz.sh
```

### 3) `ls -l` (Long List)
- Use: Shows detailed information about files and folders.
- Syntax: `ls -l`
- Example: `$ ls -l`
- Output:
```text
total 0
drwxr-xr-x 2 ubuntu ubuntu  60 Apr 10 12:22 Desktop
drwxr-xr-x 2 ubuntu ubuntu  40 Apr 10 17:48 Documents
drwxr-xr-x 2 ubuntu ubuntu  40 Apr 10 17:48 Downloads
drwxr-xr-x 2 ubuntu ubuntu  40 Apr 10 17:48 Music
drwxr-xr-x 2 ubuntu ubuntu  40 Apr 10 17:48 Pictures
-rw-rw-r-- 1 ubuntu ubuntu   0 Apr 10 19:37 file1.txt
-rw-rw-r-- 1 ubuntu ubuntu   0 Apr 10 19:37 file2.txt
drw-------  6 ubuntu ubuntu 120 Apr 10 18:02 snap
-rw-rw-r-- 1 ubuntu ubuntu   0 Apr 10 19:37 trash
-rw-rw-r-- 1 ubuntu ubuntu   0 Apr 10 19:37 tridib.sh
```

### 4) `ls -a` (Show Hidden Files)
- Use: Displays all files, including hidden files.
- Syntax: `ls -a`
- Example: `$ ls -a`
- Output:
```text
.               .bashrc     .grfs       .sudo-as-admin-successful
..              .cache      .local      Desktop    Music
.bash_history   .config     .profile    Documents  Pictures
.bash_logout    .gnupg      .ssh        Downloads  file1.txt
```

### 5) `cd` (Change Directory)
- Use: Changes from one directory to another.
- Syntax: `cd foldername`
- Example: `$ cd Documents`
- Output: `(Directory changed)`

### 6) `mkdir` (Make Directory)
- Use: Creates a new folder.
- Syntax: `mkdir directoryname`
- Example: `$ mkdir project`
- Output: `(Folder created)`

### 7) `rmdir` (Remove Empty Directory)
- Use: Deletes an empty folder.
- Syntax: `rmdir directoryname`
- Example: `$ rmdir test`
- Output: `(Folder removed)`

### 8) `touch` (Create File)
- Use: Creates a new empty file.
- Syntax: `touch filename`
- Example: `$ touch notes.txt`
- Output: `(File created)`

### 9) `cat` (Display File Content)
- Use: Shows the content of a file.
- Syntax: `cat filename`
- Example: `$ cat notes.txt`
- Output: `Hello World`

### 10) `cp` (Copy File)
- Use: Copies files or folders.
- Syntax: `cp source destination`
- Example: `$ cp file1.txt file2.txt`
- Output: `(File copied)`

### 11) `mv` (Move/Rename File)
- Use: Moves or renames files/folders.
- Syntax: `mv oldname newname`
- Example: `$ mv file1.txt file3.txt`
- Output: `(File renamed)`

### 12) `rm` (Remove File)
- Use: Deletes files.
- Syntax: `rm filename`
- Example: `$ rm notes.txt`
- Output: `(File deleted)`

### 13) `rm -r` (Remove Folder)
- Use: Deletes folders and their contents.
- Syntax: `rm -r directoryname`
- Example: `$ rm -r project`
- Output: `(Folder deleted)`

### 14) `clear` (Clear Screen)
- Use: Clears terminal screen.
- Syntax: `clear`
- Example: `$ clear`
- Output: `(Screen cleared)`

### 15) `date` (Show Date)
- Use: Displays and manipulates date/time.
- Syntax: `date`
- Example: `$ date`
- Output: `Fri Apr 10 10:30:00 IST 2026`

### 16) `cal` (Calendar)
- Use: Displays a formatted calendar.
- Syntax: `cal`
- Example: `$ cal`
- Output: `Monthly calendar`

### 17) `head` (First Lines)
- Use: Displays first few lines of a file.
- Syntax: `head filename`
- Example: `$ head notes.txt`
- Output: `First 10 lines`

### 18) `tail` (Last Lines)
- Use: Displays last few lines of a file.
- Syntax: `tail filename`
- Example: `$ tail notes.txt`
- Output: `Last 10 lines`

### 19) `wc` (Word Count)
- Use: Counts lines, words, characters and bytes.
- Syntax: `wc filename`
- Example: `$ wc notes.txt`
- Output: `10 50 300 notes.txt`

### 20) `sort` (Sort Content)
- Use: Arranges lines of a text file.
- Syntax: `sort filename`
- Example: `$ sort notes.txt`
- Output: `(Sorted lines)`

### 21) `chmod` (Change Permission)
- Use: Changes file/directory permissions.
- Syntax: `chmod permission file`
- Example: `chmod 777 test.sh`
- Output: `(Permission changed)`

### 22) `chown` (Change Owner)
- Use: Changes user/group ownership.
- Syntax: `chown owner filename`
- Example: `$ chown user1 file.txt`
- Output: `(Ownership changed; usually no message)`

### 23) `ln` (Create Link)
- Use: Creates a link to a file.
- Syntax: `ln source-file link-name`
- Example: `$ ln file.txt link1.txt`
- Output: `(Link created; usually no message)`

### 24) `echo` (Display Text)
- Use: Displays text/variables in terminal.
- Syntax: `echo text`
- Example: `$ echo Hello World`
- Output: `Hello World`

### 25) `less` (View File Page by Page)
- Use: Views file content page-by-page.
- Syntax: `less filename`
- Example: `$ less notes.txt`
- Output: `(File content shown)`

### 26) `more` (View File)
- Use: Displays file content screen-by-screen.
- Syntax: `more filename`
- Example: `$ more notes.txt`
- Output: `(File content shown)`

### 27) `cmp` (Compare Files)
- Use: Compares two files.
- Syntax: `cmp file1 file2`
- Example: `$ cmp a.txt b.txt`
- Output: `(Difference shown)`

### 28) `diff` (Show File Difference)
- Use: Compares files line-by-line.
- Syntax: `diff file1 file2`
- Example: `$ diff a.txt b.txt`
- Output: `(Changed lines shown)`

### 29) `patch` (Apply Differences to Files)
- Use: Applies a diff file to update a target file.
- Syntax: `patch original-file patch-file`
- Example: `$ patch file1.txt changes.diff`
- Output: `patching file file1.txt`

### 30) `ps` (Process Status)
- Use: Displays active processes and PIDs.
- Syntax: `ps`
- Example: `$ ps`
- Output: `(Running processes)`

### 31) `top` (System Processes)
- Use: Live view of processes and resource usage.
- Syntax: `top`
- Example: `$ top`
- Output: `(Live process list)`

### 32) `kill` (Stop Process)
- Use: Terminates process by PID.
- Syntax: `kill PID`
- Example: `$ kill 1234`
- Output: `(Process terminated)`

### 33) `df` (Disk Space)
- Use: Reports disk space usage.
- Syntax: `df -h`
- Example: `$ df -h`
- Output: `Disk usage details`

### 34) `du` (Directory Size)
- Use: Estimates folder disk usage.
- Syntax: `du -sh folder`
- Example: `$ du -sh project`
- Output: `20M project`

### 35) `history` (Command History)
- Use: Shows previously used commands.
- Syntax: `history`
- Example: `$ history`
- Output: `Previous commands list`

### 36) `grep` (Search Text)
- Use: Searches patterns in text files.
- Syntax: `grep word filename`
- Example: `$ grep hello notes.txt`
- Output: `Matching line`

### 37) `find` (Find File)
- Use: Searches for files/directories by attributes.
- Syntax: `find . -name filename`
- Example: `$ find . -name notes.txt`
- Output: `./notes.txt`

### 38) `ping` (Check Network)
- Use: Tests host connectivity.
- Syntax: `ping host`
- Example: `$ ping google.com`
- Output: `Reply from server`

### 39) `tar` (Archive File)
- Use: Creates archives from files/directories.
- Syntax: `tar -cvf file.tar folder`
- Example: `$ tar -cvf backup.tar docs`
- Output: `Archive created`

### 40) `unzip` (Extract Zip)
- Use: Lists/tests/extracts zip files.
- Syntax: `unzip file.zip`
- Example: `$ unzip test.zip`
- Output: `Files extracted`

### 41) `passwd` (Change Password)
- Use: Changes user password.
- Syntax: `passwd`
- Example: `$ passwd`
- Output: `Password updated`

### 42) `shutdown` (Turn off System)
- Use: Shuts down the system.
- Syntax: `shutdown now`
- Example: `$ shutdown now`
- Output: `System shutting down`

---

## Shell Scripts

### 1) Display File Properties
Task: Take filename as input and display size, modified date and permissions.

```bash
#!/bin/bash
echo "Enter file name:"
read filename
if [ -f "$filename" ]
then
    echo "File Properties:"
    ls -lh "$filename"
else
    echo "File does not exist."
fi
```

Output:
```text
Enter file name:
test.txt
File Properties:
-rw-r--r-- 1 user user 20K Apr 14 10:30 test.txt
```

### 2) Check if File Exists
Task: Print whether a file exists.

```bash
#!/bin/bash
echo "Enter file name:"
read filename
if [ -f "$filename" ]
then
    echo "File exists."
else
    echo "File does not exist."
fi
```

Output:
```text
Enter file name:
filesh
File exists.
```

### 3) Create Directory, File and Write Content
Task: Create directory, move into it, create file, write text.

```bash
#!/bin/bash
mkdir mydirectory
cd mydirectory
echo "Hello UNIX" > file.txt
echo "Task completed successfully."
```

Output:
```text
Task completed successfully.
```

### 4) Create File, Write Content and Display It
Task: Create a file, write content, and display it.

```bash
#!/bin/bash
echo "Enter file name:"
read filename
echo "This is a sample text file." > $filename
echo "Content of the file:"
cat $filename
```

Output:
```text
Enter file name:
myfile.txt
Content of the file:
This is a sample text file.
```

### 5) Check if File Exists in Current Directory
Task: Print `File found` or `File not found`.

```bash
#!/bin/bash
echo "Enter file name:"
read filename
if [ -f "$filename" ]
then
    echo "File found"
else
    echo "File not found"
fi
```

Output:
```text
Enter file name:
tb.sh
File found
```

### 6) Read File Line by Line and Print to Console
Task: Read file content line-by-line and print each line.

```bash
#!/bin/bash
echo "Enter file name:"
read filename
while read line
do
    echo "$line"
done < $filename
```

Output:
```text
Enter file name:
file.txt
Hello Unix.
```

### 7) Count Lines, Words and Characters in a File
Task: Show file statistics if file exists.

```bash
#!/bin/bash
echo "Enter file name:"
read filename
if [ -f "$filename" ]
then
    echo "File statistics:"
    wc $filename
else
    echo "File does not exist."
fi
```

Output:
```text
Enter file name:
example.txt
File statistics:
2 5 27 example.txt
```

### 8) Copy Content of One File to Another
Task: Prompt for source and destination file names; copy if source exists.

```bash
#!/bin/bash
echo "Enter source file name:"
read source
echo "Enter destination file name:"
read destination
if [ -f "$source" ]
then
    cp $source $destination
    echo "File copied successfully."
else
    echo "Source file does not exist."
fi
```

Output:
```text
Enter source file name:
example.txt
Enter destination file name:
newfile.txt
File copied successfully.
```

### 9) File Permissions (`chmod`) and Ownership (`chown`)

a) Create file:
```bash
touch mainfile.txt
```

b) Give owner read, write, execute:
```bash
chmod 700 mainfile.txt
```

c) View permissions:
```bash
ls -l mainfile.txt
```

Output:
```text
-rwx------ 1 user user 0 Apr 20 10:30 mainfile.txt
```

d) Change owner:
```bash
sudo chown newowner mainfile.txt
```

---

End of Unix Lab Notes (14 pages)
