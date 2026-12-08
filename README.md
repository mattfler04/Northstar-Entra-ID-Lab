
# Microsoft Entra ID Administration Lab

Hands-on Microsoft Entra ID administration lab simulating a real-world IT environment. Practiced user provisioning, MFA, role-based access control, license management, guest access, and bulk user imports.

## Evidence & Screenshots

Click each section below to view screenshots documenting the work completed in this lab.

1. [Tenant Setup](./01-Tenant-Setup/)
2. [User Creation and MFA](./02-User-Creation-MFA/)
3. [License Management](./03-License-Management/)
4. [Guest Access](./04-Guest-Access/)
5. [Roles and Permissions](./05-Roles-and-Permissions/)
6. [Security Groups](./06-Security-Groups/)
7. [Bulk User Provisioning](./07-Bulk-User-Provisioning/)

## Project Overview

This project involved building a simulated Microsoft Entra ID environment for Northstar Technologies. The lab focused on performing common IT administration tasks, including creating employee accounts, configuring authentication, managing user permissions, assigning licenses, and controlling internal and external access.

## Lab Environment

![Microsoft Entra Admin Center](./01-Tenant-Setup/01-Entra-Admin-Center.png)

## Tasks Completed

### 1. Tenant Setup and User Management
- Explored the Microsoft Entra admin center.
- Reviewed tenant properties and directory settings.
- Created and managed employee accounts.

### 2. User Creation and Multi-Factor Authentication (MFA)
- Created an employee account for Jordan Williams.
- Configured Microsoft Authenticator MFA.
- Verified successful MFA sign-in.

### 3. License Management
- Assigned Microsoft Power Automate Free to Jordan Williams.
- Verified the license assignment.

### 4. External Guest Access
- Invited MW Vending Services as an external guest.
- Verified the guest account in the directory.
- Confirmed the invitation was pending acceptance.

### 5. Roles and Permissions
- Explored Microsoft Entra built-in administrator roles.
- Assigned the Helpdesk Administrator role to Jordan Williams.
- Assigned Attribute Definition Reader and Attribute Log Reader roles.
- Reviewed role assignments and permissions.

### 6. Security Group Management
- Created an IT Support security group.
- Added Jordan Williams as a group member.
- Reviewed group membership and ownership settings.

### 7. Bulk User Provisioning
- Used Microsoft's CSV template for bulk user creation.
- Imported two employee accounts:
  - Taylor Morgan — IT Support Specialist
  - Avery Brooks — Help Desk Technician
- Verified both accounts in Microsoft Entra ID.

## PIM Licensing Limitation

Explored Privileged Identity Management (PIM) and identified that eligible role assignment functionality required Microsoft Entra ID P2 or Microsoft Entra ID Governance licensing in this tenant.

The licensing limitation prevented configuration of eligible role assignments.

## Technical Skills Practiced

- Microsoft Entra ID administration
- User account creation and provisioning
- Identity and Access Management (IAM)
- Multi-Factor Authentication (MFA)
- Role-Based Access Control (RBAC)
- Security group management
- License assignment
- External guest access
- Bulk user provisioning
- Identity security troubleshooting

## Tools Used

- Microsoft Entra admin center
- Microsoft Authenticator
- Microsoft CSV user import template
- GitHub

## Project Outcome

Completed a hands-on identity and access management lab demonstrating practical experience with Microsoft Entra ID administration, user provisioning, authentication, access control, and account management.

**Environment:** Personal lab using a fictional organization, Northstar Technologies, and fictional employee accounts.
