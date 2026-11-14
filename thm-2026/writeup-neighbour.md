---
description: >-
  Check out our new cloud service, Authentication Anywhere. Can you find other
  user's secrets?
---

# WriteUp-Neighbour

Category: Red Room

Type: Authentication Bypass/IDOR

Difficulty: Easy

Link: [https://tryhackme.com/room/neighbour](https://tryhackme.com/room/neighbour)

***

## Scenario

Check out our new cloud service, Authentication Anywhere -- log in from anywhere you would like! Users can enter their username and password, for a totally secure login process! You definitely wouldn't be able to find any secrets that other people have in their profile, right?

***

Let's start with the challenge.&#x20;

1. Start the machine and proceed to the given URL.

<figure><img src="../.gitbook/assets/image (29).png" alt=""><figcaption></figcaption></figure>

2. Open your web browser(I used Firefox) and paste the link.&#x20;
3. Now will be on the login screen.&#x20;
4. Next, right click and view page source.&#x20;

<figure><img src="../.gitbook/assets/image (30).png" alt=""><figcaption></figcaption></figure>

5. Use the guest credential to login as given in the page source
6. username: guest
7. password: guest

<figure><img src="../.gitbook/assets/image (34).png" alt=""><figcaption></figcaption></figure>

8. You will be now logged in as guest.&#x20;

<figure><img src="../.gitbook/assets/image (36).png" alt=""><figcaption></figcaption></figure>

9. Now is your turn to exploit the IDOR vulnerability that this challenge has. Change the user value to "admin".
10. You should see the flag on screen after changing the value to admin and enter.

<figure><img src="../.gitbook/assets/image (37).png" alt=""><figcaption></figcaption></figure>

Happy Learning.
