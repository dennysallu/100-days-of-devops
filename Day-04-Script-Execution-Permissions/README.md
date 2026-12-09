# Day 4: Script Execution Permissions

## 1. Objective

Grant executable permissions to the Bash script `/tmp/xfusioncorp.sh` on App Server 2 (`stapp02`) in the Stratos Datacenter.

The task also requires ensuring that all users have permission to execute the script directly.

This exercise demonstrates Linux file permissions and how administrators can manage executable access using the `chmod` command.

## 2. Task Requirements

### Original Task

<img width="587" height="194" alt="day-04-task-requirements" src="https://github.com/user-attachments/assets/d14130e9-ebbf-47ea-8d44-962aa7b4dd1f" />

### Requirements Breakdown

- Target server: App Server 2.
- Hostname: `stapp02`.
- Login user: `steve`.
- Script path: `/tmp/xfusioncorp.sh`.
- Grant executable permissions to the script.
- Ensure all users can execute the script.
- Users must be able to execute it directly using `/tmp/xfusioncorp.sh`.

## 3. Linux Concepts

### Linux File Permissions

Linux uses file permissions to control access to files and directories.

There are three permission categories:

- **Owner:** Permissions assigned to the file owner.
- **Group:** Permissions assigned to the file's group.
- **Others:** Permissions assigned to all other users.

Linux provides three basic file permissions:

| Permission | Symbol | Numeric Value | Description |
|---|---|---:|---|
| Read | `r` | 4 | Allows reading the file. |
| Write | `w` | 2 | Allows modifying the file. |
| Execute | `x` | 1 | Allows executing the file. |

### chmod Command

The `chmod` command is used to change file permissions in Linux.

It supports both numeric and symbolic permission formats.

For example:

```bash
chmod 755 filename
```

This assigns the following permissions:

| User Category | Numeric Value | Permissions |
|---|---:|---|
| Owner | 7 | Read, Write, Execute (`rwx`) |
| Group | 5 | Read, Execute (`r-x`) |
| Others | 5 | Read, Execute (`r-x`) |

Therefore, `755` allows the owner to read, modify and execute the file, while group members and other users can read and execute it.

## 4. Implementation

The permission change was performed on App Server 2 (`stapp02`).

### Step 1: Connect to App Server 2

From the jump host, establish an SSH connection:

```bash
ssh steve@stapp02
```

Here:

- `ssh` – Establishes a secure remote connection.
- `steve` – Login username provided by the lab.
- `stapp02` – Hostname of App Server 2.

Verify the server hostname:

```bash
hostname
```

Expected output:

```text
stapp02
```

### Step 2: Inspect the Existing Script Permissions

Before modifying the permissions, inspect the script:

```bash
ls -l /tmp/xfusioncorp.sh
```

The initial output showed:

```text
---------- 1 root root 40 Dec 9 17:23 /tmp/xfusioncorp.sh
```

This indicated that the script did not have any read, write or execute permissions assigned.

The file was owned by `root` and belonged to the `root` group.

### Step 3: Grant Executable Permissions

Execute the following command:

```bash
sudo chmod 755 /tmp/xfusioncorp.sh
```

**Command explanation:**

- `sudo` – Executes the command with administrative privileges.
- `chmod` – Changes the file permissions.
- `755` – Grants read, write and execute permissions to the owner, and read and execute permissions to the group and others.
- `/tmp/xfusioncorp.sh` – Specifies the target script.

This ensures that all users have permission to execute the script.

### Step 4: Verify the Updated Permissions

After changing the permissions, verify the result:

```bash
ls -l /tmp/xfusioncorp.sh
```

Expected output:

```text
-rwxr-xr-x 1 root root 40 Dec 9 17:23 /tmp/xfusioncorp.sh
```

**Permission breakdown:**

- Owner (`root`): `rwx` – Read, Write and Execute.
- Group (`root`): `r-x` – Read and Execute.
- Others: `r-x` – Read and Execute.

The `x` permission is present for all three categories, confirming that all users can execute the script.

### Permission Verification Screenshot

<img width="608" height="233" alt="day-04-permission-verification" src="https://github.com/user-attachments/assets/31ef04d8-29d8-431b-aa5b-a1b75bfd2945" />

### Step 5: Verify Direct Script Execution

The task specifically requires that users should be able to execute the script directly.

Execute:

```bash
/tmp/xfusioncorp.sh
```

The command executed successfully and returned:

```text
Welcome To KodeKloud
```

This confirms that the script can be executed directly without explicitly invoking the Bash interpreter.

### Direct Execution Screenshot

<img width="355" height="68" alt="day-04-script-execution" src="https://github.com/user-attachments/assets/94fb7246-ff55-4dbc-afd3-e2c606a055f5" />

## 5. Verification Checklist

- [x] Connected to App Server 2 (`stapp02`).
- [x] Verified the server hostname.
- [x] Inspected the initial permissions of `/tmp/xfusioncorp.sh`.
- [x] Granted permissions using `sudo chmod 755`.
- [x] Verified the updated permissions using `ls -l`.
- [x] Confirmed that owner, group and others have execute permission.
- [x] Successfully executed the script directly.
- [x] Verified the expected output: `Welcome To KodeKloud`.

## 6. Key Takeaways

- Linux file permissions control access to files and directories.
- `chmod` is used to modify file permissions.
- Numeric permission `4` represents read, `2` represents write and `1` represents execute.
- Permission `755` grants `rwx` to the owner and `r-x` to the group and others.
- `ls -l` displays file permissions, ownership and other file details.
- Executable scripts can be run directly when the execute permission is granted and the script has a valid interpreter declaration.

## 7. Conclusion

Successfully granted executable permissions to `/tmp/xfusioncorp.sh` on App Server 2 (`stapp02`) using the `chmod 755` command.

Verified the updated permissions using `ls -l` and confirmed successful direct execution of the script.

This exercise demonstrates how Linux administrators can manage file permissions and provide appropriate execution access to multiple users.

---

**Challenge:** Day 4 – Script Execution Permissions  
**Platform:** KodeKloud – 100 Days of DevOps
