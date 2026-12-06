## Title
Source Code Viewer - Basic cURL SSRF
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://viewer.pwnedbox.site/

The webhook testing functionality is vulnerable to Server-Side Request Forgery (SSRF). The application accepts a user-controlled webhook endpoint URL and processes it from the server side without adequately restricting the destination or URL scheme.

By supplying a `file://` URL, an attacker can cause the server to access local files. The proof of concept demonstrates that the contents of `/etc/passwd` are returned in the response preview.


## Steps to Reproduce

1. Open https://viewer.pwnedbox.site/.
2. Navigate to the **Webhooks** section.
3. Enter any value in the Webhook Endpoint URL field.
4. Select an event type, such as `payment.received`.
5. Click **Send Test Event** and intercept the request using Burp Suite.
6. Send the intercepted request to Burp Suite Repeater.
7. Modify the `webhook_url` parameter to the following value:

   `file:///etc/passwd`

8. Keep the other request parameters unchanged and send the request.
9. Observe the response preview containing the contents of the server's `/etc/passwd` file.


## POC (Proof of Concept)

Screenshot 1: PulsePay Webhooks interface showing the Webhook Endpoint URL field and the intercepted POST request.

<img width="1918" height="1017" alt="image" src="https://github.com/user-attachments/assets/dea4421d-a6cb-4916-a405-87660634448d" />

Screenshot 2: Burp Suite Repeater showing the `file:///etc/passwd` payload and the server response containing local file contents.

<img width="1918" height="1017" alt="image" src="https://github.com/user-attachments/assets/bfe45349-92a8-429b-a269-745fc953f8a8" />


## Impact

- Allows unauthorized access to locally stored files, potentially exposing sensitive system information.
- May expose application configuration files, credentials, or other sensitive data if accessible to the server process.
- May enable access to internal services and resources if additional SSRF restrictions are bypassed.

## Remediation

- Allow only approved HTTP and HTTPS URL schemes; reject `file://` and other unnecessary protocols.
- Implement strict destination allowlisting and block requests to localhost, private IP ranges, link-local addresses, and internal network resources.
- Validate and resolve destination IP addresses before every request, revalidate redirects, and enforce outbound network restrictions.
