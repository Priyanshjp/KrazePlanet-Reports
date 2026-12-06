## Title
Screenshot Tool - URL to Image
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://capture.pwnedbox.site/

The URL preview functionality is vulnerable to Server-Side Request Forgery (SSRF). The application accepts a user-controlled URL and fetches its contents from the server without properly restricting URL schemes.

An attacker can supply a `file://` URL to access local files on the server. The vulnerability is demonstrated by retrieving the contents of `/etc/passwd` through the URL preview functionality.

## Steps to Reproduce

1. Open https://capture.pwnedbox.site/.
2. Navigate to the **Compose** section.
3. Enter any text in the post content field.
4. Enter a URL in the **Link URL** field.
5. Click **Generate Preview** and intercept the request using Burp Suite.
6. Send the intercepted POST request to Burp Suite Repeater.
7. Modify the `url` parameter to the following payload:

   `file:///etc/passwd`

8. Keep the `generate` parameter set to `1` and send the request.
9. Observe the response containing the contents of the server's `/etc/passwd` file.

## POC (Proof of Concept)

Screenshot 1: LinkSnap Compose page showing the Link URL field and the intercepted request.

<img width="1918" height="1022" alt="image" src="https://github.com/user-attachments/assets/0aa15799-c0ef-49a1-a0d5-fbcb9951e6ac" />

Screenshot 2: Burp Suite Repeater showing the `file:///etc/passwd` payload and the response containing local file contents.

<img width="1918" height="1017" alt="image" src="https://github.com/user-attachments/assets/90f6c900-5755-446b-8633-749bb2abdfd3" />

## Impact

1. Unauthorized access to local files may expose sensitive system information.
2. Accessible configuration files may disclose application credentials, secrets, or other sensitive data.
3. The vulnerability may provide access to internal services and resources, potentially leading to further server-side compromise.

## Remediation

1. Allow only approved HTTP and HTTPS URL schemes and reject local file protocols such as `file://`.
2. Implement strict destination allowlisting and block localhost, private IP ranges, link-local addresses, and internal network resources.
3. Validate resolved IP addresses, revalidate redirect destinations, and enforce outbound network restrictions at the server level.
