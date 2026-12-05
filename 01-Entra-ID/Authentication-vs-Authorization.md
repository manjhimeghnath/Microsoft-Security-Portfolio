# Authentication vs Authorization

[![Identity & Access Management](https://img.shields.io/badge/IAM-Identity%20%26%20Access%20Management-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)](https://learn.microsoft.com/en-us/entra/)
[![Microsoft Entra ID](https://img.shields.io/badge/Platform-Microsoft%20Entra%20ID-50E6FF?style=for-the-badge&logo=microsoft&logoColor=black)](https://www.microsoft.com/en-us/security/business/identity-access/microsoft-entra-id)
[![Zero Trust](https://img.shields.io/badge/Architecture-Zero%20Trust-107C10?style=for-the-badge&logo=shield&logoColor=white)](https://www.microsoft.com/en-us/security/zero-trust)

---

## Overview

**Authentication** and **Authorization** are two fundamental concepts in **Identity and Access Management (IAM)**. Although they often work together, they serve very different security purposes.

> [!IMPORTANT]
> Understanding this distinction is critical for implementing secure access controls in **Microsoft Entra ID** and **Zero Trust** environments.

---

## Learning Objectives

After reading this article, you should be able to:

- [x] Explain **Authentication**
- [x] Explain **Authorization**
- [x] Understand the relationship between the two
- [x] Apply the concepts within **Microsoft Entra ID**
- [x] Understand their role in **Zero Trust** architecture

---

## Authentication

### Definition

**Authentication** is the process of verifying the identity of a user, application, or device.

> [!NOTE]
> Authentication answers the question: **"Who are you?"**

### Common Authentication Methods

| Factor Category | Examples |
| :--- | :--- |
| **Something You Know** | • Password<br>• PIN |
| **Something You Have** | • Microsoft Authenticator<br>• Hardware Token<br>• FIDO2 Security Key |
| **Something You Are** | • Fingerprint<br>• Face Recognition<br>• Retina Scan |

### Microsoft Authentication Examples

- **Microsoft Entra ID Sign-In**
- **Multi-Factor Authentication (MFA)**
- **Passwordless Authentication**
- **Temporary Access Pass**
- **Windows Hello for Business**

### Authentication Workflow

```mermaid
flowchart LR
    User(["User"]) --> Login["Login"]
    Login --> EntraID["Entra ID"]
    EntraID --> VerifyIdentity{"Verify Identity"}
    VerifyIdentity --> AuthenticationSuccess(["Authentication Success"])

    style User fill:#e3f2fd,stroke:#1565c0,stroke-width:2px,color:#0d47a1
    style Login fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px,color:#4a148c
    style EntraID fill:#e0f7fa,stroke:#00838f,stroke-width:2px,color:#004d40
    style VerifyIdentity fill:#fff8e1,stroke:#ff8f00,stroke-width:2px,color:#e65100
    style AuthenticationSuccess fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px,color:#1b5e20
```

---

## Authorization

### Definition

**Authorization** determines what resources an authenticated user can access.

> [!NOTE]
> Authorization answers the question: **"What are you allowed to do?"**

### Authorization Examples

#### Standard User
* **Can:**
  - Read files
  - Access Teams
  - Access Outlook
* **Cannot:**
  - Create Conditional Access Policies
  - Manage Global Administrators

#### Global Administrator
* **Can:**
  - Manage Microsoft Entra ID
  - Create Users
  - Manage Applications
  - Configure Security Policies

### Authorization Workflow

```mermaid
flowchart LR
    AuthenticationSuccess(["Authentication Success"]) --> CheckPermissions{"Check Permissions"}
    CheckPermissions --> AllowAccess(["Allow Access"])
    CheckPermissions --> DenyAccess(["Deny Access"])

    style AuthenticationSuccess fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px,color:#1b5e20
    style CheckPermissions fill:#fff8e1,stroke:#ff8f00,stroke-width:2px,color:#e65100
    style AllowAccess fill:#e3f2fd,stroke:#1976d2,stroke-width:2px,color:#0d47a1
    style DenyAccess fill:#ffebee,stroke:#c62828,stroke-width:2px,color:#b71c1c
```

---

## Authentication vs Authorization

| Category | Authentication | Authorization |
| :--- | :--- | :--- |
| **Purpose** | Verify Identity | Verify Permissions |
| **Question** | Who are you? | What can you do? |
| **Happens First?** | Yes | No |
| **Failure Result** | Access Denied | Access Restricted |
| **Example** | MFA Login | RBAC Assignment |
| **Microsoft Example** | Entra Sign-In | Role Assignment |

---

## Real-World Example

Imagine an **airport**.

### Authentication
Security verifies:
- Passport
- Identity
- Boarding Pass

> [!TIP]
> This confirms **who you are**.

### Authorization
Airport staff determines:
- Which terminal you may enter
- Whether you can access the lounge
- Which flight you can board

> [!TIP]
> This determines **what you are allowed to do**.

---

## Authentication and Authorization in Microsoft Entra ID

### Authentication Components
- Password
- MFA
- Passwordless Authentication
- Temporary Access Pass
- Smart Lockout

### Authorization Components
- Role Based Access Control (RBAC)
- Administrative Units
- Group Membership
- Enterprise Application Assignments

---

## Zero Trust Perspective

Microsoft **Zero Trust** follows three guiding principles:

1. **Verify Explicitly** — Authenticate every request.
2. **Use Least Privilege** — Authorize only necessary permissions.
3. **Assume Breach** — Continuously monitor access.

### Zero Trust Flow

```mermaid
flowchart LR
    User(["User"]) --> Authentication["Authentication"]
    Authentication --> MFA["MFA"]
    MFA --> ConditionalAccess{"Conditional Access"}
    ConditionalAccess --> Authorization["Authorization"]
    Authorization --> Application["Application"]
    Application --> Logging["Logging"]
    Logging --> Sentinel(["Microsoft Sentinel"])

    style User fill:#e3f2fd,stroke:#1565c0,stroke-width:2px,color:#0d47a1
    style Authentication fill:#ede7f6,stroke:#5e35b1,stroke-width:2px,color:#311b92
    style MFA fill:#e0f2f1,stroke:#00796b,stroke-width:2px,color:#004d40
    style ConditionalAccess fill:#fff8e1,stroke:#ff8f00,stroke-width:2px,color:#e65100
    style Authorization fill:#e1f5fe,stroke:#0288d1,stroke-width:2px,color:#01579b
    style Application fill:#f3e5f5,stroke:#8e24aa,stroke-width:2px,color:#4a148c
    style Logging fill:#eceff1,stroke:#455a64,stroke-width:2px,color:#263238
    style Sentinel fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px,color:#1b5e20
```

---

## Hands-On Lab Exercise

### Authentication Lab

* **Tasks:**
  - Create user accounts
  - Configure MFA
  - Configure SSPR
  - Enable Passwordless Sign-In
* **Validation:**
  - Verify successful logins.

### Authorization Lab

* **Tasks:**
  - Create Security Groups
  - Assign Roles
  - Configure Administrative Units
* **Validation:**
  - Verify resource access permissions.

---

## Common Interview Questions

<details>
<summary><strong>Question 1:</strong> What is the difference between Authentication and Authorization?</summary>
<br>

- **Authentication** verifies identity.
- **Authorization** verifies permissions.
- **Authentication** happens before **Authorization**.

</details>

<details>
<summary><strong>Question 2:</strong> Can Authorization occur without Authentication?</summary>
<br>

**No.** A system must know who the user is before determining what permissions should be granted.

</details>

<details>
<summary><strong>Question 3:</strong> How does Microsoft Entra ID perform Authorization?</summary>
<br>

Through:
- **RBAC**
- **Groups**
- **Administrative Units**
- **Enterprise Application Assignments**

</details>

---

## Key Takeaways

- ✅ Authentication verifies identity.
- ✅ Authorization verifies permissions.
- ✅ Authentication occurs first.
- ✅ Authorization occurs second.
- ✅ Both are essential for Zero Trust Security.
- ✅ Microsoft Entra ID uses multiple authentication and authorization mechanisms to secure enterprise environments.

---

## Skills Covered

`Microsoft Entra ID` `Identity and Access Management` `Authentication` `Authorization` `RBAC` `Multi-Factor Authentication` `Zero Trust`

---

## Author

**Meghnath**  
Mission Security Evangelist 64  
`SC-900 Certified` | `SC-300 In Progress` | `Future Microsoft Security Architect`
