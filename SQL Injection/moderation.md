## Title
Time-Based Blind SQLi - Automattic
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://moderation.pwnedbox.site/

The comment settings functionality is vulnerable to Time-Based Blind SQL Injection through the GET parameter `acctid`. The application processes the supplied account ID without properly parameterizing the database query. Testing with a SQL time-delay payload caused the server response to be delayed by approximately 10–15 seconds, indicating that user-controlled input is being interpreted as part of a SQL query.

## Steps to Reproduce

1. Open https://moderation.pwnedbox.site/ in your browser.
2. Navigate to **Settings → Comment Options** and open the comment replacement settings.
3. Capture the request using Burp Suite. The request contains the `opt` and `acctid` parameters.
4. Send the captured request to Burp Suite Intruder.
5. Configure the `acctid` parameter as the injection point.
6. Test the following time-based SQL injection payload:

   `if(now()=sysdate(),sleep(10),0)`

7. Run the Intruder attack and compare the response times with normal requests.
8. Observe the significant response delay when the time-based payload is processed.
   
## POC (Proof of Concept)

Screenshot 1: Comment settings page showing the account ID, intercepted GET request, and the lab's time-delay testing evidence.

<img width="1918" height="1017" alt="image" src="https://github.com/user-attachments/assets/e869bcc0-e2e3-4a05-9448-6e888cc83772" />

Screenshot 2: Burp Suite Intruder results showing the time-based SQL injection payload and approximately 10-second response delay.

<img width="1918" height="1025" alt="image" src="https://github.com/user-attachments/assets/97e8f8e7-3ba1-4724-94af-1a548247bc57" />

## Impact

- May allow attackers to extract sensitive database information through time-based blind SQL injection.
- Could expose account-related information and compromise the confidentiality and integrity of application data.
- Depending on database privileges, may enable unauthorized database operations and further compromise of the application.

## Remediation

- Use prepared statements and parameterized queries for every database operation involving user-controlled input.
- Enforce strict server-side validation of account IDs, including integer type validation, before database processing.
- Apply least-privilege database permissions and disable unnecessary database functionality to limit the impact of successful SQL injection.
