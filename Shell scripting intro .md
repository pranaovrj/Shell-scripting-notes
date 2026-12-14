
# Shell Scripting

## 1. What Is Shell Scripting?

Shell scripting is the process of automating mundane and regular tasks using scripts.

A **shell script** is a text file that contains Linux commands in a specific order to perform a certain task or operation.

## 2. Why Shell Scripting?

Shell scripting helps automate repetitive tasks, saves time, and reduces errors.

### Without Scripting

The following tasks need to be performed manually every day:

1. Login to Server
2. Check Disk
3. Check Memory
4. Restart Service
5. Take Backup
6. Logout
7. Repeat every day.

### With Scripting

1. Run Script
2. Done!

**Automation saves time and reduces errors.**

## 3. Most Linux Systems Use Bash

Most Linux systems use **Bash** by default.

### Check Current Shell

Command:

```bash
echo $SHELL
```

Example output:

```text
/bin/bash
```

## 4. Bash Scripting Basics

### Step 1: Create a Script

```bash
nano hello.sh
```

### Step 2: Write the Script

```bash
#!/bin/bash
echo "Hello World"
```

Save the file.

### Step 3: Give Execute Permission

```bash
chmod +x hello.sh
```

### Step 4: Run the Script

```bash
./hello.sh
```

### Output

```text
Hello World
```

## 5. What Is #!/bin/bash?

It is called a **Shebang**.

```bash
#!/bin/bash
```

- `#!` = Shebang
- `/bin/bash` = Bash interpreter

It tells Linux which interpreter to use when executing the script directly.

Without it, Linux may use another shell or interpreter, depending on how the script is executed.

## 6. Important Commands

| Command | Purpose |
|---|---|
| `echo $SHELL` | Check current login shell |
| `nano hello.sh` | Create a script |
| `chmod +x hello.sh` | Give execute permission |
| `./hello.sh` | Execute the script |

## 7. Key Takeaways

- Shell scripting automates repetitive tasks.
- Shell scripts contain Linux commands.
- Bash is commonly used in Linux systems.
- Shebang specifies the script interpreter.
- `chmod +x` gives execute permission.
- `./hello.sh` executes the script.
