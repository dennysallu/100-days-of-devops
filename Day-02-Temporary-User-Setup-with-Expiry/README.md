# Day 2: Temporary User Setup with Expiry

## 1. Objective

Create a Linux user named `ammar` on App Server 3 (`stapp03`) with an account expiry date of `2027-04-15`.

This task demonstrates Linux user administration and how to configure account expiration for temporary user access.

## 2. Task Requirements

### Original Task

<img width="607" height="238" alt="day-02-task-requirements" src="https://github.com/user-attachments/assets/5baa42d4-a225-4d2a-827a-e031e3e6a190" />


### Requirements Breakdown

- Target server: App Server 3
- Hostname: `stapp03`
- Username: `ammar`
- Account expiry date: `2027-04-15`
- Connect to the application server from the jump host using SSH.
- Create the user in lowercase.
- Use `sudo` to create the user.

## 3. Linux Concepts

### Linux User Accounts

Linux user accounts represent identities used to access system resources. Each account has a username, UID, primary group, home directory and configured login shell.

### User Account Expiration

Linux allows administrators to configure an expiration date for user accounts.

When an account reaches its configured expiration date, the account is no longer permitted to authenticate normally.

This is useful for:

- Temporary employees or contractors.
- Short-term project assignments.
- Temporary application access.
- Managing accounts that should only remain active for a specific period.

### `useradd` Command

The `useradd` command creates a new Linux user account.

The `-e` option specifies the account expiration date in `YYYY-MM-DD` format.

### `chage` Command

The `chage` command manages and displays password aging and account expiration information.

The `-l` option displays the account's current password aging and expiration settings.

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

### Step 3: Create the User with an Expiry Date

Execute:

```bash
sudo useradd -e 2027-04-15 ammar
```

**Command explanation:**

- `sudo` – Executes the command with administrative privileges.
- `useradd` – Creates a new Linux user account.
- `-e` – Specifies the account expiration date.
- `2027-04-15` – Sets the account expiry date to 15 April 2027.
- `ammar` – The username being created.

If the command completes without an error, the user creation command has been accepted.

### Verify User Creation

Execute:

```bash
id ammar
```

This displays the user's UID, primary group and supplementary groups.

**Implementation Screenshot**

The following screenshot shows the user creation command and the verification of the newly created account.

<img width="608" height="231" alt="day-02-user-creation" src="https://github.com/user-attachments/assets/00b53f92-2d81-4782-9358-3e82eb64592a" />


### Step 4: Verify the Account Expiry Date

Execute:

```bash
sudo chage -l ammar
```

This displays the password aging information and account expiration settings for the user.

Check the following field in the output:

```text
Account expires : Apr 15, 2027
```

This confirms that the account expiry date is configured correctly.

**Expiry Verification Screenshot**

The following screenshot shows the account expiration information returned by the `chage -l` command.

<img width="647" height="180" alt="day-02-expiry-verification" src="https://github.com/user-attachments/assets/0b411f52-d2de-4543-b198-98d030f074e3" />

**Important distinction:**

- `Password expires` refers to the password expiration setting.
- `Account expires` refers to the date when the user account itself expires.

For this task, the required setting is the account expiration date.

## 5. Verification Checklist

- [x] Connected to App Server 3 (`stapp03`).
- [x] Created the user `ammar`.
- [x] Used lowercase for the username.
- [x] Configured the account expiry date as `2027-04-15`.
- [x] Verified the user account using `id`.
- [x] Verified the expiry date using `chage -l`.

## 6. Key Takeaways

- `useradd` is used to create Linux user accounts.
- The `-e` option specifies an account expiration date.
- Dates supplied to `useradd -e` should use the `YYYY-MM-DD` format.
- `id` displays user and group information.
- `chage -l` displays password aging and account expiration information.
- Account expiration and password expiration are two different settings.

## 7. Conclusion

Successfully created the Linux user `ammar` on App Server 3 (`stapp03`) with an account expiration date of 15 April 2027.

This exercise demonstrates how Linux administrators can manage temporary user accounts by configuring account expiration dates.

---

**Challenge:** Day 2 – Temporary User Setup with Expiry  
**Platform:** KodeKloud – 100 Days of DevOps
