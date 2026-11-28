## Title
Open Redirect login account

## Description
**Affected URL:** https://validation.pwnedbox.site/

The application contains an open redirect in its login flow. A user-controlled redirect destination can be supplied through the redirect URL, causing the application to redirect the browser to an external website. This behavior was demonstrated by redirecting to `https://www.bing.com`.

## Steps to Reproduce

1. Open the following crafted URL directly in the browser: https://validation.pwnedbox.site/?redir=llink?url=/%2f%2f%2f%2f%2fbing%2ecom
2. Observe that the application displays the login page.
3. Continue the login flow and inspect the request in Burp Suite.
4. Observe that the request contains the external destination in the redirect URL.
5. The application redirects the browser to `https://www.bing.com`, confirming the open redirect.

## POC (Proof of Concept)

Screenshot 1: Login page and redirect request captured in Burp Suite.

<img width="1918" height="1017" alt="image" src="https://github.com/user-attachments/assets/02dcbeac-9022-41e9-a6e9-83eb3b2cda62" />

Screenshot 2: Redirect URL and login into portal.

<img width="1918" height="1020" alt="image" src="https://github.com/user-attachments/assets/e0f8c599-854d-40cf-9207-d3bad6a3d878" />

Screenshot 3: Browser address bar showing the external Bing destination.

<img width="1918" height="1017" alt="image" src="https://github.com/user-attachments/assets/a5ca6c06-ae64-4775-bf61-8438db4d8c1d" />


## Impact
- It allows attackers to redirect users to malicious or phishing websites through a trusted application URL.
- It may lead to credential theft, sensitive information disclosure, or social engineering attacks.
- It can damage the application's reputation and be abused to distribute malicious links that appear to originate from a trusted domain.

## Remediation
- Validate redirect destinations against a strict allowlist of trusted domains and reject unauthorized external destinations.
- Use predefined internal paths or relative URLs instead of accepting arbitrary user-controlled redirect destinations.
- Parse and normalize the destination URL, allow only approved schemes such as `https`, and redirect to a safe default page if validation fails.
