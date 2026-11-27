# iOS Device Management and Compliance with Microsoft Intune

A hands-on lab in a personal Microsoft 365 trial tenant. I set up Apple MDM in Microsoft Intune, enrolled a physical iPhone 11 through the Company Portal, deployed managed apps (Microsoft Defender and Microsoft Authenticator), and applied an iOS compliance policy. I later locked myself out of the phone, and Intune's remote Wipe and Remove passcode commands could not help, so I recovered the phone through Apple's recovery mode, re-enrolled it, and fixed the resulting compliance failure. The whole story is documented below, including what went wrong.

**Skills shown:** Microsoft Intune, Apple MDM push certificate (APNs), iOS user enrolment with the Company Portal, managed app deployment, iOS compliance policy, security groups, Microsoft Entra ID device registration, troubleshooting, and incident write-up.

> Status: built 15 November 2026. Locked out on 21 November. Phone restored, re-enrolled and compliant again on 27 November 2026. This is a learning lab in a trial tenant, and the limitations are listed at the end.

## Environment

| Item | Detail |
|---|---|
| Tenant | Microsoft 365 trial tenant ("Sink State") |
| Test device | iPhone 11, a physical phone (not a simulator) |
| Management | Microsoft Intune (MDM), enrolled through the Company Portal app. Ownership shown in Intune: Personal |
| Entra relationship | Microsoft Entra **registered** (a personal device known to Entra, as opposed to joined) |
| Targeting | Security group `SG-IOS-INTUNE-USERS` |
| Policy | iOS compliance policy `IOS-LAB-COMPLIANCE` |

```mermaid
flowchart TD
  A[Apple MDM push certificate] --> B[Lab user + SG-IOS-INTUNE-USERS]
  B --> C[iPhone: Company Portal enrolment]
  C --> D[Managed apps: Defender + Authenticator]
  C --> E[iOS compliance policy]
  E --> F{Compliant or Noncompliant}
  F -->|passcode forgotten| G[Locked out: recovery restore]
  G --> H[Re-enrol, fix passcode, Compliant again]
```

## What I built

### 1. Apple MDM push certificate

Intune needs an Apple MDM push certificate (APNs) before it can manage any Apple device. I created it from Intune, signed it with an Apple Account, and uploaded it back. It shows as Active and expires in a year, which is something to put in a calendar because an expired certificate stops all Apple device management.

![Apple MDM push certificate: Active](screenshots/01-APNs-Certificate-Active.png)

### 2. Enrolled the iPhone through the Company Portal (15 November)

From the Company Portal I signed in with a lab user. The app explains what the organisation can and cannot see on a personally owned device (no browsing history, personal email, passwords or photos, and no location), then downloads a management profile that I installed in Settings > General > VPN & Device Management. The profile is signed by Microsoft's Intune service and contains the device enrolment challenge.

<img src="screenshots/10-iPhone-Company-Portal-Device-Management-Privacy.png" alt="What management can and cannot see" width="240">
<img src="screenshots/11-iPhone-Company-Portal-Enrolment-Profile-Download.png" alt="Company Portal: profile download" width="240">
<img src="screenshots/12-iPhone-Install-Management-Profile-Instructions.png" alt="How to install the management profile" width="240">
<img src="screenshots/13-iPhone-Install-Management-Profile.png" alt="Install Profile: signed by Intune" width="240">
<img src="screenshots/14-iPhone-VPN-and-Device-Management-Profile-Installed.png" alt="Management profile installed" width="240">

