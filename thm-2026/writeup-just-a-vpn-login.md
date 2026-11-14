---
description: Gather threat intel to determine the risks and assist incident response.
---

# Writeup-Just a VPN Login

Category: Blue Room

Type: Threat Intel

Difficulty: Easy

Link: [https://tryhackme.com/room/justavpnlogin](https://tryhackme.com/room/justavpnlogin)

***

### Scenario

#### Unusual Login

Welcome to your first shift! You are greeted by an internal alert on the SOC dashboard titled "Unusual VPN login of susan.martin@probablyfine.thm from 37.19.201.132 (Singapore)."

The SOC handover notes did indeed mention that Susan from Marketing is in Singapore, attending a security vendor conference. It is probably just fine, but the SOC procedure tells us to verify each IP in our threat intel platform TryDetectThis. Answer the first **four** questions to gather more information and determine the threat level.

#### Security Check Tool

That login IP looks suspicious, doesn't it? Your teammates reached out to Susan, and she confirmed she did not log in to the company VPN. She also mentioned that while using a public Wi-Fi hotspot at a cafe, she was suddenly prompted to install a "security check" tool, which she did. The host telemetry reveals a suspicious binary with the hash **b8e02f2bc0ffb42e8cf28e37a26d8d825f639079bf6d948f8debab6440ee5630**. Can you help us figure out what this binary exactly does and answer the remaining questions?

***

### Start

Click on the link given the room to open the static site provided by the THM. The info we are provided with is&#x20;

* susan.martin@probablyfine.thm
* 37.19.201.132(IP)
* Singapore(Country)
* **b8e02f2bc0ffb42e8cf28e37a26d8d825f639079bf6d948f8debab6440ee5630  (binary hash256)**

Since Susan has denied login from location, lets get started from the IP. Look up on the site to get teh accurate details. What we find is that no vendor has flagged it yet, but that doesnt we we are safe and sound. But before that lets answer the question.

#### Q1. What is the ASN number related to the IP?

Answer: 212238 (You will get it on the results page when u lookup the IP on site)

#### Q2. What service is offered from this IP?

Answer: vpn (check out the tag, or just go by hunch as room name is vpn login)

**Investigation note:**

An ASN (Autonomous System Number) identifies the network operator responsible for a particular IP address or range. However, identifying the ASN alone does not establish whether the IP is malicious.

Similarly, an IP associated with a VPN service isn't necessarily malicious. VPN infrastructure can be used for legitimate privacy purposes as well as by threat actors to conceal their origin. Therefore, the IP's reputation should be considered alongside other indicators and contextual evidence.

As for the next question, we need to focus on the hash which we got earlier. Let's go ahead and do the file analysis. There we find many more details, such as 57/76 vendors flagged this as malicious, which needs to be studied, file name, tags, etc.

#### Q3: What is the filename of the file related to the hash?

Answer: zY9sqWs.exe

After scrolling through the page, under the Vendors, we find the signature given by Microsoft, revealing that this file flagged my MNC's.&#x20;

#### Q4: What is the threat signature that Microsoft assigned to the file?

Answer: Trojan:Win32/LummaStealer.PM!MTB

This is interesting, as when i looked up on [Microsoft Documentation](https://www.microsoft.com/en-us/wdsi/threats/malware-encyclopedia-description?Name=Trojan:Win32/LummaStealer), it states that  "Trojan:Win32/LummaStealer is a 32-bit information-stealing Trojan that compromises systems by collecting sensitive user data. This malware can extract credentials, financial details, and browser session cookies, allowing attackers to hijack accounts and perform unauthorized transactions."&#x20;

**A little more context:**

Lumma Stealer is an information-stealing malware family. Its primary objective is to collect sensitive information from compromised systems, potentially including browser credentials, cookies, and other stored information.

An important distinction here is that a malware detection does not automatically confirm successful execution or data exfiltration. We would need additional endpoint and network telemetry to establish whether the binary was executed and whether any information was successfully stolen.

[MITRE](https://attack.mitre.org/software/S1213/) provides much more details  and it variants.

Let head to next question.  Go to VirusTotal and look for all the three malicious domains contacted by the static site. After a few troubles, I got the gadgethgfub.icu detail. And under the details tabs, I scrolled down to get the SAN. It gave me the entire cluster for this domain asked.&#x20;

#### &#x20;Q5: One of the contacted domains is part of a large malicious infrastructure cluster. Based on its HTTPS certificate, how many domains are linked to the same campaign?

Answer: 151

<figure><img src="../.gitbook/assets/image (43).png" alt=""><figcaption></figcaption></figure>

**Understanding the finding:**

HTTPS certificates can contain Subject Alternative Names (SANs), which specify the domain names covered by a certificate.

By examining the certificate associated with a suspicious domain, we can identify other domains listed in its SAN field. This provides an opportunity to pivot from a single indicator to potentially related infrastructure.

However, sharing a certificate does not independently establish that all associated domains belong to the same threat actor. It is an investigative lead that requires further validation.



As for the next part, go to [Github](https://github.com/kevoreilly/CAPEv2/blob/master/data/yara/CAPE/Lumma.yar), and you will get the answer to the next part.&#x20;

#### Q6: The file matches one of the YARA rules made by "kevoreilly". What line is present in the rule's "condition" field?

Answer: uint16(0) == 0x5a4d and any of them

**Understanding the condition:**

The condition `uint16(0) == 0x5a4d` checks whether the first two bytes of the file correspond to the `MZ` signature, commonly associated with Windows executable files.

The `any of them` condition checks whether at least one of the referenced string patterns matches.

This is part of the rule's detection logic, rather than a standalone confirmation that a file belongs to Lumma Stealer.

For the next question, move to the Report tab, where you will get the name.&#x20;

#### Q7: The file is also mentioned in a threat intel report. What is the title of the report mentioning this hash?

Answer: Behind the Curtain: How Lumma Affiliates Operate

#### Q8: Which team did the author of the malware start collaborating with in early 2024?

Answer: GhostSocks (to this name, you need to download the report and search for keywords, like author or early 2024).&#x20;

<figure><img src="../.gitbook/assets/image (1).png" alt=""><figcaption></figcaption></figure>

**Investigation note:**

This finding highlights why threat intelligence reports are valuable beyond identifying malware. They can also reveal relationships between malware operators, affiliates, and other infrastructure or services.

Understanding these relationships helps build a broader picture of the threat ecosystem rather than treating each indicator as an isolated finding.



For the next question, when you look for Android systems that target infostealers, in the report, there are two or more, and when you google them, only one becomes our answer.&#x20;

#### Q9: A Mexican-based affiliate related to the malware family also uses other infostealers. Which mentioned infostealer targets Android systems?

Answer: CraxsRAT

**Additional context:**

CraxsRAT is an Android remote-access Trojan (RAT). RATs can provide attackers with remote access to a victim's device and potentially enable surveillance, data collection, and other malicious activities.

This finding also demonstrates that affiliates associated with a particular malware family may use multiple malware tools targeting different operating systems.



To map the MITRE ATT\&CK sub-technique, I googled anonrdp. I got to know that "AnonRDP is a commercial, privacy-focused hosting provider that sells **anonymous Remote Desktop Protocol (RDP) servers, Virtual Private Servers (VPS), and "bulletproof" infrastructure** without requiring Know Your Customer (KYC) identity verification. After further reading, I came across Acquire Infrastructure: Virtual Private Server, a sub-technique."

#### Q10: The report states that the affiliates behind the malware use the services of AnonRDP. Which Mitre ATT\&CK sub-technique does this align with?

Answer:  T1583.003

**Understanding the mapping:**

MITRE ATT\&CK T1583.003 falls under the Acquire Infrastructure tactic and specifically covers Virtual Private Server (VPS) acquisition.

Threat actors may acquire VPS infrastructure to support their operations, including hosting malicious services and other campaign-related resources.

Mapping observed infrastructure-related activities to ATT\&CK helps translate threat intelligence findings into a standardized description of adversary behavior.

***

## Conclusion

This room introduced me to the process of gathering and correlating threat intelligence using different sources and techniques.

Starting with a suspicious VPN login, I investigated the associated IP address, identified the suspicious binary as Lumma Stealer, explored related malicious infrastructure through HTTPS certificates, examined YARA detection logic, and explored threat intelligence reporting and MITRE ATT\&CK mapping.

One important takeaway from this investigation is that individual indicators rarely tell the complete story. Correlating IP addresses, file hashes, domains, certificates, malware families, and threat intelligence reports helps build a much broader understanding of a potential threat.

It is equally important to distinguish between observed evidence and assumptions. Identifying a malicious binary does not independently confirm its execution or successful data exfiltration. Those conclusions require additional endpoint and network telemetry.

Overall, this was a useful introduction to threat intelligence gathering and understanding how different indicators can be connected during an investigation.
