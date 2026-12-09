# Day 5: SELinux Installation and Configuration

## 1. Objective

Install the required SELinux packages and permanently disable SELinux on App Server 2 (`stapp02`) in the Stratos Datacenter.

This task demonstrates Linux security administration, package management using DNF, and SELinux configuration.

## 2. Task Requirements

### Original Task

<img width="592" height="336" alt="day-05-task-requirements" src="https://github.com/user-attachments/assets/b67202f8-a378-4686-968c-879d691678e9" />

### Requirements Breakdown

- Target server: App Server 2.
- Hostname: `stapp02`.
- Operating system: CentOS Stream 9.
- Install the required SELinux packages.
- Permanently disable SELinux by modifying its configuration.
- Do not reboot the server, as a scheduled maintenance reboot is already planned.
- Disregard the current SELinux runtime status; the status after reboot should be `disabled`.

## 3. Linux and SELinux Concepts

### SELinux (Security-Enhanced Linux)

SELinux is a Linux security mechanism that provides Mandatory Access Control (MAC).

It enforces security policies that control how processes and users access files, directories, ports, and other system resources.

SELinux provides an additional security layer beyond traditional Linux file permissions.

### SELinux Modes

SELinux supports three operating modes:

| Mode | Description |
|---|---|
| Enforcing | SELinux security policies are enforced. |
| Permissive | Policy violations are logged, but not enforced. |
| Disabled | SELinux is disabled. |

### SELinux Configuration File

The primary configuration file is:

```bash
/etc/selinux/config
```

The `SELINUX` parameter determines the SELinux mode configured for system startup.

The available values are:

```text
SELINUX=enforcing
SELINUX=permissive
SELINUX=disabled
```

For this task, the required setting is:

```text
SELINUX=disabled
```

### DNF Package Manager

DNF (Dandified YUM) is the package manager used by CentOS Stream 9 and other RHEL-based Linux distributions.

It is used to install, update, remove, and manage software packages and their dependencies.

## 4. Implementation

The required changes were performed on App Server 2 (`stapp02`).

### Step 1: Connect to App Server 2

From the jump host, connect to App Server 2 using SSH:

```bash
ssh steve@stapp02
```

Verify the hostname:

```bash
hostname
```

Expected output:

```text
stapp02
```

Check the operating system:

```bash
cat /etc/os-release
```

The server was running CentOS Stream 9.

### Step 2: Check the Existing SELinux Packages

Before installing the required packages, check which SELinux packages are already installed.

Execute:

```bash
rpm -qa | grep -i selinux
```

The initial package check showed:

```text
libselinux-3.6-1.el9.x86_64
libselinux-utils-3.6-1.el9.x86_64
```

Check the specific required packages:

```bash
rpm -q selinux-policy selinux-policy-targeted policycoreutils
```

The output indicated that `selinux-policy` and `selinux-policy-targeted` were not installed, while `policycoreutils` was already present.

### Step 3: Install the Required SELinux Packages

Install the required packages using DNF:

```bash
sudo dnf install -y selinux-policy selinux-policy-targeted
```

Command explanation:

- `sudo` – Executes the command with administrative privileges.
- `dnf` – Package management utility.
- `install` – Installs the specified packages.
- `-y` – Automatically confirms installation prompts.
- `selinux-policy` – Provides the SELinux security policy.
- `selinux-policy-targeted` – Provides the targeted SELinux policy.

The installation completed successfully.

**Package installation – Part 1**

<img width="1383" height="1183" alt="day-05-selinux-installation-part-1" src="https://github.com/user-attachments/assets/ff6a2ffd-7050-4c80-99c3-31898220eba3" />

**Package installation – Part 2 and verification**

<img width="1378" height="1141" alt="day-05-selinux-installation-part-2" src="https://github.com/user-attachments/assets/49e2e441-2750-4bc5-8ff7-172e5292e6be" />

Verify the installed packages:

```bash
rpm -q selinux-policy selinux-policy-targeted policycoreutils
```

The command confirmed that all three required packages were installed.

