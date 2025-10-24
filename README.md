# Active-Directory-Security-Hardening

This repository documents the end-to-end process of designing, deploying, and securely hardening a Windows Active Directory (AD) environment and integrated File Server. This project goes beyond basic setup, focusing heavily on establishing a Zero Trust identity perimeter using security best practices, Group Policy Objects (GPO) for configuration management, and Role-Based Access Control (RBAC) for resource permissions. The final environment was rigorously assessed against CIS Benchmarks and industry best practices to ensure a resilient foundation for enterprise operations.

### Skills Learned

Active Directory Administration
- Deployment, promotion, and management of Domain Controllers (DCs) and fundamental AD objects (OUs, Groups, Users).

Policy Enforcement (GPO)
- Utilizing Group Policy Objects to enforce granular security settings, password policies, and system hardening across the domain.

Role-Based Access Control (RBAC)
- Implementing least-privilege principles by configuring nested security groups and applying granular NTFS permissions on shared file resources.

Configuration Security
- Applying hardening best practices derived from industry standards (e.g., CIS Benchmarks and Microsoft security recommendations).

Security Assessment
- Using specialized tools (e.g., PingCastle) to assess the security maturity and identify misconfigurations within the production AD environment.

### Tools Used

- Operating System: Windows Server (Domain Controller and File Server roles)
- Identity Management: Active Directory Domain Services (AD DS)
- Policy Management: Group Policy Management Console (GPMC)
- Security Assessment: PingCastle (or similar AD auditing tool)
- Access Control: NTFS/Share Permissions Configuration

## Steps

The project followed a detailed, staged approach to ensure a secure and compliant identity environment:

1. Domain Controller and Core AD Setup

- Installed and promoted a dedicated Windows Server instance to a Domain Controller.
- Designed and implemented a logical Organizational Unit (OU) structure to facilitate policy enforcement and delegation of administration (See Figure 2.1 - Final OU Hierarchy).
- Created necessary Security Groups and User Accounts, establishing the basis for RBAC (See Figure 2.5 - User Account Creation Example).

2. File Server Integration and RBAC Implementation

- Joined the dedicated File Server to the newly created domain and configured the necessary roles.
- Created shared folders and applied rigorous NTFS and Share permissions, ensuring access was strictly limited via the defined security groups (RBAC implementation).

3. System Hardening via Group Policy Objects (GPO)

- Developed and linked multiple GPOs to enforce baseline security standards across all domain members.
- Key policies implemented included strong password requirements, account lockout policies, audit settings, and firewall configurations (See Figure 3.2 - Enforced GPO Settings).

4. Compliance and Security Validation

- Executed an in-depth security assessment using PingCastle to audit the configured AD environment.
- Analyzed the report results to identify any residual security gaps (e.g., GPO link misalignments or legacy protocol weaknesses).
- Implemented final remediation steps to achieve a high-security score, balancing compliance needs with operational usability.


    Ref 1: Security Onion Case Events
