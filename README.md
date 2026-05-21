# Bash Crash Course aka cheatsheet

Bash(born again shell) is a REPL(Read Eval Print Loop) program meaning it waits for an input, then **reads** the input and perform(**eval** aka evaluate) the task, **print** the result and **loops** meaning goes back to waiting for input to read.

We are always in a directory when we are in a bash shell. Usually the home directory when we first boot up the terminal with bash shell

---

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
- `mv` -> primarily it is used to move files but it can also be used to rename files. 
```bash
# Doing this will rename the foo.txt to bar.txt
[deba@potato ~]$ mv foo.txt bar.txt
```