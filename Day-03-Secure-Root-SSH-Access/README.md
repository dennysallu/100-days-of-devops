# Day 3: Secure Root SSH Access

## 1. Objective

Disable direct SSH root login on all three application servers (`stapp01`, `stapp02`, and `stapp03`) in the Stratos Datacenter.

This task demonstrates SSH security configuration and how administrators can restrict direct root access to Linux servers.

## 2. Task Requirements

### Original Task

<img width="597" height="146" alt="day-03-task-requirements" src="https://github.com/user-attachments/assets/f4b52991-acb9-4c99-bc4a-83907f66c882" />

### Requirements Breakdown

- Target servers: App Server 1, App Server 2, and App Server 3.
- Hostnames: `stapp01`, `stapp02`, and `stapp03`.
- Configuration file: `/etc/ssh/sshd_config`
- SSH parameter: `PermitRootLogin`
- Required value: `no`
- Apply the changes to the running SSH service on all three servers.

## 3. Linux and SSH Concepts

### SSH (Secure Shell)

SSH is a network protocol used to securely connect to remote systems and execute commands over an encrypted connection.

System administrators commonly use SSH to manage Linux servers remotely.

### SSH Daemon (`sshd`)

`sshd` is the SSH server daemon that listens for incoming SSH connections and handles authentication and remote sessions.

Its main configuration file is:

```bash
/etc/ssh/sshd_config
```

### Root Login

The root account is the superuser account in Linux. It has administrative privileges and can perform system-level operations.

Allowing direct root login over SSH can increase security risks because an attacker could attempt to authenticate directly as the privileged account.

### PermitRootLogin

`PermitRootLogin` is an SSH server configuration directive that controls whether the root account can log in through SSH.

The required setting for this task is:

```text
PermitRootLogin no
```

This disables direct SSH login for the root account.

## 4. Implementation

The configuration change was applied individually to all three application servers.

### Step 1: Connect to the Application Servers

The KodeKloud lab provides three separate terminal sessions, each connected to an application server.

The server details are:

| Terminal | Server | Login User |
|---|---|---|
| Terminal 1 | `stapp01` | `tony` |
| Terminal 2 | `stapp02` | `steve` |
| Terminal 3 | `stapp03` | `banner` |

Verify the target hostname in each terminal:

```bash
hostname
```

Expected hostnames:

```text
stapp01
stapp02
stapp03
```

### Step 2: Inspect the Existing SSH Configuration

Before modifying the configuration, inspect the current `PermitRootLogin` setting on each server.

Execute:

```bash
sudo grep -i '^[[:space:]]*PermitRootLogin' /etc/ssh/sshd_config
```

This command:

- `sudo` – Executes the command with administrative privileges.
- `grep` – Searches for matching text in a file.
- `-i` – Performs a case-insensitive search.
- `^[[:space:]]*` – Matches optional whitespace at the beginning of a line.
- `PermitRootLogin` – Searches for the SSH root login directive.

The initial configuration showed:

```text
PermitRootLogin yes
```

This indicated that direct root SSH login was permitted by the existing configuration.

### Step 3: Edit the SSH Configuration File

Open the SSH configuration file using the `vi` editor on each application server.

Execute:

```bash
sudo vi /etc/ssh/sshd_config
```

Locate the `PermitRootLogin` directive.

Change its value to:

```text
PermitRootLogin no
```

If the directive is commented out, uncomment it and set the value to `no`.

**Saving the changes in vi:**

1. Press `Esc` to leave insert mode.
2. Type `:wq`
3. Press `Enter` to save the file and exit.

Repeat this configuration change on:

- `stapp01`
- `stapp02`
- `stapp03`

### Alternative Method: Using `sed` to Modify the SSH Configuration

Instead of manually editing `/etc/ssh/sshd_config` using `vi` or `vim`, administrators can use `sed` to modify the configuration directly from the command line.

This approach is particularly useful when applying the same configuration change across multiple servers or automating administrative tasks.

**Step 1: Back up the SSH configuration file**

```bash
sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak
```

This creates a backup of the original configuration before making changes.

**Step 2: Update the `PermitRootLogin` directive**

