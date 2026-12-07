# Day 1: Linux User Setup with Non-Interactive Shell

## 1. Objective

Create a Linux user named `john` with a non-interactive login shell on App Server 3 (`stapp03`).

This task demonstrates Linux user administration and the use of non-interactive shells to restrict interactive login access.

## 2. Task Requirements

### Original Task

<img width="610" height="255" alt="Day 1 - Original KodeKloud task requirements" src="https://github.com/user-attachments/assets/294338cd-35b6-4e44-8698-47bc1f363ffa" />

### Requirements Breakdown

- Target server: App Server 3
- Hostname: `stapp03`
- Username: `john`
- Login shell: `/sbin/nologin`
- Connect to the application server from the jump host using SSH.
- Use `sudo` to create the user.

## 3. Linux Concepts

### Linux User Accounts

Linux user accounts represent identities used to access system resources. Each account has a username, UID, primary group, home directory and configured login shell.

### Login Shell

A login shell is the command interpreter assigned to a user when they log in.

Common examples include:

- `/bin/bash`
- `/bin/sh`
- `/bin/zsh`

### Non-Interactive Shell

A non-interactive shell prevents a user from obtaining a normal interactive command-line session.

`/sbin/nologin` is commonly used for service accounts and other accounts that should not have interactive login access.

## 4. Implementation

### Step 1: Connect to the Jump Host

The KodeKloud lab provides access to the infrastructure through a jump host.

The terminal initially opens on the jump host.

### Step 2: Connect to App Server 3

Execute:

```bash
ssh banner@stapp03
```

Here:

- `ssh` establishes a secure remote connection.
- `banner` is the application server username provided by the lab.
- `stapp03` is the hostname of App Server 3.

Enter the password when prompted.

Verify the hostname:

```bash
hostname
```

Expected output:

```text
stapp03
```

### Step 3: Create the User with a Non-Interactive Shell

Execute:

```bash
sudo useradd -s /sbin/nologin john
```

**Command explanation:**

- `sudo` – Executes the command with administrative privileges.
- `useradd` – Creates a new Linux user account.
- `-s` – Specifies the user's login shell.
- `/sbin/nologin` – Sets a non-interactive login shell.
- `john` – The username being created.

If the command completes without an error, the user creation command has been accepted.

### Step 4: Verify the User Account

Check whether the account exists:

```bash
id john
```

This displays the user's UID, primary group and supplementary groups.

Next, inspect the account entry:

```bash
getent passwd john
```

Expected output format:

```text
john:x:<UID>:<GID>::/home/john:/sbin/nologin
```

The UID and GID values are assigned by the system and may differ.

### Implementation Screenshot

The following screenshot shows the user creation and account verification.

<img width="605" height="291" alt="Day 1 - User creation and account verification" src="https://github.com/user-attachments/assets/7741b9ce-fc01-4930-947b-9ccaa40db7e0" />

### Step 5: Verify the Login Shell

Execute:

```bash
getent passwd john | cut -d: -f7
```

Expected output:

```text
/sbin/nologin
```

This confirms that the account is configured with the required non-interactive shell.

## 5. Verification Checklist

- [x] Connected to App Server 3 (`stapp03`).
- [x] Created the user `john`.
- [x] Configured `/sbin/nologin` as the login shell.
- [x] Verified the account using `id` and `getent passwd`.
- [x] Confirmed the configured login shell.

## 6. Key Takeaways

- `useradd` is used to create Linux user accounts.
- The `-s` option specifies a user's login shell.
- `/sbin/nologin` prevents normal interactive login.
- `id` displays user and group information.
- `getent passwd` retrieves account information from the system's configured user databases.
- SSH allows administrators to securely connect to remote Linux servers.

## 7. Conclusion

Successfully created the Linux user `john` on App Server 3 (`stapp03`) with `/sbin/nologin` configured as its login shell.

This exercise demonstrates a basic Linux account-management practice that is useful when creating accounts that require a system identity but should not have interactive login access.

---

**Challenge:** Day 1 – Linux User Setup with Non-Interactive Shell  
**Platform:** KodeKloud – 100 Days of DevOps
