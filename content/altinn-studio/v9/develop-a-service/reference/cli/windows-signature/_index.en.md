---
draft: true
title: Check the studioctl signature on Windows
linktitle: Windows signature
description: How to check whether Digitaliseringsdirektoratet signed the studioctl installer and executable on Windows.
toc: true
---

Use PowerShell to check who signed a file and whether it has changed since signing.
This guide applies to signed releases of studioctl. Older releases may be unsigned.

## Check the installer

Open PowerShell in an empty folder. These commands download `install.ps1` and display the status and publisher without running the script.

```powershell
$url = 'https://altinn.studio/designer/api/v1/studioctl/install.ps1'
Invoke-WebRequest -Uri $url -OutFile .\install.ps1 -UseBasicParsing
$sig = Get-AuthenticodeSignature -LiteralPath .\install.ps1
$sig.Status
$sig.SignerCertificate.Subject
```

Check that the status is `Valid` and the publisher is Digitaliseringsdirektoratet.
Compare the `Subject` field with this value.

```text
CN=Digitaliseringsdirektoratet, O=Digitaliseringsdirektoratet, L=Oslo, C=NO
```

If both checks pass, you can run `.\install.ps1` in the same folder.
The status `NotSigned` means the file has no signature. Do not run the script if the signature is missing, invalid or from a different publisher. Contact your IT department if you are unsure.

## Check studioctl after installation

Open a new PowerShell window. These commands check the file PowerShell finds when you type `studioctl.exe`.

```powershell
$exe = (Get-Command studioctl.exe -CommandType Application).Source
$sig = Get-AuthenticodeSignature -LiteralPath $exe
$sig.Status
$sig.SignerCertificate.Subject
```

Check that the status is `Valid` and the publisher matches the installer.

## Allow studioctl on managed Windows devices

If you manage software for your organization, you can let developers update studioctl without approving each new file. Use a signed release your organization has approved as the reference for your rules.

### Scope the rules to studioctl

A publisher-only rule can also allow other software from Digitaliseringsdirektoratet. Use the properties in the table to narrow the rules.

| Property | Value |
| --- | --- |
| Publisher | `Digitaliseringsdirektoratet` |
| Product name (`ProductName`) | `Altinn Studio` |
| Original file name (`OriginalFilename`) | `studioctl.exe` and `studioctl-server.exe` |

- In **App Control for Business**, create a [FilePublisher rule](https://learn.microsoft.com/en-us/windows/security/application-security/application-control/app-control-for-business/design/select-types-of-rules-to-create) for each executable. Select the original file name and the lowest file version your organization accepts.
- In **AppLocker**, scope [publisher rules](https://learn.microsoft.com/en-us/windows/security/application-security/application-control/app-control-for-business/applocker/understanding-the-publisher-rule-condition-in-applocker) by product name, file name and version.

Use the file version shown in Windows file properties. For example, `0.1.0-preview.37` has file version `0.1.0.37`. The stable release `0.1.0` has file version `0.1.0.65535` so it sorts after every preview of that release.

Avoid pinning a rule to a single certificate thumbprint. [Microsoft renews the certificates daily](https://learn.microsoft.com/en-us/azure/artifact-signing/concept-certificate-management).

### Test the rules before rollout

Try the rules in audit mode on a developer device with your organization's usual configuration. If you use `install.ps1`, also review your PowerShell script policy. The installer runs `studioctl.exe` from a temporary folder during installation.

Install studioctl, start an app locally and try `studioctl self update` if developers will manage their own updates. Check the event logs for files Windows would have blocked before enforcing the rules.
