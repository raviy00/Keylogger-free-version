Cross-Platform Keylogger Tool Guide
Disclaimer

This is a cross-platform educational tool designed to demonstrate keystroke logging for authorized research and testing purposes only.
The original concept of this tool belongs to security researchers in the open-source community. The intention behind making this tool public is to help cybersecurity enthusiasts understand how keyloggers function and to support malware analysis and prevention research.
We do not support any form of illegal usage. Please use this tool responsibly.

Features

- Cross-platform (Linux and Windows)
- Smart analysis and timestamp logging
- Stealth mode options for both OSes
- Email reporting capability
- Lightweight and open source Python script

Latest Release

Version: 1.0
Release Date: 20-Apr-2025

Installation & Usage

1. Prerequisites:
   - Python 3.6+
   - Git
   - Admin/root privileges

2. Clone the Repository:
   git clone https://github.com/raviy00/Linux-tool.git
   cd adkeylogger

3. Install Dependencies:
   Linux/macOS: pip3 install -r requirements.txt
   Windows:     pip install -r requirements.txt

4. Configuration:
   Edit the 'keylogger_config.ini' file to modify log file path, email settings, and mode preferences.

Running the Tool

Linux/macOS:
- Visible Mode: python3 keylogger.py
- Stealth Mode: nohup python3 keylogger.py > /dev/null 2>&1 &

Windows:
- Visible Mode: python keylogger.py
- Stealth Mode: rename file to keylogger.pyw and double-click to run
- Optional: Setup Task Scheduler for persistence

Output & Logs

- Logs are stored in the keystrokes.log file in the same directory
- If email is enabled, logs are sent to the configured receiver address

Stop the Tool

Linux/macOS: pkill -f keylogger.py
Windows:     End task via Task Manager

Troubleshooting

- Permission Denied: Run as administrator/root
- Email Errors: Check SMTP and app password config
- AV Blocking: Add exception for the script
- Hidden Mode Not Working: Use '.pyw' for Windows, 'nohup' for Linux

Legal Notice

WARNING: This tool is for educational and authorized testing only. Unauthorized use may violate privacy laws.
Only use this tool on machines you own or have explicit permission to monitor.


