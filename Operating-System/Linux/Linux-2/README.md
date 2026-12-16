# TryHackMe: Linux Fundamentals Part 2 Writeup

> **Category:** Operating Systems | **Difficulty:** Easy | **Platform:** TryHackMe

In this room I went from basic terminal use to working like a real analyst: logging into a remote machine over SSH, using flags to reveal hidden files, copying and moving files, learning where things live on a Linux system, and switching users to access files I was not allowed to read before.

> **Mission:** go from "I can type `ls`" to "I can SSH into a box, dig out hidden files, move things around, and switch users to read what I wasn't supposed to see."

Previous room: [Linux 1](../Linux-1/README.md)

---

## Table of Contents

1. [TL;DR](#tldr)
2. [Task 1: Remote access with SSH](#task-1-remote-access-with-ssh)
3. [Task 2: Flags, making commands do more](#task-2-flags-making-commands-do-more)
4. [Task 3: Creating, copying, moving, deleting](#task-3-creating-copying-moving-deleting)
5. [Task 4: The Linux filesystem map](#task-4-the-linux-filesystem-map)
6. [Task 5: Permissions, users and groups](#task-5-permissions-users-and-groups)
7. [Key takeaways](#key-takeaways)
8. [Command cheat line](#command-cheat-line)

---

## TL;DR

| Skill | Commands | Why it matters in security |
|---|---|---|
| Remote access | `ssh` | Almost every Linux server you'll ever touch is reached this way |
| Flags & help | `ls -a`, `-l`, `-lh`, `--help`, `man` | Hidden files are where interesting things live |
| File handling | `touch`, `mkdir`, `cp`, `mv`, `rm` | Moving evidence, staging files, cleaning up |
| Filesystem map | `/etc`, `/var`, `/root`, `/tmp` | Knowing *where* to look saves hours |
| Permissions & users | `ls -l`, `su -l` | Privilege = access. Understanding it is the core of privilege escalation |

---

## Task 1: Remote access with SSH

**Concept:** SSH is an encrypted tunnel to another machine. Anything sent is unreadable in transit and only revealed at the destination. Linux servers usually have no desktop, so SSH is how you get a command line on them.

You only need two things:

1. The machine's **IP address**
2. A **username and password** for an account on it

```bash
ssh tryhackme@<MACHINE_IP>
```

The password prompt shows **nothing** while you type. That is normal behaviour, not a bug. Type it and press Enter.

Once connected, the prompt changes and every command runs on the **remote** box, not my own machine.

**Q: What two key pieces of information do we need to know about the machine we want to log into?**
→ The IP address, and the username and password of an account on that machine.

*Example: logging in over SSH (prompt changes to the remote machine)*

![ssh login](images/ssh-login.png)

---

## Task 2: Flags, making commands do more

A command on its own does its basic job. A **flag** (hyphen + option) changes its behaviour.

```bash
ls            # shows only visible items
ls -a         # -a = all, also shows hidden items (names starting with .)
ls -lh        # -l = long detailed view, -h = human-readable sizes
ls --help     # quick list of options
man ls        # full manual page (arrows to scroll, q to quit)
```

The key insight: **a plain `ls` lied to me by omission.** There was a hidden folder sitting in the home directory the whole time, and only `-a` revealed it.

**Q: What argument can we use to see what arguments a command accepts?**
→ `--help`

**Q: What is the name of the hidden folder?**
→ Ran `ls -a` in the home directory. Hidden folder: `<REDACTED>` *(fill in your answer)*

*Example: `ls` vs `ls -a` (the hidden folder only appears with `-a`)*

![ls vs ls -a](images/ls-a.png)

`ls -lh` is also worth trying here. It adds permissions, owner, group, size and date, which sets up Task 5.

---

## Task 3: Creating, copying, moving, deleting

| Command | Meaning | Example |
|---|---|---|
| `touch` | create an empty file | `touch recipe` |
| `mkdir` | make a directory | `mkdir mydirectory` |
| `cp` | copy (original stays) | `cp recipe recipe2` |
| `mv` | move **or rename** | `mv recipe recipe2` |
| `rm` | delete (no recycle bin!) | `rm file` / `rm -R folder` |

Things worth remembering:

- `cp` and `mv` both read as *"take THIS, put it THERE"*. The only difference is whether the original survives.
- `mv` doubles as the rename command. There is no separate `rename`.
- Deleting a **folder** needs `-R` (recursive). Plain `rm` only removes files.
- Full paths work everywhere: `mkdir Documents/Homework/Assignment1`.
- `touch` only makes blank files. To put content in, use `echo` or an editor (next room).

**Q: What command would you use to copy the file `important` to a new file called `homework`?**
→ `cp important homework`

**Challenge: copy the file `note` into the `Documents` directory.**

```bash
cp note Documents
```

The terminal then displays the flag (press Enter once it appears).

**Flag:** `THM{****-******}` *(redacted, go earn it!)*

*Example: copying `note` into `Documents` (flag redacted)*

![cp flag](images/cp-flag.png)

---

## Task 4: The Linux filesystem map

Think of the filesystem as a tree. **`/`** is the trunk (this is "root"), the main directories are branches, and files are leaves.

```
/
├── etc    → system & program configuration (sudoers lives here)
├── var    → data that changes often (databases, backups, /var/log = logs)
├── root   → home directory of the ROOT USER
├── tmp    → temporary files, wiped on reboot, writable by anyone
└── home   → regular users' home directories
```

Two traps I want to remember:

- The root **user's** home is `/root`, **not** `/home/root`.
- `/tmp` is writable by *any* user, which makes it a classic spot for staging files during an engagement.

**Q: Where would we expect logs to be stored?**
→ `/var/log`

**Q: If I were the root user, where would I expect my files to be stored?**
→ `/root`

---

## Task 5: Permissions, users and groups

Run `ls -l` and each line starts with a permissions string:

```
-rw-r--r-- 1 tryhackme tryhackme 0 Feb 19 10:37 file1
```

Decoded:

```
 -  rw-  r--  r--
 │   │    │    └── OTHERS: everyone else (read only)
 │   │    └─────── GROUP:  users in the file's group (read only)
 │   └──────────── OWNER:  the user who owns it (read + write)
 └──────────────── type:   - means a regular file
```

- `r` = read (open it)
- `w` = write (change it)
- `x` = execute (run it as a script/program)
- `-` = not allowed

A file has **one owner** and can be assigned to a **group** with its own separate permissions. That lets you give a team different powers from the owner without changing who owns the file.

### Switching users with `su`

Like a school: students use limited accounts so they can't touch each other's grades, and admins only step up to a powerful account when needed. `su` is how you move between accounts. You need the target user's password (unless you are root or using `sudo`).

```bash
su -l user2
```

`-l` starts a **login shell**, so I inherit the new user's environment, closer to actually logging in as them.

**Q: What would the command be to switch to the user `user2`?**
→ `su -l user2`

**Challenge: read the file `important` as `user2`.**

```bash
su -l user2        # password: user2
cat important
```

As `tryhackme` the file was off-limits. As `user2` it opens right up.

**Flag:** `THM{****}` *(redacted)*

*Example: denied as `tryhackme`, access granted after `su -l user2` (flag redacted)*

![su user2](images/su-user2.png)

---

## Key takeaways

1. **Hidden ≠ secure.** A single `-a` flag reveals dot-files. Always check.
2. **`--help` and `man` are free documentation.** No need to memorise every flag.
3. **`mv` is also rename; `rm` has no undo.** Double-check before running.
4. **Know the map.** `/etc` for configs, `/var/log` for logs, `/tmp` for scratch, `/root` for root's stuff.
5. **Permissions are access.** The question "who can read, write, run this?" is the foundation of privilege escalation, which is where this is all heading.

## Command cheat line

```
ssh user@ip   ls -a -l -lh   --help   man cmd
touch f   mkdir d   cp a b   mv a b   rm f   rm -R d
su -l user    /etc  /var/log  /root  /tmp
```

---

*Part of my [TryHackMe writeups](../../README.md). Previous: [Linux 1](../Linux-1/README.md).*
