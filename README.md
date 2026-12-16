 # Windows Server 2025 File Server, Active Directory (AGDLP) & GPO Lab

📄 **[Read the full 42-page technical lab report with screenshots (PDF)](./Windows-Server-2025-FileServer-AD-GPO-Lab.pdf.pdf)**

## 📌 Project Overview

In this hands-on infrastructure lab, I deployed and configured a dedicated Windows Server 2025 file server (GBG-FILE-01) integrated into an existing Active Directory domain (domail.local). The goal was to build a secure, scalable file-sharing environment following Microsoft best practices for storage separation, access control, and centralized Group Policy management.

## 🏗️ Architecture & Key Components

• Virtualization & Networking (Hyper-V): Multi-VM environment (GBG-DC-01, GBG-FILE-01, and Windows 11 Pro KLIENT-01) configured with static IP addressing and internal DNS resolution.
• Storage & SMB Shares: Dedicated GPT/NTFS data volume (E:) hosting structured SMB shares (ekonomi, gemensamt, policy) with Access-Based Enumeration (ABE) enabled.
• Identity & Access Management (AGDLP Model): Structured Organizational Units (Company/Users, Company/Groups), Global Security Groups (GG_), and Domain Local Resource Groups (DL_).
• Layered Security (SMB + NTFS): Hardened SMB share permissions (Authenticated Users – Full Control) combined with explicit NTFS permissions (inheritance disabled, default Users removed, Least Privilege enforced).
• Centralized Management (Group Policy): Deployed GPO_Mappa_Ekonomi_Drive (automated X: drive mapping via Group Policy Preferences and Item-Level Targeting for GG_Ekonomi) and GPO_Dölj_Papperskorg.
