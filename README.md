# Bash Crash Course aka cheatsheet

Bash(born again shell) is a REPL(Read Eval Print Loop) program meaning it waits for an input, then **reads** the input and perform(**eval** aka evaluate) the task, **print** the result and **loops** meaning goes back to waiting for input to read.

We are always in a directory when we are in a bash shell. Usually the home directory when we first boot up the terminal with bash shell

## basic file manipulation
Lets talk about some commands

- `echo` ->  anything followed by the command will be printed back in the terminal
```bash
[deba@potato]$ echo hello world
hello world
```
- `pwd` (print working directory) -> it prints the current working directory as the name suggests
```bash
[deba@potato ~]$ pwd
/home/deba
 ```
- `ls` -> lists all the files in a directory
```bash
[deba@potato ~]$ ls
config temp work Downloads 
```
- `touch` -> it is used to create an empty file
```bash
[deba@potato ~]$ touch foo.txt
```
- `rm` -> this command help us remove any file from a directory
```bash
# this commands will remove(delete) the foo.txt from our system
[deba@potato ~]$ rm foo.txt
```
- `mv` -> primarily it is used to move files but it can also be used to rename files. 
```bash
# Doing this will rename the foo.txt to bar.txt
[deba@potato ~]$ mv foo.txt bar.txt
```

> [!CAUTION]
> `rm` and `mv` are very dangerous commands as they can remove or overwrite files without asking any confirmation so please check your command properly while using these commands before pressing the enter key

> [!TIP]
> - You can press `⬆️` and `⬇️` key on our keyboard to move back and forth in the history of the commands that we have previously ran
> - we can press `CTRL + L` to clear the screen or enter the command `clear` in the terminal to do the same


## hidden files

when a file has a `.` in the front of its name like `.foo.txt` it is by default hidden and wont show up if you ls into the directory, to see all the files in a directory including the hidden files we need to run the ls command with a flag that adds additional instruction to the command. we need to run it with a `-a` flag
```bash
# this will show all the files including the hidden one
[deba@potato ~]$ ls -a
.  ..  .foo.txt 
```
you might have noticed that there are two new folders that are shown in the directory that you didn't create `./` and `../` these are directories that are created by the filesystem by default in all the directories and you cannot remove them. if you try to cd into the `./` this is do nothing because `.`(dot) means the current directory that we are already in and if you try to cd into the `../` you'll notice that you are now suddenly into one directory up in the filesystem that is in the parent folder of the folder that you were already in because `..`(dot dot) means to move up a directory.