# Part 2 — Microsoft Learn Identity and Access Labs

Documentation of my Microsoft Entra ID learning labs.


# Part 2 — Microsoft Learn: Get Started with Identity and Access Labs

## Project Overview

This project documents my work completing Microsoft's **Get Started with Identity and Access Labs** using Microsoft Entra ID.

The objective was to develop practical experience with identity and access management, user administration, authentication methods, and security controls used in organizational IT environments.

## Lab Environment

- **Platform:** Microsoft Entra ID
- **Tenant:** Northstar Technologies
- **License:** Microsoft Entra ID Free
- **Admin Portal:** [Microsoft Entra Admin Center](https://entra.microsoft.com/)
- **Training Platform:** [Microsoft Learn](https://learn.microsoft.com/en-us/training/modules/get-started-identity-access-labs/)
- **Documentation:** GitHub

---

# 1. User Management

## Overview

Explored Microsoft Entra ID user administration and the management of organizational user accounts.

Topics included:

- Creating user accounts
- Reviewing user properties
- Managing user information
- Understanding user administrator permissions

**Screenshot documentation:** User Management screenshots will be added when available.

---

# 2. Group Management

## Overview

Explored group administration and how security groups help organizations manage access to resources.

Topics included:

- Creating security groups
- Managing group membership
- Understanding group-based access
- Reviewing group administration

**Screenshot documentation:** Group Management screenshots will be added when available.

---

# 3. Password Protection

## Overview

Reviewed Microsoft Entra ID password protection settings and the security features used to protect organizational accounts.

Topics included:

- Smart lockout threshold
- Smart lockout duration
- Custom banned password lists
- Password protection enforcement

**Lab Limitation:**

The password protection configuration options were unavailable in my Microsoft Entra ID Free tenant. The settings were reviewed, but the requested configuration could not be completed.

---

# 4. Self-Service Password Reset (SSPR)

## Overview

Configured and reviewed Self-Service Password Reset settings in Microsoft Entra ID.

SSPR allows users to reset their passwords without requiring direct assistance from the IT Help Desk, subject to organizational policy.

### Tasks Performed

- Selected the IT Support group for the password reset scope.
- Set the required number of authentication methods to two.
- Reviewed user registration requirements.
- Reviewed password reset notification settings.

### Screenshot 1 — SSPR Group Selection

![SSPR Group Selection](./04-Self-Service-Password-Reset/07-Northstar-SSPR-Selected-Group.png)

### Screenshot 2 — Authentication Methods

![SSPR Authentication Methods](./04-Self-Service-Password-Reset/08-Northstar-SSPR-Two-Authentication-Methods.png)

### Screenshot 3 — Registration Settings

![SSPR Registration Settings](./04-Self-Service-Password-Reset/09-Northstar-SSPR-Registration-Settings.png)

### Screenshot 4 — Password Reset Notifications

![SSPR Notifications](./04-Self-Service-Password-Reset/10-Northstar-SSPR-Password-Reset-Notifications.png)

**Configuration note:** The notification screenshot shows user notifications enabled and administrator notifications disabled at the time of capture.

---

# 5. Multifactor Authentication (MFA)

## Overview

Reviewed Microsoft Entra ID Multifactor Authentication settings and modern authentication method policies.

MFA adds another layer of security by requiring users to verify their identity through an additional authentication method.

### Tasks Performed

- Reviewed legacy per-user MFA status.
- Examined trusted IP settings.
- Reviewed authentication method policies.
- Examined Microsoft Authenticator configuration.
- Reviewed number matching settings.
- Examined additional Authenticator security settings.

### Screenshot 1 — Per-User MFA Status

![Per User MFA Status](./05-Multifactor-Authentication/11-Northstar-Per-User-MFA-Status.png)

### Screenshot 2 — Authentication Methods Policy

![Authentication Methods Policy](./05-Multifactor-Authentication/12-Northstar-Authentication-Methods-Policy.png)

### Screenshot 3 — Microsoft Authenticator Policy

![Microsoft Authenticator Policy](./05-Multifactor-Authentication/13-Northstar-Microsoft-Authenticator-Policy.png)

### Screenshot 4 — Authenticator Advanced Settings

![Authenticator Advanced Settings](./05-Multifactor-Authentication/14-Northstar-Authenticator-Advanced-Settings.png)

### Screenshot 5 — Additional Authenticator Settings

![Additional Authenticator Settings](./05-Multifactor-Authentication/15-Northstar-Authenticator-Additional-Settings.png)

---

# 6. Conditional Access

## Overview

Studied Microsoft Entra Conditional Access and how organizations use access policies to protect applications and company resources.

Topics covered:

- Users and groups
- Cloud applications
- Conditions
- Grant controls
- Session controls
- Requiring Multifactor Authentication
- Blocking access based on security requirements

**Lab Limitation:**

Hands-on Conditional Access policy creation was unavailable because my Microsoft Entra ID Free tenant did not include the required license.

The feature and its purpose were reviewed as part of the learning module.

---

# Tools and Technologies

- Microsoft Entra ID
- Microsoft Entra Admin Center
- Microsoft Authenticator
- Microsoft Learn
- GitHub

# Technical Skills Developed

- Identity and Access Management (IAM)
- User Administration
- Group Management
- Role-Based Access Control (RBAC)
- Self-Service Password Reset (SSPR)
- Multifactor Authentication (MFA)
- Authentication Methods
- Microsoft Authenticator
- Access Control Concepts
- Identity Security

---

# Project Outcome

Completed Microsoft's **Get Started with Identity and Access Labs** learning module.

This project strengthened my understanding of Microsoft Entra ID and how organizations manage user identities, authentication, and access to company resources.

Hands-on configuration was completed where supported by the available tenant license. Features requiring additional licensing were reviewed and documented as limitations.

This project represents part of my continued development toward a career in IT Support, Help Desk, and Systems Administration.
