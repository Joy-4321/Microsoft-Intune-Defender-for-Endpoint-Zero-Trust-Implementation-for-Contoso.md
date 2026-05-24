# Step-by-Step Guide: Microsoft Intune + Defender for Endpoint + Zero Trust Implementation for Contoso

This guide explains how Microsoft technologies can be configured for Contoso’s 500 users across South Africa and Eastern Europe using:
Microsoft 365 E5
Microsoft Intune
Microsoft Defender for Endpoint
Microsoft Entra ID

# 1. Solution Architecture Overview
Objectives
Contoso wants to:
Manage Windows and iOS devices.
Enforce compliance policies.
Protect endpoints using Defender for Endpoint.
Implement Zero Trust access.
Enforce MFA.
Allow only compliant devices to access Microsoft 365 apps.

# 2. Prerequisites
## Before configuration:
### Requirement	Status
Microsoft 365 E5 Licenses	Required
Microsoft Entra ID P1/P2	Included in E5
Intune Licenses	Included
Defender for Endpoint P2	Included
Company-owned Windows devices	Required
Apple Push Notification Certificate (APNs)	Required for iOS
Admin Accounts	Global Admin + Intune Admin

# 3. Configure Microsoft Intune
Step 1 — Access Intune Admin Center
Open:
Microsoft Intune Admin Center
Login using Global Administrator credentials.

# 4. Set Up Device Enrollment
### A. Windows Enrollment
Step 1 — Enable Automatic Enrollment

### Navigate to:
Devices → Enroll Devices → Automatic Enrollment
Configure:
Setting	Value
MDM User Scope	All
MAM User Scope	None

Save changes.

### B. iOS Enrollment Setup
Step 1 — Configure Apple MDM Push Certificate
### Navigate:
Devices → iOS/iPadOS → iOS/iPadOS Enrollment
Select:
Apple MDM Push Certificate
Follow the wizard to:
Download CSR
Upload to Apple Push Certificates Portal
Download APNs Certificate
Upload back into Intune

# 5. Create Device Compliance Policies
A. Windows Compliance Policy
### Navigate:
Devices → Compliance Policies → Create Policy
### Platform:
Windows 10 and later
Configure Compliance Settings
Device Health
Enable:
Setting	Value
BitLocker	Require
Secure Boot	Require
Code Integrity	Require
System Security

### Configure OS versions:

Setting	Value
Minimum OS Version	10.0.19045.5608
Maximum OS Version	10.0.26100.3476
Assign Policy

### Assign to:
All Windows Users
# B. iOS Compliance Policy
### Navigate:
Devices → Compliance Policies → Create Policy
### Platform:
iOS/iPadOS
Configure Settings
System Security
Setting	Value
Require Passcode	Yes
Require Encryption	Yes
OS Version
Setting	Value
Minimum OS Version	16.1.1
Maximum OS Version	18.1.1
Assign to iOS users.

# 6. Create Device Configuration Policies
### A. Windows Configuration Policy
Navigate:
Devices → Configuration Profiles → Create Profile
Platform:
Windows 10 and later
Profile Type:
Settings Catalog
Configure Windows Update
### Add settings:
Setting	Recommended Value
Automatic Updates	Enabled
Active Hours	Configured
Quality Update Deferral	7 Days
Feature Update Deferral	14 Days
Configure Microsoft Defender Antivirus
Add:
### Setting	Value
Real-Time Protection	Enabled
Cloud Protection	Enabled
Tamper Protection	Enabled
Scheduled Scans	Enabled

# Assign to Windows devices.
### B. iOS Email Profile Configuration

Navigate:

Devices → iOS/iPadOS → Configuration Profiles
Create profile:
Setting	Value
Profile Type	Email
Email Server	Exchange Online
Authentication	OAuth
Configure:
Email Address
Account Name
Exchange ActiveSync
  
Assign to users.

# 7. Configure Microsoft Defender for Endpoint
Open:
Microsoft Defender Security Portal
### A. Onboard Windows Devices
Navigate:
Settings → Endpoints → Device Management → Onboarding
Choose:
Microsoft Intune
Enable connection between Intune and Defender.


