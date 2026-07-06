# 🥛 Hotmilk Server Manual v2.0

Welcome to the **Hotmilk** server. This Wiki provides practical guidelines for users to keep the research environment stable, secure, and efficient.

---

## 📚 Table of Contents

- [0. Quick Reference](#0-quick-reference)
- [1. Access and Login](#1-access-and-login)
- [2. User Management and Security](#2-user-management-and-security)
- [3. Group Management and Shared Permissions](#3-group-management-and-shared-permissions)
- [4. Sudo Access Policy](#4-sudo-access-policy)
- [5. Software Environments](#5-software-environments)
- [6. Disk Space and Storage Policy](#6-disk-space-and-storage-policy)
- [7. Resource Monitoring](#7-resource-monitoring)
- [8. Troubleshooting](#8-troubleshooting)
- [9. Support](#9-support)
- [10. Administrator Checklists](#10-administrator-checklists)

---

# 0. Quick Reference

## 🚀 Most Useful Commands

| Task                       | Command                              |
| -------------------------- | ------------------------------------ |
| Login to server            | `ssh <username>@<server-ip>`         |
| Login using SSH alias      | `ssh Hotmilk`                        |
| Check disk usage           | `df -h`                              |
| Check folder size          | `du -sh /path/to/folder`             |
| Show largest files/folders | `du -ah . \| sort -rh \| head -n 10` |
| Monitor CPU and memory     | `htop`                               |
| Check current users        | `who` or `w`                         |
| Show groups for a user     | `groups <username>`                  |
| List sudo users            | `getent group sudo`                  |
| Check running jobs by user | `ps -u <username> -f`                |

---

## 🧭 Where Should I Work?

| Use case                                   | Recommended location       |
| ------------------------------------------ | -------------------------- |
| Shell configs, small scripts               | `/home/<username>`         |
| Personal research data                     | `/data/<username>`         |
| Heavy processing / temporary working files | `/fdata/<username>`        |
| Shared software                            | `/fdata/utils`             |
| Primary shared XMM dataset                 | `/data/galaxy/xmm/GalDisc` |

> [!CAUTION]
> Do **not** run heavy jobs or store large data products in `/home/<username>`.  
> Home directories are small and should only be used for configuration files, scripts, and lightweight documents.

---

# 1. Access and Login

## 1.1 Basic SSH Login

Use:

```bash
ssh <username>@<server-ip>
```

Example:

```bash
ssh baotong@192.167.39.30
```

---

## 1.2 Recommended SSH Configuration

To simplify login, create or edit your local SSH configuration file:

```bash
nano ~/.ssh/config
```

Add:

```ssh
Host Hotmilk
  HostName <server-ip>
  User <username>
  ForwardX11 yes
  ForwardX11Trusted yes
```

Then log in with:

```bash
ssh Hotmilk
```

### Notes

- `Hotmilk` is only a local alias. You can choose another alias, such as `Merate`.
- Replace `<username>` with your actual server username.
- Replace `<server-ip>` with the real server address.
- Use `ForwardX11` only if you need graphical applications.
- Use `ForwardX11Trusted yes` with care.

> [!TIP]
> If you do not need graphical software, you can remove:
>
> ```ssh
> ForwardX11 yes
> ForwardX11Trusted yes
> ```

## 1.3 Basic Login Troubleshooting

If login fails, check:

```bash
ssh -v <username>@<server-ip>
```

Common issues:

| Symptom                        | Possible cause                                  |
| ------------------------------ | ----------------------------------------------- |
| `Permission denied`            | Wrong username, wrong password, missing SSH key |
| `Connection timed out`         | Server unreachable or network/firewall issue    |
| `Host key verification failed` | Server key changed or known_hosts mismatch      |
| X11 does not work              | Missing `-X` / `-Y`, missing local X server     |

---

# 2. User Management and Security

> [!CAUTION]
> The commands in this section require administrator privileges.  
> Always double-check the username before modifying, locking, or deleting accounts.

---

## 2.1 Create a New User

Use:

```bash
sudo adduser <username>
```

This interactive command creates:

- the user account
- the home directory
- the initial shell profile
- the initial password prompt

After creation, optionally add the user to a research group:

```bash
sudo usermod -aG <groupname> <username>
```

Check the result:

```bash
id <username>
groups <username>
```

---

## 2.2 Change or Reset Password

Change a user's password:

```bash
sudo passwd <username>
```

Force password change at next login:

```bash
sudo chage -d 0 <username>
```

> [!TIP]
> A forced password change is useful after creating an initial temporary password.

---

## 2.3 Lock or Unlock an Account

Lock an account:

```bash
sudo passwd -l <username>
```

Unlock an account:

```bash
sudo passwd -u <username>
```

Alternative method:

```bash
sudo usermod -L <username>
sudo usermod -U <username>
```

> [!TIP]
> If you are unsure whether a user should be deleted, lock the account first instead of deleting it immediately.

---

## 2.4 List Users

List all usernames:

```bash
cut -d: -f1 /etc/passwd
```

List regular human users, usually UID ≥ 1000:

```bash
awk -F: '$3 >= 1000 {print $1, $3, $6, $7}' /etc/passwd
```

List detailed account information:

```bash
column -t -s: /etc/passwd
```

Check currently logged-in users:

```bash
who
w
```

---

## 2.5 Check Sudo Privileges

List users in the `sudo` group:

```bash
getent group sudo
```

Check a specific user's privileges:

```bash
sudo -l -U <username>
```

Check group membership:

```bash
groups <username>
```

---

## 2.6 Remove a User

Before deleting a user, check:

```bash
id <username>
groups <username>
sudo -l -U <username>
```

Check whether the user has active jobs:

```bash
ps -u <username> -f
```

Lock the account first if you are unsure:

```bash
sudo passwd -l <username>
```

Delete the user but keep their files:

```bash
sudo deluser <username>
```

Delete the user and remove their home directory:

```bash
sudo deluser --remove-home <username>
```

Remove a user from the `sudo` group without deleting the account:

```bash
sudo deluser <username> sudo
```

Kill all active processes of a user:

```bash
sudo killall -u <username>
```

> [!WARNING]
> `sudo killall -u <username>` terminates all processes owned by that user.  
> Use it only after confirming that the user is not running important jobs.

> [!CAUTION]
> Never delete system users such as `bin`, `sys`, `daemon`, `nobody`, or service accounts.  
> Always check the UID and account purpose before deletion.

---

## 2.7 Password Policy

Recommended password practices:

- Use a non-trivial password.
- Avoid names, birthdays, institute names, or simple keyboard patterns.
- Do not reuse passwords from other services.
- Prefer SSH keys with passphrases for regular use.

> [!NOTE]
> More complexity is recommended but not mandatory. The main goal is to avoid easily guessed passwords.

---

# 3. Group Management and Shared Permissions

Groups are the primary way to manage shared access to data and software.

---

## 3.1 Basic Group Commands

Create a new group:

```bash
sudo groupadd <groupname>
```

Add an existing user to a group:

```bash
sudo usermod -aG <groupname> <username>
```

> [!IMPORTANT]
> The `-aG` option is important.  
> It appends the user to the new group without removing the user from existing groups.

View groups of a user:

```bash
groups <username>
```

List all groups:

```bash
getent group
```

Delete a group:

```bash
sudo groupdel <groupname>
```

---

## 3.2 Shared Directory Permissions

Change group ownership of a folder:

```bash
sudo chgrp <groupname> <directory_path>
```

Apply recursively:

```bash
sudo chgrp -R <groupname> <directory_path>
```

Change both owner and group:

```bash
sudo chown <owner>:<groupname> <directory_path>
```

Grant group read, write, and execute permissions:

```bash
sudo chmod g+rwx <directory_path>
```

---

## 3.3 Recommended Shared Directory Setup

For a shared research directory, use **SGID** so that new files inherit the directory group.

Example:

```bash
sudo chgrp -R <groupname> /data/shared_project
sudo chmod -R 2770 /data/shared_project
```

This gives:

| Permission target | Access                  |
| ----------------- | ----------------------- |
| Owner             | read / write / execute  |
| Group             | read / write / execute  |
| Others            | no access               |
| New files         | inherit group ownership |

Check:

```bash
ls -ld /data/shared_project
```

Expected output:

```text
drwxrws---  user group  /data/shared_project
```

The `s` in `rws` means SGID is active.

---

# 4. Sudo Access Policy

The `sudo` command allows authorized users to run commands with administrator privileges.

---

## 4.1 Sudo Responsibility

Users with sudo access must follow the principle of **least privilege**.

Rules:

- Use `sudo` only when necessary.
- Double-check destructive commands.
- Do not modify other users' files without permission.
- Do not install system-wide software unless needed by multiple users.
- Prefer virtual environments for user-specific software.
- Keep system-wide environments clean and reproducible.

> [!CAUTION]
> Commands such as `rm -rf`, `chmod -R`, `chown -R`, and `killall` can cause serious damage if used incorrectly.

---

## 4.2 Grant or Remove Sudo Access

Grant sudo access:

```bash
sudo usermod -aG sudo <username>
```

Check:

```bash
groups <username>
```

Remove sudo access:

```bash
sudo deluser <username> sudo
```

---

## 4.3 Software Installation Policy

For users with sudo access:

```bash
sudo apt update
sudo apt install <package_name>
```

For users without sudo access, contact the administrator to install:

Recommended user-level environments:

- `conda`
- `venv`
- local source builds
- containers, if available

---

# 5. Software Environments

> [!NOTE]
> This section should be updated with the actual Hotmilk paths and environment-loading commands.

---

## 5.1 Conda

Recommended practice:

```bash
conda create -n myenv python=3.11
conda activate myenv
```

Avoid installing too many packages into the base environment.

> [!TIP]
> Use one environment per project when possible.

---

## 5.2 Python venv

Create a virtual environment:

```bash
python3 -m venv ~/venvs/myenv
source ~/venvs/myenv/bin/activate
```

Install packages locally:

```bash
pip install numpy scipy matplotlib astropy
```

Deactivate:

```bash
deactivate
```

---

## 5.3 HEASoft

Suggested shared location:

```text
/fdata/utils/heasoft/
```

Users should not modify the shared installation directly.

A typical setup may look like:

```bash
source /fdata/utils/heasoft/BUILD_DIR/headas-init.sh
```

> [!NOTE]
> Replace the path above with the actual HEASoft installation path on Hotmilk.

---

## 5.4 SAS

Suggested shared location:

```text
/fdata/utils/sas/
```

Users should load the shared environment instead of installing duplicate versions.

Example placeholder:

```bash
source /fdata/utils/sas/setsas.sh
```

> [!NOTE]
> Replace this with the actual SAS setup command.

---

## 5.5 CIAO

Suggested shared location:

```text
/fdata/utils/ciao/
```

Example placeholder:

```bash
source /fdata/utils/ciao/bin/ciao.sh
```

> [!NOTE]
> Replace this with the actual CIAO setup command.

---

## 5.6 Local Software Installation

For personal tools, prefer local paths such as:

```text
/home/<username>/software
/data/<username>/software
/fdata/<username>/software
```

Recommended pattern:

```bash
mkdir -p /fdata/<username>/software
```

---

# 6. Disk Space and Storage Policy

Storage is limited and must be used carefully.

---

## 6.1 Directory Structure

| Directory                  | Purpose                                | Retention Policy | User Policy                                          |
| -------------------------- | -------------------------------------- | ---------------- | ---------------------------------------------------- |
| `/home/<username>`         | Shell config, scripts, small files     | Permanent        | Do not store large data here                         |
| `/data/galaxy/xmm/GalDisc` | Primary research datasets              | No auto-delete   | Read-only for normal users; do not create files here |
| `/data/<username>`         | Personal research data                 | Permanent        | Use for personal data products                       |
| `/fdata/`                  | Fast drive for processing and software | Permanent        | Use for heavy processing and temporary working files |
| `/fdata/utils`             | Shared software/tools                  | Permanent        | Admin-managed only                                   |

> [!IMPORTANT]
> Do not run large data-processing jobs in `/home/<username>`.  
> Use `/data/<username>` or `/fdata/<username>` instead.

---

## 6.2 Recommended Working Locations

For personal data:

```text
/data/<username>
```

For fast processing:

```text
/fdata/<username>
```

For scripts and small config files:

```text
/home/<username>
```

For shared tools:

```text
/fdata/utils
```

---

## 6.3 Check Disk Usage

Check overall disk usage:

```bash
df -h
```

Check the size of a specific directory:

```bash
du -sh /path/to/directory
```

List largest files and folders in the current directory:

```bash
du -ah . | sort -rh | head -n 10
```

List largest directories only:

```bash
du -h --max-depth=1 . | sort -rh
```

Check your home directory:

```bash
du -sh ~
```

---

## 6.4 Clean Up Safely

Before deleting files:

```bash
ls -lh
du -sh <folder>
```

Use interactive deletion when unsure:

```bash
rm -i <file>
```

Avoid dangerous commands such as:

```bash
rm -rf *
```

unless you are absolutely sure you are in the correct directory.

> [!CAUTION]
> Always run `pwd` before deleting large numbers of files.

---

# 7. Resource Monitoring

## 7.1 Check CPU and Memory Usage

Use:

```bash
htop
```

If `htop` is unavailable:

```bash
top
```

Check memory:

```bash
free -h
```

Check load average:

```bash
uptime
```

---

## 7.2 Check User Processes

Show processes owned by a user:

```bash
ps -u <username> -f
```

Show high CPU processes:

```bash
ps aux --sort=-%cpu | head
```

Show high memory processes:

```bash
ps aux --sort=-%mem | head
```

---

## 7.3 Process Etiquette

Before killing a process:

1. Check the process owner.
2. Check whether it is a long-running analysis job.
3. Contact the user if possible.
4. Kill only if necessary.

Kill a specific process:

```bash
kill <PID>
```

Force kill only when needed:

```bash
kill -9 <PID>
```

> [!WARNING]
> Avoid killing other users' processes unless you are the administrator or the process is clearly causing a system problem.

---

# 8. Troubleshooting

## 8.1 “No Space Left on Device”

Check disk usage:

```bash
df -h
```

Find large files:

```bash
du -ah . | sort -rh | head -n 20
```

Check your home directory:

```bash
du -sh ~
```

Move large data from:

```text
/home/<username>
```

to:

```text
/data/<username>
```

or:

```text
/fdata/<username>
```

---

## 8.2 “Permission Denied”

Check ownership and permissions:

```bash
ls -ld /path/to/directory
ls -l /path/to/file
```

Check your groups:

```bash
groups
```

If you recently joined a new group, log out and log in again.

---

## 8.3 X11 Forwarding Does Not Work

Check:

```bash
echo $DISPLAY
```

Try:

```bash
ssh -X <username>@<server-ip>
```

or:

```bash
ssh -Y <username>@<server-ip>
```

On macOS, you need an X server such as XQuartz.

---

## 8.4 Conda Environment Problems

Check current environment:

```bash
conda info --envs
```

Deactivate:

```bash
conda deactivate
```

Avoid mixing `pip` and `conda` unless necessary.

---

## 8.5 Library Path Problems

Check:

```bash
echo $LD_LIBRARY_PATH
echo $PATH
```

If a scientific package fails after loading multiple environments, start a fresh shell and load only the required environment.

---

# 9. Support

For help, contact:

```text
xzbaotong@gmail.com
```

---

# 10. Administrator Checklists

## 10.1 New User Onboarding

<details>


<summary>👤 Click to expand new user checklist</summary>

### 1. Create user

```bash
sudo adduser <username>
```

### 2. Add user to project group

```bash
sudo usermod -aG <groupname> <username>
```

### 3. Create personal data directory

```bash
sudo mkdir -p /data/<username>
sudo chown <username>:<username> /data/<username>
sudo chmod 700 /data/<username>
```

### 4. Create fast working directory

```bash
sudo mkdir -p /fdata/<username>
sudo chown <username>:<username> /fdata/<username>
sudo chmod 700 /fdata/<username>
```

### 5. Confirm login

```bash
ssh <username>@<server-ip>
```

### 6. Confirm group membership

```bash
groups <username>
```

### 7. Ask user to test

```bash
pwd
df -h
groups
```

</details>

---

## 10.2 User Removal

<details>


<summary>🗑️ Click to expand user removal checklist</summary>

### 1. Check identity

```bash
id <username>
```

### 2. Check sudo privileges

```bash
sudo -l -U <username>
groups <username>
```

### 3. Check running processes

```bash
ps -u <username> -f
```

### 4. Lock account first

```bash
sudo passwd -l <username>
```

### 5. Backup or transfer important data if needed

```bash
du -sh /home/<username>
du -sh /data/<username>
du -sh /fdata/<username>
```

### 6. Remove user

```bash
sudo deluser <username>
```

### 7. Remove home directory only if approved

```bash
sudo deluser --remove-home <username>
```

### 8. Remove personal data directories only after approval

```bash
sudo rm -rf /data/<username>
sudo rm -rf /fdata/<username>
```

> [!CAUTION]
> Do not remove data directories unless the data owner or administrator has explicitly approved.

</details>

---

## 10.3 Shared Project Directory Setup

<details>


<summary>📁 Click to expand shared directory setup checklist</summary>

### 1. Create group

```bash
sudo groupadd <groupname>
```

### 2. Add users

```bash
sudo usermod -aG <groupname> <username1>
sudo usermod -aG <groupname> <username2>
```

### 3. Create shared directory

```bash
sudo mkdir -p /data/shared_project
```

### 4. Set group ownership and SGID

```bash
sudo chgrp -R <groupname> /data/shared_project
sudo chmod -R 2770 /data/shared_project
```

### 5. Verify

```bash
ls -ld /data/shared_project
```

Expected:

```text
drwxrws---  user group  /data/shared_project
```

</details>

---

# 11. Final Notes

- Keep `/home/<username>` small.
- Use `/data/<username>` for personal research data.
- Use `/fdata/<username>` for heavy processing.
- Do not write into protected shared datasets.
- Prefer virtual environments over system-wide installations.
- Check `htop` before assuming the server is frozen.
- Contact the administrator before killing other users' jobs.

---

_Last updated: 2026-07-06_  
_Maintainer: `<Tong Bao>`_