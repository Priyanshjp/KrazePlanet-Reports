## Title
Omise - Race Condition in Team Member Invitations
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://condition.pwnedbox.site/

The application allows administrators to invite team members by assigning specific permissions.

During testing, multiple identical invitation requests were sent simultaneously using Burp Suite Repeater's parallel request functionality. The application processed these concurrent requests successfully and created multiple pending invitations for the same email address.

This indicates a race condition in the team member invitation process, allowing duplicate invitations to bypass the intended restriction.

## Steps to Reproduce

1. Log in to the https://condition.pwnedbox.site/ using an authorized account.
2. Navigate to the **Team & Access** section.
3. Click **Invite Member** and enter an email address.
4. Select the required permissions, such as Technical.
5. Click **Send Invitation** and intercept the POST request to `/team/memberships.php` using Burp Suite.
6. Send the intercepted request to Burp Suite Repeater.
7. Create multiple copies of the same request and group them together.
8. Configure the Repeater group to send requests in parallel.
9. Send all requests simultaneously.
10. Open the Team & Access section and verify that multiple pending invitations have been created for the same email address.

## POC (Proof of Concept)

Screenshot 1: Invitation form with the target email address and Technical permission selected, alongside the intercepted POST request.

<img width="1918" height="1017" alt="image" src="https://github.com/user-attachments/assets/ebcb0040-c282-448d-92a3-42edbb51ff5d" />

Screenshot 2: Multiple identical invitation requests sent simultaneously using Burp Suite Repeater, with successful HTTP responses.

<img width="1918" height="1008" alt="image" src="https://github.com/user-attachments/assets/9966a251-2b61-4cad-ab20-015658553cc3" />

Screenshot 3: Team Members page displaying multiple pending invitations for the same email address.

<img width="1918" height="1016" alt="image" src="https://github.com/user-attachments/assets/01acb49e-a875-49c5-9571-aedac3e2d383" />

## Impact
- Allows duplicate team invitations to be created for the same email address.
- May cause unauthorized or unintended access invitations and administrative confusion.
- Compromises the integrity of team membership and invitation management.

## Remediation
- Implement atomic invitation creation using database transactions and appropriate locking mechanisms.
- Enforce a unique database constraint on active invitations for each email address and team.
- Use server-side idempotency checks to ensure concurrent duplicate requests create only one invitation.
