## Title
OTP Verification Bypass via Response Manipulation
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://verify.pwnedbox.site/

The application relies on the OTP verification response to determine email verification status. By intercepting and modifying the server response in Burp Suite, an attacker can change an unsuccessful verification response into a successful one, causing the application to display the account as email verified without entering the correct OTP.

## Steps to Reproduce

1. Open https://verify.pwnedbox.site/ and register a new account.
2. Enter an incorrect OTP (e.g., `123456`).
3. Intercept the response to https://verify.pwnedbox.site/?action=verify in Burp Suite.
4. Change `"verify": false` to `"verify": true` and forward the response.
5. Observe that the dashboard displays the account as email verified.

## POC (Proof of Concept)

**Screenshot 1:** Entering an incorrect OTP while intercepting the verification response.


<img width="1918" height="1018" alt="image" src="https://github.com/user-attachments/assets/a705c492-1e5e-4ea0-b37e-fdc7e9e81fad" />

**Screenshot 2:** Original server response showing `verify: false` and `Invalid OTP`.

<img width="1918" height="1021" alt="image" src="https://github.com/user-attachments/assets/bcac49d8-99c3-40c5-94ac-772447dad951" />

**Screenshot 3:** Modified response showing `verify: true` and `Valid OTP`.

<img width="1918" height="1012" alt="image" src="https://github.com/user-attachments/assets/4ce4b238-adfc-43a9-8d12-2dee30fd46c6" />

**Screenshot 4:** Dashboard displaying the account with an Email Verified status.

<img width="1918" height="1018" alt="image" src="https://github.com/user-attachments/assets/2e1c5d47-c574-42a7-9668-947753737f34" />

## Impact
- Unauthorized email verification without providing the correct OTP.
- Bypass of the application's email verification workflow.
- Potential account misuse if the backend trusts the manipulated verification state.

## Remediation
- Enforce OTP verification and account status changes exclusively on the server side.
- Never rely on client-side responses or browser state to establish successful verification.
- Validate OTPs securely, enforce expiration, and implement attempt limits.
