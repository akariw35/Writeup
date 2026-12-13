## Scenario
In this Sherlock, you will familiarize yourself with Sysmon logs and various useful EventIDs for identifying and analyzing malicious activities on a Windows system. Palo Alto's Unit42 recently conducted research on an UltraVNC campaign, wherein attackers utilized a backdoored version of UltraVNC to maintain access to systems. This lab is inspired by that campaign and guides participants through the initial access stage of the campaign.

To answer the questions in this lab, you will only need the Event Viewer, with VirusTotal as an optional supplement. Below are some important Sysmon Event IDs that can be utilized in your analysis:

- Event ID 1: Process Creation/Execution. Includes:
	- *Process path*: Full path of the executable file for newly created process
	- *Parent process path*: Full path of the executable file for parent process that created the process
	- *Command-line arguments*: Full command line usd to execute the process
- Event ID 2: File Creation Time Changed. Includes :
	- *File making the change* : Process responsible for change the creation time
	- *File to which the change is being made*: The file whose creation time is changed
	- *Tampered timestamp*: The new creation time being set
	- *Original timestamp*: The original before changing.
	
- Event ID 3: Network Connection. Includes:
	- *Process making the connection*: The process initiating the network connection
	- *Destination IP Address, and port*
- Event ID 5: Process Termination. Includes the name of the process that was killed or terminated itself.
- Event ID 11: File Created. Includes the process creating the file, the file being created, and its full path.
- Event ID 22: DNS Query. Includes:
	- *Process querying the domain*:Process that initiated the query 
	- *Target domain name*
	- *IP Addresses they resolve to*: IP addresses returned in response to the DNS query

**Artifacts Provided**

unit42.zip: A ZIP file with SHA1 hash: 1D8AC45395551187EAF23793CE525056C4136D6E

## Theory:
Before analyzing the log, we need to have a basic understanding of Windows Event Logs and Sysmon

### Windows Event Logs

Windows Event Logs are a fundamental component of the Windows OS that record information about computer's activities and operations
These logs provide a detailed record of event occurring on the system
**Types:
- Application Logs:Related to Windows applications, including errors,warnings and messages from software programs
- Security Logs: Records of security related events specified by system's audit policy
- System Logs: Document system events (driver failures,hardware issues,...)
- Setup Logs: Related to the installation of Windows and other software components
- Forwarded Events: Store events collected from remote computers
-> Event Logs can be reviewed using the Event Viewer
-> Converting to json or CSV with EvtxEcmd
### Sysmon(System Monitor)
It is designed to assist in detection and analysis of advanced threats and malware
**Uses**: 
- Process tracking
- Network Monitoring: Record in4 about incoming and outgoing network connections
- File Creation Tracking : Monitor creation of files 
- Registry Events: Logs changes to the Windows registry
- Driver and DLL Loading: Help identify the exploitation of kits and rootkits

Check the official writeup in here:[Hack The Box :: Unit42 Sherlock](https://app.hackthebox.com/sherlocks/Unit42)
