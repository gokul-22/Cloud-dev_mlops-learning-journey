# SadServers: Runaway Log File (Easy)

A short incident write-up from a hands-on troubleshooting scenario on [SadServers](https://sadservers.com). I'm keeping it high level, with no step-by-step answer key.

## Scenario

A developer's application kept writing to `/var/log/bad.log`. The file kept growing, and left alone it could fill the disk and bring the server down.

## Approach

I treated it like a NOC incident: find the file, find who is writing to it, stop the source.

1. **Locate the file and read the clues.** The task pointed at `/var/log`.
2. **Watch it live.** `tail -f /var/log/bad.log` shows new lines as they are written.
3. **Check the file details.** `ls -l /var/log/bad.log` for permissions, owner, group and size.
4. **Look at running processes.** `ps auxf` shows the process tree.
5. **Find which process has the file open.** `fuser /var/log/bad.log` prints the PID of the process using it. (`lsof /var/log/bad.log` also works.)
6. **Stop the process.** `kill <PID>`, escalating to `kill -9 <PID>` only if it ignores the normal signal.
7. **Confirm.** Check the file stops growing: `ls -l /var/log/bad.log` a few seconds apart, or `tail -f` shows no new lines.

## Commands used

| Command | Why |
|---|---|
| `ls -l <file>` | Permissions, owner, size |
| `tail -f <file>` | Watch a log live |
| `ps auxf` | List processes as a tree |
| `fuser <file>` | Find the PID using a file |
| `kill <PID>` | Stop the process |

## Lessons

- The same checks I use in a NOC apply here: confirm the symptom, find the source, stop it, confirm it stopped.
- Killing the process stops the growth, but the real fix is in the application's logging (log rotation, log level, or a bug).
- Always double-check the PID before killing it.

## What I'd also check in a real incident

- `df -h` to see how full the disk is.
- Whether the file should be truncated or rotated afterwards. Deleting a file that a running process still holds open does not free the space until the process stops.
- Set up `logrotate` so logs can't grow forever.
- Add a disk usage alert so it's caught before the server goes down.
