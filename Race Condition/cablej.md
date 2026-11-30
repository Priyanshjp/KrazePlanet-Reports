## Title
Urban Dictionary - Race Condition in Definition Votes
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://cablej.pwnedbox.site/


The voting functionality is vulnerable to a race condition. Sending multiple vote requests simultaneously allows the same user to increase a definition's vote count multiple times.

## Steps to Reproduce

1. Access https://cablej.pwnedbox.site/ and log in to the application.
2. Open a definition and click the **Like** button while intercepting the POST request to `/vote.php` using Burp Suite.
3. Send the intercepted request to Burp Suite Repeater, create multiple copies, and group them together.
4. Configure the Repeater group to send all requests in parallel and execute them simultaneously.
5. Observe the responses and verify that the definition's like count increases multiple times.


## POC (Proof of Concept)

**Screenshot 1:** Initial definition page showing the Like button and existing vote count.

<img width="1918" height="1020" alt="image" src="https://github.com/user-attachments/assets/43566e1c-09ad-4ce4-b768-9a5a2e111141" />

**Screenshot 2:** Multiple parallel vote requests executed in Burp Suite Repeater with successful server responses.

<img width="1918" height="1017" alt="image" src="https://github.com/user-attachments/assets/b0742de8-327c-4e88-80b4-a411a7b7a106" />

**Screenshot 3:** Updated definition page displaying the increased like count of 1849.

<img width="1913" height="1010" alt="image" src="https://github.com/user-attachments/assets/86d29252-9277-4773-85c8-63be38465c30" />


## Impact
- Allows users to cast multiple votes through concurrent requests.
- Enables artificial manipulation of definition vote counts and popularity.
- Undermines the integrity and reliability of the voting system.

## Remediation
- Enforce server-side validation to prevent duplicate votes from the same user.
- Use atomic database transactions to handle concurrent voting requests.
- Add unique database constraints for each user-definition vote combination.