```bash
sudo sed -i 's/^PermitRootLogin.*/PermitRootLogin no/' /etc/ssh/sshd_config
```

Command explanation:

- `sed` – Stream editor used to modify text.
- `-i` – Applies changes directly to the file.
- `s/old/new/` – Replaces matching text with the specified value.
- `PermitRootLogin no` – Sets the directive to disable direct root SSH login.

*Note: This command assumes an active `PermitRootLogin` directive already exists in the file. If the directive is absent or commented out, it needs to be handled separately.*

**Step 3: Validate and apply the configuration**

```bash
sudo sshd -t
sudo systemctl reload sshd
```

**Step 4: Verify the effective configuration**

```bash
sudo sshd -T | grep -i permitrootlogin
```

Expected output:

```text
permitrootlogin no
```

**Note:** This is an alternative method for reference. The primary implementation in this lab used the `vi` editor.

### Step 4: Validate the SSH Configuration

After editing the configuration file, validate it on each server.

Execute:

```bash
sudo sshd -t
```

The `sshd -t` command checks the SSH daemon configuration for syntax errors.

If the command completes without displaying an error, the configuration has passed the syntax check.

### Step 5: Reload the SSH Service

Apply the updated configuration by reloading the SSH service on each application server.

Execute:

```bash
sudo systemctl reload sshd
```

**Why reload instead of restart?**

- `reload` makes the SSH daemon re-read its configuration without unnecessarily terminating existing SSH sessions.
- `restart` stops and starts the service, which is generally unnecessary for this configuration change.

The reload command completed without errors on all three servers.

### Step 6: Verify the Effective SSH Configuration

Finally, verify that the running SSH configuration has the required setting.

Execute:

```bash
sudo sshd -T | grep -i permitrootlogin
```

The `sshd -T` command displays the effective SSH configuration after processing the settings.

Expected output:

```text
permitrootlogin no
```

This verification was performed on all three application servers.

### Verification Screenshots

**App Server 1 – stapp01**

<img width="524" height="63" alt="day-03-stapp01-verification" src="https://github.com/user-attachments/assets/e154bccc-bfe9-4d8b-9dfb-8d32c2beca1b" />

**App Server 2 – stapp02**

<img width="520" height="69" alt="day-03-stapp02-verification" src="https://github.com/user-attachments/assets/731052a3-515d-40b4-aea2-9cdb96efa408" />

**App Server 3 – stapp03**

<img width="533" height="66" alt="day-03-stapp03-verification" src="https://github.com/user-attachments/assets/80f48294-9b37-4e4c-8d55-486bb0606bf3" />

## 5. Verification Checklist

- [x] Connected to App Server 1 (`stapp01`).
- [x] Connected to App Server 2 (`stapp02`).
- [x] Connected to App Server 3 (`stapp03`).
- [x] Inspected the existing SSH configuration.
- [x] Set `PermitRootLogin no` on all three servers.
- [x] Validated the SSH configuration using `sshd -t`.
- [x] Reloaded the SSH service using `systemctl reload sshd`.
- [x] Verified the effective configuration using `sshd -T`.
- [x] Confirmed `permitrootlogin no` on all three servers.

## 6. Key Takeaways

- SSH provides secure remote access to Linux servers.
- `sshd_config` contains the SSH server configuration.
- `PermitRootLogin` controls direct root login through SSH.
- Setting `PermitRootLogin no` disables direct SSH root login.
- `sshd -t` checks the SSH configuration for syntax errors.
- `systemctl reload sshd` applies configuration changes without unnecessarily terminating existing SSH sessions.
- `sshd -T` displays the effective SSH configuration.

## 7. Conclusion

Successfully disabled direct SSH root login on all three application servers (`stapp01`, `stapp02`, and `stapp03`) in the Stratos Datacenter.

The configuration was validated, the SSH service was reloaded, and the effective configuration was verified on each server.

This exercise demonstrates an important Linux security practice: restricting direct root access through SSH to reduce the risk of unauthorized privileged access.

---

**Challenge:** Day 3 – Secure Root SSH Access  
**Platform:** KodeKloud – 100 Days of DevOps
