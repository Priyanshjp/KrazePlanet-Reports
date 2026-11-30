## Title
CSRF Email Hijack - Silent Account Takeover

## Description
**Affected URL:** https://preferences.pwnedbox.site/

The account settings functionality is vulnerable to Cross-Site Request Forgery (CSRF). The application allows an authenticated user's email address to be changed through a POST request without effective CSRF protection or additional verification. An attacker can create a malicious HTML form containing an email address under their control. When an authenticated victim visits the attacker's page, the browser submits the request using the victim's active session. During testing, the generated CSRF PoC successfully changed the victim's registered email address to the attacker's email address without the victim's intentional interaction or confirmation.

## Steps to Reproduce

1. Log in to https://preferences.pwnedbox.site/ and open Account Settings.
2. Intercept the email update POST request using Burp Suite.
3. Generate a CSRF PoC with an attacker-controlled email address.
4. Open the generated PoC in the authenticated victim's browser.
5. Verify that the account email address changes successfully.

## POC (Proof of Concept)

**Screenshot 1:** Victim and attacker email details with the intercepted request.

<img width="1918" height="1021" alt="image" src="https://github.com/user-attachments/assets/5c40b0dd-f8b9-406e-a91a-dcd828861c86" />

**Screenshot 2:** Generated CSRF HTML PoC.

<img width="1918" height="1022" alt="image" src="https://github.com/user-attachments/assets/2f88b6a0-d3ef-48fc-8b76-5eb3808407e7" />

**Screenshot 3:** CSRF PoC executed in the victim's browser.

<img width="1918" height="1026" alt="image" src="https://github.com/user-attachments/assets/b613ac5a-7449-4b7a-bb4e-d4628dcf7c0c" />

**Screenshot 4:** Successful email address change confirmation.

<img width="1918" height="1017" alt="image" src="https://github.com/user-attachments/assets/dd878e1d-7606-4b06-a5e9-876f74e7dbcb" />

## Impact
- Allows attackers to replace a victim's registered email address without consent.
- May enable account takeover through attacker-controlled email and password recovery functionality.
- Can cause account lockout and loss of access for legitimate users.

## Remediation
- Implement and validate unique CSRF tokens for all email-changing requests.
- Require email verification before applying an email address change.
- Enforce Origin/Referer validation and appropriate SameSite cookie settings.