In Entra the phone appears as a **registered** device with Intune as the MDM, next to my Windows laptop from the [Windows Intune lab](https://github.com/RyanParryProjects/intune-windows-defender-lab), which is **joined**.

![Entra devices: iPhone registered](screenshots/05-Entra-Devices-iPhone-Registered.png)

### 3. Deployed managed apps

I assigned Microsoft Defender and Microsoft Authenticator as managed apps. Intune prompts the user to let the organisation manage the app, and the install runs from the App Store without charging the Apple Account. Both apps showed as installed on the device, and Defender reported the device and network protection as healthy.

<img src="screenshots/15-iPhone-Company-Portal-Managed-App-Install-Prompt-REDACTED.png" alt="Managed app install prompt" width="240">
<img src="screenshots/16-iPhone-App-Store-Authenticator-Install-REDACTED.png" alt="Authenticator installing from the App Store" width="240">
<img src="screenshots/17-iPhone-Microsoft-Defender-Healthy-REDACTED.png" alt="Defender: everything looks good" width="240">

### 4. Created and assigned an iOS compliance policy

`IOS-LAB-COMPLIANCE` was assigned to `SG-IOS-INTUNE-USERS`, with the noncompliance action "Mark device noncompliant" immediately. The original settings:

- Jailbroken devices: Block
- Minimum OS version: 26
- Require a password to unlock: Required, simple passwords blocked, minimum length 6
- Required password type: **at least alphanumeric**, with 3 non-alphanumeric characters
- Lock after 1 minute of inactivity, password required within 15 minutes, 30-day expiry, no reuse of the previous password

![Original compliance policy settings](screenshots/02-iOS-Compliance-Policy-Settings.png)
![Actions and assignment](screenshots/03-iOS-Compliance-Policy-Actions-and-Assignment.png)

With the policy applied, the iPhone showed Compliant with both compliance policies passing and two managed apps installed.

![iPhone overview: Compliant, 2 managed apps installed](screenshots/04-iPhone-Device-Overview.png)

## Troubleshooting: locked out, restored and re-enrolled

### The lockout (21 November)

I forgot the passcode on the lab phone and repeated wrong guesses locked it out ("iPhone Unavailable"). From Intune I sent two remote commands: **Reset/Remove passcode** and **Wipe**.

<img src="screenshots/26-iPhone-Lock-Screen-Enter-Passcode.png" alt="Lock screen asking for the passcode" width="240">

![Secure menu: Remove passcode](screenshots/06-iPhone-Secure-Menu-Remove-Passcode.png)
![Remove data menu: Wipe](screenshots/07-iPhone-Remove-Data-Menu-Wipe.png)
![Wipe confirmation](screenshots/08-iPhone-Wipe-Confirmation-Dialog.png)

Both commands stayed **Pending** and never ran. MDM commands are delivered when the device checks in with Intune, and the phone was stuck on the lock screen and not checking in (most likely because it was offline), so the commands were never delivered. A remote Wipe is useless if the device cannot receive it.

![Device action status: Pending](screenshots/09-iPhone-Device-Action-Status-Pending.png)

### The recovery (26 to 27 November)

I put the phone into recovery mode and restored it from a Windows laptop with Apple's Apple Devices app, choosing **Restore** (not Update), because Update keeps the passcode. Issues on the way:

- The restore failed three times with **error 1109** and once with **error -18** (update server could not be contacted), at the point where the app verifies the restore with Apple.
- I tried changing the laptop's DNS settings, which made no difference, so I put DNS back to automatic.
- What worked was forcing the phone back into recovery mode and retrying. The next run completed.
- After the restore, **Activation Lock** required the Apple Account the phone had been set up with. Without those credentials a restored iPhone is a brick, which is the protection working as designed.

### Re-enrolment and the compliance fix (27 November)

I enrolled the restored phone again. It came back as a fresh device record with a new management name, while the two old commands stayed listed against the old record, still Pending.

![Stale Wipe and Remove passcode commands, still Pending](screenshots/18-device-actions-stale-pending-REDACTED.png)

The new device immediately showed **Error** against `IOS-LAB-COMPLIANCE`, and the Company Portal said **Update device password** and **Automatic remediation failed**.

![Compliance state: Error](screenshots/28-iPhone-Compliance-Error-After-Re-enrolment-REDACTED.png)

<img src="screenshots/27-iPhone-Company-Portal-Noncompliant-Update-Password.png" alt="Company Portal: update device password" width="240">

**Cause:** a freshly restored phone has no passcode, and the policy requires one. The "automatic remediation failed" message is expected on iOS. Intune can evaluate a passcode but it cannot set one, so the user has to.

**Fix:**

1. I set a new passcode on the phone that met the policy.
2. I changed the policy's required type from alphanumeric (with 3 special characters) to **at least numeric**, so a lab phone is not locked out by a complicated code again. I treat this as a deliberate lab trade-off, not a recommendation, and it is recorded in the limitations.
3. I synced and checked the result. The policy went from Error to **Remediated** and then **Compliant**, with all ten settings compliant.

![Compliance state: Remediated](screenshots/29-iPhone-Compliance-Remediated-After-Passcode-REDACTED.png)
![iPhone overview: Compliant](screenshots/19-iPhone-Overview-Compliant-REDACTED.png)
![Both policies Compliant](screenshots/20-iPhone-Device-Compliance-Both-Compliant-REDACTED.png)
![Per-setting view: all 10 Compliant](screenshots/21-iOS-Policy-Per-Setting-All-Compliant-REDACTED.png)

The policy as it stands now:

![Policy monitor: 1 compliant, 0 noncompliant](screenshots/22-iOS-Policy-Monitor-1-Compliant-0-Noncompliant-REDACTED.png)
![Policy properties](screenshots/23-iOS-Policy-Properties-Top-REDACTED.png)
![Password settings: numeric](screenshots/24-iOS-Policy-Password-Settings-Numeric-REDACTED.png)
![Actions and assignment](screenshots/25-iOS-Policy-Actions-and-Assignment-REDACTED.png)

Personal details such as email addresses, serial numbers, IMEI, management names and the home Wi-Fi name have been redacted with black boxes.

## Limitations (and what I'd do next)

- **Single test phone in a trial tenant.** This is a lab, not a production rollout.
- **The passcode rule is relaxed on purpose.** In production I would require a stronger passcode and enforce it with a device configuration profile (the passcode payload), so the user is prompted to set a compliant code. A compliance policy on iOS can only report on it.
- **The 30-day password expiry will make the phone noncompliant again** about a month after the passcode change, until the passcode is changed. I would lengthen it, or follow current guidance that favours length over forced rotation.
- **The old Wipe and Remove passcode commands are still listed as Pending** against the old device record. I left them as evidence and will cancel them.
- **Authenticator is deployed but not yet registered** as a sign-in method for the lab user. That is part of the Conditional Access lab.
- **Noncompliance only marks the device.** There is no email to the user, no grace period, and nothing yet blocks access.
- **Next:** use the compliance status as the gate for a Conditional Access policy (my next lab, starting in report-only mode), then a joiner/mover/leaver lab.

## What I learned

- Remote MDM actions (Wipe, Remove passcode) only work when the device can check in. For a locked-out phone the realistic recovery path is physical: recovery mode, restore, then re-enrol.
- **Activation Lock** and the Apple Account matter. A restored iPhone cannot be reused without the original credentials, so MDM labs need the Apple Account and device passcodes stored somewhere safe.
- Intune compliance on iOS can **evaluate** a passcode but cannot **set** one, and the Company Portal's "automatic remediation failed" message is the expected result, not a fault.
- A re-enrolled device is a new record. The old record's pending commands do not move across to it.
- How to read the per-setting compliance report, and how an Error state can turn into Remediated and then Compliant after a check-in.
- The difference between a device that is **registered** (personal device known to Entra), **joined** (signs in with a work identity) and **enrolled** (managed by Intune). My iPhone is registered and enrolled, and my laptop is joined and enrolled.
