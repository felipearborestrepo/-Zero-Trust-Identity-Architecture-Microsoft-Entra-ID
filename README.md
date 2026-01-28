# 🏗️ Zero Trust Identity Architecture – Microsoft Entra ID

**Author:** Felipe Restrepo  
**Role Focus:** IAM Analyst / Engineer  
**Platform:** Microsoft Entra ID  
**Architecture Model:** Zero Trust Identity  

<img width="1536" height="1024" alt="ChatGPT Image Jan 28, 2026 at 04_04_48 PM" src="https://github.com/user-attachments/assets/b186c097-e149-4f3c-9edb-a6d6ac0934e6" />

---

## 📘 Project Overview

This project documents the design and implementation of a **Zero Trust Identity Architecture** using Microsoft Entra ID.

The objective was to build an enterprise-grade IAM security model that separates identity planes, removes standing privilege, enforces phishing-resistant authentication, and applies conditional access based on risk and role.

This lab simulates how modern organizations architect identity systems to reduce credential theft, privilege abuse, and unauthorized access.

---

## 🎯 Architecture Goals

- Eliminate password-only authentication  
- Segment workforce, admin, and guest identities  
- Enforce phishing-resistant MFA  
- Remove standing administrative privilege  
- Implement just-in-time access  
- Apply risk-based access controls  
- Maintain full audit visibility  

---

## 🏛️ Zero Trust Identity Model

### Identity Planes
- Workforce users  
- Privileged administrators  
- Emergency break-glass account  
- External guest identities  

### Control Planes
- Authentication methods  
- Conditional Access  
- Privileged Identity Management  
- Session controls  
- Risk policies  

### Security Outcomes
- Explicit verification  
- Least privilege enforcement  
- Segmented access paths  
- Continuous evaluation  

---

## 🧱 PHASE 0 — Identity Foundation

- Created segmented accounts:
  - Felipe-User (workforce)
  - Felipe-Admin (privileged)
  - BreakGlass-Admin (emergency)
  - External guest user
- Verified admin separation
- Enabled Privileged Identity Management

📸 Evidence:

