## Title
CSRF 2FA Bypass - Silent Security Downgrade
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://mfa.pwnedbox.site/

The application's Two-Factor Authentication (2FA) disable functionality is vulnerable to Cross-Site Request Forgery (CSRF). The application processes the 2FA disable request through a POST endpoint without effective CSRF protection or additional user verification.

An attacker can craft a malicious HTML page containing an auto-submitting form that targets the application's 2FA disable endpoint. When an authenticated victim visits this page, their browser automatically sends the request along with the active session cookie. As a result, the attacker can trigger the disabling of 2FA without the victim intentionally accessing the security settings or clicking the disable button.

During testing, a CSRF PoC was generated using Burp Suite and executed in the authenticated victim's browser. The application processed the request successfully. The security settings page subsequently displayed a confirmation message stating that two-factor authentication had been disabled, and the authenticator app status changed from Enabled to Disabled.


## Steps to Reproduce

1. Log in to https://mfa.pwnedbox.site/ using a test account.
2. Navigate to the Security section and ensure that TOTP-based 2FA is enabled.
3. Intercept the 2FA disable request using Burp Suite.
4. Generate a CSRF PoC for the intercepted POST request.
5. Open the generated PoC in the authenticated victim's browser.
6. Observe that the application processes the request and disables 2FA.
7. Verify that the authenticator app status changes from Enabled to Disabled.

## POC (Proof of Concept)

**Screenshot 1:** 2FA is enabled in the victim's account security settings.

<img width="1918" height="1021" alt="image" src="https://github.com/user-attachments/assets/8d1f3350-bc4b-4516-84d4-584b429c5545" />

**Screenshot 2:** Burp Suite-generated CSRF HTML PoC.

<img width="1918" height="1020" alt="image" src="https://github.com/user-attachments/assets/97e4e46c-d7e7-47e7-aefc-f4f90149c2d7" />

**Screenshot 3:** PoC executed in the authenticated victim's browser.

<img width="1918" height="1016" alt="image" src="https://github.com/user-attachments/assets/b70bed04-af80-4d8b-95bc-d10c7c7845bc" />

**Screenshot 4:** Confirmation message showing that 2FA has been disabled.

<img width="1918" height="1021" alt="image" src="https://github.com/user-attachments/assets/fbfc427c-ff8b-4b6e-a068-470884f2c5e7" />

## Impact
- Allows attackers to disable two-factor authentication on a victim's account without their intentional consent.
- Weakens account security by removing the additional authentication layer.
- Increases the risk of unauthorized account access if an attacker obtains or already knows the victim's password.

## Remediation
- Implement unique CSRF tokens and validate them on every 2FA enable/disable request.
- Require password re-authentication or authenticator OTP verification before disabling 2FA.
- Enforce Origin/Referer validation and appropriate SameSite cookie settings as additional CSRF defenses.
