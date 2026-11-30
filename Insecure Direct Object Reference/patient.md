## Title
MediCare+ - Healthcare Records IDOR

## Description
**Affected URL:** https://patient.pwnedbox.site/

The application is vulnerable to IDOR due to missing ownership-based authorization checks. By changing the record ID in the URL, an authenticated patient can access another patient's confidential medical information, including appointments, lab results, prescriptions, and doctor's notes.

## Steps to Reproduce


1. Log in using a normal patient account.
2. Open an appointment using: https://patient.pwnedbox.site/index.php?action=appointment&id=1
3. Change the appointment ID from `1` to `5`.
4. Observe that another patient's appointment details are displayed.
5. Similarly, modify the IDs in the lab results and prescription URLs to access other patients' records.

## POC (Proof of Concept)

**Screenshot 1:** Accessing the logged-in patient's appointment (`id=1`).

<img width="1918" height="1017" alt="image" src="https://github.com/user-attachments/assets/05fe2a45-fc22-4cf8-8f90-fca869222059" />

**Screenshot 2:** Accessing another patient's appointment (`id=5`), exposing confidential medical information.

<img width="1918" height="1017" alt="image" src="https://github.com/user-attachments/assets/9cf1639b-1587-4197-b5b8-b209c1506706" />

**Screenshot 3:** Accessing another patient's lab result (`id=4`).

<img width="1918" height="1018" alt="image" src="https://github.com/user-attachments/assets/c1c49691-5e2e-4557-8e0f-45b3f4393fee" />

**Screenshot 4:** Accessing another patient's prescription (`id=4`).

<img width="1918" height="1016" alt="image" src="https://github.com/user-attachments/assets/e819c5ef-050d-45ac-a7ac-9d2b575ee961" />

## Impact
- Unauthorized access to patients' confidential medical records and personal information.
- Exposure of sensitive health information, including diagnoses, symptoms, lab results, and prescriptions.
- Privacy violations, potential identity misuse, and regulatory compliance risks.

## Remediation
- Enforce server-side ownership checks for every medical record request.
- Ensure users can access only records associated with their authenticated patient account.
- Use indirect or unpredictable record identifiers as an additional security measure, not as a replacement for authorization checks.
