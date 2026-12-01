## Title
Authentication bypass leads to Information Disclosure
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://airforce.pwnedbox.site/

The Harbor container registry application is vulnerable to an authentication bypass. During testing, the `/api/v2.0/users/current` endpoint initially returned an `UNAUTHORIZED` response. After manipulating the intercepted response in Burp Suite, access to the Harbor administration dashboard was obtained without normal authentication.

The dashboard exposed administrative information, including projects, repositories, storage usage, and user details.

## Steps to Reproduce

1. Open https://airforce.pwnedbox.site/ and attempt to log in.
2. Intercept the `/api/v2.0/users/current` response using Burp Suite.
3. Modify the response to simulate an authorized state and forward it.
4. Observe access to the Harbor dashboard without valid authentication.

## POC (Proof of Concept)

**Screenshot 1:** Initial `UNAUTHORIZED` response from the current-user endpoint.

<img width="1918" height="1017" alt="image" src="https://github.com/user-attachments/assets/27101d1c-579c-439f-aa39-f4e814c0d928" />

**Screenshot 2:** Modified response showing the authorized state.

<img width="1918" height="1020" alt="image" src="https://github.com/user-attachments/assets/98d10e94-bd9b-48df-807c-293942ff2bdf" />

**Screenshot 3:** Successful access to the Harbor administration dashboard.

<img width="1918" height="1022" alt="image" src="https://github.com/user-attachments/assets/7a5a591a-c906-43a6-a8d3-d35cfe37d045" />


## Impact

- Allows unauthorized access to the Harbor administration dashboard.
- Exposes sensitive information about projects, repositories, users, and storage.
- May allow unauthorized access to private container repositories and administrative functionality.

## Remediation

- Enforce authentication and authorization checks on the server side for every protected endpoint.
- Never trust client-side response manipulation or authorization status.
- Validate user sessions and permissions before returning sensitive data or allowing administrative actions.
