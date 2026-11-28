## Title
Open Redirect on Affirm

## Description
**Affected URL:** https://affirm.pwnedbox.site/

The application can be manipulated to redirect users to an external website by using a specially crafted URL. The redirect validation can be bypassed using an alternative URL format, resulting in an HTTP 302 response with an external redirect destination.

## Steps to Reproduce

1. Open the following crafted URL directly in the browser: https://affirm.pwnedbox.site///bing.com?category=product&page=1
2. Observe that the application responds with an HTTP 302 redirect.
3. Verify that the response contains a `Location` header pointing to `///bing.com?category=product&page=1`.
4. Observe that the browser navigates to the external Bing website.

   
## POC (Proof of Concept)

**Screenshot 1:** Affirm website and the intercepted request in Burp Suite.

<img width="1911" height="1020" alt="image" src="https://github.com/user-attachments/assets/676d2c73-094a-4317-88d9-a9c69bfbdb2d" />

**Screenshot 2:** Burp Intruder result showing the `302` response and external redirect in the `Location` header.

<img width="1918" height="1011" alt="image" src="https://github.com/user-attachments/assets/54be266a-13d7-4b18-99e9-b71995ab8893" />

**Screenshot 3:** Crafted URL entered directly into the browser.

<img width="1918" height="1016" alt="image" src="https://github.com/user-attachments/assets/51bba9b0-65c3-47e7-92b2-c0b14e800739" />

**Screenshot 4:** Browser successfully redirected to the external Bing website.

<img width="1918" height="1017" alt="image" src="https://github.com/user-attachments/assets/e36e10d4-6be7-4e79-9de7-b7d28d41124e" />

## Impact
- It allows attackers to redirect users to malicious or phishing websites through a trusted application URL.
- It may lead to credential theft, sensitive information disclosure, or social engineering attacks.
- It can damage the application's reputation and be abused to distribute malicious links that appear to originate from a trusted domain.

## Remediation
- Validate redirect destinations against a strict allowlist of trusted domains and reject unauthorized external destinations.
- Use predefined internal paths or relative URLs instead of accepting arbitrary user-controlled redirect destinations.
- Parse and normalize the destination URL, allow only approved schemes such as `https`, and redirect to a safe default page if validation fails.