### Step 4: Permanently Disable SELinux

Open the SELinux configuration file:

```bash
sudo vi /etc/selinux/config
```

Locate the following parameter:

```text
SELINUX=enforcing
```

Change it to:

```text
SELINUX=disabled
```

Save and exit the editor:

1. Press `Esc`.
2. Type `:wq`.
3. Press `Enter`.

The `SELINUXTYPE` parameter was left unchanged:

```text
SELINUXTYPE=targeted
```

**Updated SELinux configuration**

<img width="1381" height="508" alt="day-05-selinux-config-disabled" src="https://github.com/user-attachments/assets/23359809-ca55-4626-85c1-ce09647b2de0" />

### Alternative Method: Using `sed` to Modify the SELinux Configuration

Instead of manually editing the configuration file using `vi`, administrators can use `sed` to update the SELinux setting directly from the command line.

This approach is useful when applying configuration changes through shell scripts or automation.

Execute:

```bash
sudo sed -i 's/^SELINUX=.*/SELINUX=disabled/' /etc/selinux/config
```

Command explanation:

- `sed` – Stream editor used to modify text.
- `-i` – Applies the modification directly to the file.
- `s/old/new/` – Replaces the matching text with the specified value.
- `^SELINUX=` – Matches a line beginning with `SELINUX=`.
- `SELINUX=disabled` – Sets SELinux to disabled mode.

**Note:** This alternative command assumes an active `SELINUX` directive already exists in the configuration file. The primary implementation in this lab used the `vi` editor.

### Step 5: Verify the SELinux Configuration

After saving the configuration, verify that the required setting is present.

Execute:

```bash
sudo grep '^SELINUX=' /etc/selinux/config
```

Expected output:

```text
SELINUX=disabled
```

The output confirmed that the configuration file contains the required persistent setting.

**Final configuration verification**

<img width="548" height="63" alt="day-05-selinux-final-verification" src="https://github.com/user-attachments/assets/54e982d6-7931-47ef-81fb-1609b5327664" />

### Step 6: Reboot Consideration

The task explicitly stated that a scheduled maintenance reboot was already planned.

Therefore:

- The server was not rebooted manually.
- The current runtime SELinux status was not used as the final verification.
- The persistent configuration was set to `SELINUX=disabled`.
- SELinux is configured to be disabled after the next reboot.

## 5. Verification Checklist

- [x] Connected to App Server 2 (`stapp02`).
- [x] Verified the operating system (CentOS Stream 9).
- [x] Checked the existing SELinux packages.
- [x] Identified the missing SELinux packages.
- [x] Installed `selinux-policy`.
- [x] Installed `selinux-policy-targeted`.
- [x] Verified `policycoreutils` was installed.
- [x] Updated `/etc/selinux/config`.
- [x] Set `SELINUX=disabled`.
- [x] Verified the saved configuration.
- [x] Avoided rebooting the server as instructed.

## 6. Key Takeaways

- SELinux provides an additional security layer for Linux systems through Mandatory Access Control.
- SELinux supports Enforcing, Permissive, and Disabled modes.
- DNF is used to install and manage packages on CentOS Stream 9.
- The `rpm -q` command checks whether specific packages are installed.
- The `/etc/selinux/config` file controls the SELinux mode configured for system startup.
- Setting `SELINUX=disabled` configures SELinux to be disabled after the next boot.
- The `sed` command can be used to automate configuration file modifications.
- A configuration change intended for the next boot does not necessarily change the current runtime status immediately.

## 7. Conclusion

Successfully installed the required SELinux packages and configured SELinux to be permanently disabled on App Server 2 (`stapp02`) in the Stratos Datacenter.

The configuration was updated in `/etc/selinux/config` and verified using the `grep` command.

The server was not rebooted, in accordance with the task requirements. The configured SELinux status will take effect after the scheduled reboot.

This exercise demonstrates Linux package management, security configuration, and the importance of verifying persistent system settings.

---

**Challenge:** Day 5 – SELinux Installation and Configuration  
**Platform:** KodeKloud – 100 Days of DevOps
