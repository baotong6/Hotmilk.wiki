# 🖥️ Server Usage Policy & Best Practices

Welcome to the **Hotmilk** server. This Wiki provides essential guidelines for user management, resource monitoring, and storage control to ensure a stable research environment.

## 1. User Management & Security

### (1) Access

* **Quick SSH Command:**
`ssh <username>@192.167.39.30`


#### Recommended: SSH Configuration File

I strongly suggest writing a configuration file to make the login process easier. Open `~/.ssh/config` on your local laptop or desktop and add the following:

```ssh
Host Merate
  HostName 192.167.39.30
  User baotong
  ForwardX11 yes
  ForwardX11Trusted yes
```

**Note:**

* Now, you only have to type `ssh Merate` to log in to the server.
* `Merate` is just an alias; you can change it to any name you prefer.
* **Important:** Make sure to change `baotong` to your own actual username.

Here is the completed section in professional English, maintaining the formatting style and technical accuracy for an Ubuntu environment.

---

### (2) Account and Password Policy

To maintain system integrity, user management is handled via standard Ubuntu CLI tools. Below are the essential commands for administrators:

* **Create a New User:**
`sudo adduser <username>`
*(This is the preferred interactive method as it automatically creates home directories and sets initial profiles.)*
* **Modify a User's Password:**
`sudo passwd <username>`
* **Force Password Change on Next Login:**
`sudo chage -d 0 <username>`
* **Lock/Unlock an Account:**
`sudo usermod -L <username>` (Lock) / `sudo usermod -U <username>` (Unlock)


To supplement your manual, here are the essential commands for **Group Management** and directory permission handling in Ubuntu:

---

###  Group Management and Permissions

User groups are the primary method for managing shared access and organizing users with similar roles.

* **Create a New Group:**
`sudo groupadd <groupname>`
* **Add an Existing User to a Group:**
`sudo usermod -aG <groupname> <username>`
*(The `-a` flag is critical; it appends the user to the new group without removing them from their current groups.)*
* **View All Groups for a Specific User:**
`groups <username>`
* **List All Groups on the System:**
`getent group`
* **Delete a Group:**
`sudo groupdel <groupname>`


* To grant a group control over a specific folder, you must change the folder's group ownership and set the appropriate permissions. *

* **Change Group Ownership of a Folder:**
`sudo chgrp <groupname> <directory_path>`
*To apply this to all subfolders and files, use the recursive flag:*
`sudo chgrp -R <groupname> <directory_path>`
* **Change Both Owner and Group Simultaneously:**
`sudo chown <owner>:<groupname> <directory_path>`
* **Grant Permissions to the Group:**
`sudo chmod g+<permissions> <directory_path>`
*(Example: `sudo chmod g+rwx /data/galaxy/xmm/GalDisc/` gives the group read, write, and execute access.)*


* When setting up a folder for a team to collaborate, use the **SGID (Set Group ID)** bit. This ensures that any new file created within the folder automatically inherits the folder's group, rather than the user's primary group.*

1. **Assign the Group:**
`sudo chgrp team_alpha /shared/folder`
2. **Enable SGID:**
`sudo chmod g+s /shared/folder`
3. **Set Strict Access:**
`sudo chmod 770 /shared/folder`
*(This grants full access to the Owner and Group, but denies all access to others.)*

---

> **Admin Tip:** Use `ls -ld <directory_path>` to verify settings. Look for the "s" in the group permission field (e.g., `drwxrws---`) to confirm that SGID is active.



* ** Password Requirements **:
More complexity is recommended but not mandatory—just try not to make it too easy to guess. If you’re looking for more convenience, you can even set up SSH Key-based authentication for passwordless login. However, this is not strictly recommended for security reasons; do this at your own risk···

---

###  (3) Sudo Access

The `sudo` (SuperUser DO) command allows authorized users to execute programs with the security privileges of the system administrator.

#### **The "Sudoer" Responsibility**

Access to `sudo` is granted based on the principle of **Least Privilege**. Users with sudo rights must adhere to the following:

1. **Caution:** Always double-check commands before execution. A single typo (e.g., `rm -rf`) can result in irreversible data loss.
2. **Accountability:** All `sudo` actions are logged in `/var/log/auth.log`. These logs are regularly audited for security purposes.
3. **Privacy:** Use administrative power only for system maintenance. Accessing other users' private files without explicit authorization is strictly prohibited.

#### **Managing Permissions**

To grant a user sudo privileges, they must be added to the `sudo` group:
`sudo usermod -aG sudo <username>`

#### **Process for Requesting New Software**

* **Self-Service:** If you have `sudo` rights, use the official repositories:
`sudo apt update && sudo apt install <package_name>`
* **Software Requests:** Users without `sudo` access should email the administrator with the **Package Name**.
* **Environment Policy:** Whenever possible, users are encouraged to use virtual environments (e.g., `venv`, `conda`) or local installations to avoid dependency conflicts within the system-wide libraries.

#### Software Environments
- **Conda:** [Policy on using virtual environments]
- **heasoft:** [Details on using Docker or Singularity if applicable]
- **SAS:** []

- **CIAO:** []

---

##  2. Activity Monitoring
### Real-time Checks
Before launching any jobs, check the current system load:
- **CPU/RAM:** Use `htop` or `top`.
- **GPU:** Use `nvidia-smi`.

### Session Management
Always use terminal multiplexers for long-running tasks:
- **Tmux:** [Instructions for naming sessions, e.g., `tmux new -s project_name`]
- **Screen:** [Instructions if preferred]

---

##  3. Memory (RAM) Management
###  Resource Limits
- **Per-user Limit:** [e.g., Please do not exceed 128GB RAM per person]
- **Multi-threading:** [Guidelines on setting `OMP_NUM_THREADS` or similar]

###  The OOM Killer
- Explain what happens when the system runs out of memory and how to avoid being the cause of a system-wide slowdown.

---

##  4. Disk Space & Storage Control
###  Directory Structure
| Directory | Purpose | Retention Policy | |Caution|
| :--- | :--- | :--- |
| `/home/<username>` | Configs, scripts, small files | Permanent |  |Only 93GB, DO NOT RUN SCRIPT OR PUT DATA FILES!!!|
| `/data/galaxy/xmm/GalDisc` | Primary research datasets | No auto-delete |   |Synchronized to the MPE server, do not create or write files in this path|
| `/data/<username>` | For saving your datafiles | Permanent | |Be cautious on the disk space, Now it only have 2TB left|
| `/fdata/<username>` |
###  Maintenance
- **Compression:** [Advice on using `tar` or `gzip` for old projects]
- **Quota:** [Mention if there is a hard disk quota per user]

---

##  5. Troubleshooting & Support
- **Common Errors:** [e.g., How to fix "No space left on device" or Library path issues]
- **Contact:** [Who to contact or which Slack channel to use for server issues]

---

> **Tip:** If you notice the server is sluggish, please check `htop` first to identify the owner of the heavy process before taking action.