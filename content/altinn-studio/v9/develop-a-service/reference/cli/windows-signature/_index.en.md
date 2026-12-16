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

## If Windows blocks studioctl

If your organization only allows software from approved publishers, your IT department can use the publisher above in App Control for Business or AppLocker rules.
Digitaliseringsdirektoratet signs `install.ps1`, `studioctl.exe`, `studioctl-server.exe` and its own DLLs.
Third-party libraries may have a different publisher or no signature. If Windows blocks a DLL, send the file name and error message to your IT department. The file may need a separate rule.
