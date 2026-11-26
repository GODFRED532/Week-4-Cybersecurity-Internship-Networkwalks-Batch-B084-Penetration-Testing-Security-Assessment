# Week 4 Cybersecurity Internship — Penetration Testing & Security Assessment

![Mediroza General Hospital homepage — reconnaissance evidence](01-homepage_001.png)

*Figure 1 — The public-facing hospital homepage reviewed during initial web reconnaissance.*

## Project Overview

This repository documents the **Week 4 practical cybersecurity assessment** completed during the Networkwalks Cybersecurity Internship, **Batch B084**. The work focuses on the web security posture of **Mediroza General Hospital** and records evidence from public-facing web reconnaissance, patient and staff portal reviews, TLS/HTTPS inspection, PDF and document protection testing, and public data exposure assessment.

> **Scope and authorization:** This material is intended for educational and authorized defensive security assessment. Handle all evidence responsibly, and do not use it to access, disclose, or disrupt systems or data without authorization.

## Assessment Objectives

- Identify publicly accessible assets and exposed services.
- Review patient and staff portal authentication surfaces.
- Examine HTTP response headers and browser security controls.
- Validate TLS certificate and HTTPS configuration.
- Assess PDF document encryption, permissions, and metadata exposure.
- Review potentially sensitive information that may be publicly accessible.
- Document evidence, risks, and appropriate remediation considerations.

## Assessment Areas and Evidence

### 1. Web Reconnaissance

Publicly available website pages and related configuration were reviewed to understand the application surface, including the homepage, login portals, public documents, HTTPS configuration, response headers, and TLS certificate details.

![Mediroza General Hospital homepage](01-homepage_001.png)

*Figure 1 — Public-facing homepage captured as an initial reconnaissance reference.*

### 2. Patient Portal Security

The patient portal review considered the login surface, response/source information, security-related HTTP headers, HTTPS use, and controls relevant to browser and session security.

![Patient portal login page](02-patient-login.png)

*Figure 2 — Patient portal login interface reviewed as part of the authentication-surface assessment.*

![Patient portal response and source evidence](04-patient-response-source.png)

*Figure 3 — Patient portal response/source inspection used to review information exposed to a visitor.*

![Patient portal security headers](05-patient-security-headers.png)

*Figure 4 — Patient portal HTTP security-header evidence, reviewed for controls such as content security policy, framing protection, cache behavior, and HSTS.*

![Additional patient portal header evidence](05-patient-security-headers_000.png)

*Figure 5 — Supplementary capture supporting the patient portal header review.*

### 3. Staff Portal Security

The staff login interface was reviewed as an important administrative authentication surface. Considerations included HTTPS enforcement, response-header protections, cookie attributes, and other browser security controls.

![Staff portal login page](03-staff-login.png)

*Figure 6 — Staff portal login interface documented during the staff-facing portal review.*

![Staff portal security headers](06-staff-security-headers.png)

*Figure 7 — Staff portal HTTP security-header evidence reviewed for protective browser and transport controls.*

### 4. TLS and HTTPS Assessment

The TLS evidence was reviewed to document certificate details and assess HTTPS availability and configuration. Relevant review areas include certificate validity and trust, protocol/cipher posture, and redirect behavior.

![TLS certificate evidence](07-tls-certificate.png)

*Figure 8 — TLS certificate evidence collected for the HTTPS and transport-security review.*

### 5. PDF Encryption and Document Protection

Publicly available PDF and document resources were assessed for password protection, permission restrictions, encryption and access controls, metadata exposure, and potentially sensitive information. Protecting documents should rely on appropriate access controls and encryption rather than obscurity.

### 6. Public Data Exposure

Publicly accessible and indexed information was reviewed for potential exposure of personal information, internal system details, directory structures, documents, or configuration metadata. Sensitive findings should be handled through authorized reporting and responsible disclosure channels.

## Tools and Techniques

The assessment used standard defensive review techniques, including browser developer tools, HTTP response-header inspection, TLS certificate inspection, source/response review, public document review, manual portal analysis, and risk-based findings analysis.

## General Risk Categories Considered

| Risk category | Potential impact |
|---|---|
| Missing or weak security headers | Reduced browser-side protections and increased exposure to common web risks. |
| Weak TLS configuration | Reduced confidentiality or integrity of data in transit. |
| Public document exposure | Unauthorized access to confidential records or metadata. |
| Portal information disclosure | Unnecessary information that may aid further reconnaissance. |
| Insecure cookie settings | Increased session exposure. |
| Insufficient document protection | Unauthorized reading or redistribution of documents. |

Actual severity must be confirmed through authorized, controlled validation and in the context of the target environment. The screenshots in this repository are assessment evidence; they should not be interpreted on their own as proof of a specific vulnerability.

## Recommended Remediation

### Web and Portal Security

- Enforce HTTPS across applications and assets, and redirect HTTP requests to HTTPS.
- Deploy HSTS and a carefully tested Content Security Policy.
- Apply anti-framing protections and appropriate cache-control policies.
- Configure cookies with `Secure`, `HttpOnly`, and suitable `SameSite` attributes.
- Avoid unnecessary information disclosure in response headers and page source.

### Authentication

- Enforce strong password policies and multi-factor authentication where appropriate.
- Apply rate limiting and protections for password-reset and recovery workflows.
- Use least-privilege access controls and monitor suspicious authentication activity.

### PDF and Document Protection

- Restrict document access to authorized users instead of relying only on PDF passwords.
- Use appropriate encryption and document controls for sensitive material.
- Remove sensitive metadata before publication and audit document access where applicable.

### Public Data Protection

- Remove sensitive data from public directories and document indexes.
- Review search-engine indexing and public asset exposure.
- Apply data classification and data-loss prevention practices.
- Maintain a documented incident-response and responsible-disclosure process.

## Repository Evidence

All eight image files in the repository are embedded above in the relevant assessment sections. Use the captions to understand what each capture documents.

| Image | Assessment evidence |
|---|---|
| `01-homepage_001.png` | Public-facing homepage and initial reconnaissance reference. |
| `02-patient-login.png` | Patient portal login interface. |
| `03-staff-login.png` | Staff portal login interface. |
| `04-patient-response-source.png` | Patient portal response/source inspection. |
| `05-patient-security-headers.png` | Patient portal security-header evidence. |
| `05-patient-security-headers_000.png` | Supplementary patient portal header evidence. |
| `06-staff-security-headers.png` | Staff portal security-header evidence. |
| `07-tls-certificate.png` | TLS certificate and HTTPS assessment evidence. |

## Conclusion

This Week 4 assessment documents practical work in healthcare web reconnaissance and security review. It brings together evidence from the hospital homepage, patient and staff portals, response headers, TLS configuration, document protection, and public data exposure assessment. The evidence is intended to support responsible analysis, prioritization, and remediation of security controls.

## Ethical Use

This repository is intended for cybersecurity internship learning, authorized security assessment, defensive analysis, academic documentation, and security awareness. Do not use the techniques or evidence for unauthorized access, data theft, exploitation, or disruption.

## Author

**GODFRED532**  
GitHub: [@GODFRED532](https://github.com/GODFRED532)

[View this project on GitHub](https://github.com/GODFRED532/Week-4-Cybersecurity-Internship-Networkwalks-Batch-B084-Penetration-Testing-Security-Assessment)
