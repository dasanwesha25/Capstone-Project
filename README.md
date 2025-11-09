# 🧰 Capstone Project – System Maintenance Automation Suite

This repository contains a set of **Bash scripts** designed to automate basic system maintenance tasks such as backups, log monitoring, cleanup, and testing.  
The suite provides a simple text-based interface and can be run on both Linux and Windows (via Git Bash).

---

## 📂 Project Structure

| File | Description |
|------|--------------|
| `backup.sh` | Creates a compressed backup (`.tar.gz`) of important user directories such as **Documents** and **Desktop**. |
| `update_cleanup.sh` | Simulates a system update and removes temporary/log files older than a certain threshold. |
| `log_monitor.sh` | Scans log files for keywords like `error`, `fail`, or `warning`, and writes alerts to a separate file. |
| `maintenance_suite.sh` | The main **menu-driven interface** that allows users to select maintenance tasks interactively. |
| `test_suite.sh` | A simple **test script** that performs sanity checks on all scripts (executability and dry-run validation). |

---

## 🚀 Features

- ✅ Automated system backup  
- ✅ Simulated update and cleanup routine  
- ✅ Log file error/warning detection  
- ✅ Interactive terminal menu interface  
- ✅ Simple test harness for validation

---

## 🧑‍💻 Usage

### 1. Clone the Repository
```bash
git clone https://github.com/dasanwesha25/Capstone-Project.git
cd Capstone-Project
