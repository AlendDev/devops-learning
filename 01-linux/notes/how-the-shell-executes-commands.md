# How the Shell Executes Commands

## 

1. The shell reads the first word of the inpu,
2. Searches the directories in my `PATH` for an executable with that exact name of the command typed.
3. If that it command is found it startsit.
4. It passes everything else I typed to that executable.

# For Example

"docker run nginx"

The shell looks at the first word "docker", it searches the directories in the PATH for an executable called "docker". If it finds it, it starts Docker.

Then it passes:

"run nginx" to Docker.

Then docker understands the run nginx. The shell doesn't.

The shell has no idea what `run` means.

# Another example

```bash
git status
```

The shell:

* reads `git`
* searches for the Git executable
* starts Git
* passes `status` to Git

Git understands `status`.

The shell doesn't.

---

# What actually is a command?

A command is simply the **first word typed.

Examples of this maybe "git", "docker" or "code".

The shell doesn't differentiate them it only asks "Can I find an executable with this name?".

---

# What is an executable?

An executable is a file that can be run.

Examples of this:
/usr/bin/git
/usr/local/bin/docker
/usr/local/bin/code

The name of the executable is decided by the developer.

# PATH

PATH is a list of directories. When I type a command, the shell searches those directories until it finds an executable with the same name as the command.

Example:

```text
/usr/local/bin
/usr/bin
/bin
```

It's basically a list of places where the shell looks for programs.

---

# What does `which` do?

This finally made sense.

`which` performs the same search that the shell normally performs.

The difference is:

It **doesn't run** the executable.

It only tells me where it found it.

Example:

```bash
which git
```

Output:

```text
/usr/bin/git
```

Meaning:

> "If you typed `git`, this is the executable I would run."

---

# What does `grep` do?

Completely different.

`grep` searches for text.

Example:

```bash
grep Linux notes.md
```

The shell:

* finds the `grep` executable
* starts it
* passes:

```text
Linux
notes.md
```

to `grep`.

Now **grep** decides:

* `Linux` = what to search for
* `notes.md` = where to search

The shell doesn't know that.

---

# The biggest thing I misunderstood

I thought the shell understood my whole command.

It doesn't.

It only understands enough to:

* find the executable
* start the executable
* hand over the remaining arguments

Everything after that is the executable's responsibility.

---

# `which` vs `grep`

I kept mixing these up.

### `which`

Searches for an executable.

Example:

```bash
which terraform
```

Meaning:

> "Where is the executable called `terraform`?"

---

### `grep`

Searches for text.

Example:

```bash
grep Linux notes.md
```

Meaning:

> "Find the word Linux inside this file."

---

# Mental picture

The shell is like a receptionist.

I say:

```text
docker run nginx
```

The receptionist hears:

> "Docker."

The receptionist finds Docker and says:

> "Someone wants to talk to you."

Docker now receives:

```text
run nginx
```

Docker understands what that means.

The receptionist doesn't.

---

# Things I want future me to remember

✅ The shell only looks at the **first word**.

✅ The shell searches the directories in `PATH`.

✅ It looks for an executable with the same name as the first word.

✅ If it finds one, it starts it.

✅ Everything after the first word is passed to that executable.

✅ The executable interprets the remaining arguments.

✅ `which` searches for executables.

✅ `grep` searches for text.

✅ Executables are just files that can be run.

✅ The developers decide what the executable is called.

---

# Questions that helped me understand

* What is a command?
* Is a command the same as a program?
* What is an executable?
* Why is the executable called `code`?
* How can the executable have the same name as the command?
* Who interprets the second word?
* Why doesn't the shell understand `run`?
* Why does `which` return a path?
* What is PATH actually used for?
* Why do I get `command not found`?

---

# One sentence I never want to forget

> **The shell finds the right executable. The executable does the actual work.**
