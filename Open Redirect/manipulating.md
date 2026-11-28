## Title
Open Redirect Vulnerability in OAuth Flow Leading to Potential Phishing Attack

## Description
**Affected URL:** https://manipulating.pwnedbox.site/

The OAuth authorization endpoint accepts an untrusted external redirect destination through the `redirect_uri` parameter. By modifying this value to an attacker-controlled or external website, the authorization flow can redirect users away from the intended destination.

## Steps to Reproduce

1. Open the following crafted URL directly in the browser: https://manipulating.pwnedbox.site/oauth/authorize?client_id=lichess4545&redirect_uri=https://bing.com&response_type=code&scope=preference:read&state=test
2. Observe that the OAuth authorization page displays the external destination, `https://bing.com`, as the redirect destination.
3. Click **Authorize**.
4. Observe that the browser redirects to the external Bing website.

## POC (Proof of Concept)

Screenshot 1: Burp Suite captures the OAuth authorization request.

<img width="1918" height="1020" alt="image" src="https://github.com/user-attachments/assets/d518e35a-cd08-4867-ab5b-f45df2d00ae8" />

Screenshot 2: OAuth authorization page displays the external redirect destination.

<img width="1918" height="1012" alt="image" src="https://github.com/user-attachments/assets/89e76594-5036-4897-bdcd-b092db62c463" />

Screenshot 3: Browser navigates to the external Bing website.

<img width="1918" height="1018" alt="image" src="https://github.com/user-attachments/assets/5e1839ca-0ca0-45ea-add8-a8c469090fc8" />

## Impact
- It allows attackers to redirect users to malicious or phishing websites through a trusted application URL.
- It may lead to credential theft, sensitive information disclosure, or social engineering attacks.
- It can damage the application's reputation and be abused to distribute malicious links that appear to originate from a trusted domain.

## Remediation
- Validate redirect destinations against a strict allowlist of trusted domains and reject unauthorized external destinations.
- Use predefined internal paths or relative URLs instead of accepting arbitrary user-controlled redirect destinations.
- Parse and normalize the destination URL, allow only approved schemes such as `https`, and redirect to a safe default page if validation fails.
