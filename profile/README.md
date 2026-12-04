[![au2mator](https://github.com/au2mator/.github/blob/main/profile/GitHubLogo.jpg "au2mator")](https://au2mator.com/?utm_source=github&utm_medium=social&utm_campaign=OrgProfile&utm_content=Readme)

# au2mator Self-Service Portal for Microsoft Automation

This is the official GitHub organization of the **au2mator Self-Service Portal**. It contains more than 40 ready-to-use **PowerShell services** that automate everyday tasks in Active Directory, Azure, Microsoft Teams, Microsoft 365, System Center, and more, plus open master data for au2mator Asset Management.

The au2mator Self-Service Portal gives users and help desk staff a form for a request, optionally with approval, and starts the matching script in your Microsoft automation engine: [PowerShell](https://au2mator.com/powershell-automation-self-service/?utm_source=github&utm_medium=social&utm_campaign=OrgProfile&utm_content=Readme), [Azure Automation](https://au2mator.com/azure-automation-self-service/?utm_source=github&utm_medium=social&utm_campaign=OrgProfile&utm_content=Readme), or [System Center Orchestrator](https://au2mator.com/scorch-automation/?utm_source=github&utm_medium=social&utm_campaign=OrgProfile&utm_content=Readme). The scripts also run on their own, but we recommend using them with au2mator :-)

## How to use the scripts

1. [Install au2mator Self-Service Portal](https://click.au2mator.com/au2matorInstall/?utm_source=github&utm_medium=social&utm_campaign=OrgProfile&utm_content=Readme)
2. [Configure au2mator to run PowerShell scripts](https://click.au2mator.com/StartWithPowerShell/?utm_source=github&utm_medium=social&utm_campaign=OrgProfile&utm_content=Readme)
3. Pick a repository below, download the script, and save it to your au2mator PowerShell script path.
4. Adapt the variables at the top of the script to your environment.

Every repository README lists the requirements, input parameters, and the commands the script uses.


## Beyond scripts: au2mator solutions

The scripts in this organization are building blocks. These ready-made solutions from au2mator build on them:

### Hybrid PIM: Privileged Identity Management without Microsoft licenses

Privileged Identity Management for **on-premises and Azure** that works **without Microsoft Entra ID P2 and without Microsoft 365 E5 licenses**. One portal for privileged access, optional approval, role management that defines who may request which roles, and an audit trail. A good start for Just-in-Time access is [AD-Time-Based-Group-Membership](https://github.com/au2mator/AD-Time-Based-Group-Membership).
[Privileged Identity Management](https://au2mator.com/privileged-identity-management/?utm_source=github&utm_medium=social&utm_campaign=OrgProfile&utm_content=Readme) | [Book a PIM call](https://au2mator.com/book-a-pim-call/?utm_source=github&utm_medium=social&utm_campaign=OrgProfile&utm_content=Readme)

### Least Privileged Report (LPR): Azure App Registration security report

An automated security report for all app registrations and Graph permissions in your Azure tenant, delivered by email. It runs as a PowerShell runbook in your own Azure Automation, with no agent and no VM, and your data stays in your tenant. The report maps the used API endpoints to the required permissions, classifies every app as *Optimal*, *Excessive*, *Unmatched*, or *No Activity*, and monitors expiring secrets and certificates. Also available as a managed service.
[Least Privileged Report](https://au2mator.com/ms-least-privileged-report/?utm_source=github&utm_medium=social&utm_campaign=OrgProfile&utm_content=Readme) | [Interactive demo report](https://au2mator.com/lpr-demo-report/?utm_source=github&utm_medium=social&utm_campaign=OrgProfile&utm_content=Readme)

### App Registration Management: control Azure app registrations from creation to decommissioning

Structured requests with optional approval (for example by the CISO), clear ownership, alerts for expiring secrets and certificates, renewal by IT or delegated to the app owner, periodic permission reviews, cleanup of unused app registrations, and full documentation of every change. The building blocks are in this organization: [AZURE-Create-Azure-Application-Registration](https://github.com/au2mator/AZURE-Create-Azure-Application-Registration), [AZURE-Add-Owner-to-Azure-App-Reg](https://github.com/au2mator/AZURE-Add-Owner-to-Azure-App-Reg), [AZURE-Add-Secret-to-Azure-App-Reg](https://github.com/au2mator/AZURE-Add-Secret-to-Azure-App-Reg), and [AZURE-Delete-Secret-from-Azure-App-Reg](https://github.com/au2mator/AZURE-Delete-Secret-from-Azure-App-Reg).
[Application Registration Management](https://au2mator.com/application-registration/?utm_source=github&utm_medium=social&utm_campaign=OrgProfile&utm_content=Readme) | [Book an app registration call](https://au2mator.com/book-a-app-reg-call/?utm_source=github&utm_medium=social&utm_campaign=OrgProfile&utm_content=Readme)

### Help Desk Automation: resolve requests without admin rights

The help desk triggers approved actions through guided forms in the self-service portal, while a protected service account does the work in the background. That means fewer escalations to second and third level, first-contact resolution, integration with your ticket system, and an audit-ready log of every action. Typical examples are MFA resets, out-of-office messages, and one-time passwords in Entra ID.
[Help Desk Automation](https://au2mator.com/help-desk/?utm_source=github&utm_medium=social&utm_campaign=OrgProfile&utm_content=Readme) | [Book a help desk call](https://au2mator.com/book-a-helpdesk-call/?utm_source=github&utm_medium=social&utm_campaign=OrgProfile&utm_content=Readme)

## Repositories by area

### Active Directory

- [AD-Add-User-to-Group](https://github.com/au2mator/AD-Add-User-to-Group): Add an Active Directory User to a Group
- [AD-Disable-Computer-Account](https://github.com/au2mator/AD-Disable-Computer-Account): Disable an Active Directory Computer
- [AD-Disable-User](https://github.com/au2mator/AD-Disable-User): Disable an Active Directory User
- [AD-Enable-Computer-Account](https://github.com/au2mator/AD-Enable-Computer-Account): Enable an Active Directory Computer Account
- [AD-Enable-User](https://github.com/au2mator/AD-Enable-User): Enable an Active Directory User
- [AD-Move-User-in-OU](https://github.com/au2mator/AD-Move-User-in-OU): Move a User to a different OU
- [AD-Remove-User-from-Group](https://github.com/au2mator/AD-Remove-User-from-Group): Remove an Active Directory User from a Group
- [AD-Time-Based-Group-Membership](https://github.com/au2mator/AD-Time-Based-Group-Membership): Add an Active Directory user to a group for a limited time (TTL) with PowerShell and the au2mator Self-Service Portal - Just-in-Time group membership
- [AD-Update-User-Details](https://github.com/au2mator/AD-Update-User-Details): Update Properties of an Active Directory User
- [AD-User-Onboarding](https://github.com/au2mator/AD-User-Onboarding): Active Directory User Onboarding, including O365, Azure AD Sync

More: [Active Directory solutions in the au2mator Showcase Gallery](https://au2mator.com/Active-Directory/?utm_source=github&utm_medium=social&utm_campaign=OrgProfile&utm_content=Readme)

### Azure Automation

- [AA-au2mator-AD-AddUserToGroup](https://github.com/au2mator/AA-au2mator-AD-AddUserToGroup): Add an Active Directory User to a Group

More: [Azure Automation solutions in the au2mator Showcase Gallery](https://au2mator.com/Active-Directory/?utm_source=github&utm_medium=social&utm_campaign=OrgProfile&utm_content=Readme)

### Azure

- [AZURE-Add-Owner-to-Azure-App-Reg](https://github.com/au2mator/AZURE-Add-Owner-to-Azure-App-Reg): Add a new Owner to an Azure App Registration
- [AZURE-Add-Secret-to-Azure-App-Reg](https://github.com/au2mator/AZURE-Add-Secret-to-Azure-App-Reg): Add a Secret to an Azure Application Registration
- [AZURE-Assign-Azure-Role-in-Resource-Group](https://github.com/au2mator/AZURE-Assign-Azure-Role-in-Resource-Group): Assign an Azure Role in Resource Group
- [AZURE-Create-an-Azure-VM](https://github.com/au2mator/AZURE-Create-an-Azure-VM): Create an Azure VM
- [AZURE-Create-Azure-Application-Registration](https://github.com/au2mator/AZURE-Create-Azure-Application-Registration): Create an Azure Application Registration
- [AZURE-Create-Guest-User](https://github.com/au2mator/AZURE-Create-Guest-User): Create an Azure Guest User Invite
- [AZURE-Create-Resource-Group](https://github.com/au2mator/AZURE-Create-Resource-Group): Create an Azure Resource Group
- [AZURE-Delete-Secret-from-Azure-App-Reg](https://github.com/au2mator/AZURE-Delete-Secret-from-Azure-App-Reg): Delete a Secret from an Azure Application Registration
- [AZURE-Remove-Azure-Role-from-Resource-Group](https://github.com/au2mator/AZURE-Remove-Azure-Role-from-Resource-Group): Remove a User role assignment from an Azure Resource Group
- [AZURE-Remove-Resource-Group](https://github.com/au2mator/AZURE-Remove-Resource-Group): Remove an Azure Resource Group
- [AZURE-Start-VM](https://github.com/au2mator/AZURE-Start-VM): Start an Azure VM
- [Azure-Stop-VM](https://github.com/au2mator/Azure-Stop-VM): Stop an Azure VM
- [Azure-Upload-User-Photo](https://github.com/au2mator/Azure-Upload-User-Photo): Upload User Profile Photo to Azure AD User

More: [Azure solutions in the au2mator Showcase Gallery](https://au2mator.com/Azure/?utm_source=github&utm_medium=social&utm_campaign=OrgProfile&utm_content=Readme)

### Microsoft Teams

- [TEAMS-Add-Member-to-Teams-Team](https://github.com/au2mator/TEAMS-Add-Member-to-Teams-Team): Add a Member to a Microsoft Team
- [TEAMS-Backup-Teams-Chat-History](https://github.com/au2mator/TEAMS-Backup-Teams-Chat-History): Backup Microsoft Teams Chat and Send via Mail
- [TEAMS-Create-a-Channel-in-Teams](https://github.com/au2mator/TEAMS-Create-a-Channel-in-Teams): Create a Channel in Teams
- [TEAMS-New-Teams-Team](https://github.com/au2mator/TEAMS-New-Teams-Team): Create a new Microsoft Teams Team
- [TEAMS-Remove-a-Team-from-Microsoft-Teams](https://github.com/au2mator/TEAMS-Remove-a-Team-from-Microsoft-Teams): Remove a Microsoft Teams Team
- [TEAMS-Remove-Member-from-Teams-Team](https://github.com/au2mator/TEAMS-Remove-Member-from-Teams-Team): Remove a Member from a Microsoft Teams Team
- [TEAMS-Remove-Owner-from-Teams-Team](https://github.com/au2mator/TEAMS-Remove-Owner-from-Teams-Team): Remove Owner from Microsoft Teams
- [TEAMS-Sync-Teams-for-au2mator](https://github.com/au2mator/TEAMS-Sync-Teams-for-au2mator): This is a Background Sync Script to sync Microsoft 365 Teams to local au2mator Help Database

More: [Microsoft Teams solutions in the au2mator Showcase Gallery](https://www.au2mator.com/Microsoft-teams/?utm_source=github&utm_medium=social&utm_campaign=OrgProfile&utm_content=Readme)

### Microsoft 365

- [M365-Assign-License-to-User](https://github.com/au2mator/M365-Assign-License-to-User): Assign Office 365 / Microsoft 365 License to a User
- [M365-Remove-License-from-User](https://github.com/au2mator/M365-Remove-License-from-User): Remove Office 365 / Microsoft 365 License to a User
- [M365-Set-Out-of-Office-Reply](https://github.com/au2mator/M365-Set-Out-of-Office-Reply): Set an Out of Office Reply

### System Center Operations Manager (SCOM)

- [SCOM-Add-Maintenance-Mode-Schedule](https://github.com/au2mator/SCOM-Add-Maintenance-Mode-Schedule): Add a System Center Operations Manager (SCOM) Maintenance Mode Schedule
- [SCOM-Export-Monitoring-Configuration](https://github.com/au2mator/SCOM-Export-Monitoring-Configuration): Export System Center Operations Manager (SCOM) Monitoring Configuration
- [SCOM-Install-SCOM-Agent](https://github.com/au2mator/SCOM-Install-SCOM-Agent): Install a System Center Operations Manager (SCOM) Agent
- [SCOM-Remove-Maintenance-Mode-Schedule](https://github.com/au2mator/SCOM-Remove-Maintenance-Mode-Schedule): Remove a System Center Operations Manager (SCOM) Maintenance Mode Schedule
- [SCOM-Remove-SCOM-Agent](https://github.com/au2mator/SCOM-Remove-SCOM-Agent): Remove a System Center Operations Manager (SCOM) Agent
- [SCOM-Start-Maintenance-Mode](https://github.com/au2mator/SCOM-Start-Maintenance-Mode): Start a System Center Operations Manager (SCOM) Maintenance Mode for a Distributed Application
- [SCOM-Stop-Maintenance-Mode](https://github.com/au2mator/SCOM-Stop-Maintenance-Mode): Stop System Center Operations Manager (SCOM) Maintenance Mode for a Distributed Application

More: [System Center Operations Manager (SCOM) solutions in the au2mator Showcase Gallery](https://au2mator.com/system-center-operations-manager/?utm_source=github&utm_medium=social&utm_campaign=OrgProfile&utm_content=Readme)

### Microsoft Endpoint Configuration Manager (MEMCM / SCCM)

- [MEMCM-Add-Computer-to-Collection](https://github.com/au2mator/MEMCM-Add-Computer-to-Collection): Add Computer to a Collection in Microsoft Endpoint Configuration Manager (System Center Configuration Manager)
- [MEMCM-Add-User-to-Collection](https://github.com/au2mator/MEMCM-Add-User-to-Collection): Add a User to Collection in Microsoft Endpoint Configuration Manager (System Center Configuration Manager)
- [MEMCM-Assign-Primary-User-To-Computer](https://github.com/au2mator/MEMCM-Assign-Primary-User-To-Computer): Assign a Primary User to Microsoft Endpoint Configuration Manager (System Center Configuration Manager)

More: [Microsoft Endpoint Configuration Manager (MEMCM / SCCM) solutions in the au2mator Showcase Gallery](https://au2mator.com/microsoft-endpoint-configuration-manager/?utm_source=github&utm_medium=social&utm_campaign=OrgProfile&utm_content=Readme)

### Asset Management and templates

- [au2mator-AssetManagement](https://github.com/au2mator/au2mator-AssetManagement): open master data (models, manufacturers, categories, icons) for importing hardware assets into [au2mator Asset Management](https://au2mator.com/asset-management/?utm_source=github&utm_medium=social&utm_campaign=OrgProfile&utm_content=Readme).
- [au2mator-PS-Templates](https://github.com/au2mator/au2mator-PS-Templates): PowerShell templates to build your own au2mator services.

## Need help?

au2mator is happy to support you with automation: [au2mator.com/premier-services](https://au2mator.com/premier-services/?utm_source=github&utm_medium=social&utm_campaign=OrgProfile&utm_content=Readme). Feel free to open issues and pull requests.

**Connect with us:** [LinkedIn](https://www.linkedin.com/company/au2mator) | [YouTube](https://www.youtube.com/channel/UCUdkfOxKtCj0_21WjRv5q-w) | [au2mator.com](https://au2mator.com/?utm_source=github&utm_medium=social&utm_campaign=OrgProfile&utm_content=Readme)
