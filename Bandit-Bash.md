Notes for bandit bash:
 * [Link To Bandit Bash Documentation](https://overthewire.org/wargames/bandit/)

### Levels:

#### Level 1:
Command used for printing a file to screen:
```
cat <file>
```

 #### Level 2:
What to do with a - named file:
```
cat ./-
```
The reason we use the `./` is to tell the computer to look in the current directory This will print the contents of `-` to the screen

 #### Level 3:
What to do with spaces in the file name:
```
cat "name with spaces"
```
The use of quotation marks allows the system to understand that the selected file is one single file instead of multiple files. 

 #### Level 4:
Looking for hidden files:
```
ls -a 
```
This command will show hidden files in a directory. The -a flag stands for all, not just visible. 

 #### Level 5:
Locating a human readable file in a directory populated with files:
```
file ./-file*
```
List file type of all files

 #### Level 6:
Find a file by size in a tree of directories:
```
find -readable -size 1033c
```

 #### Level 7:
Search the whole operating system for a file with known creds. 
```
find / -type f -user bandit7 -group bandit6 -size 33c 2> /dev/null
```
`/` means search whole operating system, type file, user bla bla `2> /dev/null` sends all permission denied entry's to fucking mars. 
 