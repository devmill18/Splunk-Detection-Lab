# Walkthrough: Brute Force Detection

## 1. Lab setup
Windows 10 VM (10.10.10.10) and Kali VM (10.10.10.20) in VirtualBox. I added a firewall rule so Kali could ping Windows.

<img width="656" height="518" alt="Screenshot_2026-12-27_13-24-16" src="https://github.com/user-attachments/assets/2f433ea2-6cf1-4cc5-983d-a667afbddbb8" />


## 2. Log collection
Splunk Enterprise on the Windows VM collects Windows Security logs.

## 3. Attack simulation
I ran failed SMB logins from Kali against the Windows VM.

<img width="1064" height="668" alt="Screenshot_2026-12-27_15-10-03" src="https://github.com/user-attachments/assets/800f7544-e2e3-42ad-a41f-ae7610e389ec" />


## 4. Detection
Searched for Event ID 4625 (failed logon), with a threshold of 3 or more.

<img width="946" height="387" alt="threshold based" src="https://github.com/user-attachments/assets/cbc749d6-b7e5-48fc-89e8-0d84d95b8334" />


## 5. Automation
Exported the results to CSV and ran [the Python script](soc_case_automation.py) to create [the case note](case_note_bruteforce.md).
