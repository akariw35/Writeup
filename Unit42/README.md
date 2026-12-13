## Initial preparation

To download the file, we can unzip it with 7zip in windows, or `7zip x 'file'` in Linux

## Questions:

---

## Task 1

> How many Event logs are there with Event ID 11?

![](PNG/Pasted%20image%2020261212201027.png)

Filtering the event logs with ID:11

![](PNG/Pasted%20image%2020261212201101.png)

Ans: **56**

---

## Task 2

> Whenever a process is created in memory, an event with Event ID 1 is recorded with details such as command line, hashes, process path, parent process path, etc. This information is very useful for an analyst because it allows us to see all programs executed on a system, which means we can spot any malicious processes being executed. What is the malicious process that infected the victim's system?

By filtering the event ID 1, we can get this:

![](PNG/Pasted%20image%2020261212201217.png)

Switch to detail mode for closer look

There are only 6 events, so we can go one by one in this task

For this task, I have an initial analyze by spotting the technique name, so currently 4 events with Signed Binary Proxy Execution, 1 User execution and 1 Obfuscated Files or Information.

Assuming that the malware is downloaded by users, I'll check the User execution file:

![](PNG/Pasted%20image%2020261212201618.png)

There was an unusual event where a Windows executable is executed with a suspicious file contain:

- Double .exe extensions
- The file is executed directly from the: `C:\Users\CyberJunkie\Downloads\`

Windows intentionally hiding the extensions,for example:

- Filename.pdf.exe -> Filename.pdf

So in this scenario, the file is like

- Preventivo24.02.14.exe.exe -> Preventivo24.02.14.exe

We can also check the hash in **VirusTotal**

to see if it's malicious or not

![](PNG/Pasted%20image%2020261212202432.png)

Ans: **C:\Users\CyberJunkie\Downloads\Preventivo24.02.14.exe.exe**

---

## Task 3

> Which Cloud drive was used to distribute the malware?

> Hint: Event ID 22 can be used to look for any DNS Queries made by the system. Do not filter for any specific event ID; start analyzing the events from the oldest available event. If you see events related to the malicious file being created, look for an Event ID 22 event surrounding that event.

Cloud service is also a main distribution for malware. So we'll filter the event ID:22 to see all the events

![](PNG/Pasted%20image%2020261214044541.png)

There are 3 events presented here, according to the hint, I'll check the the oldest available event(according to the timestamp) to see what happened

![](PNG/Pasted%20image%2020261214044700.png)

In the QueryResults domain, `type: 5 edge-block-www-env.dropbox-dns.com`:is a subdomain of Dropbox’s DNS infrastructure, used for geolocation-based edge blocking and file-sharing services, but some sandbox analyses have flagged it as exhibiting malicious activity in specific contexts

Let's memorize the timestamp:**2024-02-14 03:41:25.269** and continue investigating the events surrounding this one

I'll assume that, after downloading something malicious to the computer, some files are created, so let's add the filter *Event ID:11* to see what's happened

![](PNG/Pasted%20image%2020261214045610.png)

After accessing the dropbox's dns, the computer is downloaded with some exe files. I'll check the 3 nearest events for more detail

![](PNG/Pasted%20image%2020261214045752.png)

![](PNG/Pasted%20image%2020261214045819.png)

![](PNG/Pasted%20image%2020261214045837.png)

In previous analyzation, we have seen that the **Preventivo24.02.14.exe.exe** is a malicious file

Ans: **dropbox**

---

## Task 4

> For many of the files it wrote to disk, the initial malicious file used a defense evasion technique called Time Stomping, where the file creation date is changed to make it appear older and blend in with other files. What was the timestamp changed to for the PDF file?

TimeStomping indicates a technique related to *file creation time*, so let's filter with the event ID 2 and a find filter ".pdf"

![](PNG/Pasted%20image%2020261214050500.png)

Ans: **2024-01-14 08:10:06**

---

## Task 5

> The malicious file dropped a few files on disk. Where was "once.cmd" created on disk? Please answer with the full path along with the filename.

The task is related to the file creation after the malicious one is downloaded, so let's filter the event id = 11 and the find filter once.cmd

![](PNG/Pasted%20image%2020261214050948.png)

The image is the Preventivo, so the full path is:**C:\Users\CyberJunkie\AppData\Roaming\Photo and Fax Vn\Photo and vn 1.1.2\install\F97891C\WindowsVolume\Games\once.cmd**

---

## Task 6

> The malicious file tried to reach a dummy Domain, most probably to check internet connection status. What domain name it tried to connect to?

Finding the dummy domain with event id = 22:

![](PNG/Pasted%20image%2020261214051250.png)

The 2 previous events related to the dropbox's dns infrastructure, and the final one is trying to reach this domain

Ans: **www.example.com**

---

## Task 7

> Which IP address did the malicious process try to reach out to?

Event ID 3: Network Connection. Includes:

- *Process making the connection*: The process initiating the network connection
- *Destination IP Address, and port*

-> Filter the event id 3:

![](PNG/Pasted%20image%2020261214051506.png)

Ans: **93.184.216.34**

---

## Task 8

> The malicious process terminated itself after infecting the PC with a backdoored variant of UltraVNC. When did the process terminate itself?

Event ID 5: Process Termination. Includes the name of the process that was killed or terminated itself.

![](PNG/Pasted%20image%2020261214051641.png)

Ans: **2024-02-14 03:41:58**
