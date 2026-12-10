# Day 6 – Create a Cron Job

## Objective

The objective of this task was to install and configure the cron service on all Nautilus application servers and schedule a cron job for the root user to execute every five minutes.

The scheduled job writes the text `hello` to the file `/tmp/cron_text`.

## Task Requirements

<img width="589" height="208" alt="00-day-06-task-requirements" src="https://github.com/user-attachments/assets/e325417b-628c-4a09-9d26-18028f812781" />

1. Install the `cronie` package on all Nautilus application servers.
2. Start and enable the `crond` service on all application servers.
3. Configure the following cron job for the root user on all application servers:

   ```bash
   */5 * * * * echo hello > /tmp/cron_text
   ```

### Application Server Details

| Server | Login User |
|---|---|
| stapp01 | tony |
| stapp02 | steve |
| stapp03 | banner |

## Concepts Covered

### 1. Cron

Cron is a time-based job scheduler in Linux. It allows users to schedule commands or scripts to run automatically at specified intervals.

### 2. Crontab

A crontab (cron table) contains scheduled tasks for a particular user. Each entry defines when a command should execute and which command should run.

### 3. Cronie

`cronie` is a package that provides the cron daemon and related utilities on RHEL-based Linux distributions.

### 4. crond Service

`crond` is the background service responsible for checking and executing scheduled cron jobs.

## Implementation

The following steps were performed on all three application servers: `stapp01`, `stapp02`, and `stapp03`.

### Step 1: Connect to the Application Servers

Connected to each application server using the respective login credentials provided in the lab environment.

- `stapp01` – tony
- `stapp02` – steve
- `stapp03` – banner

### Step 2: Check Whether Cronie Is Installed

Checked whether the `cronie` package was already installed on each server.

```bash
rpm -q cronie
```

The package was not installed on any of the three application servers.

### Step 3: Install the Cronie Package

Installed `cronie` on all three application servers using:

```bash
sudo dnf install -y cronie
```

**Command explanation:**

- `sudo` – Executes the command with administrative privileges.
- `dnf` – Package manager used on RHEL-based distributions.
- `install` – Installs the specified package.
- `-y` – Automatically confirms installation prompts.
- `cronie` – Package that provides the cron scheduling service.

The installation completed successfully on all three servers.

**Screenshots – Cronie Installation**

<img width="1379" height="1122" alt="01-stapp01-cronie-installation" src="https://github.com/user-attachments/assets/11442dec-447b-4403-8d03-774a78912741" />

<img width="1380" height="1123" alt="02-stapp02-cronie-installation" src="https://github.com/user-attachments/assets/35525628-5cae-4042-80c0-2e4a336ef4b6" />

<img width="1383" height="1122" alt="03-stapp03-cronie-installation" src="https://github.com/user-attachments/assets/9addad73-23cc-412b-a902-9996681b4dee" />

### Step 4: Enable and Start the Cron Service

Enabled and started the `crond` service on all three application servers.

```bash
sudo systemctl enable --now crond
```

**Command explanation:**

- `systemctl` – Manages system services using systemd.
- `enable` – Configures the service to start automatically during system boot.
- `--now` – Starts the service immediately in addition to enabling it.
- `crond` – Cron daemon service.

### Step 5: Verify the Cron Service

Verified the service status on each application server.

```bash
sudo systemctl status crond
```

Confirmed the following details in the output:

- `Loaded: loaded` – The service unit is available.
- `enabled` – The service is configured to start automatically during boot.
- `Active: active (running)` – The cron daemon is currently running.

**Screenshots – Cron Service Status**

<img width="945" height="305" alt="04-stapp01-crond-status" src="https://github.com/user-attachments/assets/ccaec050-e1d2-4a80-821b-3312c74abf75" />

<img width="934" height="306" alt="05-stapp02-crond-status" src="https://github.com/user-attachments/assets/eca6b9fa-ba62-45e3-b384-cf64986f03c9" />

<img width="934" height="304" alt="06-stapp03-crond-status" src="https://github.com/user-attachments/assets/b5d6be1c-44c4-421d-8ee2-3fcb9aaa56c5" />

### Step 6: Configure the Cron Job for the Root User

Opened the root user's crontab on each application server.

```bash
sudo crontab -e
```

Added the following cron entry:

```bash
*/5 * * * * echo hello > /tmp/cron_text
```

Saved the crontab and exited the editor.

**Cron expression explanation:**

| Field | Value | Meaning |
|---|---|---|
| Minute | `*/5` | Every 5 minutes |
| Hour | `*` | Every hour |
| Day of Month | `*` | Every day of the month |
| Month | `*` | Every month |
| Day of Week | `*` | Every day of the week |

**Command explanation:**

- `echo hello` – Prints the text `hello`.
- `>` – Redirects the command output to a file, overwriting its previous contents.
- `/tmp/cron_text` – File where the output is stored.

Since the crontab was opened using `sudo crontab -e`, the scheduled job was configured for the root user.

### Step 7: Verify the Root Crontab

Verified that the cron entry was saved correctly on all three application servers.

```bash
sudo crontab -l
```

The following entry was displayed on each server:

```bash
*/5 * * * * echo hello > /tmp/cron_text
```

This confirmed that the scheduled job was configured successfully for the root user on all three servers.

**Screenshots – Root Crontab Verification**

<img width="362" height="64" alt="07-stapp01-root-crontab" src="https://github.com/user-attachments/assets/42fb1284-5ba0-4480-879a-5f34be287f82" />

<img width="360" height="64" alt="08-stapp02-root-crontab" src="https://github.com/user-attachments/assets/3105fce1-825f-49a9-b46b-eaba63ff0a45" />

<img width="362" height="64" alt="09-stapp03-root-crontab" src="https://github.com/user-attachments/assets/3377141b-d1a9-4974-8620-b7bc4ebeec3e" />

## Final Verification Checklist

- [x] Connected to all three application servers.
- [x] Checked the existing `cronie` package installation.
- [x] Installed `cronie` on `stapp01`, `stapp02`, and `stapp03`.
- [x] Enabled and started the `crond` service on all three servers.
- [x] Verified that `crond` was enabled and running.
- [x] Added the required cron job to the root user's crontab on all three servers.
- [x] Verified the cron entry using `sudo crontab -l` on all three servers.

## Key Takeaways

- Cron is a time-based job scheduler used to automate recurring tasks in Linux.
- The `cronie` package provides the cron daemon and utilities for managing scheduled jobs.
- The `crond` service must be running for scheduled cron jobs to execute.
- `systemctl enable --now` enables a service to start automatically at boot and starts it immediately.
- Cron expressions use five fields to define the execution schedule: minute, hour, day of month, month, and day of week.
- `crontab -e` is used to create or modify scheduled jobs, while `crontab -l` displays existing cron entries.
- Using `sudo crontab` allows scheduled jobs to be configured and managed for the root user.

## Conclusion

Successfully installed and configured the cron service on all three Nautilus application servers.

The `crond` service was enabled and running on each server, and the required cron job was configured for the root user to execute every five minutes.

This task provided practical experience with Linux package management, service administration, and cron job scheduling.

---

**Challenge:** Day 6 – Create a Cron Job

**Platform:** KodeKloud – 100 Days of DevOps
