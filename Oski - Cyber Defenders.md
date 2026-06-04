# Oski - Cyber Defenders

## Scenario

The accountant at the company received an email titled "Urgent New Order" from a client late in the afternoon. When he attempted to access the attached invoice, he discovered it contained false order information. Subsequently, the SIEM solution generated an alert regarding downloading a potentially malicious file. Upon initial investigation, it was found that the PPT file might be responsible for this download. Could you please conduct a detailed examination of this file?

## Investigation

Analyze a sandbox report using Any.Run to identify Stealc malware behavior, extract configuration details, and map observed tactics to MITRE ATT&CK.

What is `Stealc Malware?`
**Stealc** is a sophisticated **infostealer malware** written in **C, It uses Windows API functions third-party DLLs such as (sqlite3.dll) to harvest sensitive data while evading detection through RC4 and Base6(Both are encryption algorithm) obfuscation**

**Family labels**

mint, zitirez, cmpnbakayd

![image.png](Oski%20-%20Cyber%20Defenders/image.png)

---

Q1: Determining the creation time of the malware can provide insights into its origin. What was the time of malware creation?
YYYY-MM-DD HH:MMQ2
`2022-09-28 17:40:46`

---

![image.png](Oski%20-%20Cyber%20Defenders/image%201.png)

---

2. Identifying the command and control (C2) server that the malware communicates with can help trace back to the attacker. Which C2 server does the malware in the PPT file communicate with?
****://***.**.**.***/****************.***Q3

Command and Control are communication channels attackers use to remotely manage and control compromised devices as malware-infected or botnets
`http://171.22.28.221/5c06c05b7b34e8e6.php` is where it responds to from where attacker can control the infected system

---

![image.png](Oski%20-%20Cyber%20Defenders/image%202.png)

---

![image.png](Oski%20-%20Cyber%20Defenders/image%203.png)

---

Identifying the initial actions of the malware post-infection can provide insights into its primary objectives. What is the first library that the malware requests post-infection?
*******.***Q4
`sqlite3.dll` (sqlite3.dll a legitimate dynamic link library of windows for SQLite Database. It is a everywhere component used by many applications to store sensitive data, making it a high-value target for data theft.)

---

![image.png](Oski%20-%20Cyber%20Defenders/image%204.png)

---

By examining the provided [Any.run report](https://any.run/report/a040a0af8697e30506218103074c7d6ea77a84ba3ac1ee5efae20f15530a19bb/d55e2294-5377-4a45-b393-f5a8b20f7d44), what RC4 key is used by the malware to decrypt its base64-encoded string?
`5329514621441247975720749009` The decoded string `Delete every dll from C:/programData`

---

![image.png](Oski%20-%20Cyber%20Defenders/image%205.png)

---

By examining the MITRE ATT&CK techniques displayed in the [Any.run sandbox report](https://app.any.run/tasks/d55e2294-5377-4a45-b393-f5a8b20f7d44), identify the main MITRE technique (not sub-techniques) the malware uses to steal the user’s password.

`MITRE ATT&CK` is a framework provides structured matrix of tatics (the attackers goals specific methods used to achieve goals)
`T1555` 

---

![image.png](Oski%20-%20Cyber%20Defenders/image%206.png)

---

By examining the child processes displayed in the [Any.run sandbox report](https://app.any.run/tasks/d55e2294-5377-4a45-b393-f5a8b20f7d44), which directory does the malware target for the deletion of all **DLL** files?
`C:\ProgramData`

---

![image.png](Oski%20-%20Cyber%20Defenders/image%207.png)

---

Understanding the malware's behavior post-data exfiltration can give insights into its evasion techniques. By analyzing the child processes, after successfully exfiltrating the user's data, **how many seconds does** it take for the malware to **self-delete**?
5

---

![image.png](Oski%20-%20Cyber%20Defenders/image%208.png)

---