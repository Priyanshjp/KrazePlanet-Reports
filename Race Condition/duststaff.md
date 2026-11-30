## Title
Dust - Race Condition in Folder Creation (Folder Limit Bypass)

## Description
**Affected URL:** https://duststaff.pwnedbox.site/

The folder creation functionality is vulnerable to a race condition that allows an authenticated user to bypass the application's intended folder creation limit. When multiple folder creation requests are submitted simultaneously, the server processes concurrent requests without properly enforcing the folder limit. As a result, multiple folders can be created even when the intended limit should prevent further creation. During testing, parallel requests sent through Burp Suite Repeater received successful responses, and multiple folders with the same name appeared in the folder listing. This indicates that the server-side validation is not handling concurrent folder creation requests safely. 

## Steps to Reproduce

1. Access https://duststaff.pwnedbox.site/ and log in.
2. Navigate to **Knowledge → Folders** and intercept a folder creation request to `/api/folders.php` using Burp Suite.
3. Send the request to Burp Suite Repeater, create multiple copies, and send them in parallel.
4. Verify that multiple folders are created despite the intended folder limit.

## POC (Proof of Concept)

**Screenshot 1:** Folder creation form showing the folder name and Save button.

<img width="1918" height="1022" alt="image" src="https://github.com/user-attachments/assets/52d461b1-cf26-4e7a-a3c5-bed51f62e787" />

**Screenshot 2:** Burp Suite Repeater showing parallel requests and successful folder creation response.

<img width="1918" height="1021" alt="image" src="https://github.com/user-attachments/assets/2ea0ea42-d2cb-4e1d-882e-52268abb162b" />

**Screenshot 3:** Folder listing showing multiple folders with the same name after the race condition.

<img width="1918" height="1018" alt="image" src="https://github.com/user-attachments/assets/2ec5bec2-ce10-47b8-b4ae-b61f1a038508" />

## Impact
- Allows users to bypass the intended folder creation limit.
- Enables creation of multiple duplicate folders through concurrent requests.
- May cause resource exhaustion and affect application data integrity.

## Remediation
- Enforce folder limits through atomic server-side database transactions.
- Prevent duplicate folder creation using appropriate database constraints.
- Apply concurrency-safe validation before creating each folder.
