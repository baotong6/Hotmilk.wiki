# 🖥️ Server Usage Policy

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

---

### (2) Account, Password Policy, Users permission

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

- **List all usernames (simple list):**

   `cut -d: -f1 /etc/passwd`

- **List users with detailed info (UID, Home Directory, Shell):**

   `column -t -s: /etc/passwd`

- **Check who is currently logged in:** `who` or `w`

Before deleting a user, you may want to check if they have administrative (`sudo`) privileges:

- **List all users in the sudo group:** 

  `getent group sudo`

- **Check a specific user's privileges:**

   `sudo -l -U <username>`

When removing a user, you must decide whether to keep or destroy their data.

- **Delete the user but KEEP their files:** 

  `sudo deluser <username>`

- **Delete the user and REMOVE their Home Directory:**

   `sudo deluser --remove-home <username>`

- **Remove a user from the Sudo group (without deleting the account):** 

  `sudo deluser <username> sudo`

If you are unsure whether to delete a user yet, it is safer to **lock** the account first:

- **Lock the account immediately:** 

  `sudo passwd -l <username>`

- **Kill all active processes for a user (before deletion):** 

  `sudo killall -u <username>`

**Password Requirements **:
More complexity is recommended but not mandatory—just try not to make it too easy to guess. If you’re looking for more convenience, you can even set up SSH Key-based authentication for passwordless login. However, this is not strictly recommended for security reasons; do this at your own risk···

------

> **Warning:** Never delete system users (like `bin`, `sys`, or `nobody`) as these are required for the OS to function. Always verify the UID is **1000 or greater** before manually deleting a user you did not create.

###  (3) Group Management and Permissions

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


* **Change Group Ownership of a Folder:**
  `sudo chgrp <groupname> <directory_path>`
  *To apply this to all subfolders and files, use the recursive flag:*
  `sudo chgrp -R <groupname> <directory_path>`
* **Change Both Owner and Group Simultaneously:**
  `sudo chown <owner>:<groupname> <directory_path>`
* **Grant Permissions to the Group:**
  `sudo chmod g+<permissions> <directory_path>`
  *(Example: `sudo chmod g+rwx /data/galaxy/xmm/GalDisc/` gives the group read, write, and execute access.)*


> **Admin Tip:** Use `ls -ld <directory_path>` to verify settings. Look for the "s" in the group permission field (e.g., `drwxrws---`) to confirm that SGID is active.



---

###  (4) Sudo Access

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

##  2. Disk Space & Storage Control
###  Directory Structure
| Directory                  | Purpose                           | Retention Policy | Caution                                                      |
| -------------------------- | --------------------------------- | ---------------- | ------------------------------------------------------------ |
| `/home/<username>`         | Configs, scripts, small files     | Permanent        | Only 93GB, **DO NOT** run scripts or store data files here!  |
| `/data/galaxy/xmm/GalDisc` | Primary research datasets         | No auto-delete   | Synchronized to MPE server; **DO NOT** create/write files here. |
| `/data/<username>`         | Personal data file storage        | Permanent        | Limited space: Only **~2TB** remaining.                      |
| `/fdata/`                  | Fast drive: Processing & Software | Permanent        | Limited space: Only **~2TB** remaining.                      |
| `/fdata/utils`             | Shared software/tools             | Permanent        | Admin use only: Update/Install software (CIAO, HEASoft, SAS). |

---

### Common Disk Management Commands

To help users monitor the space mentioned in the "Caution" column, you can add these commands to this section:

* **Check overall disk usage (human-readable):**
`df -h`
* **Check the size of a specific directory:**
`du -sh /path/to/directory`
* **List the largest files/folders in the current path:**
`du -ah . | sort -rh | head -n 10`

---

##  5. Troubleshooting & Support
- **Common Errors:** [e.g., How to fix "No space left on device" or Library path issues]
- **Contact:** [xzbaotong@gmail.com]

---

> **Tip:** If you notice the server is sluggish, please check `htop` first to identify the owner of the heavy process before taking action.