# Linux Cheat Sheet

## 1. Who am I? (users and groups)

| Command | What it does |
|---|---|
| `whoami` | Shows the current user name |
| `id` | Shows user ID, group ID and groups |
| `groups` | Lists the groups the current user belongs to |

## 2. Moving around and managing files

| Command | What it does |
|---|---|
| `pwd` | Prints the current directory |
| `ls` | Lists files. `ls -l` long format, `ls -a` includes hidden files |
| `cd <dir>` | Changes directory. `cd ..` goes up, `cd ~` goes home |
| `mkdir <dir>` | Creates a directory. `mkdir -p a/b/c` creates nested ones |
| `touch <file>` | Creates an empty file or updates its timestamp |
| `cp <src> <dest>` | Copies a file. `cp -r` copies a directory |
| `mv <src> <dest>` | Moves or renames a file |
| `rm <file>` | Deletes a file. `rm -r <dir>` deletes a directory (careful) |
| `rmdir <dir>` | Deletes an empty directory |

## 3. Reading and comparing file contents

| Command | What it does |
|---|---|
| `cat <file>` | Prints the whole file |
| `less <file>` | Scrolls through a file (press `q` to quit) |
| `head -n 10 <file>` | Shows the first 10 lines |
| `tail -n 10 <file>` | Shows the last 10 lines. `tail -f` follows a log live |
| `wc -l <file>` | Counts lines |
| `diff file1 file2` | Shows the differences between two files |
| `cmp file1 file2` | Reports the first byte where two files differ |
| `sort <file>` | Sorts lines |
| `uniq <file>` | Removes repeated adjacent lines |

## 4. File permissions

Reading `ls -l` output:

```
-rwxr-xr-- 1 alice staff 120 Dec 21 09:00 script.sh
```

- First character: file type (`-` file, `d` directory)
- Next 9 characters: owner, group, others (each as read `r`, write `w`, execute `x`)

| Command | What it does |
|---|---|
| `chmod u+x file` | Adds execute for the owner |
| `chmod 644 file` | Owner read/write, everyone else read only |
| `chmod 755 file` | Owner full access, others read and execute |
| `chmod -R 755 dir` | Applies the permissions to a directory recursively |

Number meaning: read = 4, write = 2, execute = 1. Add them together per group.

Symbolic mode: `chmod [who][action][permission] file`

| Part | Meaning |
|---|---|
| `u` / `g` / `o` / `a` | User (owner), group, others, all |
| `+` / `-` / `=` | Add, remove, set exactly |
| `r` / `w` / `x` | Read, write, execute |

Example: `chmod g+w file` adds write for the group.

## 5. Changing ownership

| Command | What it does |
|---|---|
| `chown user file` | Changes the file owner |
| `chown user:group file` | Changes owner and group |
| `chgrp group file` | Changes only the group |
| `sudo <command>` | Runs a command with admin rights |
