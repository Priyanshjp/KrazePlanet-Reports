## Title
CSRF Account Wipe - Irreversible Data Deletion
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://privacy.pwnedbox.site/

The account deletion functionality is vulnerable to Cross-Site Request Forgery (CSRF). The application processes the account deletion request through a POST endpoint without effective CSRF protection or additional user verification.

An attacker can create a malicious HTML page containing an auto-submitting form targeting the account deletion endpoint. If an authenticated victim visits this page, their browser automatically sends the deletion request along with the active session cookie. This allows the attacker to trigger account deletion without the victim intentionally accessing the account settings or clicking the delete button.

During testing, a CSRF Proof of Concept (PoC) was generated using Burp Suite and executed in the victim's authenticated browser. The application processed the request and redirected the victim to the sign-in page.

## Steps to Reproduce

1. Log in to https://privacy.pwnedbox.site/ and open My Account.
2. Intercept the account deletion request using Burp Suite.
3. Generate a CSRF PoC for the deletion request.
4. Open the PoC in the authenticated victim's browser and observe the result.

## POC (Proof of Concept)

**Screenshot 1:** Account details and intercepted deletion request in Burp Suite.

<img width="1917" height="1013" alt="image" src="https://github.com/user-attachments/assets/8b720e63-b6ad-4dc3-98a6-2f666c009a3e" />

**Screenshot 2:** Generated CSRF HTML PoC.

<img width="1918" height="1022" alt="image" src="https://github.com/user-attachments/assets/08581efe-bfdd-4140-91b2-52792cb98afc" />

**Screenshot 3:** PoC executed in the victim's browser.

<img width="1918" height="1017" alt="image" src="https://github.com/user-attachments/assets/0da536a3-11c1-4489-9a82-1daad3293709" />

**Screenshot 4:** Victim redirected to the sign-in page after the request.

<img width="1901" height="1018" alt="image" src="https://github.com/user-attachments/assets/24fc38c0-082e-49cb-866c-60f9f64e8fb0" />

## Impact
- Allows attackers to trigger unauthorized deletion of victim accounts.
- Can cause permanent loss of order history, saved addresses, and account data.
- May result in financial inconvenience and disruption for affected users.

## Remediation
- Implement and validate unique CSRF tokens for all account deletion requests.
- Require password re-authentication or explicit confirmation before deletion.
- Enforce Origin/Referer validation and appropriate SameSite cookie settings.
