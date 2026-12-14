# L1 SOC Lab: Network Scan, Connection Check & File Triage

I built this hands-on Level 1 (L1) SOC home lab using a **Windows 10 VM** and a **Kali Linux VM** in VMware Workstation. The goal was to practice basic SOC investigation steps: checking network connectivity, running a port scan, inspecting active connections, and verifying a running file with its SHA-256 hash and VirusTotal.

- **Final Verdict:** Benign / Safe (No threat found)
- **Action Taken:** Closed as normal activity; no escalation needed

## Tools Used
- VMware Workstation (Windows 10 & Kali Linux VMs)
- `ping` (Network reachability)
- `nmap` (Port scanning)
- `netstat -ano` (Active network connections)
- PowerShell (`Get-Process` & `Get-FileHash`)
- VirusTotal (File reputation check)

## What I Did in This Lab
1. **Network Reachability Check:** Tested connectivity between Kali Linux and Windows 10 using `ping` and confirmed both VMs could communicate with 0% packet loss.
2. **Port Scan (Nmap):** Ran a SYN scan (`nmap -sS -Pn -T4`) from Kali Linux against the Windows 10 VM. All 1,000 scanned TCP ports came back as **filtered**, showing that Windows Firewall blocked the scan packets cleanly.
3. **Active Connections Check (`netstat`):** Checked `netstat -ano` on Windows 10 after the scan and confirmed there were no `ESTABLISHED` connections from Kali Linux.
4. **Process Path & Hash Check:** Inspected `notepad.exe` using PowerShell to verify its PID, legitimate path (`C:\Windows\System32\notepad.exe`), and SHA-256 hash on VirusTotal.

## Full Lab Report (With Screenshots)
You can view the complete step-by-step investigation report and screenshots in the PDF file below:
- [View Full L1 SOC Lab Report (PDF)] [L1 SOC Project.pdf)](https://github.com/kabeershehzad/L1-SOC-Network-File-Triage/blob/main/L1%20SOC%20Project.pdf)
