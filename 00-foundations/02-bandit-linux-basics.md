# Learning Linux commands with Bandit (levels 0 to 5)

**Date:** December 22, 2026
**Machine:** Kali Linux on my HP EliteBook 845 G8
**Result:** I finished levels 0 to 5 and can now log in to a remote Linux machine, move around it, and search for files.

## Goal

[Bandit](https://overthewire.org/wargames/bandit/) is a free, legal game from [OverTheWire](https://overthewire.org/) that teaches Linux through small challenges. Each level hides the password for the next one. I had never used Linux before setting up this laptop, so I wanted practice with the basic commands.

I got hints from an AI assistant (Claude) along the way, including the full `file` command in level 4. The [OverTheWire rules](https://overthewire.org/rules/) allow write-ups but not publishing passwords, so there are none here.

**Spoiler warning:** the commands I used are below. If you plan to play, try the levels first.

## What I did

| Level | The challenge | What worked |
|---|---|---|
| 0 | Log in to the game server and read a file | `ssh`, `ls`, `cat readme` |
| 1 | Read a file named `-` | `cat ./-` |
| 2 | Read a file with dashes and spaces in its name | `cat ./"--spaces in this filename--"` |
| 3 | Find a hidden file | `ls -a` |
| 4 | Find the only readable file in a group | `file ./*` |
| 5 | Find one file by its size, among many folders | `find . -type f -size 1033c` |

### Level 0: logging in remotely

```bash
ssh bandit0@bandit.labs.overthewire.org -p 2220
ls
cat readme
```

`ssh` opens a session on another computer. `bandit0` is the username and `-p 2220` is the port. `ls` lists files and `cat` shows what's inside one.

### Level 1: a file named `-`

```bash
cat ./-
```

`cat` treats a lone `-` as "read from the keyboard", not as a file. `./` means "in this folder", so `./-` makes it clear that I mean a file.

### Level 2: dashes and spaces

```bash
ls
cat ./"--spaces in this filename--"
```

The quotes keep the name together, because Linux uses spaces to separate the parts of a command. The `./` stops `cat` from reading the dashes as an option.

### Level 3: a hidden file

```bash
ls
cd inhere
ls -a
cat ...Hiding-From-You
```

A name that starts with a dot is hidden from a normal `ls`. The `-a` option shows everything.

### Level 4: the one readable file

```bash
ls
cd inhere
ls -a
file ./*
cat ./-file07
```

`file` checks what a file contains, whatever its name says. The `*` means "everything here", so one command checked them all. Only `-file07` came back as `ASCII text`.

### Level 5: searching by size

```bash
ls
cd inhere
find . -type f -size 1033c
cd maybehere07
ls -a
cat ./.file2
```

`find` searches a folder and everything inside it. `-type f` means files only, and `1033c` means exactly 1033 bytes. The match was a hidden file, so I needed `ls -a` again to see it.

## Problems and fixes

### "Permission denied" when logging in

**Cause:** I was using the level 1 password with the `bandit0` username. Each level is a separate user with its own password.

**Fix:** I changed the username in the command to `bandit1`.

### "Command not found" after entering a password

**Cause:** I entered the password at the `$` prompt, so Linux tried to run it as a command.

**Fix:** I waited for the `password:` prompt before entering it.

**Security lesson:** Commands can be saved in the shell history, so a real password entered there could be exposed.

### "No such file or directory" in level 4

**What I ran:** `cat ./-file00* file`

**Cause:** `file` is a command, but I put it at the end, so `cat` looked for a file with that name.

**Fix:** The command goes first, then what to use it on: `file ./*`.

### Too many results in level 5

**Cause:** I searched for `+1033c`. The `+` means "more than", so I got every larger file.

**Fix:** I removed the `+` to match the exact size.

## Why this matters for SOC work

- **Failed logins:** my wrong-username attempts are the kind of event an analyst sees in login logs. A few can be a simple mistake, but many can mean someone is guessing passwords.
- **Hidden files:** attackers can use dot files to hide their tools, so `ls -a` is a useful habit.
- **File types:** a harmful program can be renamed to look like a document. `file` checks the contents instead of trusting the name.
- **Narrowing a search:** a search that's too broad buries the result that matters, as my first `find` showed me.
