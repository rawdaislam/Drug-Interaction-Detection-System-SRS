# Drug Interaction Detection System (DIDS) — SRS

Software Requirements Specification (SRS) and UML analysis models for **DIDS**, a medical decision-support platform designed to detect drug-drug interactions, therapeutic duplication, and disease/allergy conflicts, with emergency QR code support[cite: 66, 69].

- **Standard:** Karl E. Wiegers SRS Template (aligned with ISO/IEC/IEEE 29148)[cite: 66]
- **Version:** 1.0 (Draft) — December 5, 2026[cite: 66]
- **Academic Reviewer:** Eng. Mariam Fayad (Software Engineering Course)[cite: 66]
- **SRS Document:** [`SRS_DIDS_V1_1_Updated.docx_2.pdf`](./SRS_DIDS_V1_1_Updated.docx_2.pdf)[cite: 65]

## Team
Malak Ghandour, Sherouq Atef, Mariam Mohamed, Shams Mohamed, **Rawda Islam**, Habiba Azmi, Esraa Ahmed[cite: 66]

## Key Highlights
- **66 Functional Requirements (`FR-01` to `FR-66`)** covering user management, medication profiling, interaction engine, external APIs, emergency QR, notifications, and content[cite: 70, 80, 89].
- **Non-Functional Requirements (`NFR-01` to `NFR-32`)** covering performance, safety disclaimers, RBAC, AES-256 / TLS 1.3 security, and WCAG 2.1 Level AA accessibility[cite: 70, 76, 92, 93].
- **Traceability & Governance:** Requirements Traceability Matrix (Appendix B.4) and Open Issues tracking (Appendix C)[cite: 68, 110, 112].

## Diagrams & Analysis Models

### UML Class Diagram (Figure B.2)
![UML Class Diagram](./UML%20Class%20Diagram.jpeg)[cite: 113]

### UML Activity Diagrams (Figures B.3a–B.3e)
| Diagram | Preview |
| :--- | :--- |
| **Figure B.3a — Patient Registration**[cite: 118] | ![Patient Registration](./Patient%20Registration.jpeg)[cite: 118] |
| **Figure B.3b — Add Medication & Interaction Alert**[cite: 117] | ![Add Medication & Interaction Alert](./Add%20Medication%20%26%20Interaction%20Alert.jpeg)[cite: 117] |
| **Figure B.3c — Emergency QR Scan**[cite: 116] | ![Emergency QR Scan](./Emergency%20QR%20Scan.jpeg)[cite: 116] |
| **Figure B.3d — External API Request/Response**[cite: 115] | ![External API Request](./External%20API%20Request.jpeg)[cite: 115] |
| **Figure B.3e — Alternative Medication Search**[cite: 114] | ![Alternative Medication Search](./Alternative%20Medication%20Search.jpeg)[cite: 114] |
