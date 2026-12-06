## Title
Port-based Timing Attack
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://scanner.pwnedbox.site/

The Run Health Check functionality is vulnerable to Server-Side Request Forgery (SSRF). The application accepts a user-controlled URL and performs server-side requests without properly validating the URL scheme or restricting access to local resources.

By supplying a `file://` URL, an attacker can make the application read local files from the server. This is demonstrated by retrieving `/etc/passwd` and observing its contents in the HTTP response.

## Steps to Reproduce

1. Open https://scanner.pwnedbox.site/ and navigate to the Services section.
2. Locate the Run Health Check functionality.
3. Enter any test value in the input field and click Check Now.
4. Intercept the request using Burp Suite and send it to Burp Suite Repeater.
5. Modify the `url` parameter with the following payload:

   `file:///etc/passwd`

6. Keep the `health_check` parameter set to `1`.
7. Send the modified request.
8. Observe the HTTP response, which contains the contents of the server's `/etc/passwd` file.


## POC (Proof of Concept)

Screenshot 1: PulseOps Services page showing the Run Health Check functionality and the intercepted request in Burp Suite.

<img width="1918" height="1017" alt="image" src="https://github.com/user-attachments/assets/8ee96ae1-dc07-48ce-a9c5-06cc6bc27aad" />

Screenshot 2: Burp Suite Repeater showing the modified file URL and the HTTP response containing local file contents.

<img width="1918" height="1022" alt="image" src="https://github.com/user-attachments/assets/80d7d7e5-22a5-4f8f-821c-f89c6c2b1fb6" />


## Impact

1. Unauthorized access to local server files may expose sensitive system information, configuration data, and credentials.
2. Attackers may abuse server-side requests to access internal services and resources that are not directly accessible externally.
3. Exposed sensitive information could facilitate further compromise of the application and underlying server infrastructure.

## Remediation

1. Allow only approved HTTP and HTTPS URL schemes. Explicitly reject dangerous schemes such as `file://`.
2. Validate and restrict destination URLs, blocking localhost, private IP ranges, link-local addresses, and internal network resources.
3. Implement outbound network restrictions and validate DNS resolution and redirects to prevent access to unauthorized internal resources.
