# 🔍 Linux Activity Monitor (Ansible-based)

A powerful **user activity monitoring system for Linux servers** built using Ansible, Bash hooks, PAM integration, and auditd.

This tool tracks:

* User logins / logouts
* Commands executed
* Directory changes
* Sudo usage ⚠
* Network commands 🌐
* File edits & deletions
* Session-level activity
* Daily reports

---

## 🚀 Features

✅ Real-time user activity tracking
✅ Per-user logs
✅ Per-session logs
✅ Command-level auditing
✅ Sudo & privilege escalation detection
✅ Cron-based session snapshots
✅ Daily automated reports
✅ CLI tool for live monitoring
✅ Log rotation support

---

## 🛡️ Why This Is Useful in Production

In real-world production environments, it is often difficult to answer:

* ❓ *Who executed this command?*
* ❓ *Who deleted or modified a file?*
* ❓ *Who used sudo privileges?*
* ❓ *Which user accessed the server and from where?*

This tool provides **complete traceability of user activity**, making it easy to identify:

### 🔍 User Accountability

Every action is logged with:

* Username
* Timestamp
* Hostname
* Source IP (SSH / local)
* Command executed
* Exit status

Example:

```bash
[2026-03-20 10:15:22] [COMMAND] [user=ubuntu] CMD="rm -rf /tmp/test" | exit=0
```

---

### ⚠️ Incident Investigation

If something breaks in production:

* Check **who ran the command**
* Identify **what exactly was executed**
* Track **sequence of actions in a session**

➡️ No more guessing or blaming — you have **actual logs**

---

### 🔐 Security & Compliance

* Detect unauthorized access
* Monitor suspicious commands (sudo, usermod, etc.)
* Track privilege escalation
* Maintain audit logs for compliance

---

### 📊 Real Example Use Case

> A file was deleted from production.

With this tool, you can:

1. Go to:

```bash
/var/log/activity_monitor/commands.log
```

2. Search:

```bash
grep "rm" commands.log
```

3. Instantly see:

* Which user ran the command
* At what time
* From which directory
* Whether it succeeded

---

### 🧑‍💻 DevOps Advantage

* Debug production issues faster
* Monitor team activity transparently
* Avoid "it wasn’t me" situations 😄
* Maintain clean audit trails

---

### 🧠 Summary

This tool transforms your system into a **fully auditable environment**, where:

👉 Every action is traceable
👉 Every user is accountable
👉 Every issue is debuggable

---


## 🧠 How It Works

This system combines multiple Linux mechanisms:

| Component                  | Purpose                         |
| -------------------------- | ------------------------------- |
| PAM Hook                   | Detect login/logout events      |
| Bash Hook                  | Track commands & shell activity |
| auditd                     | Monitor system-level changes    |
| Cron Jobs                  | Generate snapshots & reports    |
| CLI Tool (`show-activity`) | Visualize logs                  |

---

## 📁 Directory Structure

All logs are stored in:

```
/var/log/activity_monitor/
```

### Main Files

| File                | Purpose                  |
| ------------------- | ------------------------ |
| master_activity.log | Combined logs            |
| commands.log        | All executed commands    |
| auth_events.log     | Login/logout events      |
| sessions.log        | Session snapshots        |
| sudo_events.log     | Sudo activity            |
| network_events.log  | Network-related commands |

### Subdirectories

```
users/        → Per-user logs
sessions/     → Per-session logs
reports/      → Daily reports
archive/      → Old logs
screen_sessions/
```

---

## ⚙️ Installation (Step-by-Step)

### 1. Clone Repository

```
git clone https://github.com/abhimanyu8829/activity-monitor.git
cd activity-monitor
```

---

### 2. Update Inventory

Edit your Ansible inventory:

```
[servers]
your-server-ip
```

---

### 3. Run Playbook

```
ansible-playbook -i inventory activity_monitor.yml
```

This will:

* Install dependencies (`auditd`, `rsyslog`, etc.)
* Setup logging directories
* Configure PAM hooks
* Add bash tracking
* Setup cron jobs
* Install CLI tool

---

## ⏰ Cron Jobs

### 1. Session Snapshot (Every 5 Minutes)

```
*/5 * * * * /usr/local/bin/activity_monitor/session_snapshot.sh
```

📌 Purpose:

* Logs currently active users
* Tracks system load
* Writes into:

```
/var/log/activity_monitor/sessions.log
```

---

### 2. Daily Report (11:55 PM)

```
55 23 * * * /usr/local/bin/activity_monitor/daily_report.sh
```

📌 Output:

```
/var/log/activity_monitor/reports/report_YYYY-MM-DD.txt
```

---

## 📊 How to View Logs

### 🔴 Live Monitoring

```
show-activity -l
```

➡️ Shows:

* New sessions
* Commands in real time
* Sudo alerts
* Network activity

---

### 👀 Active Users

```
show-activity -a
```

---

### 📜 All Sessions

```
show-activity -ls
```

---

### 👤 User Activity

```
show-activity -f ubuntu
```

---

### 📂 Session Detail

```
show-activity -ss <session_file>
```

---

### ⚠️ Sudo Activity

```
show-activity -p
```

---

### 📅 Daily Report

```
show-activity -r
```

---

## 🔍 Where to Check What

| Activity         | File Location            |
| ---------------- | ------------------------ |
| Login/Logout     | `auth_events.log`        |
| Commands         | `commands.log`           |
| All logs         | `master_activity.log`    |
| User-specific    | `users/<user>.log`       |
| Session-specific | `sessions/<session>.log` |
| Reports          | `reports/`               |

---

## 🧪 How to Test

### 1. Login via SSH

```
ssh user@server
```

➡️ Check:

```
tail -f /var/log/activity_monitor/auth_events.log
```

---

### 2. Run Commands

```
cd /tmp
ls
sudo apt update
```

➡️ Check:

```
tail -f /var/log/activity_monitor/commands.log
```

---

### 3. Check Session File

```
ls /var/log/activity_monitor/sessions/
```

---

### 4. Run Live Monitor

```
show-activity -l
```

---

## 🔐 Security Notes

* Logs are world-readable (`0666`) → adjust if needed
* Tracks all user activity → ensure compliance with policies
* Recommended for:

  * DevOps monitoring
  * Security auditing
  * Production servers

---

## 🔄 Log Rotation

Configured via:

```
/etc/logrotate.d/activity_monitor
```

* Daily rotation
* Compression enabled
* Retention:

  * Logs: 30 days
  * Sessions: 8 weeks

---

## 🛠 Requirements

* Ubuntu / Debian-based system
* Ansible
* Root / sudo access

---

## 📌 Use Cases

* DevOps auditing
* Security monitoring
* Insider threat detection
* Production debugging
* Compliance tracking

---

## 🤝 Contributing

PRs are welcome!
If you find bugs or improvements, open an issue.

---

## 📜 License

MIT License

---

## ⭐ Author

Abhimanyu Bhardwaj
DevOps Engineer
