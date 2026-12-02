## Title
INSERT SQL Injection - Comment System
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://reviews.pwnedbox.site/

The application's comment submission functionality appears vulnerable to SQL Injection through the POST parameter `comment`. Testing with time-based SQL injection payloads produced a significant response-time difference, indicating that user-controlled input may be executed within a database query without proper parameterization.

## Steps to Reproduce

1. Open https://reviews.pwnedbox.site/ in your browser.
2. Navigate to the comment section of a review and enter a test comment.
3. Enable Burp Suite Proxy and intercept the comment submission request.
4. Send the POST request to Burp Suite Intruder.
5. Set the `comment` parameter as the injection position.
6. Test the following time-based SQL injection payload:

   `1'XOR(94102*if(now()=sysdate(),sleep(10),0))XOR'Z`

7. Compare response times and lengths for the normal and injected requests.
8. Observe the significantly delayed response for the injected payload.

## POC (Proof of Concept)

Screenshot 1: Comment submission through the application's reply form with the POST request captured in Burp Suite.

<img width="1918" height="1023" alt="image" src="https://github.com/user-attachments/assets/af926b85-d671-4537-9a57-5b41994fc736" />

Screenshot 2: Intruder results showing the time-based SQL injection payload and significantly delayed server response.

<img width="1918" height="1012" alt="image" src="https://github.com/user-attachments/assets/83f0b756-557a-48cf-9cae-1350e6571c3e" />

## Impact

- May expose sensitive database information.
- Could compromise confidentiality and integrity of application data.
- May enable unauthorized database operations depending on privileges.

## Remediation

- Use prepared statements and parameterized queries.
- Validate and safely handle all user-controlled input.
- Restrict database permissions and disable detailed SQL error messages.
