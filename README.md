🧰 Dockerized System Maintenance & Backup Suite (Bash + Docker)

A fully automated System Maintenance Suite designed using pure Bash scripting and containerized with Docker.
It simplifies essential system management tasks like backups, updates, cleanup, and log monitoring, all from a neat menu-based interface.

⚡ Key Highlights

🧳 Smart Backup Automation

Instantly archive and compress directories into .tar.gz format

Keeps your last N backups and removes outdated ones automatically

🧼 System Update & Cleanup Module

Handles apt update, upgrade, and system cleanup routines safely inside a Docker environment

📊 Log Scanner & Alert System

Scans through log files for critical patterns such as error, fail, or panic

Generates structured alert logs for quick debugging

💻 Interactive Terminal Menu

Run all modules manually using a simple, text-based menu

🐋 Containerized Setup

All dependencies (Bash, Cron, coreutils) are bundled in a minimal Ubuntu Docker image

No need to clutter your host machine

🧩 Project Layout
sys_maint_suite/
├── Dockerfile               # Docker image definition
├── docker-compose.yml       # Optional: Compose file for service orchestration
├── entrypoint.sh            # Default container entrypoint
├── scripts/                 # Main Bash scripts for automation
│   ├── backup.sh            # Handles directory backups & rotation
│   ├── update_cleanup.sh    # Manages system updates & cleanups
│   ├── log_monitor.sh       # Scans log files for errors/warnings
│   └── suite_menu.sh        # Interactive menu interface
└── data/                    # Mounted volume for persistent data
    ├── source/              # Input files / directories
    ├── backups/             # Generated backup archives (.tar.gz)
    └── logs/                # Logs for all operations

⚙️ Requirements

Before you begin, ensure the following tools are installed:

Docker Desktop (latest version)

Git Bash or WSL (Ubuntu) terminal

Basic understanding of command-line navigation

🚀 Setup Guide
Step 1️⃣ — Clone this Repository
git clone https://github.com/HADES5800/BASH_SCRIPTING_SYST_MAIN_DOCKERS_CAPSTONE_PROJECT.git
cd BASH_SCRIPTING_SYST_MAIN_DOCKERS_CAPSTONE_PROJECT

Step 2️⃣ — Build the Docker Image
docker build -t maint_suite:latest .

Step 3️⃣ — Prepare Folder Structure
mkdir -p data/logs data/source data/backups
echo "2025-11-07 ERROR: Test log entry" > data/source/sample.log

🧠 Usage
▶️ Run the Interactive Menu

Run this in Git Bash (adjust the path if needed):

MSYS_NO_PATHCONV=1 docker run --rm -it \
  -v "C:/Users/Pratyush/Documents/sys_maint_suite/data:/data" \
  -v "C:/Users/Pratyush/Documents/sys_maint_suite/scripts:/workspace/scripts" \
  maint_suite:latest /workspace/scripts/suite_menu.sh

🧭 Menu Options
=============================================
     ⚙️  System Maintenance Suite - MENU
=============================================
1) Create a Backup
2) Update & Cleanup System
3) Analyze Logs
4) View Script Files
5) Run Complete Maintenance Suite
6) Exit
=============================================

📜 Example Backup Command

To manually run a backup outside the menu:

MSYS_NO_PATHCONV=1 docker run --rm -it \
  -v "C:/Users/Pratyush/Documents/sys_maint_suite/data:/data" \
  maint_suite:latest /workspace/scripts/backup.sh \
  /data/source /data/backups 3 /data/logs/manual_backup.log

🗂️ Log & Output Files
Module	Log File Location
Backup	/data/logs/backup.log
Update & Cleanup	/data/logs/update_cleanup.log
Log Monitor	/data/logs/log_monitor.log
Full Maintenance Run	/data/logs/full_run_<timestamp>.log
🧹 Cleanup Commands

Remove all stopped containers:

docker ps -a
docker rm -f $(docker ps -aq)


Rebuild the image if changes are made:

docker build -t maint_suite:latest .

🎯 Sample Log Output
[2025-11-07 22:05:47] Backup completed successfully.
[2025-11-07 22:05:47] File created: /data/backups/source_backup_2025-11-07_220547.tar.gz

[2025-11-07 17:52:43] Found 'error' in log:
4:2025-11-07 ERROR: Disk space low on drive C:

🧑‍💻 Developer

Created by: Pratyush Kumar Sahoo
Branch: Electronics and Communication Engineering
Year: 4th Year

“Turning Bash scripts into smarter systems — one container at a time.” ⚙️
