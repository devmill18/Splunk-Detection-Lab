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

[case_note_bruteforce.md](https://github.com/user-attachments/files/36903561/case_note_bruteforce.md)
# Brute Force Case Note


<img width="962" height="221" alt="Screenshot 2026-12-27 171506" src="https://github.com/user-attachments/assets/99f65a97-b576-4ee1-8288-bc73e5c2cf55" />


- Alerts found: **4**

## Medium: from 10.10.10.20
- Host: DESKTOP-23LI5PO
- Account: labtest
- Failed logins: 5
- Next step: check for a successful login (4624) from this IP

## Medium: from -
- Host: DESKTOP-23LI5PO
- Account: todostussecretos
- Failed logins: 4
- Next step: check for a successful login (4624) from this IP

## High: from 10.10.10.20
- Host: DESKTOP-23LI5PO
- Account: todostussecretos
- Failed logins: 30
- Next step: check for a successful login (4624) from this IP

## Medium: from 127.0.0.1
- Host: DESKTOP-23LI5PO
- Account: todostussecretos
- Failed logins: 6
- Next step: check for a successful login (4624) from this IP