![1](https://github.com/user-attachments/assets/caa2fefb-def6-45cc-ae19-eec31dcc00ed)

![Image 1-28-26 at 15 52](https://github.com/user-attachments/assets/8586ec06-3b2d-465e-b34b-6f861c80e371)

---

## 🧱 PHASE 1 — Authentication Modernization

Configured modern authentication:

- Microsoft Authenticator  
- Temporary Access Pass (TAP)  
- Passwordless onboarding  

Validated secure onboarding using TAP and passwordless registration.

📸 Evidence:

![3](https://github.com/user-attachments/assets/d61dc9b6-f357-4412-88a4-e0eddf5f366f)

![4](https://github.com/user-attachments/assets/f4d85aae-23a0-4d93-9ead-80d088cb5faa)

![5](https://github.com/user-attachments/assets/c4e27446-43fc-427b-a574-cebce617e3dc)

![6](https://github.com/user-attachments/assets/c6f3e5fd-4a6d-452e-81a4-5d295aaacd0b)

---

## 🧱 PHASE 2 — Conditional Access Architecture

Designed layered Conditional Access policies:

### Workforce
- MFA enforcement  
- Legacy authentication blocked  

### Privileged Admins
- Strong authentication  
- Session controls  
- Role-based targeting  

### Guests
- Explicit guest targeting  
- MFA enforcement  

### Risk
- High sign-in risk enforcement  
- User risk remediation  

📸 Evidence:

![7](https://github.com/user-attachments/assets/e04ecbf0-3e05-4613-9e3f-a53c5855737c)

![8](https://github.com/user-attachments/assets/b438aaa3-c7a8-4571-a8dd-f5b53d152f66)

![9](https://github.com/user-attachments/assets/7e7923b7-ab33-4c6f-bf80-cae499d09c21)

![10](https://github.com/user-attachments/assets/f3926e46-ccd5-4153-a67f-557dfe73be3e)

![11](https://github.com/user-attachments/assets/ed50fed4-746a-460c-aa87-3edfefc8e5d9)

![12](https://github.com/user-attachments/assets/d0512cd2-b8a2-45e9-ae10-c74c3e9f4cd9)

![14](https://github.com/user-attachments/assets/04fa61ce-3d9a-40e5-a748-5e6322e629ed)

![15](https://github.com/user-attachments/assets/f58b17e6-39e8-4938-a080-14c05346a4d1)

![16](https://github.com/user-attachments/assets/e194ed48-fbea-4058-892d-bfa305471a31)

![17](https://github.com/user-attachments/assets/6db7aab0-d167-499d-b1b4-6ae59a6d0735)

![18](https://github.com/user-attachments/assets/c67542d9-b72e-4f28-b3fa-52fc725f348d)

![19](https://github.com/user-attachments/assets/a67a7cca-f12b-431e-ac1d-01dfaf2705ae)

![20](https://github.com/user-attachments/assets/b7585ac2-a381-4e2e-9ba3-c4707cd336fa)

---

## 🧱 PHASE 3 — Privilege Protection

Implemented full privilege security model:

- PIM eligible roles  
- MFA on activation  
- Justification required  
- Approval workflow  
- Time-bound access  
- Automatic de-elevation  

Validated elevation and audit logs.

📸 Evidence:

![21](https://github.com/user-attachments/assets/5e620b85-400e-41e3-b039-466d36e8a4c7)

![22](https://github.com/user-attachments/assets/f62b4490-acad-4b47-9490-8de767344729)

![23](https://github.com/user-attachments/assets/39443bf3-bce9-4838-ab5b-7d40928dffb3)

![24](https://github.com/user-attachments/assets/9aa1380d-e10c-44d6-90ab-64ec86e48df0)

![25](https://github.com/user-attachments/assets/ea760798-5ddd-4515-a382-a4c8012145c8)

![26](https://github.com/user-attachments/assets/ceec4339-bd11-447e-a6a2-98708206bcde)

![27](https://github.com/user-attachments/assets/fe893906-5397-434e-a6a8-892f53eda8f2)

![28](https://github.com/user-attachments/assets/ce3f16a1-74f9-4acd-8c71-2477fd18c250)

![29](https://github.com/user-attachments/assets/60dbbb63-3fc1-4a7f-9f73-bbb2e4cfbdcd)

![30](https://github.com/user-attachments/assets/8dd85663-3d78-40c1-91da-e0fa6d44de19)

![31](https://github.com/user-attachments/assets/4a12849e-7595-4717-9301-32a4f412d321)

![32](https://github.com/user-attachments/assets/0cd4227b-7a36-4355-aa54-336150e9a785)

---

## 🧱 PHASE 4 — Zero Trust Validation

Validated enforcement through real sign-ins:

- Workforce MFA enforcement  
- Guest isolation  
- Risk-based policy logic  
- Privilege audit trail  

📸 Evidence:

![33](https://github.com/user-attachments/assets/0d186af3-213b-4472-a006-66a34797d940)

![34](https://github.com/user-attachments/assets/35367b3d-0afa-41d6-8b81-993e9eedc807)

![35](https://github.com/user-attachments/assets/31cbd061-9507-4da3-b06b-946df6b45d88)

![36](https://github.com/user-attachments/assets/dd880cd8-2340-4408-8deb-84076f30aea4)

![37](https://github.com/user-attachments/assets/97e6d679-83c0-4855-b800-a0e6a8791fb8)

![38](https://github.com/user-attachments/assets/df12593d-7b8d-4e8e-9a85-fecac5e5b5e5)

![39](https://github.com/user-attachments/assets/23a9c11b-ecc0-4496-b9f2-5d6924a5b8cf)

![40](https://github.com/user-attachments/assets/0041dfd6-32e3-48a9-b25b-c5dd8133af10)

![41](https://github.com/user-attachments/assets/c025a9e6-057e-479b-acdf-862fb393435e)

![42](https://github.com/user-attachments/assets/1947e24f-ceae-4c04-b1b7-c027b378836d)

![43](https://github.com/user-attachments/assets/00cd40ce-3cf2-46ca-b412-d9e01bce5a2e)

---

## 🧠 What This Project Demonstrates

- Enterprise Zero Trust IAM design  
- Identity plane segmentation  
- Conditional Access architecture  
- Privileged access security  
- Phishing-resistant authentication  
- Risk-based identity controls  
- Audit-ready IAM operations  
