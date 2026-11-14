---
description: Are you able to use open source intelligence to solve this challenge?
---

# WriteUp-OhSINT

Category: Red Team

Type: Ohsint

Link: [https://tryhackme.com/room/ohsint](https://tryhackme.com/room/ohsint)

***

Okay so lets start with the challenge. Join the room to see further details. I know the video walk through is very tempting. However, is it better not use it unless you have clue about. But before that make sure to interact with "Echo" to get hints. &#x20;

Open the attack box and move to bash shell. I changed my directory to&#x20;

```bash
cd /Rooms/OhSINT
```

Then typed ls to get the content in the current directory

```bash
ls
```

The ls command gave me the name of the image.

```
WindowsXP.jpg
```

Since it was only image, and to get more info rather its meta data, the tool which i remembered was "Exiftool" my only best friend which gives me all the meta data about the image. So i immediately ran the command

```bash
exiftool WindowsXP.jpg
```

Only to realise that exif was not installed on attack box. So i used the apt manager along with root privileges to install the exiftool.

Note: Here we already logged in as root user so we do not need to use sudo.

```bash
apt install exif
```

Tool got installed and again i ran  the previous command to get metadat

```bash
exiftool WindowsXP.jpg
```

I got the following output on screen.

<figure><img src="../.gitbook/assets/image (17).png" alt=""><figcaption></figcaption></figure>

The only name which i got was "OWoodflint". But if you think it hit me directly. No, after this i uploaded the image on google search by image and got something else. Then, I tried the name Copyright name which was the only option and name. I googled it and got 3 main results.&#x20;

* [https://oliverwoodflint.wordpress.com/author/owoodflint/](https://oliverwoodflint.wordpress.com/author/owoodflint/)
* [https://github.com/OWoodfl1nt/people\_finder](https://github.com/OWoodfl1nt/people_finder)
* [https://x.com/OWoodflint](https://x.com/OWoodflint)

The above mentioned are the only which got "<mark style="color:$success;">OWoodflint</mark>" name.&#x20;

So for question 1 when you visit the [https://x.com/OWoodflint](https://x.com/OWoodflint) can checkout the avatar. it is <mark style="color:$success;">cat</mark>, right? I submittted my answer and it was correct.&#x20;

The second question asks for city of "OWoodflint" which was a bit tedious work. At first my dead brain thought i should look the gps positon present in the metadata of the image. But that was not. Then visit the site above one by one. Then on the [https://x.com/OWoodflint](https://x.com/OWoodflint), i got the hint from the comment section.

<figure><img src="../.gitbook/assets/image (12).png" alt=""><figcaption></figcaption></figure>

The BSSID was the hint. For  those who don't know what is it. I check got this from [https://7signal.com/blog/bssid-basic-service-set-identifier/](https://7signal.com/blog/bssid-basic-service-set-identifier/)

> The Basic Service Set Identifier (BSSID) is a unique identifier for a Wi-Fi access point (AP) within a network. It is typically represented as a MAC (Media Access Control) address, a 48-bit number that uniquely identifies the wireless interface of the AP. The BSSID allows devices to distinguish between different access points, especially in environments with multiple APs, such as large offices or public spaces. While the SSID (Service Set Identifier) is the name of the Wi-Fi network, the BSSID ensures that devices connect to the correct AP within that network.

In short it is the  physical MAC address of the specific wireless router or access point (AP) you are currently connected to, assigned by the manufacturer. The first half reprensent  Manufacturer code and second half represents Device identifier. \
\
After few searches i got to know that it is helpful to find location which will directly link to the user here "OWoodflint". I went to [https://wigle.net ](https://wigle.net/) logged in and headed to _**advanced search**_ section.&#x20;

<figure><img src="../.gitbook/assets/image (13).png" alt=""><figcaption></figcaption></figure>

On the above page entered the BSSID which you got and click on Query. You will get the results below. \
Now click on the "Map" category which link to location. And yeah it points to <mark style="color:$success;">London</mark>. This was answer for second question.&#x20;

Consequenlty, under the SSID category you will find the answer to the 3rd question which is <mark style="color:$success;">UnileverWiFi.</mark>

The email address was clearly visible on the github website.&#x20;

<figure><img src="../.gitbook/assets/image (14).png" alt=""><figcaption></figcaption></figure>

It is [<mark style="color:$success;">OWoodflint@gmail.com</mark>](mailto:OWoodflint@gmail.com) . It is answer to the 4th question.&#x20;

For the the 5th quesiton enter the site name wher you found the email i.e. <mark style="color:$success;">github</mark>.

The answer to the the 6th quesiton can be found on wordpress site.&#x20;

<figure><img src="../.gitbook/assets/image (15).png" alt=""><figcaption></figcaption></figure>

Yeah, its was <mark style="color:$success;">New York</mark>. I know it wasn't direct but yeah that how problem works.&#x20;

The last question was about password. Having no clue about it. I check the the resources which i had. The 3 sites which listed above. At first i went to github and checked the commits in the repository but nothing was found there. Even in the comments people were asking for password.&#x20;

Twitter was of no help as it didn't had much. By the way it already gave the hint it was supposed to. \
My next target was wordpress only since it was custom built site. I look the source code and tried to search bar in it and look for keywords like pass, password, secret, key, etc. But no clue after hitting head to dead end I look the walkhrough video. On the instrutor search page there was a specifc line which was displayed but not on  mine page results by google. After watching further the video, the instructor find the password, which was totally unexpected.&#x20;

<figure><img src="../.gitbook/assets/image (16).png" alt=""><figcaption></figcaption></figure>

Yes, it is <mark style="color:$success;">pennYDr0pper.!</mark>. Who would have thought it, right?

Now, given below is the final answer but my advice is please read the writeup and build a approch towards solving the problem. Don't just copy the answers. It is always the journey that matters the most, least is the destination while solving problems cybersecurity during learning process.



1.  What is this user's avatar of?

    ```
    cat
    ```
2.  What city is this person in?

    ```
    London
    ```
3.  What is the SSID of the WAP he connected to?

    ```
    UnileverWiFi
    ```
4.  What is his personal email address?

    ```
    OWoodflint@gmail.com
    ```
5.  What site did you find his email address on?

    ```
    Github
    ```
6.  Where has he gone on holiday?

    ```
    New York
    ```
7.  What is the person's password?

    ```
    pennYDr0pper.!
    ```

