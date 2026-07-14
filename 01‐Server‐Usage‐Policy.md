<a id="top"></a>

# 🥛 Hotmilk Server Manual

Welcome to the **Hotmilk** server. This Wiki provides practical guidelines for users to keep the research environment stable, secure, and efficient.

> [!TIP]
> Most users only need to read **Quick Start**, **Where Should I Work?**, and **Common Commands**.  
> Administrator-only or less frequently used sections are collapsed by default.

---

## 📚 Table of Contents

- [0. Quick Start](#0-quick-start)
- [1. Access and Login](#1-access-and-login)
- [2. Storage Policy](#2-storage-policy)
- [3. Common Resource Monitoring](#3-common-resource-monitoring)
- [4. Software Environments](#4-software-environments)
- [5. Troubleshooting](#5-troubleshooting)
- [6. User and Permission Management](#6-user-and-permission-management)
- [7. Administrator Checklists](#7-administrator-checklists)
- [8. Final Notes](#8-final-notes)
- [Support](#support)

---

# 0. Quick Start

## 🚀 Most Useful Commands

| Task                       | Command                              |
| -------------------------- | ------------------------------------ |
| Login to server            | `ssh <username>@192.167.39.30`       |
| Login using SSH alias      | `ssh Hotmilk`                        |
| Check disk usage           | `df -h`                              |
| Check folder size          | `du -sh /path/to/folder`             |
| Show largest files/folders | `du -ah . \| sort -rh \| head -n 10` |
| Monitor CPU and memory     | `htop`                               |
| Check current users        | `who` or `w`                         |
| Show groups for a user     | `groups <username>`                  |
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

<a id="1-access-and-login"></a>

<details>
<summary><h2>🔐 1. Access and Login</h2></summary>

## 1.1 Basic SSH Login

```bash
ssh <username>@192.167.39.30
```

Example:

```bash
ssh baotong@192.167.39.30
```

---

## 1.2 Recommended SSH Configuration

To simplify login, create or edit your local SSH configuration file (your own laptop):

```bash
nano ~/.ssh/config
```

Add:

```ssh
Host Hotmilk
  HostName 192.167.39.30
  User <username>
  ForwardX11 yes
  ForwardX11Trusted yes
```

Then log in with:

```bash
ssh Hotmilk
```

> **📝 Note**
> `Hotmilk` is only a local alias. You can choose another name, such as `Merate`.  
> Replace `<username>` with your actual server username.

> **💡 Tip**
> If you do not need graphical software, you can remove:
>
> ```ssh
> ForwardX11 yes
> ForwardX11Trusted yes
> ```

<details>


<summary>🔧 Basic login troubleshooting</summary>

If login fails, check:

```bash
ssh -v <username>@192.167.39.30
```

| Symptom                        | Possible cause                                  |
| ------------------------------ | ----------------------------------------------- |
| `Permission denied`            | Wrong username, wrong password, missing SSH key |
| `Connection timed out`         | Server unreachable or network/firewall issue    |
| `Host key verification failed` | Server key changed or known_hosts mismatch      |
| X11 does not work              | Missing `-X` / `-Y`, missing local X server     |

</details>

---

<p align="right"><a href="#1-access-and-login">⬆ Back to the section header / collapse button</a></p>

</details>

<a id="2-storage-policy"></a>

<details>
<summary><h2>💾 2. Storage Policy</h2></summary>

## 2.1 Directory Structure

| Directory                  | Purpose                                | Retention Policy | User Policy                                          |
| -------------------------- | -------------------------------------- | ---------------- | ---------------------------------------------------- |
| `/home/<username>`         | Shell config, scripts, small files     | Permanent        | Do not store large data here                         |
| `/data/galaxy/xmm/GalDisc` | Primary research datasets              | No auto-delete   | Read-only for normal users; do not create files here |
| `/data/<username>`         | Personal research data                 | Permanent        | Use for personal data products                       |
| `/fdata/`                  | Fast drive for processing and software | Permanent        | Use for heavy processing and temporary working files |
| `/fdata/utils`             | Shared software/tools                  | Permanent        | Admin-managed only                                   |

> **❗ Important**
> Use `/data/<username>` or `/fdata/<username>` for real data processing.  
> Avoid running large jobs in `/home/<username>`.

---

## 2.2 Recommended Working Locations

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

## 2.3 Check Disk Usage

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

<details>


<summary>🧹 Clean up safely</summary>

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

> **🚨 Caution**
> Always run `pwd` before deleting large numbers of files.

</details>

---

<p align="right"><a href="#2-storage-policy">⬆ Back to the section header / collapse button</a></p>

</details>

<a id="3-common-resource-monitoring"></a>

<details>
<summary><h2>📈 3. Common Resource Monitoring</h2></summary>

## 3.1 Check CPU and Memory Usage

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

## 3.2 Check User Processes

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

<details>


<summary>⚠️ Process etiquette and killing jobs</summary>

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

> **⚠️ Warning**
> Avoid killing other users' processes unless you are the administrator or the process is clearly causing a system problem.

</details>

---

<p align="right"><a href="#3-common-resource-monitoring">⬆ Back to the section header / collapse button</a></p>

</details>

<a id="4-software-environments"></a>

<details>
<summary><h2>🧰 4. Software Environments</h2></summary>

## 4.1 Recommended Practice

Users are encouraged to use personal environments instead of modifying system-wide libraries.

Recommended user-level environments:

- `conda`
- `venv`
- local source builds
- containers, if available

---

## 4.2 Conda

```bash
conda create -n myenv python=3.11
conda activate myenv
```

Avoid installing too many packages into the base environment.

---

<details>


<summary>🐍 Python venv</summary>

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

</details>

---

<details>


<summary>🛰️ HEASoft</summary>

Suggested shared location:

```text
/fdata/utils/heasoft-6.33.2/
```

Users should not modify the shared installation directly.

A typical setup may look like:

```bash
source /fdata/utils/heasoft-6.33.2/BUILD_DIR/headas-init.sh
```

> **📝 Note**
> Replace the path above with the actual HEASoft installation path on Hotmilk.

</details>

---

<details>


<summary>🔭 SAS</summary>

Suggested shared location:

```text
/fdata/utils/SASv22/
```

Users should load the shared environment instead of installing duplicate versions.

Example placeholder:

```bash
source /fdata/utils/SASv22/setsas.sh
```

> **📝 Note**
> Replace this with the actual SAS setup command.

</details>

---

<details>


<summary>✨ CIAO</summary>

Suggested shared location:

```text
/fdata/utils/ciao-4.17/
```

Example placeholder:

```bash
source /fdata/utils/ciao-4.17/bin/ciao.sh
```

> **📝 Note**
> Replace this with the actual CIAO setup command.

</details>

---

<details>


<summary>📦 Local software installation</summary>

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

</details>

---

<p align="right"><a href="#4-software-environments">⬆ Back to the section header / collapse button</a></p>

</details>

<a id="5-troubleshooting"></a>

<details>
<summary><h2>🛠️ 5. Troubleshooting</h2></summary>

## 5.1 “No Space Left on Device”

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

## 5.2 “Permission Denied”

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

<details>


<summary>🖥️ X11 forwarding does not work</summary>

Check:

```bash
echo $DISPLAY
```

Try:

```bash
ssh -X <username>@192.167.39.30
```

or:

```bash
ssh -Y <username>@192.167.39.30
```

On macOS, you need an X server such as XQuartz.

</details>

---

<details>


<summary>🐍 Conda environment problems</summary>

Check current environment:

```bash
conda info --envs
```

Deactivate:

```bash
conda deactivate
```

Avoid mixing `pip` and `conda` unless necessary.

</details>

---

<details>


<summary>📚 Library path problems</summary>

Check:

```bash
echo $LD_LIBRARY_PATH
echo $PATH
```

If a scientific package fails after loading multiple environments, start a fresh shell and load only the required environment.

</details>

---

<p align="right"><a href="#5-troubleshooting">⬆ Back to the section header / collapse button</a></p>

</details>

<a id="6-user-and-permission-management"></a>

<details>
<summary><h2>👥 6. User and Permission Management</h2></summary>

> **🚨 Caution**
> Most commands in this section require administrator privileges.  
> Always double-check the username before modifying, locking, or deleting accounts.

<details>


<summary>👤 Create, modify, lock, and remove users</summary>

## Create a New User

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

## Change or Reset Password

Change a user's password:

```bash
sudo passwd <username>
```

Force password change at next login:

```bash
sudo chage -d 0 <username>
```

## Lock or Unlock an Account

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

## Remove a User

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

> **⚠️ Warning**
> `sudo killall -u <username>` terminates all processes owned by that user.  
> Use it only after confirming that the user is not running important jobs.

> **🚨 Caution**
> Never delete system users such as `bin`, `sys`, `daemon`, `nobody`, or service accounts.  
> Always check the UID and account purpose before deletion.

</details>

---

<details>


<summary>📋 List users and check sudo privileges</summary>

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

</details>

---

<details>


<summary>👥 Group management and shared permissions</summary>

## Basic Group Commands

Create a new group:

```bash
sudo groupadd <groupname>
```

Add an existing user to a group:

```bash
sudo usermod -aG <groupname> <username>
```

> **❗ Important**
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

## Shared Directory Permissions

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

## Recommended Shared Directory Setup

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

</details>

---

<details>


<summary>🔑 Sudo access policy</summary>

The `sudo` command allows authorized users to run commands with administrator privileges.

## Sudo Responsibility

Users with sudo access must follow the principle of **least privilege**.

Rules:

- Use `sudo` only when necessary.
- Double-check destructive commands.
- Do not modify other users' files without permission.
- Do not install system-wide software unless needed by multiple users.
- Prefer virtual environments for user-specific software.
- Keep system-wide environments clean and reproducible.

> **🚨 Caution**
> Commands such as `rm -rf`, `chmod -R`, `chown -R`, and `killall` can cause serious damage if used incorrectly.

## Grant or Remove Sudo Access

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

## Software Installation Policy

For users with sudo access:

```bash
sudo apt update
sudo apt install <package_name>
```

For users without sudo access, contact the administrator to install the package.

</details>

---

<details>


<summary>🔒 Password policy</summary>

Recommended password practices:

- Use a non-trivial password.
- Avoid names, birthdays, institute names, or simple keyboard patterns.

> **📝 Note**
> More complexity is recommended but not mandatory. The main goal is to avoid easily guessed passwords.

</details>

---

<p align="right"><a href="#6-user-and-permission-management">⬆ Back to the section header / collapse button</a></p>

</details>

<a id="7-administrator-checklists"></a>

<details>
<summary><h2>✅ 7. Administrator Checklists</h2></summary>

## 7.1 New User Onboarding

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
ssh <username>@192.167.39.30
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

## 7.2 User Removal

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

> **🚨 Caution**
> Do not remove data directories unless the data owner or administrator has explicitly approved.

</details>

---

## 7.3 Shared Project Directory Setup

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

<p align="right"><a href="#7-administrator-checklists">⬆ Back to the section header / collapse button</a></p>

</details>

<a id="8-final-notes"></a>

<details>
<summary><h2>📝 8. Final Notes</h2></summary>

- Keep `/home/<username>` small.
- Use `/data/<username>` for personal research data.
- Use `/fdata/<username>` for heavy processing.
- Do not write into protected shared datasets.
- Check `htop` before assuming the server is frozen.

---

_Last updated: 2026-07-06_  
_Maintainer: Tong Bao_

</details>

---

<a id="support"></a>

# 💬 Support

For help, contact **Tong Bao** at [xzbaotong@gmail.com](mailto:xzbaotong@gmail.com).
