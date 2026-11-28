## Title
Open Redirect in the Path of Vend VDP
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://vendhq.pwnedbox.site/

The application exhibits open redirect behavior when specially crafted path values containing backslashes are supplied. The crafted path causes the browser to navigate away from the application to an external destination.

## Steps to Reproduce

1. Open the following crafted URL directly in the browser: https://vendhq.pwnedbox.site/\\\bing.com
2. Observe the browser navigation and the resulting destination.
3. Verify the redirect behavior using Burp Suite Proxy or Intruder. The server responds with HTTP `302 Found` for the tested path variations.

## POC (Proof of Concept)

Screenshot 1: Vend VDP homepage and captured request in Burp Suite.

<img width="1910" height="1016" alt="image" src="https://github.com/user-attachments/assets/979140cc-b445-4a1b-a1f6-6d5100ebfee5" />

Screenshot 2: Burp Suite Intruder results showing HTTP 302 responses.

<img width="1906" height="1020" alt="image" src="https://github.com/user-attachments/assets/ced98f27-d237-4bfa-afbd-a7ec88fb4962" />

Screenshot 3: Crafted path entered in the browser.

<img width="1918" height="1017" alt="image" src="https://github.com/user-attachments/assets/f4808fbd-710f-4dc7-8b03-abeb5c0fb632" />

Screenshot 4: Browser navigation to Bing.

<img width="1918" height="1016" alt="image" src="https://github.com/user-attachments/assets/871b6b1a-987b-488c-8437-2e396842686b" />

## Impact
- It allows attackers to redirect users to malicious or phishing websites through a trusted application URL.
- It may lead to credential theft, sensitive information disclosure, or social engineering attacks.
- It can damage the application's reputation and be abused to distribute malicious links that appear to originate from a trusted domain.

## Remediation
- Validate redirect destinations against a strict allowlist of trusted domains and reject unauthorized external destinations.
- Use predefined internal paths or relative URLs instead of accepting arbitrary user-controlled redirect destinations.
- Parse and normalize the destination URL, allow only approved schemes such as `https`, and redirect to a safe default page if validation fails.
