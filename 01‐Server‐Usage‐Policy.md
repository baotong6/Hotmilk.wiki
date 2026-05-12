# 🖥️ Server Usage Policy & Best Practices

Welcome to the **Hotmilk** server. This Wiki provides essential guidelines for user management, resource monitoring, and storage control to ensure a stable research environment.

---

## 🙋 1. User Management & Security
### 🔐 Access (using username=baotong for example)
- **SSH Keys:** ssh baotong@192.167.39.30
I strongly suggest write the configuration file to make it easier.
Open ~/.ssh/config in your own laptop/Desktop,
`Host Merate
  HostName 192.167.39.30
  ForwardX11 yes
  ForwardX11Trusted yes
  User baotong
`
Then you only have to type `ssh Merate` for login in the server.
`Merate` could be any alias you want. Make sure change `baotong` to your own username.


- **Password Policy:** [Details about password rotation or strength]
- **Sudo Access:** [Explain who has sudo rights and the process for requesting new software]

### 🐍 Software Environments
- **Conda/Mamba:** [Policy on using virtual environments]
- **Containerization:** [Details on using Docker or Singularity if applicable]
- **Pinned Versions:** *Note: To avoid compatibility issues (e.g., NumPy 2.x), please pin critical libraries.*

---

## 📈 2. Activity Monitoring
### 🔍 Real-time Checks
Before launching any jobs, check the current system load:
- **CPU/RAM:** Use `htop` or `top`.
- **GPU:** Use `nvidia-smi`.

### 🪟 Session Management
Always use terminal multiplexers for long-running tasks:
- **Tmux:** [Instructions for naming sessions, e.g., `tmux new -s project_name`]
- **Screen:** [Instructions if preferred]

---

## 🧠 3. Memory (RAM) Management
### ⚠️ Resource Limits
- **Per-user Limit:** [e.g., Please do not exceed 128GB RAM per person]
- **Multi-threading:** [Guidelines on setting `OMP_NUM_THREADS` or similar]

### 🚫 The OOM Killer
- Explain what happens when the system runs out of memory and how to avoid being the cause of a system-wide slowdown.

---

## 💾 4. Disk Space & Storage Control
### 📂 Directory Structure
| Directory | Purpose | Retention Policy |
| :--- | :--- | :--- |
| `/home/user` | Configs, scripts, small files | Permanent |
| `/data/galdisc` | Primary research datasets | No auto-delete |
| `/scratch` | Temporary computation files | Deleted after X days |

### 🧹 Maintenance
- **Compression:** [Advice on using `tar` or `gzip` for old projects]
- **Quota:** [Mention if there is a hard disk quota per user]

---

## 🛠️ 5. Troubleshooting & Support
- **Common Errors:** [e.g., How to fix "No space left on device" or Library path issues]
- **Contact:** [Who to contact or which Slack channel to use for server issues]

---

> **Tip:** If you notice the server is sluggish, please check `htop` first to identify the owner of the heavy process before taking action.