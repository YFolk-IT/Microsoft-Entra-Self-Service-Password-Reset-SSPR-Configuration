# Lab: Implementing Self-Service Password Reset (SSPR)

## Project Overview
In this lab, I configured and deployed Self-Service Password Reset (SSPR) within Microsoft Entra ID. The objective was to empower users with secure recovery workflows while reducing administrative overhead. This project demonstrates the ability to manage recovery scopes, enforce registration cycles, and audit credential changes across a specific group of users.

* Tools Used: Microsoft Entra Admin Center.
* Key Focus: Identity Governance, Help Desk Optimization, and Technical Troubleshooting.

---

## Technical Execution

### 1. Scoped SSPR Enablement
* Task: Establish a controlled rollout of password recovery features.
* Process: Configured the Self-Service Password Reset status to "Selected" and targeted the Project23 security group. This ensures a phased rollout, limiting the feature to authorized project members rather than the entire tenant.

### 2. Authentication Gate Configuration and Troubleshooting
* Task: Define security requirements for identity verification during a reset event.
* Process: Established a requirement for one verified authentication method. 
* Environment Constraint: While the lab objective specified Email and Mobile App Code, the current tenant configuration restricted selections to Security Questions. I successfully implemented Security Questions as the primary recovery gate to maintain project momentum while noting the security implications of this legacy method.

### 3. Registration Enforcement and Maintenance
* Task: Ensure user readiness for recovery events.
* Process: Enforced a registration requirement upon user sign-in and established a 90-day re-confirmation cycle. This ensures that user recovery data remains current and verified, reducing the risk of failed recovery attempts.

### 4. Administrative Notifications and Auditability
* Task: Maintain visibility over credential changes within the tenant.
* Process: Enabled user notifications for all password resets and configured global administrative alerts for admin-level password changes to ensure full auditability of high-privilege account actions.

---

## Security Analysis and Best Practices

* Balancing Security and Usability: Implementing SSPR significantly reduces the volume of manual "Locked Account" tickets, allowing IT personnel to focus on infrastructure security.
* Defense in Depth: Although constrained to Security Questions in this lab, a production environment should ideally utilize OATH hardware tokens or the Microsoft Authenticator app to align with modern NIST password standards and prevent social engineering attacks.
* Principle of Explicit Verification: This configuration follows Zero Trust principles by requiring users to prove their identity via verified secondary channels before being granted the ability to modify primary credentials.

---

## Evidence of Completion
> [!NOTE]
> All sensitive Tenant data has been redacted to maintain Operational Security.

### SSPR Group Scoping and Enablement
![01-sspr-enablement.png](./01-sspr-enablement.png)

### Authentication Methods and Gate Configuration
![02-sspr-auth-methods.png](./02-sspr-auth-methods.png)

### Registration and Notification Policies
![03-sspr-registration-settings.png](./03-sspr-registration-settings.png)

---

## Learning Credits
This lab is based on the Microsoft Learn module: Enable users to reset their own passwords.
