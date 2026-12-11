# Day 08 – Install Ansible

## Objective

Install a specific version of Ansible on the jump host using the Python package manager (`pip3`) and ensure that the Ansible executable is available system-wide.

## Task Requirements

The Nautilus DevOps team decided to use Ansible for automation and configuration management. The jump host will serve as the Ansible control node for managing and automating tasks on other servers.

The requirements are:

- Install Ansible version `4.8.0` on the jump host.
- Use `pip3` only for the installation.
- Ensure that the Ansible executable is available globally on the system.

<img width="597" height="267" alt="01-task-requirements" src="https://github.com/user-attachments/assets/a648a1b7-0a5d-464a-bb69-6a4de645ffab" />

## Server Details

| Parameter | Details |
|---|---|
| Hostname | jump-host |
| User | thor |
| Operating System | CentOS Stream 9 |
| Python Version | 3.9.19 |
| pip Version | 21.3.1 |
| Required Ansible Version | 4.8.0 |
| Installation Method | pip3 |
| Server Role | Ansible Control Node |

## Concepts Covered

- Ansible installation and configuration management
- Ansible control node and managed nodes
- Python package management using pip
- Installing specific package versions
- System-wide package installation
- Ansible and Ansible Core version differences
- Linux executable permissions and ownership
- PATH environment variable
- Package and executable verification

## Implementation

### Step 1 – Verify the Initial Environment

Before installing Ansible, verify the operating system, Python version, pip version, and whether Ansible is already installed.

```bash
cat /etc/os-release
```

This command displays the operating system information.

```bash
python3 --version
```

This command verifies the installed Python 3 version.

```bash
pip3 --version
```

This command verifies that the Python package manager is installed and available.

```bash
ansible --version
```

This command checks whether Ansible is already installed and accessible through the command line.

**Initial observations:**

- The jump host was running CentOS Stream 9.
- Python 3.9.19 was already installed.
- pip 21.3.1 was available.
- The Ansible command was not available.

Since Python and pip were already installed, no additional prerequisite installation was required.

<img width="598" height="424" alt="02-initial-environment-check" src="https://github.com/user-attachments/assets/2d527be7-bb29-452d-a48d-aa212b7484d9" />

### Step 2 – Install Ansible Using pip3

Install the required Ansible version using the following command:

```bash
sudo pip3 install ansible==4.8.0
```

**Command explanation:**

- `sudo` – Executes the installation with elevated privileges.
- `pip3` – Python 3 package manager used to install and manage Python packages.
- `install` – Installs the specified package and its required dependencies.
- `ansible==4.8.0` – Specifies the exact Ansible package version to install.

Using `sudo` in this environment allows the package to be installed system-wide rather than being restricted to the current user's local Python package directory.

During installation, pip automatically downloaded and installed Ansible and its required dependencies.

**Installed components:**

| Package | Version |
|---|---|
| ansible | 4.8.0 |
| ansible-core | 2.11.12 |
| Jinja2 | 3.1.6 |
| PyYAML | 6.0.3 |
| cryptography | 51.0.1 |
| packaging | 26.3 |
| resolvelib | 0.5.4 |
| MarkupSafe | 3.0.4 |
| cffi | 2.0.0 |
| pycparser | 2.23 |

The installation completed successfully without any installation errors.

<img width="1390" height="824" alt="03-ansible-installation" src="https://github.com/user-attachments/assets/db954d20-bc1b-4de6-84b6-fbfe4e8967f1" />

**Note:** pip displayed a warning about running as the root user. A system-wide installation was performed to satisfy the specific requirements of this lab. In production environments, isolated Python environments or other supported installation methods are generally preferred to avoid conflicts with system-managed Python packages.

### Step 3 – Verify the Installed Ansible Package Version

Verify that the required Ansible package version has been installed:

```bash
pip3 show ansible
```

This command displays metadata about the installed Ansible package, including its version, installation location, and dependencies.

**Relevant output:**

```text
Name: ansible
Version: 4.8.0
Location: /usr/local/lib/python3.9/site-packages
Requires: ansible-core
```

The output confirms that:

- Ansible version `4.8.0` is installed.
- The package is installed in a system-wide Python package directory.
- Ansible Core is installed as a dependency.

