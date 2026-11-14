---
description: >-
  Analyze a sandbox report using Any.Run to identify Stealc malware behavior,
  extract configuration details, and map observed tactics to MITRE ATT&CK.
---

# \[WriteUP] Oski Lab

**Category**: Threat Intel

**Tactic**: Initial Acces, Execution, Defense Evasion, Credential access, C2, Exfiltration

**Tools**: Virus Total

Link: [https://cyberdefenders.org/blueteam-ctf-challenges/oski/](https://cyberdefenders.org/blueteam-ctf-challenges/oski/)

**Scenario**:&#x20;

The accountant at the company received an email titled "Urgent New Order" from a client late in the afternoon. When he attempted to access the attached invoice, he discovered it contained false order information. Subsequently, the SIEM solution generated an alert regarding downloading a potentially malicious file. Upon initial investigation, it was found that the PPT file might be responsible for this download. Could you please conduct a detailed examination of this file?

#### Start:

Download the given zip file and extract it in safe environment(**VM preferrable**).  Use password given below the download block to unlock the file. Copy the MD-5 hash (**12c1842c3ccafe7408c23ebf292ee3d9**) from the file.&#x20;

#### Questions

***

{% stepper %}
{% step %}
### Determining the creation time of the malware can provide insights into its origin. What was the time of malware creation?

1. Go to https://www.virustotal.com
2. Go to "_**Search"**_ section and paste the hash and press enter.
3. Then go to Detail tab under it look for History section. You will Get the creation time.
4. Answer: <mark style="color:$success;">**2022-09-28 17:40**</mark>  {Follow the strict format given}

<figure><img src="../.gitbook/assets/Screenshot From 2026-05-19 00-37-51.png" alt=""><figcaption></figcaption></figure>
{% endstep %}

{% step %}
### Identifying the command and control (C2) server that the malware communicates with can help trace back to the attacker. Which C2 server does the malware in the PPT file communicate with?

1. Go to the Relations tab on the same page.
2. Under the Contacted Url you will find the C2.
3. The first url is the answer
4. Answer: <mark style="color:$success;">**http://171.22.28.221/5c06c05b7b34e8e6.php**</mark>

<figure><img src="../.gitbook/assets/image (4).png" alt=""><figcaption></figcaption></figure>
{% endstep %}

{% step %}
### Identifying the initial actions of the malware post-infection can provide insights into its primary objectives. What is the first library that the malware requests post-infection?

1. Go to Behavior tab.
2. Find the file dropped Category.
3. The .dll file is the answer.
4. Answer: <mark style="color:$success;">sqlite3.dll</mark>

<figure><img src="../.gitbook/assets/image (5).png" alt=""><figcaption></figcaption></figure>
{% endstep %}

{% step %}
### By examining the provided Any.run report, what RC4 key is used by the malware to decrypt its base64-encoded string?

1. Open the given link in question.
2. Under the child process ID:3484 click on CFG
3. A dialog box will open and you will find the answer on the right section

<figure><img src="../.gitbook/assets/image (11).png" alt=""><figcaption></figcaption></figure>

1. Answer:  <mark style="color:$success;">5329514621441247975720749009</mark>
{% endstep %}

{% step %}
### By examining the MITRE ATT\&CK techniques displayed in the Any.run sandbox report, identify the main MITRE technique (not sub-techniques) the malware uses to steal the user’s password.

1. Go the given link and focus on Tracker list.&#x20;
2. Open the Stealer(external link)

<figure><img src="../.gitbook/assets/image (7).png" alt=""><figcaption></figcaption></figure>

3. You will get: _Stealers are a group of malicious software that are intended for gaining unauthorized access to users’ information and transferring it to the attacker. The stealer malware category includes various types of programs that focus on their particular kind of data, including files, passwords, and cryptocurrency. Stealers are capable of spying on their targets by recording their keystrokes and taking screenshots. This type of malware is primarily distributed as part of phishing campaigns._
4. Got to any google search engine and type "Stealer Mitre Techniques" or something similar(Results of AI image).

<figure><img src="../.gitbook/assets/image (8).png" alt=""><figcaption></figcaption></figure>

5. Answer:  <mark style="color:$success;">T1555</mark>
{% endstep %}

{% step %}
### By examining the child processes displayed in the Any.run sandbox report, which directory does the malware target for the deletion of all DLL files?

1. Go the given link.
2. Click on child process id 2780:  cmd.exe on the right pane.
3. Under Process Details look in the Command Line, the last concatenation using &.

<figure><img src="../.gitbook/assets/image (9).png" alt=""><figcaption></figcaption></figure>

4. Answer: <mark style="color:$success;">C:\ProgramData</mark>
{% endstep %}

{% step %}
### Understanding the malware's behavior post-data exfiltration can give insights into its evasion techniques. By analyzing the child processes, after successfully exfiltrating the user's data, how many seconds does it take for the malware to self-delete?

1. On same page in previous question.
2. Look at the child process id 3320: timeout.exe which give the time in seconds succeded by "/t"

<figure><img src="../.gitbook/assets/image (10).png" alt=""><figcaption></figcaption></figure>

3. Answer: <mark style="color:$success;">5</mark>
{% endstep %}
{% endstepper %}
