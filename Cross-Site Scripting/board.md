## Title
Reflected XSS - HTML Tag Blacklist Filter
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://board.pwnedbox.site/

The application accepts user-controlled input through the `fname` and `lname` GET parameters and reflects the submitted values on the page.

During testing, an XSS payload was supplied through the input parameters. However, inspection of the application's source code revealed that it uses PHP's `str_ireplace()` function with a blacklist of HTML tags and related strings to modify user-supplied input before rendering it.

The tested payload did not achieve JavaScript execution. The source code indicates that the application's blacklist filtering interferes with the supplied payload.

## Steps to Reproduce

1. Open the following crafted URL directly in the browser: https://board.pwnedbox.site/?fname=Priyanshxop%2527%22%3C%3EScRipT%3Ea%5Cu006cert%281%29%3C%2FScRipT%3E
2. Observe how the supplied input is reflected in the First Name field.
3. Inspect the page source and observe how the submitted input is modified before being reflected.
4. Review the application's PHP source code at: https://github.com/KrazePlanet/KrazePlanetLabs/blob/main/subdomains/board/index.php
5. Observe the use of `str_ireplace()` with a blacklist of HTML tags and related strings.
6. Verify that the tested payload does not execute JavaScript in the browser.
   
## POC (Proof of Concept)

Screenshot 1: Crafted input supplied through the First Name and Last Name fields.

<img width="1918" height="1022" alt="image" src="https://github.com/user-attachments/assets/8b5981fd-349e-4c47-82f4-c6bf76c5696c" />

Screenshot 2: Page source showing the modified reflected input.

<img width="1918" height="1017" alt="image" src="https://github.com/user-attachments/assets/1855fb7b-a67e-436b-bdfd-5d1bd0e01315" />

Screenshot 3: Application source code showing the `str_ireplace()` blacklist filtering implementation.

<img width="1918" height="1017" alt="image" src="https://github.com/user-attachments/assets/1fe2987b-409e-4c8d-afaf-0d37740c3e74" />


## Impact
- No exploitable reflected XSS impact was confirmed during this test.
- The implemented blacklist filtering interferes with the tested payload, preventing the demonstrated JavaScript execution.
- This test does not establish account takeover, session compromise, or unauthorized actions.

## Remediation
- Replace blacklist-based filtering with context-aware output encoding appropriate to the location where user input is rendered.
- Use safe output-handling methods and a strict allowlist sanitizer if HTML input is genuinely required.
- Implement a restrictive Content Security Policy (CSP) as an additional defense-in-depth measure.
