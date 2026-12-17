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
The status `NotSigned` means the file has no signature. Do not run the script if the signature is missing, invalid or from a different publisher.

## Check studioctl after installation

Open a new PowerShell window. These commands check the file PowerShell finds when you type `studioctl.exe`.

```powershell
$exe = (Get-Command studioctl.exe -CommandType Application).Source
$sig = Get-AuthenticodeSignature -LiteralPath $exe
$sig.Status
$sig.SignerCertificate.Subject
```

Check that the status is `Valid` and the publisher matches the installer.

## Windows file properties

Digitaliseringsdirektoratet signs the installation script (`install.ps1`) and both executables. The executables have the following properties in Windows.

| Property | Value |
| --- | --- |
| Publisher | `Digitaliseringsdirektoratet` |
| Product name (`ProductName`) | `Altinn Studio` |
| Original file name (`OriginalFilename`) | `studioctl.exe` and `studioctl-server.exe` |

The product name and original file names stay the same when you update studioctl. The file version (`FileVersion`) and product version (`ProductVersion`) change with each release.
