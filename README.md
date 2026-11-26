# Week 4 Cybersecurity Internship — Penetration Testing & Security Assessment

![Cybersecurity Assessment](01-homepage_001.png)

## 📋 Project Overview

This repository documents the **Week 4 practical cybersecurity assessment** completed during the Networkwalks Cybersecurity Internship, **Batch B084**.

The assessment focuses on the web security posture of **Mediroza General Hospital**, including public-facing web reconnaissance, patient and staff portal security analysis, PDF/document protection testing, TLS configuration, HTTP security headers, and public data exposure assessment.

> **Scope and Authorization:** This project is presented for educational and authorized security-assessment purposes only. All testing documentation and evidence should be handled responsibly and without accessing, collecting, or publishing sensitive information.

---

## 🎯 Assessment Objectives

The main objectives of this project are to:

- Identify publicly accessible assets and exposed services
- Review patient and staff portal authentication surfaces
- Examine HTTP response headers and browser security controls
- Validate TLS certificate and HTTPS configuration
- Test whether PDF documents have meaningful encryption or access controls
- Identify potentially sensitive public data exposure
- Document findings, evidence, risks, and remediation recommendations

---

## 🔍 Assessment Areas

### 1. Web Reconnaissance

Public-facing information was reviewed to establish the application surface, including:

- Website homepage
- Login portals
- Authentication-related pages
- Public documents
- HTTP/HTTPS configuration
- Security headers
- TLS certificate details

**Evidence:**

- [Homepage Screenshot](01-homepage_001.png)

### 2. Patient Portal Security

The patient portal was reviewed for security-relevant behavior, including:

- Authentication page exposure
- Security response headers
- Source-page information disclosure
- HTTPS and certificate usage
- Secure session and browser controls

**Evidence:**

- [Patient Login](02-patient-login.png)
- [Patient Response Source](04-patient-response-source.png)
- [Patient Security Headers](05-patient-security-headers.png)
- [Additional Header Evidence](05-patient-security-headers_000.png)

### 3. Staff Portal Security

The staff login portal was examined as a high-risk administrative interface.

**Evidence:**

- [Staff Login](03-staff-login.png)
- [Staff Security Headers](06-staff-security-headers.png)

Key review considerations included:

- HTTPS enforcement
- HSTS availability
- Content Security Policy
- X-Frame-Options or frame-ancestors protection
- Referrer Policy
- Cache-control behavior
- Cookie security attributes

### 4. TLS/HTTPS Assessment

The target website's encryption and certificate configuration was documented.

**Evidence:**

- [TLS Certificate](07-tls-certificate.png)

Areas reviewed:

- Certificate issuer and validity
- HTTPS availability
- Certificate trust
- Protocol and cipher posture
- Redirect behavior

### 5. PDF Encryption & Document Protection

Publicly available PDF and document resources were assessed for:

- Password protection
- Permission restrictions
- Encryption and access controls
- Metadata exposure
- Sensitive information disclosure

### 6. Public Data Exposure

Publicly indexed or accessible information was reviewed to determine whether confidential or sensitive data could be exposed, including:

- Personal patient or staff information
- Internal system details
- Directory structures
- Publicly accessible documents
- Configuration or application metadata

---

## 🛠️ Tools and Techniques

The assessment used standard reconnaissance and web security techniques, including:

- Browser developer tools
- HTTP header inspection
- TLS certificate inspection
- Source-code review
- Publicly accessible document review
- Manual portal analysis
- Security header validation
- Risk-based findings analysis

---

## 🚨 General Risk Categories

Potentially relevant findings may include:

| Risk Category | Typical Impact |
|---|---|
| Missing security headers | Increased exposure to clickjacking, script injection, and data leakage |
| Weak TLS configuration | Potential interception or downgrade risk |
| Public document exposure | Unauthorized access to sensitive or confidential records |
| Portal information disclosure | Assists attackers with user enumeration or reconnaissance |
| Insecure cookie settings | Higher session and authentication risk |
| Unencrypted PDFs | Unauthorized reading or document redistribution |

> Actual severity must be confirmed through controlled validation and in the context of the target environment.

---

## 🛡️ Recommended Remediation

### Web and Portal Security

- Enforce HTTPS across every application and asset
- Redirect all HTTP requests to HTTPS
- Deploy HTTP Strict Transport Security (HSTS)
- Add a strong Content Security Policy (CSP)
- Implement anti-framing protections
- Configure secure cache-control policies
- Apply `Secure`, `HttpOnly`, and appropriate `SameSite` attributes to cookies
- Avoid unnecessary information disclosure in response headers and source code

### Authentication

- Enforce strong password policies
- Add multi-factor authentication for patient and staff accounts
- Implement account lockout or rate limiting
- Monitor failed authentication attempts
- Protect password-reset and recovery workflows
- Use least-privilege access controls
- Log and alert on suspicious login activity

### PDF and Document Protection

- Store documents using strong access controls rather than relying only on PDF passwords
- Restrict document access to authorized users
- Apply document-level encryption and digital rights management where appropriate
- Remove sensitive metadata before publication
- Review downloaded documents for confidentiality markings
- Enable audit logging for document access

### Public Data Protection

- Remove sensitive data from public web directories and document indexes
- Review search-engine indexing and robots directives
- Use data classification and data-loss prevention controls
- Conduct regular public-asset and breach-exposure reviews
- Establish a documented incident-response and disclosure process

---

## 📁 Repository Evidence

| File | Description |
|---|---|
| `01-homepage_001.png` | Public-facing homepage evidence |
| `02-patient-login.png` | Patient portal login screenshot |
| `03-staff-login.png` | Staff portal login screenshot |
| `04-patient-response-source.png` | Patient portal source/response evidence |
| `05-patient-security-headers.png` | Patient portal security-header analysis |
| `05-patient-security-headers_000.png` | Additional patient header evidence |
| `06-staff-security-headers.png` | Staff portal security-header evidence |
| `07-tls-certificate.png` | TLS certificate evidence |

---

## 📈 Conclusion

This Week 4 assessment applies structured penetration-testing and security-review concepts to a healthcare web environment. The project demonstrates practical experience in reconnaissance, HTTPS/TLS review, portal security analysis, HTTP security headers, document protection, and public data exposure assessment.

The collected evidence should be used to prioritize remediation, validate that security controls are effective, and help healthcare systems protect patient privacy and organizational data.

---

## ⚖️ Ethical Use

This repository is intended only for:

- Cybersecurity internship learning
- Authorized security assessment
- Defensive security analysis
- Academic documentation
- Security awareness and improvement

Do not use the techniques or evidence in this repository for unauthorized access, data theft, exploitation, or disruption.

---

## 👤 Author

**GODFRED532**

GitHub: [@GODFRED532](https://github.com/GODFRED532)

## 🔗 Project Repository

[View this project on GitHub](https://github.com/GODFRED532/Week-4-Cybersecurity-Internship-Networkwalks-Batch-B084-Penetration-Testing-Security-Assessment)
