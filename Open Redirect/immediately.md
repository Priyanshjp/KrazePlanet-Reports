## Title
Open Redirect via "next" parameter in third-party authentication

## Description
**Affected URL:** https://immediately.pwnedbox.site/

The login page accepts a user-controlled redirect destination through the `next` parameter. By modifying this value to an external URL, an attacker can cause users to be redirected away from the trusted application to an attacker-controlled or malicious website.

## Steps to Reproduce

1. Open the following crafted URL directly in your browser: https://immediately.pwnedbox.site/accounts/login/?next=///bing.com
2. Observe that the login page loads with the modified redirect destination.
3. Continue the login flow as required by the application.
4. Observe that the browser redirects to the external Bing website instead of remaining within the application.


## POC (Proof of Concept)

**Screenshot 1:** Login page and Burp request showing the redirect parameter.

<img width="1918" height="1017" alt="image" src="https://github.com/user-attachments/assets/ce32fbbf-80c2-4ca4-99b4-72cd46afffed" />

**Screenshot 2:** Crafted URL with the external redirect destination.

<img width="1918" height="1021" alt="image" src="https://github.com/user-attachments/assets/aaab9cb1-9606-43e9-8aeb-2b181ca3b611" />

**Screenshot 3:** Browser redirected to the external website.

<img width="1918" height="1022" alt="image" src="https://github.com/user-attachments/assets/1f34adb4-cdd6-40ad-b7bb-9960500db7c9" />


## Impact
- It allows attackers to redirect users to malicious or phishing websites through a trusted application URL.
- It may lead to credential theft, sensitive information disclosure, or social engineering attacks.
- It can damage the application's reputation and be abused to distribute malicious links that appear to originate from a trusted domain.

## Remediation
- Validate redirect destinations against a strict allowlist of trusted domains and reject unauthorized external destinations.
- Use predefined internal paths or relative URLs instead of accepting arbitrary user-controlled redirect destinations.
- Parse and normalize the destination URL, allow only approved schemes such as `https`, and redirect to a safe default page if validation fails.
