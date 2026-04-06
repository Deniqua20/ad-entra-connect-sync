# Project 1: Sync On-Prem Active Directory to the Cloud with Entra Connect

## Overview
Built a hybrid identity environment by installing Active Directory on a local Windows Server VM and syncing users to Microsoft Entra ID using Microsoft Entra Connect. Practiced both individual user creation and bulk provisioning via CSV import to simulate real enterprise onboarding workflows.

**Why it matters:** 90% of enterprises still run hybrid AD. This lab proves you can work in the environments most companies actually have — not just cloud-only setups.

---

## Tools & Technologies
- VirtualBox (free)
- Windows Server 2022
- Active Directory Domain Services (AD DS)
- Microsoft Entra Connect (free)
- Microsoft Entra ID (free tier)
- PowerShell
- CSV import for bulk provisioning

---

## What I Built

### Environment Setup
- Spun up a Windows Server 2022 VM in VirtualBox
- Installed and configured Active Directory Domain Services (AD DS)
- Promoted the server to a Domain Controller

### User Provisioning — Two Methods

**Individual User Creation**
- Created users manually in Active Directory Users and Computers (ADUC)
- Assigned users to OUs (Organizational Units) by department
- Set attributes including display name, UPN, group memberships

**Bulk User Provisioning**
- Built a CSV file with user attributes (FirstName, LastName, Username, Department, OU)
- Wrote a PowerShell script to import the CSV and create all users in a single run
- Validated each account was created and properly placed in the correct OU

### Entra Connect Sync
- Installed Microsoft Entra Connect on the Windows Server
- Configured directory sync between on-prem AD and Entra ID
- Verified both individual and bulk-provisioned users appeared in the Entra ID portal after sync
- Reviewed sync errors and confirmed attribute mapping was accurate

---

## Key Concepts Practiced
- Hybrid identity architecture
- Organizational Unit (OU) design and user placement
- Bulk vs. individual provisioning workflows
- Directory synchronization and attribute mapping
- UPN suffix configuration for cloud identity

---

## Screenshots
> *(Add screenshots of: AD user list, Entra Connect sync status, Entra ID portal showing synced users)*