# B. Enable Endpoint Security Policies in Intune
Navigate:
Endpoint Security
Antivirus Policy
Create policy:
Setting	Value
Real-Time Protection	Enabled
Behavior Monitoring	Enabled
Scan Downloads	Enabled
Attack Surface Reduction (ASR)
Navigate:
Endpoint Security → Attack Surface Reduction

# Recommended Rules:
Rule	Action
Block Office from creating child processes	Block
Block credential stealing	Block
Block executable email content	Block
Endpoint Detection and Response (EDR)
# Create EDR Policy:
Setting	Value
EDR in Block Mode	Enabled
Automated Investigation	Enabled
Live Response	Enabled
Network Protection
Enable:
Setting	Value
Network Protection	Enable
SmartScreen	Enable
# 8. Configure Defender for iOS
Deploy Microsoft Defender App
Publish:
Microsoft Defender
through Intune.
Configure App Protection
Navigate:
Apps → App Protection Policies
Enable:
Setting	Value
Web Protection	Enabled
Jailbreak Detection	Enabled
Network Protection	Enabled
# 9. Integrate Defender with Intune
Navigate in Defender Portal:
Settings → Endpoints → Advanced Features
Enable:
Feature	Value
Microsoft Intune Connection	On
Conditional Access Enforcement	On
# 10. Configure Zero Trust Strategy
A. Enable Multi-Factor Authentication (MFA)
Open:
Microsoft Entra Admin Center

Navigate:

Protection → Conditional Access
Create MFA Policy

Assignments:

Setting	Value
Users	All Users
Cloud Apps	Office 365
Conditions	Any Location

Grant:

Require Multi-Factor Authentication

Enable policy.

B. Configure Conditional Access for Compliant Devices

Create another Conditional Access policy.

Assignments
Setting	Value
Users	All Users
Apps	Office 365
Device Platforms	Windows + iOS
Grant Controls

Require:

Require device to be marked as compliant

AND

Require MFA

Enable:

Require all selected controls
11. Recommended Zero Trust Design

Contoso should follow these principles:

Principle	Implementation
Verify Explicitly	MFA + Conditional Access
Least Privilege	RBAC
Assume Breach	Defender EDR + ASR
Device Trust	Intune Compliance
Continuous Monitoring	Defender Security Center
12. Suggested Rollout Plan
Phase	Action
Phase 1	Pilot with IT Team
Phase 2	Deploy Compliance Policies
Phase 3	Deploy Defender Policies
Phase 4	Enable Conditional Access
Phase 5	Organization-wide Rollout
13. Benefits of the Proposed Solution
Benefit	Description
Stronger Security	Prevents unauthorized access
Device Visibility	Centralized device management
Threat Protection	Defender protects endpoints
Compliance Enforcement	Only healthy devices gain access
Reduced Attack Surface	ASR rules minimize threats
Zero Trust Security	Continuous verification
14. Potential Challenges
Challenge	Mitigation
User MFA Resistance	User awareness training
Legacy Devices	Replace unsupported devices
Policy Conflicts	Pilot testing
iOS Enrollment Issues	Proper APNs configuration
False Positives	Gradual ASR rollout
15. Best Practice Recommendations
Security Recommendations
Enable phishing-resistant MFA where possible.
Use Privileged Identity Management (PIM).
Enable Defender Tamper Protection.
Monitor Secure Score regularly.
Operational Recommendations
Start with audit mode before enforcement.
Deploy policies gradually.
Use dynamic device groups.
Monitor compliance reports daily.
16. Verification and Monitoring
Intune Monitoring

Navigate:

Devices → Monitor

Check:

Compliance status
Device configuration success
Enrollment failures
Defender Monitoring

Navigate:

Incidents & Alerts

Monitor:

Malware detections
Risky devices
Active investigations
17. Sample Conditional Access Flow
User Signs In
       ↓
MFA Verification
       ↓
Device Compliance Check
       ↓
Defender Risk Evaluation
       ↓
Access Granted or Blocked
18. Final Recommendation

Contoso should implement:

Microsoft Intune for centralized endpoint management.
Microsoft Defender for Endpoint for advanced threat protection.
Microsoft Entra Conditional Access for Zero Trust enforcement.
MFA for all users.
Compliance-based access controls.

This architecture provides:

Enterprise-grade security
Regulatory compliance
Centralized management
Reduced cyber risk
Secure hybrid work enablement
