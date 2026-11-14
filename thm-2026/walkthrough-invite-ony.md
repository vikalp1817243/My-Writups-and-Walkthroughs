---
description: >-
  Extract insight from a set of flagged artefacts, and distil the information
  into usable threat intelligence.
---

# Walkthrough-Invite Ony

Category: Blue Room

Type: Threat Intel

Difficulty: Easy

Link: [https://tryhackme.com/room/invite-only](https://tryhackme.com/room/invite-only)

***

### Scenario

You are an SOC analyst on the SOC team at Managed Server Provider TrySecureMe. Today, you are supporting an L3 analyst in investigating flagged IPs, hashes, URLs, or domains as part of IR activities. One of the L1 analysts flagged two suspicious findings early in the morning and escalated them. Your task is to analyse these findings further and distil the information into usable threat intelligence.

Flagged IP: **101\[.]99\[.]76\[.]120**\
Flagged SHA256 hash: **5d0509f68a9b7c415a726be75a078180e3f02e59866f193b0a99eee8e39c874f**

***

### Questions

{% stepper %}
{% step %}
#### What is the name of the file identified with the flagged SHA256 hash?

syshelpers.exe
{% endstep %}

{% step %}
### What is the file type associated with the flagged SHA256 hash?

Win32 EXE
{% endstep %}

{% step %}
### What are the execution parents of the flagged hash? List the names chronologically, using a comma as a separator. Note down the hashes for later use.

361GJX7J,installer.exe  (You will get it in relations tab)
{% endstep %}

{% step %}
### What is the name of the file being dropped? Note down the hash value for later use.

AClient.exe
{% endstep %}

{% step %}
### Research the second hash in question 3 and list the four malicious dropped files in the order they appear (from up to down), separated by commas.

searchhost.exe,syshelpers.exe,nat.vbs,runsys.vbs
{% endstep %}

{% step %}
### Analyse the files related to the flagged IP. What is the malware family that links these files?

asyncrat
{% endstep %}

{% step %}
### What is the title of the original report where these flagged indicators are mentioned? Use Google to find the report.

From Trust to Threat: Hijacked Discord Invites Used for Multi-Stage Malware Delivery
{% endstep %}

{% step %}
### Which tool did the attackers use to steal cookies from the Google Chrome browser?

ChromeKatz
{% endstep %}

{% step %}
### Which phishing technique did the attackers use? Use the report to answer the question.

ClickFix
{% endstep %}

{% step %}
### What is the name of the platform that was used to redirect a user to malicious servers?

Discord
{% endstep %}
{% endstepper %}
