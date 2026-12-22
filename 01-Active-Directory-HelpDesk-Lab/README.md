Project 1: Enterprise Active Directory & Tier-1 Help Desk Support Lab


Overview

Built a virtualized Windows enterprise domain environment (helpdesklab.local) using Oracle VirtualBox, Windows Server 2022, and Windows 10 Pro to simulate day-to-day Tier-1 IT Help Desk operations, identity and access management (IAM), Group Policy enforcement, and network file sharing.

Lab Architecture & Tools

• Hypervisor: Oracle VirtualBox (NAT Network topology)
• Server OS: Windows Server 2022 Standard (Domain Controller, AD DS, DNS)
• Client OS: Windows 10 Pro Workstation
• Core Skills Demonstrated: Active Directory Users & Computers (ADUC), Group Policy Management (GPO), Static IP & DNS Configuration, Account Lockout Remediation, NTFS/Share Permissions, Mapped Network Drives

Implementation & Help Desk Ticket Walkthrough


1. Domain Controller & DNS Deployment

• Configured a static IPv4 address (10.0.2.10) and local DNS resolution on Windows Server 2022.
• Installed Active Directory Domain Services (AD DS) and DNS, promoting the server to a primary Domain Controller for helpdesklab.local.


2. Workstation Domain Join

• Pointed the Windows 10 Pro client's Preferred DNS to the Domain Controller (10.0.2.10) and verified connectivity via ICMP (ping).
• Joined the workstation to helpdesklab.local and verified domain membership.

3. Organizational Units (OUs) & User Onboarding

• Structured the directory by creating department-specific Organizational Units (Sales, HR, IT_Support).
• Provisioned new employee user accounts (Mabel Chike, Obioma Okoro, Excel Adam) and verified end-to-end authentication by signing into the Windows 10 client as HELPDESKLAB\eadam.


4. Group Policy Security & Account Lockout Remediation

• Configured an Account Lockout Policy (threshold of 3 invalid logon attempts) via Group Policy Management (Default Domain Policy) and forced policy replication (gpupdate /force).
• Simulated a common Tier-1 Help Desk lockout ticket by triggering the lockout on Windows 10, verifying the locked status in ADUC, unlocking the account, and performing a password reset.




5. Department File Share & Network Drive Mapping

• Created a restricted department share (C:\HR_Shared) on the server with granular Share and NTFS permissions assigned exclusively to authorized HR staff.
• Mapped the shared folder as persistent network drive Z: (\\10.0.2.10\Sales_Shared) on the Windows 10 workstation and verified read/write access.