### Step 4 – Verify Ansible Command-Line Functionality

Execute the following command without elevated privileges:

```bash
ansible --version
```

This command verifies that the Ansible executable is accessible and can initialize successfully.

**Relevant output:**

```text
ansible [core 2.11.12]
  config file = None
  ansible python module location = /usr/local/lib/python3.9/site-packages/ansible
  executable location = /usr/local/bin/ansible
  python version = 3.9.19
  jinja version = 3.1.6
  libyaml = True
```

The command executed successfully as the `thor` user without requiring `sudo`.

#### Ansible vs Ansible Core

Ansible and Ansible Core have separate version numbers.

| Component | Description | Installed Version |
|---|---|---|
| Ansible | Community distribution containing Ansible Core and additional collections | 4.8.0 |
| Ansible Core | Underlying automation engine containing the core runtime and command-line utilities | 2.11.12 |

The `ansible --version` command reports the Ansible Core version, whereas `pip3 show ansible` reports the installed Ansible community package version.

Therefore, the displayed Ansible Core version of `2.11.12` does not indicate an incorrect installation.

The `config file = None` output indicates that no Ansible configuration file was detected. Creating a custom configuration file was not required for this task.

<img width="1007" height="424" alt="04-ansible-version-verification" src="https://github.com/user-attachments/assets/afcb896c-10bd-4779-8e33-c80bbfdc7166" />

### Step 5 – Verify Global Availability of Ansible

Verify the ownership and permissions of the Ansible executable:

```bash
ls -l /usr/local/bin/ansible
```

**Output:**

```text
-rwxr-xr-x 1 root root 6437 Dec 11 03:48 /usr/local/bin/ansible
```

The executable has `755` permissions and is owned by the root user and root group.

**Permission breakdown:**

| Permission | Applies To | Access |
|---|---|---|
| rwx | Owner | Read, write and execute |
| r-x | Group | Read and execute |
| r-x | Others | Read and execute |

These permissions allow other users to execute the Ansible file without granting them permission to modify it.

Next, verify that the Ansible executable can be located through the shell's PATH:

```bash
command -v ansible
```

**Output:**

```text
/usr/local/bin/ansible
```

The output confirms that the executable is installed in `/usr/local/bin`, a standard system-wide executable directory, and is accessible through the current user's PATH.

The system-wide package location, executable permissions, and successful command execution provide evidence that Ansible is not restricted to a user-specific installation.

No additional permission or PATH configuration changes were required.

<img width="582" height="101" alt="05-ansible-global-availability" src="https://github.com/user-attachments/assets/b5a20d77-a7a0-427e-899a-95f8ae9ccfa3" />

## Final Verification Checklist

- [x] Verified the operating system and initial environment.
- [x] Confirmed Python 3 and pip3 availability.
- [x] Installed Ansible using pip3 only.
- [x] Verified the required Ansible package version 4.8.0.
- [x] Verified Ansible Core version 2.11.12.
- [x] Confirmed system-wide package installation.
- [x] Verified the executable location in `/usr/local/bin`.
- [x] Verified executable ownership and 755 permissions.
- [x] Confirmed successful Ansible command execution without sudo.
- [x] Successfully passed the KodeKloud task validation.

## Key Takeaways

- Ansible is an agentless automation and configuration management tool used to manage infrastructure from a central control node.
- The `pip3` package manager can install specific Python package versions using the `==` version specifier.
- System-wide installations make software available beyond an individual user's local environment.
- Ansible and Ansible Core follow separate versioning schemes.
- The `pip3 show` command verifies installed Python package metadata and version information.
- The `ansible --version` command verifies command-line functionality and reports the Ansible Core version.
- Linux file permissions determine which users can read, modify, and execute a file.
- The PATH environment variable determines where the shell searches for executable commands.
- Package installation, executable permissions, and command-line functionality should be verified before completing an installation task.

## Conclusion

Ansible version `4.8.0` was successfully installed on the jump host using `pip3`.

The installed package version, Ansible Core version, system-wide installation location, executable permissions, and command-line functionality were verified.

The installation satisfied the task requirements, and the KodeKloud platform successfully validated the completed challenge.

---

**Challenge:** Day 8 – Install Ansible

**Platform:** KodeKloud – 100 Days of DevOps
