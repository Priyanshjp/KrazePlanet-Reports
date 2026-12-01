## Title
Phone OTP Bypass via Response Manipulation
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://mobile.pwnedbox.site/

The application is vulnerable to Phone OTP Verification Bypass due to improper handling of the OTP verification response. During testing, it was observed that the application relies on a verification status received in the HTTP response to determine whether a phone number has been successfully verified.

While registering an account, the application sends a six-digit OTP to the registered mobile number. When an incorrect OTP (`123456`) is submitted, the server initially returns a response indicating that verification has failed, with the parameter `"verify": false`.

Using Burp Suite, the verification response can be intercepted and modified by changing the verification status from `false` to `true`. After forwarding the modified response to the browser, the application treats the phone number as successfully verified and allows access to the dashboard without entering the correct OTP.

This demonstrates that the application's verification workflow can be manipulated through response modification. The application should not rely on client-side verification status to establish successful OTP validation. Verification must be enforced independently on the server side before granting access to protected functionality.

## Steps to Reproduce

1. Open https://mobile.pwnedbox.site/ and register using a phone number.
2. Enter an incorrect OTP (e.g., `123456`).
3. Intercept the response to https://mobile.pwnedbox.site/?action=verify in Burp Suite.
4. Change `"verify": false` to `"verify": true` and forward the response.
5. Observe that the application marks the phone number as verified and grants access to the dashboard.

## POC (Proof of Concept)

**Screenshot 1:** Incorrect OTP submitted and verification response intercepted.

<img width="1918" height="1017" alt="image" src="https://github.com/user-attachments/assets/4c620f84-80ae-41d6-8363-cfc03b1e7b46" />

**Screenshot 2:** Verification response modified from `false` to `true`.

<img width="1918" height="1017" alt="image" src="https://github.com/user-attachments/assets/eebff17a-543b-4439-b126-cfcb3daf6438" />

**Screenshot 3:** Dashboard accessed with the phone number marked as verified.

<img width="1918" height="1023" alt="image" src="https://github.com/user-attachments/assets/25229792-0fbf-4101-986a-729a7ced6a8a" />

## Impact

- Allows users to bypass phone number verification without a valid OTP.
- May enable unauthorized account registration or access to accounts.
- Undermines the application's phone-based authentication and verification process.

## Remediation

- Perform OTP validation exclusively on the server side.
- Never trust client-side response values to determine verification status.
- Implement OTP expiration, attempt limits, and server-side verification before granting access.
