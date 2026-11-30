## Title
CSRF Password Change - Unprotected Account Settings

## Description
**Affected URL:** https://security.pwnedbox.site/

The account settings functionality is vulnerable to Cross-Site Request Forgery (CSRF) because the password change request does not appear to have effective CSRF protection. An attacker can craft a malicious HTML form that submits a password change request to the application. If an authenticated victim visits the attacker's page, the browser automatically includes the victim's session cookie with the request. As a result, the password can be changed without the victim's intentional interaction with the account settings page. During testing, a CSRF PoC generated through Burp Suite was successfully executed in the victim's browser, and the application confirmed that the password had been updated.

## Steps to Reproduce

1. Log in to https://security.pwnedbox.site/ and navigate to Account Settings.
2. Intercept the password change POST request using Burp Suite.
3. Generate a CSRF PoC using Burp Suite's engagement tools.
4. Open the generated PoC in the authenticated victim's browser.
5. Verify that the victim's account password is changed successfully.
   
## POC (Proof of Concept)

**Screenshot 1:** Password change request intercepted in Burp Suite.

<img width="1918" height="1017" alt="image" src="https://github.com/user-attachments/assets/0e17805e-056a-47a0-8448-cee16e77d3f8" />

**Screenshot 2:** Generated CSRF PoC HTML form.

<img width="1918" height="1020" alt="image" src="https://github.com/user-attachments/assets/21d53b01-d210-492e-b809-28afe788f379" />

**Screenshot 3:** CSRF PoC executed in the victim's browser.

<img width="1918" height="1020" alt="image" src="https://github.com/user-attachments/assets/8b226770-3251-46c4-b50d-dc0157efd303" />

**Screenshot 4:** Successful password change confirmation.

<img width="1918" height="1008" alt="image" src="https://github.com/user-attachments/assets/f48b0bdb-75ec-45d5-b235-b90f03aa65d8" />

## Impact
- Allows attackers to change a victim's password without consent.
- May result in account takeover if the attacker knows the submitted password.
- Can prevent legitimate users from accessing their accounts.

## Remediation
- Implement and validate unique CSRF tokens for all state-changing requests.
- Enforce Origin/Referer validation and use appropriate SameSite cookie settings.
- Require re-authentication before sensitive account changes such as password updates.
