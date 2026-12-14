# TryHackMe: Linux 1 (Beginner Room) Writeup

> **Category:** Operating Systems | **Difficulty:** Beginner | **Platform:** TryHackMe

In this room I used my first Linux terminal and learned the basic commands every cyber security learner needs: finding out who I am, moving around the file system, searching for information, and combining commands.

---

## Table of Contents

1. [Where is Linux used?](#1-where-is-linux-used)
2. [Who are you on this machine?](#2-who-are-you-on-this-machine)
3. [Moving around the system](#3-moving-around-the-system)
4. [Searching for things](#4-searching-for-things)
5. [Combining commands and saving output](#5-combining-commands-and-saving-output)
6. [Command cheat sheet](#6-command-cheat-sheet)
7. [Key takeaways](#7-key-takeaways)

---

## 1. Where is Linux used?

Linux is an Operating System (OS) like Windows, but it is lightweight and used almost everywhere. It powers:

- Websites we visit
- Car entertainment and control panels
- Point of Sale (PoS) systems such as shop tills
- Critical infrastructure such as traffic light controllers and industrial sensors
- Phones and other small computing devices

**Why it matters for security:** most servers and many target machines run Linux, and a lot of security work (running tools, reading logs, hunting attackers) happens in the terminal.

---

## 2. Who are you on this machine?

The terminal works like a conversation: I type a **command**, Linux replies with **output**.

| Command | Purpose |
|---------|---------|
| `whoami` | Shows which user I am on the system |
| `echo` | Prints the text I give it |

```bash
$ whoami
tryhackme

$ echo TryHackMe
TryHackMe

$ echo "hello world"
hello world
```

**What I learned**

- Knowing the current user tells me what access I have. In security work I often switch between users.
- Text with multiple words must be wrapped in quotes.
- `echo` is the first step toward creating output and sending it somewhere (see section 5).
- Tip: the up and down arrow keys scroll through previous commands.

**Questions**

| Question | Answer |
|----------|--------|
| Command to find out who we are? | `whoami` |
| Command to output some text? | `echo` |

---

## 3. Moving around the system

| Command | Purpose |
|---------|---------|
| `ls` | List what is in the current folder |
| `cd` | Change directory (move into a folder) |
| `cat` | Show the contents of a file |
| `pwd` | Print working directory ("where am I?") |

**My workflow**

```bash
$ ls              # see what is in my home folder
$ cd <folder>     # enter a folder
$ ls              # check what is inside now
$ cat <file>      # read a file
$ pwd             # check my location if I get lost
```

**Notes**

- The folder I am currently in is called the **working directory**.
- Linux colours items by type. On this machine folders are blue.
- Navigating by keyboard feels slow at first, but becomes faster than a mouse with practice.

**Questions**

For this part I ran `ls` to count the folders, used `cd` to open the one that contained a file, and read the file with `cat`. (Your machine shows the answers, so try it yourself.)

---

## 4. Searching for things

Real systems have huge amounts of text and logs, so searching by hand is not realistic.

| Command | Searches | Example |
|---------|----------|---------|
| `find` | File **names** | `find -name passwords.txt` |
| `grep` | Text **inside** files | `grep "password123" passwords.txt` |

**Task:** `access.log` (a web server log, hundreds of lines long) in the home folder contains a flag.

```bash
$ cd /home/tryhackme
$ grep "THM" access.log
```

`grep` prints only the lines that contain `THM`, which reveals the flag instantly.

**Flag:** *(solve it on your own machine)*

**What I learned**

- `find` answers "where is the file?", `grep` answers "which line has this text?".
- Together they save huge amounts of time when working with logs.

---

## 5. Combining commands and saving output

Operators tell Linux how to run commands together.

| Operator | Meaning |
|----------|---------|
| `&` | Run the command in the background |
| `&&` | Run the second command only after the first one finishes |
| `>` | Redirect output into a file (**overwrites** existing content) |
| `>>` | Redirect output into a file (**appends** to the end) |

```bash
$ echo "TryHackMe" > thm      # creates file thm
$ echo "thm" >> thm           # adds a new line at the bottom
$ cat thm
TryHackMe
thm
```

Notice that `>>` kept the old text, while `>` would have replaced it.

**Questions**

| Question | Answer |
|----------|--------|
| Operator that waits for the first command to finish? | `&&` |
| Redirector that saves output without overwriting? | `>>` |

---

## 6. Command cheat sheet

| Command | Meaning |
|---------|---------|
| `whoami` | Current user |
| `echo "text"` | Print text |
| `ls` | List files and folders |
| `cd folder` | Move into a folder |
| `cat file` | Show file contents |
| `pwd` | Show current location |
| `find -name file` | Find a file by name |
| `grep "text" file` | Search for text inside a file |
| `cmd &` | Run in background |
| `cmd1 && cmd2` | Run cmd2 after cmd1 finishes |
| `cmd > file` | Save output (overwrite) |
| `cmd >> file` | Save output (append) |

---

## 7. Key takeaways

- The terminal is a conversation of instructions and outputs.
- Always know **who you are** (`whoami`) and **where you are** (`pwd`).
- `find` locates files and `grep` locates text inside them.
- `>` overwrites, `>>` appends. Choose carefully.
- These building blocks are used constantly in cyber security work.

---

*Writeup by [ravneet999-cyber](https://github.com/ravneet999-cyber). Part of my TryHackMe learning journey.*
