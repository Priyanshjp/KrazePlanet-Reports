## Title
PDF Generator - URL to PDF
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://print.pwnedbox.site/

The external content fetching functionality is vulnerable to Server-Side Request Forgery (SSRF). The application accepts a user-controlled URL and retrieves content from the server side without properly restricting the URL scheme.

By supplying a `file://` URL, an attacker can make the application access local files on the server. This is demonstrated by retrieving `/etc/passwd` and observing its contents in the HTTP response.

## Steps to Reproduce

1. Open https://print.pwnedbox.site/ and navigate to the Invoices section.
2. Locate the **Add External Content** functionality.
3. Select any available content type and enter a test value in the URL field.
4. Click **Fetch & Preview** and intercept the request using Burp Suite.
5. Send the intercepted request to Burp Suite Repeater.
6. Modify the `url` parameter with the following payload:

   `file:///etc/passwd`

7. Keep the `fetch` parameter set to `1` and send the request.
8. Observe the HTTP response, which contains the contents of the server's `/etc/passwd` file.

## POC (Proof of Concept)

Screenshot 1: DocuGen invoice page showing the Add External Content functionality and the intercepted request in Burp Suite.

<img width="1917" height="1017" alt="image" src="https://github.com/user-attachments/assets/4d792218-adb0-4973-923c-a6a29a868def" />

Screenshot 2: Burp Suite Repeater showing the modified `file:///etc/passwd` URL and the response containing local file contents.

<img width="1918" height="1016" alt="image" src="https://github.com/user-attachments/assets/763d57f1-6f90-4714-9a40-08908f8c65a6" />


## Impact

1. Unauthorized access to local server files may expose sensitive system information and configuration data.
2. Internal services and resources may be accessible through server-side requests, potentially exposing additional sensitive information.
3. Exposed credentials, configuration files, or internal resources could facilitate further compromise of the application or server.

## Remediation

1. Allow only approved HTTP and HTTPS URL schemes. Explicitly reject local file protocols such as `file://`.
2. Implement strict destination validation and block localhost, private IP ranges, link-local addresses, and internal network resources.
3. Validate resolved IP addresses and redirect destinations, and enforce outbound network restrictions to prevent access to unauthorized internal resources.
