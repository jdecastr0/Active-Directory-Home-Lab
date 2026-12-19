# Password policies and auditing

[Back to the help desk lab](README.md)

## Which password rule applies?

I set the minimum password length to **14 characters** in the Default Domain Policy. Then I configured a fine-grained password policy with a **16-character** minimum for Domain Admins.

![Default Domain Policy showing 14 characters](media/domain.png)

![Fine-grained password settings showing 16 characters and Domain Admins](media/admin.png)

If an administrator asked why a 14-character password was rejected, the first thing I’d check is which policy applies to that account. The domain default alone gives me only part of the answer.

These are the checks I’d run in the Active Directory PowerShell module. The second command prompts for the lab account to check.

```powershell
Get-ADDefaultDomainPasswordPolicy | Select-Object MinPasswordLength
$user = Read-Host 'Enter the lab account username'
Get-ADUserResultantPasswordPolicy -Identity $user |
    Select-Object Name, MinPasswordLength
```

## Sydney computer settings

In the Sydney Group Policy Object, I configured **Audit User Account Management** for successful and failed events.

![Audit User Account Management showing Success and Failure](media/audit.png)

I also added Sydney Administrators to **Deny log on as a service**. Giving someone permission to reset passwords is a separate decision from letting a Windows service run under their account.

![Sydney Administrators in the service logon restriction](media/service.png)

These screenshots show the policy settings. To verify enforcement, I’d check the applied policies on a Sydney computer. For a domain password reset, I’d look for event 4724 in the Security log on the domain controller that handled the request, with account management auditing enabled there.
