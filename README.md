# Splunk-Detection-Lab
# SOC Detection Lab: Brute Force with Splunk and Python

## Goal
Detect a simulated brute force attack and automate the case note.

## Setup
- VirtualBox
- Windows 10 VM (10.10.10.10) running Splunk Enterprise
- Kali Linux VM (10.10.10.20) as the attacker

## Steps
1. Simulated failed SMB logins from Kali
2. Found Event ID 4625 in Splunk
3. Exported the results to CSV
4. Generated a case note with Python

![Attack simulation](brute-force-sim.png

## What I learned
I built a SOC lab using Kali and Windows virtual machines and collected Windows Security logs using Splunk. I emulated failed logins and found the logins using Event Code 4625, while including the targeted account and the IP Address. Python was also used to create a case note. I also did some troubleshooting with networking and firewall issues as well.
