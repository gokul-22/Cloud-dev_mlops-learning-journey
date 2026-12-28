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

## 6. User account management

### Create and verify a user

```bash
sudo useradd USERNAME
sudo grep -w 'USERNAME' /etc/passwd
```

Create the user with a home directory:

```bash
sudo useradd -m USERNAME
```

Create the user, home directory and login shell in one command:

```bash
sudo useradd -m -s /bin/bash USERNAME
```

On Debian/Ubuntu, `sudo adduser USERNAME` also creates the home directory and asks for a password.

### Set or change a password

```bash
sudo passwd USERNAME
```

### Modify user properties

Change the login shell:

```bash
sudo usermod -s /bin/bash USERNAME
```

Change the recorded home directory (only updates the path in `/etc/passwd`):

```bash
sudo usermod -d /home/NEW_HOME USERNAME
```

Move an existing home directory's contents to the new location:

```bash
sudo usermod -d /home/NEW_HOME -m USERNAME
```

### Add a user to a group

```bash
sudo usermod -aG GROUPNAME USERNAME
groups USERNAME
```

Example: adding `joker` to `sudo`:

```bash
sudo usermod -aG sudo joker
```

- Keep the `-a`. Without it, the user's groups are replaced instead of added to.
- The admin group is `sudo` on Ubuntu/Debian and `wheel` on RHEL-family systems.

### Lock and unlock an account

```bash
sudo usermod -L USERNAME
sudo usermod -U USERNAME
```

`-L` locks the password only. A user with an SSH key may still be able to log in.

### Delete a user

```bash
sudo userdel USERNAME
```

Delete the user and their home directory:

```bash
sudo userdel -r USERNAME
```

Check the current account with `whoami`. Be careful with `sudo` access and `userdel -r`, since they can grant powerful privileges or remove a user's files.

### My findings

- A new user has no password until I run `passwd`.
- `useradd` does not always create a home directory. Use `-m` to be sure.
- I created a home directory by hand with `sudo mkdir`, so it was owned by `root`, not the user.
- `userdel -r` would not remove that directory. I had to change its owner to the user (`batman`) first, then delete the user and the directory.
- If I create a home directory by hand in future:

```bash
sudo mkdir /home/USERNAME
sudo chown USERNAME:USERNAME /home/USERNAME
sudo chmod 750 /home/USERNAME
```

- `getent passwd USERNAME` shows the user record, including users not in the local file.

### Shells and bytes

| Check | Command |
|---|---|
| Login shell | `echo $SHELL` |
| Shell I'm in right now | `echo $0` |
| Shells installed | `cat /etc/shells` |
| Bash version | `bash --version` |
| File size in bytes | `wc -c file` or `ls -l file` |
| File size, readable | `ls -lh file` |

A shell reads the commands I type and runs them. Bash ("Bourne Again Shell") is one shell. A byte is 8 bits.

## 7. System info, organising files and log investigation

### System and user information

| Command | What it does |
|---|---|
| `whoami` | Shows the current user |
| `id` | Shows user ID, group ID and group memberships |
| `uname -a` | Shows OS and kernel information |
| `who` | Shows who is logged in |
| `top` | Live view of processes and resource usage (press `q` to quit) |

### Output redirection

| Command | What it does |
|---|---|
| `command > file.txt` | Writes output to a file (creates it or **overwrites** it) |
| `command >> file.txt` | **Appends** output to the end of a file |

### Organising files

| Command | What it does |
|---|---|
| `mkdir -p a/b/c` | Creates nested directories |
| `cp -r dir backup/` | Copies a directory |
| `mv old new` | Moves or renames |
| `rm file` | Deletes a file |

### Archive and compress with tar

```bash
tar -czf archive.tar.gz file1 file2
```

- `c` create, `z` compress with gzip, `f` the archive file name that follows
- It makes a compressed `.tar.gz` archive, which is not the same format as `.zip`
- List the contents: `tar -tzf archive.tar.gz`
- Extract: `tar -xzf archive.tar.gz`

### Check kernel messages and filter errors

```bash
sudo dmesg | grep -iE 'fail|error' > errors.txt
```

- `dmesg` prints kernel messages (hardware, drivers, boot problems)
- `|` pipes the output into the next command
- `grep -i` ignores upper and lower case (case-insensitive)
- `grep -E` allows several patterns at once, separated by `|` (here: fail or error)
- `>` saves the result to a file

### Compare files and directories

```bash
diff file1 file2
diff -r dir1 dir2 > differences.txt
```

- `diff` shows the lines that differ
- `-r` compares directories recursively
- With directories, it also reports files that exist in only one of them
- Use `>>` instead of `>` to add to an existing report

### My findings

- A pipeline (`dmesg | grep | >`) lets me find, filter and save a result in a single line, like a small incident report.
- `>` replaces a file's contents and `>>` appends, so use `>>` when keeping earlier results.
