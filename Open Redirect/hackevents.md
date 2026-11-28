## Title
Open Redirect on HackerOne Events

## Description
**Affected URL:** https://hackevents.pwnedbox.site/

The application contains an open redirect vulnerability in its event registration redirect functionality. The redirect destination is controlled by user-supplied input, allowing the application to redirect users to an external website. This behavior was demonstrated by redirecting to `https://bing.com`.

## Steps to Reproduce

1. Open the following crafted URL directly in the browser: https://hackevents.pwnedbox.site/redirect?url=https%3A%2F%2Fbing.com
2. Observe the request in Burp Suite.
3. Inspect the response and observe the HTTP `302 Found` status.
4. Check the `Location` response header, which points to the external destination.
5. Observe that the browser is redirected to `https://bing.com`.
## POC (Proof of Concept)

Screenshot 1: Event website and redirect request captured in Burp Suite.

<img width="1918" height="1020" alt="image" src="https://github.com/user-attachments/assets/7dec38fb-9ce2-4bfc-b418-cc1cf42ed222" />

Screenshot 2: Burp Intruder results showing HTTP 302 responses for redirect payloads.

<img width="1905" height="1012" alt="image" src="https://github.com/user-attachments/assets/9e76b6e0-9fe8-49ae-b0e4-1e0b25b154fd" />

Screenshot 3: Crafted URL entered directly in the browser.

<img width="1918" height="1013" alt="image" src="https://github.com/user-attachments/assets/64e48fe7-1c2d-444f-b663-cff146a86af2" />

Screenshot 4: Browser redirected to the external Bing website.

<img width="1912" height="1021" alt="image" src="https://github.com/user-attachments/assets/6f5fcd5a-8c0f-4410-a50d-b82f54b5dff3" />

## Impact
- It allows attackers to redirect users to malicious or phishing websites through a trusted application URL.
- It may lead to credential theft, sensitive information disclosure, or social engineering attacks.
- It can damage the application's reputation and be abused to distribute malicious links that appear to originate from a trusted domain.

## Remediation
- Validate redirect destinations against a strict allowlist of trusted domains and reject unauthorized external destinations.
- Use predefined internal paths or relative URLs instead of accepting arbitrary user-controlled redirect destinations.
- Parse and normalize the destination URL, allow only approved schemes such as `https`, and redirect to a safe default page if validation fails.
