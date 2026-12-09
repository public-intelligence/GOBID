# GOB-ID Privacy Policy (Software)

**Effective date:** 2026-12-15
**Last updated:** 2026-12-15
**Published by:** Center for Public Intelligence (CPI), Santo Domingo, Dominican Republic

## 1. Scope

This Privacy Policy explains how the **GOB-ID** open-source software (the GOB-ID API, the GOB-ID web application and IdentityHub) processes personal data. It applies to the software as published by the Center for Public Intelligence (CPI) at `https://github.com/public-intelligence/GOBID`.

GOB-ID is a shared identity and access control platform that lets government applications use one sign-on and a common administration of users, institutions, roles, permissions and access policies. Each deploying institution determines whose data it registers, for what purposes, and under what legal basis. This document describes the software's data-handling behavior and is not a substitute for the deploying institution's own privacy notice to its staff and the public.

## 2. Data Controller and Data Processor Roles

Responsibility for personal data depends on how GOB-ID is deployed:

- **Self-hosted deployments:** The deploying institution is the sole **Data Controller** and operates its own infrastructure. CPI does not receive, access, or process personal data from self-hosted instances.
- **Instances operated or hosted by CPI:** The deploying institution is the **Data Controller**, and CPI acts as **Data Processor** solely on the institution's documented instructions, pursuant to a written Data Processing Agreement (DPA).

## 3. Personal Data Processed by the Software

Depending on how an institution uses GOB-ID, the software processes the following categories of data. The complete technical mapping is in [`docs/DATA_INVENTORY.md`](docs/DATA_INVENTORY.md).

1. **Account data:** email, phone number, a link to the person record, and admission and discharge dates of each user account.
2. **Person records (IdentityHub):** first and last name, national ID or passport number, birth date, gender, email, phone number and a reference to a profile photo.
3. **Institutional data:** organization contacts (name, position, email and phone) and staff records (the link between a person, a position, an organization and a locality).
4. **Session and security data:** IP address, user agent, trusted-device flag and timestamps of sessions, sign-ins, failed sign-ins, security events and access-policy decisions.
5. **Administrative change logs:** before and after copies of changed records, with the identifier of the administrator who made the change.

Passwords and client secrets are never stored in readable form: only their BCrypt hashes are kept.

## 4. What the Software Does Not Do

As verified in the published source code, GOB-ID:

- **Does not sell** personal data;
- **Does not issue** legal identity: it relies on, and does not replace, the official registries of the institutions legally responsible for them;
- **Does not build** advertising profiles or embed third-party behavioral analytics or tracking SDKs.

## 5. Purposes and Legal Basis

GOB-ID processes data to:

- Authenticate people and services that use government applications;
- Authorize each person according to their institution, application, role and access policies;
- Keep a security and administrative audit trail; and
- Protect the service against unauthorized access and abuse.

Each deploying institution is responsible for establishing and documenting the appropriate **legal basis** for its deployment under applicable law (for example, performance of a task carried out in the public interest or compliance with a legal obligation).

**Applicable legal frameworks considered in this policy:**

- **Dominican Republic:** Law No. 172-13 on Comprehensive Protection of Personal Data (*Ley Orgánica sobre Protección de Datos de Carácter Personal*).
- **Costa Rica:** Law No. 8968 on Protection of the Person Regarding the Processing of Personal Data (*Ley de Protección de la Persona frente al Tratamiento de sus Datos Personales*).
- **International good practice:** EU General Data Protection Regulation (GDPR) principles (data minimization, purpose limitation, storage limitation, integrity and confidentiality, and accountability).

Institutions deploying GOB-ID in other countries must review their own national data-protection laws.

## 6. Third-Party Services

GOB-ID runs without third-party services. When an institution enables the optional email service (Microsoft Graph), recipient addresses and the content of account emails are transmitted to that provider. Each institution must review the provider's data-processing terms and applicable cross-border transfer rules before enabling it.

## 7. Data Retention and Deletion

- **Accounts:** Deleting a user account is logical: the account is marked as deleted and inactive, which keeps the audit trail consistent.
- **Sessions, tokens and logs:** The software does not yet purge expired sessions, used authorization codes, expired refresh tokens or old log entries automatically. Self-hosted institutions define and apply their own retention periods through scheduled database maintenance, in accordance with applicable public-records and data-protection laws.
- **Instances operated by CPI:** The retention period for sessions, tokens and logs is **90 days**, unless a different period is required by applicable law or specified in the institution's Data Processing Agreement.

## 8. Data Subject Rights

Individuals whose personal data is processed through GOB-ID may exercise their rights under applicable law, including the rights to **access**, **rectification**, **erasure (deletion)**, **objection**, and **restriction of processing** (ARCO rights under Law 172-13 and Law 8968, and Chapter III rights under GDPR).

- **How to submit a request:** Because each deploying institution controls its own instance and database, individuals should direct rights requests to the institution operating GOB-ID. For instances operated by CPI, requests may also be sent to CPI at the contact below, and CPI will forward and assist the responsible institution in fulfilling the request.
- **Response timeframe:** Valid requests on CPI-operated instances are addressed within **10 business days**. Authorized database administrators can locate, export, anonymize or delete specific records on request.

## 9. Security Measures

GOB-ID implements BCrypt hashing of passwords and client secrets, SHA-256 hashing of authorization codes and refresh tokens, short-lived and rotating tokens, per-application signing keys, role-based and attribute-based access control, throttling of failed sign-ins, session revocation and audit logs. Full details are in [`docs/DATA_INVENTORY.md`](docs/DATA_INVENTORY.md) and the [security chapter](docs/security.md). To report a security vulnerability, follow [`SECURITY.md`](SECURITY.md).

## 10. Changes to This Policy

CPI may update this Privacy Policy as the GOB-ID software evolves. Material changes will be reflected in the "Last updated" date above and announced in the repository.

## 11. Contact

For privacy questions regarding the GOB-ID software or instances operated by CPI:

- **Organization:** Center for Public Intelligence (CPI)
- **Privacy Contact:** Melissa Muñoz (`melissa@publicintelligence.ai`)
- **Website:** `https://publicintelligence.ai`
