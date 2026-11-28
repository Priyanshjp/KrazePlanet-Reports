## Title
Reflected XSS - Cloud Instance Console

## Description
**Affected URL:** https://instance.pwnedbox.site/

The application accepts user-controlled input through the `fname` and `lname` GET parameters and reflects the values in the HTML response.

During testing, an XSS payload was submitted through these parameters. However, the application applies `htmlspecialchars()` with `ENT_QUOTES` to the input before rendering it.

The source code confirms that special HTML characters and quotes are encoded, preventing the supplied input from being interpreted as executable HTML or JavaScript in the tested context.

No successful XSS execution was observed. This test demonstrates that the attempted reflected XSS is blocked by the application's existing output encoding.

## Steps to Reproduce

1. Open the following crafted URL directly in the browser: https://instance.pwnedbox.site/?fname=Priyanshxop%27%22%3C%3EScRipT%3Ea%5Cu006cert(1)%3C%2FScRipT%3E
2. Observe that the supplied value is reflected in the First Name field.
3. Open the page source and inspect the reflected value. The special characters are encoded as HTML entities.
4. Review the application's source code and observe that both `fname` and `lname` are processed using `htmlspecialchars()` with `ENT_QUOTES`.
5. Confirm that the supplied payload does not execute JavaScript in the tested context.

## POC (Proof of Concept)

Screenshot 1: The crafted input is submitted through the First Name and Last Name fields.

<img width="1918" height="1017" alt="image" src="https://github.com/user-attachments/assets/9c3c1573-6ec7-4f78-97b1-e465fa191b0b" />

Screenshot 2: The page source shows the reflected input encoded as HTML entities.

<img width="1917" height="1020" alt="image" src="https://github.com/user-attachments/assets/2b82fb9d-8d64-49cf-a789-c0c50eb95ff7" />

Screenshot 3: The source code shows `htmlspecialchars($_GET["fname"], ENT_QUOTES)` and `htmlspecialchars($_GET["lname"], ENT_QUOTES)`.

<img width="1913" height="1021" alt="image" src="https://github.com/user-attachments/assets/c3d7ed1a-b8b9-4104-9905-7134e91ac5b8" />

Screenshot 4: The application displays the input as text and no JavaScript execution is observed.

<img width="1918" height="1016" alt="image" src="https://github.com/user-attachments/assets/70ec91f4-17a4-45e1-a0ed-9cbd340eb299" />


## Impact
- No exploitable reflected XSS impact was confirmed during this test.
- The existing output encoding prevents the tested input from being interpreted as executable HTML or JavaScript in the reflected context.
- This test does not establish an account takeover, session compromise, or unauthorized action.

## Remediation
- Continue applying context-aware output encoding to all user-controlled data before rendering it in HTML.
- Ensure output is encoded appropriately for its context, including HTML text, attributes, JavaScript, and URL contexts.
- Maintain a restrictive Content Security Policy (CSP) as an additional defense-in-depth measure.
