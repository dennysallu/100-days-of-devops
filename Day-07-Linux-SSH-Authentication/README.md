# Day 7 – Linux SSH Authentication

## Objective

The objective of this task was to configure passwordless SSH authentication from the `thor` user on the jump host to all three Nautilus application servers.

This was achieved by generating an SSH key pair on the jump host, distributing the public key to the respective application server users, and verifying that SSH connections could be established without entering passwords.

## Task Requirements

<img width="600" height="224" alt="00-day-07-task-requirements" src="https://github.com/user-attachments/assets/25296694-4baf-435d-b749-bca9bc63c1c3" />

1. Configure passwordless SSH authentication from the `thor` user on the jump host.
2. Enable SSH access to all three application servers through their respective sudo users.
3. Verify passwordless connectivity to each application server.

### Server Details

| Server | Login User | Purpose |
|---|---|---|
| jump-host | thor | Source server for SSH connections |
| stapp01 | tony | Application Server 1 |
| stapp02 | steve | Application Server 2 |
| stapp03 | banner | Application Server 3 |

## Concepts Covered

### 1. SSH (Secure Shell)

SSH is a network protocol used to establish secure connections between systems over an unsecured network. It provides encrypted communication for remote administration and file transfers.

### 2. SSH Key-Based Authentication

SSH key-based authentication uses a pair of cryptographic keys to authenticate users:

- **Private Key:** Kept securely on the client machine and should never be shared.
- **Public Key:** Copied to the remote server and used to verify authentication requests.

### 3. Passwordless SSH Authentication

Passwordless SSH authentication allows users to connect to remote servers using SSH keys instead of entering the account password for every connection.

### 4. ssh-keygen

`ssh-keygen` is a command-line utility used to generate SSH public and private key pairs.

### 5. ssh-copy-id

`ssh-copy-id` is a utility used to install the public SSH key on a remote server by adding it to the user's `~/.ssh/authorized_keys` file.

## Implementation

The following steps were performed from the jump host using the `thor` account.

### Step 1: Connect to the Jump Host

Accessed the jump host using the `thor` user account provided in the lab environment.

The jump host acts as an intermediary system through which SSH connections are established to the application servers.

### Step 2: Check the Existing SSH Directory

Checked whether the `.ssh` directory already existed in the `thor` user's home directory.

```bash
ls -la ~/.ssh/
```

The directory did not exist initially.

### Step 3: Generate an SSH Key Pair

Generated an RSA SSH key pair on the jump host using:

```bash
ssh-keygen -t rsa
```

Accepted the default key file location:

```text
/home/thor/.ssh/id_rsa
```

Left the passphrase empty when prompted, as required for passwordless SSH authentication in this lab.

The command generated two files:

- `id_rsa` – Private SSH key.
- `id_rsa.pub` – Public SSH key.

The private key remained on the jump host, while the public key was distributed to the application servers.

**Command explanation:**

- `ssh-keygen` – Generates an SSH key pair.
- `-t` – Specifies the type of key to generate.
- `rsa` – Specifies the RSA key algorithm.

**Screenshot – SSH Key Generation**

<img width="660" height="153" alt="01-ssh-key-generation" src="https://github.com/user-attachments/assets/a09f410e-b2a9-4439-8713-6e95017f1b71" />

### Step 4: Distribute the Public Key to the Application Servers

Used the `ssh-copy-id` command to copy the public key from the jump host to the respective users on all three application servers.

**Application Server 1 – stapp01**

```bash
ssh-copy-id tony@stapp01
```

**Application Server 2 – stapp02**

```bash
ssh-copy-id steve@stapp02
```

**Application Server 3 – stapp03**

```bash
ssh-copy-id banner@stapp03
```

During the initial connection, accepted the SSH host authenticity prompts and provided the respective user passwords when requested.

The public key was successfully installed on all three application servers.

The following confirmation was displayed for each server:

```text
Number of key(s) added: 1
```

**Command explanation:**

- `ssh-copy-id` – Installs the local public SSH key on a remote server.
- `tony@stapp01` – Specifies the remote username and hostname.
- `steve@stapp02` – Specifies the remote username and hostname.
- `banner@stapp03` – Specifies the remote username and hostname.

**Screenshot – Public Key Distribution**

<img width="1071" height="843" alt="02-public-key-distribution-redacted" src="https://github.com/user-attachments/assets/6517d08c-a07e-4c91-bdf8-0c7c88f7c817" />

### Step 5: Verify Passwordless SSH Authentication

After distributing the public key, tested SSH connectivity from the jump host to each application server.

**Connect to Application Server 1**

```bash
ssh tony@stapp01
```

Verify the logged-in user:

```bash
whoami
```

Expected output:

```text
tony
```

**Connect to Application Server 2**

```bash
ssh steve@stapp02
```

Verify the logged-in user:

```bash
whoami
```

Expected output:

```text
steve
```

**Connect to Application Server 3**

```bash
ssh banner@stapp03
```

Verify the logged-in user:

```bash
whoami
```

Expected output:

```text
banner
```

After verifying each connection, used the following command to return to the jump host:

```bash
exit
```

All three SSH connections were established without requiring the application server account passwords.

**Command explanation:**

- `ssh` – Establishes a secure remote connection.
- `whoami` – Displays the username of the currently logged-in user.
- `exit` – Terminates the current SSH session and returns to the previous shell.

**Screenshot – Passwordless SSH Verification**

<img width="338" height="366" alt="03-passwordless-ssh-verification" src="https://github.com/user-attachments/assets/91c2935e-e62c-413a-a877-810c8d8b9952" />

## Final Verification Checklist

- [x] Accessed the jump host using the `thor` account.
- [x] Checked the existing SSH directory.
- [x] Generated an RSA SSH key pair on the jump host.
- [x] Kept the private key on the jump host.
- [x] Distributed the public key to `tony@stapp01`.
- [x] Distributed the public key to `steve@stapp02`.
- [x] Distributed the public key to `banner@stapp03`.
- [x] Verified successful SSH connectivity to all three application servers.
- [x] Confirmed the logged-in usernames using `whoami`.
- [x] Verified that subsequent SSH connections did not require passwords.

## Key Takeaways

- SSH provides secure remote access to Linux systems through encrypted communication.
- SSH key-based authentication uses a public and private key pair.
- `ssh-keygen` is used to generate SSH key pairs.
- The private key must remain securely stored on the client machine and should never be shared.
- `ssh-copy-id` simplifies the process of installing public keys on remote servers.
- The `authorized_keys` file stores public keys permitted to authenticate to a user account.
- Passwordless SSH authentication simplifies secure access to multiple servers and is useful for automation.
- The `whoami` command can be used to verify the currently authenticated user.

## Conclusion

Successfully configured passwordless SSH authentication from the `thor` user on the jump host to all three Nautilus application servers.

Generated an RSA SSH key pair, distributed the public key to the respective application server users, and verified that subsequent SSH connections could be established without entering passwords.

This task provided practical experience with SSH key generation, public key distribution, remote authentication, and secure access management across multiple Linux servers.

---

**Challenge:** Day 7 – Linux SSH Authentication

**Platform:** KodeKloud – 100 Days of DevOps
