---
description: Investigate a suspected breach on a CRM portal using logs and EDR data.
---

# WriteUp-Portal Drop

Category: Blue Room

Type: Log Investigation and EDR

Difficulty: Easy

Link: [https://tryhackme.com/room/portaldrop](https://tryhackme.com/room/portaldrop)

## Scenario

### Portal Drop

You are on the day shift in ProbablyFine when the monitoring dashboard flashes red. A new alert appears in the WAF summary, reporting a web scan `crm.trypatchme.thm` followed by a suspicious file upload anomaly. The affected website is TryPatchMe's public-facing CRM portal for a valued customer who provides software patching consulting services.

That should be an easy case, since you have access to both the web access logs and the EDR console. Combined, they should give you a clear answer: either it's a false positive, or the portal has been breached, and TryPatchMe needs to patch the CRM now!

### Analysing the Evidence

Download Task Files

To solve this case, you will need to correlate activity between two primary sources:

* Web Access Logs: Click the **Download Task Files** button to retrieve the raw traffic data. You may find it helpful to use tools like `grep or awk or` a spreadsheet editor to work through the file.
* EDR Console (link: [https://static-labs.tryhackme.cloud/apps/portal-drop-edr/](https://static-labs.tryhackme.cloud/apps/portal-drop-edr/)): You have access to the EDR console below, which is the primary tool for investigating the resulting attack detections and initiating response actions to contain the threat.

### START

#### What is the IP address that initiated the brute force on the CRM web portal?

* After downloading the file, I used the cat commands to get the overview of the file content.&#x20;
* Then, as the name suggests, brute force, there must be an IP address or user agent making repeated requests in the log file.
* But before that we need to know the number of lines present in the log to estimate how many lines we have. I used <mark style="color:$primary;">**cat access-combined-crm-1767978582478-1768841821765.log | wc -l,**</mark> which gave me 685 lines.
* The intuition to get the IP is to look for words such as 'login', 'brute', or 'ssh', as these attacks are mostly done on the login page or SSH service. Luckily, using the "login" keyword, I got the details, and I could see an IP making repeated requests with a suspicious user agent (PF-Scanner). The highlighted IP is the answer to the problem.

<figure><img src="../.gitbook/assets/Screenshot From 2026-11-12 10-44-12.png" alt=""><figcaption></figcaption></figure>

#### How many successful and failed logins are seen in the web logs?

To know the answer to this question, you need to be familiar with the http/https status codes such as 2xx, 3xx, 4xx, and 5xx. In case we must know that the 200 status code denotes a successful request, while 4xx requests are not successful or unauthorised. So for success, use 200; while unsuccessful, use 401 in the log file. Command that can be used

```bash
grep "login" access-combined-crm-1767978582478-1768841821765.log | grep <Status code> | wc -l
```

#### Following the brute force, which user-agent was used for the file upload?

To get the solution, we need to build a map. Till now we have the IP of the adversary and the user agent used. So instead of using the upload keyword to get the upload, we will filter the log by IP of the attacker, which will give the list of what the user has tried. And since this is an upload, we need to look for the POST method in the log output.&#x20;

<figure><img src="../.gitbook/assets/image (2).png" alt=""><figcaption></figcaption></figure>

The highlighted string is the answer to the problem asked.

Now from the same image above, few questions are asked for which direct answers have been provided, as it were easy to look.

#### What was the name of the suspicious file uploaded by the attacker?

Answer: invoice.php

#### At what time did the attacker first invoke the uploaded file?

Answer: 2025-11-06 14:27:34

#### What is the first decoded command the attacker ran on the CRM?

Now head over to the EDR link and go to the Parent-Child Anomaly: Shell Spawn section. Open the process info, where you will find the <mark style="color:$success;">**whoami**</mark> command, which is the answer to the problem. Also solve the Action/Response tab to close the alert.&#x20;



<figure><img src="../.gitbook/assets/Screenshot From 2026-11-12 11-19-28.png" alt=""><figcaption></figcaption></figure>



Summarize the actions of the file and the way it was uploaded.\
Which MITRE Persistence sub-technique ID is most applicable to it?

During the investigation the attack has uploaded a PHP file and tried opening a reverse shell, which can be figured out from the upload invoice log, which is followed by a base64 encoded string twice.  After googling, the appropriate result is <mark style="color:$success;">**T1505.003.**</mark>

<figure><img src="../.gitbook/assets/Screenshot From 2026-11-12 11-10-05.png" alt=""><figcaption></figcaption></figure>

#### Which process image executes attacker commands received from the web?

Head over to Suspicious File Write: Backdoor:PHP/Generic on and click on IOC tab and expand the items present.

<figure><img src="../.gitbook/assets/image (41).png" alt=""><figcaption></figcaption></figure>

#### What command allowed the attacker to open a bash reverse shell?

You must have identified a string in the log file for the attacker IP previously; let's re-examine it.&#x20;

> 34.67.91.83 - - \[06/Nov/2025:14:28:34 +0000] "POST /CRM/portal/uploads/invoice.php?q=WW1GemFDQXRhU0ErSmlBdlpHVjJMM1JqY0M4eE1UVXVOVGd1TVRRNExqZzJMemd3T0RBZ01ENG1NUT09\&auth=31337 HTTP/1.1" 200 29 "https://crm.trypatchme.thm" "python-requests/2.31.0"

The line contains a query (?q=...) parameter with a value, a string which is base64 encoded twice. As shown below is the decoded command.&#x20;

<figure><img src="../.gitbook/assets/Screenshot From 2026-11-12 11-04-35.png" alt=""><figcaption></figcaption></figure>

#### Which Linux user executes the entered malicious commands?

From the previous question you will find the user who is <mark style="color:$success;">**www-data.**</mark>

Do complete the Actions/Response tab.&#x20;

<figure><img src="../.gitbook/assets/Screenshot From 2026-11-12 11-18-38.png" alt=""><figcaption></figcaption></figure>

#### What sensitive CRM configuration file did the attacker access?&#x20;

To find the sensitive file, we need to look at details of where some files have been touched or modified. Head over to the System Discovery section on EDR and click on the Process info tab. There we see a list of commands that show that the attacker is trying to find a JSON file using the find command and later also opens it using the cat command. That JSON file is the answer to the problem asked.&#x20;

<figure><img src="../.gitbook/assets/image (42).png" alt=""><figcaption></figcaption></figure>

#### Which domain was used to exfiltrate the CRM portal database?

Since the attacker needs to exfiltrate the data, then they must have used a command which must connect to the internet. Click on the curl command in the area to view it. There you will find the DNS request, which contains a value. That value is the answer to the problem.&#x20;

Also complete the Actions/Response tab as given below to close the alert. Note that here order doesn't matter, but as a SOC analyst you must analyse the result in proper order.&#x20;

<figure><img src="../.gitbook/assets/Screenshot From 2026-11-12 11-21-38.png" alt=""><figcaption></figcaption></figure>

#### After responding to all detections, what flag do you obtain?

Complete the Hands-On-Keyboard Root Activity.&#x20;

<figure><img src="../.gitbook/assets/Screenshot From 2026-11-12 11-27-03.png" alt=""><figcaption></figcaption></figure>



After completion you will get the flag.&#x20;



### Conclusion

Through the analysis of system logs and EDR telemetry, we successfully identified a brute-force attack targeting the CRM portal and traced the activity to the adversary's source IP address and User-Agent.

Further investigation revealed that the attacker successfully authenticated and attempted to upload a malicious file to establish a reverse TCP connection. The attacker executed a Base64-encoded command to facilitate the payload execution and gain a reverse shell. Following successful access, the adversary attempted to locate the `json` file, indicating a potential attempt to access and exfiltrate sensitive data.

As SOC analysts, we correlated the available log and EDR evidence to reconstruct the attack sequence, identify the indicators of compromise (IoCs), and understand the potential impact. To mitigate the incident and reduce the risk of recurrence, we blocked the identified malicious IP address and updated the Nginx configuration to strengthen the security of the portal.

This investigation highlights the importance of log correlation, endpoint monitoring, and timely incident response in detecting and mitigating web-based attacks.
