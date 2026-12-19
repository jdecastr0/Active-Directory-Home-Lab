# Active Directory home lab | Help desk account management

Windows Server 2022 · Hyper-V · Microsoft Learn AZ-1008

As I move into IT support, I’m keeping one habit from my previous work. I check exactly what changed before I call a job done.

I started this lab with a question I could see coming up on a help desk. If the Sydney team needs to reset passwords for its contractors, how much access does it actually need?

I worked in the training domain `tailwindtraders.internal`. The accounts and locations below are part of the lab.

## 🏆 Microsoft Applied Skills
**Administer Active Directory Domain Services**  
Microsoft | Earned December 19, 2026

As part of my transition into IT, I completed Microsoft's Applied Skills assessment for Active Directory Domain Services. I 
built this home lab to reinforce what I learned, practice independently, and document the challenges I encountered along the 
way.

[Verify My Microsoft Credential](https://learn.microsoft.com/en-us/users/josephdecastro-4956/credentials/applied-skill/administer-active-directory-domain-services)

## Getting Hyper-V running on my PC

Hyper-V Manager opened, but it couldn’t connect to my PC. The error said the management tools couldn’t access an expected WMI class. That gave me a symptom to investigate. The message alone didn’t tell me which setting was wrong.

![Hyper-V Manager connection error with the host name hidden](media/error.png)

Before I could even create a user in Active Directory, I had to get my own PC ready to run the lab. I bought Windows 11 Pro for Hyper-V, but I still had to enable hardware virtualization in my PC’s firmware.

On my machine, I had to reset the CMOS using the motherboard battery. After the reset, I went into the BIOS and enabled virtualization. Once I had Hyper-V running, I could start my Windows Server 2022 virtual machine and get to work on the lab.

My takeaway was to check two things up front next time — which edition of Windows I’m running and whether virtualization is enabled in the BIOS. Those are separate checks, and I’d do both before spending money on an upgrade.

I checked Hyper-V Manager again. This time I could see both lab machines, `TAILWIND-DC1` and `TAILWIND-MBR1`, running together.

![Both test servers running in Hyper-V Manager](media/vms.png)

<details>
<summary>Setting up the second server</summary>

I selected the TAILWINDTRADERS domain in the computer name settings for TAILWIND-MBR1.

![Domain selected for the member server](media/join.png)

After the Active Directory Domain Services role installed, Server Manager still had one step waiting for me. I needed to promote the server to a domain controller. This screenshot shows the prompt before promotion.

![Server Manager showing the promotion prompt](media/promotion.png)

</details>

## Giving the Sydney team permission to reset passwords

In Active Directory Users and Computers, I organized contractor accounts by location. I put `SydneyContractor` in the Sydney organizational unit (OU). That gave me a place to assign permissions for that office.

![SydneyContractor listed in the Sydney OU](media/sydney.png)

I opened the Delegation of Control Wizard on Sydney and selected the **Sydney Administrators** group. I chose **Reset user passwords and force password change at next logon**. I left the broader option to create, delete and manage accounts unchecked.

![The specific password reset task selected in the wizard](media/task.png)

<details>
<summary>View the Sydney OU and group in the wizard summary</summary>

![Delegation summary showing Sydney and Sydney Administrators](media/scope.png)

</details>

## Two separate support requests

I used different test accounts for these exercises. The confirmations show what happened to each account. I still need to test the Sydney group's permissions separately.

### Brisbane · Reset a contractor's password

I selected `BrisbaneContractor` in the Brisbane OU and reset the password. Active Directory confirmed the change. On a real ticket, I’d verify the caller’s identity first and ask them to confirm they could sign in before closing it.

![Active Directory confirms the password change for BrisbaneContractor](media/reset.png)

### Melbourne · Disable a contractor’s account

I disabled `MelbourneContractor` and checked the account name in the confirmation. Disabling the account leaves the directory object in place, which gives me a way to reverse the change if the contractor returns.

![Active Directory confirms MelbourneContractor was disabled](media/disabled.png)

## What I’d test next

The part I want to prove is where the Sydney team's permissions stop. I’d use a test account whose only delegated access comes from Sydney Administrators and try two resets on disposable lab users.

| Test | Expected result |
| --- | --- |
| Reset a test user's password in Sydney | Reset succeeds |
| Repeat in Brisbane with the same operator | Access denied |

If both resets worked, I’d check the operator’s other group memberships and inherited permissions before signing off on the change.

[See my password policy and auditing notes](policies.md)
