---
description: Practice your Game Hacking skills.
---

# WriteUp-The Game

Category: Red Room

Type: Forensics/Reverse

Difficulty: Easy

Link: [https://tryhackme.com/room/hfb1thegame](https://tryhackme.com/room/hfb1thegame)

***

## Scenario

Cipher has gone dark, but intel reveals he’s hiding critical secrets inside Tetris, a popular video game. Hack it and uncover the encrypted data buried in its code.

_This challenge was originally a part of the Hackfinity Battle 2025 CTF Event._

***

#### Download File

Let's start with the challenge.&#x20;

1. Download the file given in task.&#x20;
2. Extract the file in safe environment by using the command below.

```bash
unzip Tetrix.exe-1741979048280.zip
```

After unzip you will get two files named "\_MACOSX" and "Tetrix.exe".

#### Though Process

Our main file is the "Tetrix.exe"

My initial thought process was to check the file info using&#x20;

```bash
file Tetrix.exe
```

But it didn't reveal anything when I looked again at the challenge description once more

<figure><img src="../.gitbook/assets/image (38).png" alt=""><figcaption></figcaption></figure>

maybe it was hidden in code or strings.

So I tried using the command.

```
strings Tetrix.exe
```

It gave a bunch of string and after scrolling few line in it, you will find the code written in various places but not combined.&#x20;

So my next approach was to use the "grep" to filter the results. I applied it as "<mark style="color:$danger;">strings Tetrix.exe | grep "flag{"</mark>" , how the information was not useful.&#x20;

#### Result

Then I change the grep string to "<mark style="color:$success;">THM{</mark>" and got the flag.&#x20;

```bash
strings Tetrix.exe | grep "THM{"
```

<figure><img src="../.gitbook/assets/image (39).png" alt=""><figcaption></figcaption></figure>

Therefore, that's it.&#x20;

Happy learning.&#x20;
