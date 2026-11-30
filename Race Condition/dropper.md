## Title
Hacker101 CTF - Race Condition in Flag Submission

## Description
**Affected URL:** https://dropper.pwnedbox.site/

The flag submission functionality is vulnerable to a race condition. Sending multiple identical submission requests simultaneously allows the same flag to be processed multiple times, resulting in duplicate points.

## Steps to Reproduce

1. Access https://dropper.pwnedbox.site/ and log in to the Hacker101 CTF application.
2. Open the flag submission form and enter a valid flag.
3. Intercept the POST request to `/submit.php` using Burp Suite and send it to Repeater.
4. Create multiple copies of the request, group them, and configure the group to send requests in parallel.
5. Send the requests simultaneously and verify that the dashboard displays duplicate points and a Race Triggered status.

## POC (Proof of Concept)

**Screenshot 1:** Flag submission request intercepted in Burp Suite Proxy.

<img width="1918" height="1017" alt="image" src="https://github.com/user-attachments/assets/41b93c19-ef31-48d8-8486-9f608f112edd" />

**Screenshot 2:** Multiple parallel flag submission requests executed using Burp Suite Repeater.

<img width="1918" height="1022" alt="image" src="https://github.com/user-attachments/assets/7ecf8a0b-4bab-4aa0-8528-ea9fd1b3b462" />

**Screenshot 3:** Dashboard displaying `10 / 1 points` and `Race Triggered` status, confirming duplicate flag processing.

<img width="1918" height="1026" alt="image" src="https://github.com/user-attachments/assets/8f2489c1-2fef-4cd4-a6a0-f261470c7510" />

## Impact
- Allows the same flag to be processed multiple times.
- Can cause unauthorized points and leaderboard manipulation.
- Undermines the integrity of the CTF scoring system.

## Remediation
- Implement atomic server-side validation and flag submission.
- Enforce unique database constraints to prevent duplicate submissions.
- Use transaction locking to prevent concurrent processing of the same flag.
