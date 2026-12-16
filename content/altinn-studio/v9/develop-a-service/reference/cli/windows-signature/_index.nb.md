---
title: Kontrollere signaturen til studioctl på Windows
linktitle: Signatur på Windows
description: Slik sjekker du om Digitaliseringsdirektoratet har signert installasjonsskriptet og studioctl på Windows.
toc: true
---

Du kan bruke PowerShell til å sjekke hvem som har signert en fil, og om noen har endret den etterpå.
Veiledningen gjelder versjoner av studioctl med digital signatur. Eldre versjoner kan mangle signatur.

## Kontrollere installasjonsskriptet

Åpne PowerShell i en tom mappe. Kommandoene laster ned `install.ps1` og viser status og utgiver uten å kjøre skriptet.

```powershell
$url = 'https://altinn.studio/designer/api/v1/studioctl/install.ps1'
Invoke-WebRequest -Uri $url -OutFile .\install.ps1 -UseBasicParsing
$sig = Get-AuthenticodeSignature -LiteralPath .\install.ps1
$sig.Status
$sig.SignerCertificate.Subject
```

Sjekk at statusen er `Valid` og at utgiveren er Digitaliseringsdirektoratet.
Sammenlign innholdet i `Subject` med denne verdien.

```text
CN=Digitaliseringsdirektoratet, O=Digitaliseringsdirektoratet, L=Oslo, C=NO
```

Hvis begge deler stemmer, kan du kjøre `.\install.ps1` i samme mappe.
Hvis du får `NotSigned`, mangler filen en signatur. Ikke kjør skriptet hvis signaturen mangler, er ugyldig eller viser en annen utgiver. Kontakt IT-avdelingen hvis du er usikker.

## Kontrollere studioctl etter installasjonen

Åpne et nytt PowerShell-vindu. Disse kommandoene sjekker filen som PowerShell finner når du skriver `studioctl.exe`.

```powershell
$exe = (Get-Command studioctl.exe -CommandType Application).Source
$sig = Get-AuthenticodeSignature -LiteralPath $exe
$sig.Status
$sig.SignerCertificate.Subject
```

Sjekk at statusen er `Valid` og at utgiveren er den samme som for installasjonsskriptet.

## Hvis Windows blokkerer studioctl

Hvis virksomheten din bare tillater programmer fra godkjente utgivere, kan IT-avdelingen bruke utgivernavnet over i reglene for App Control for Business eller AppLocker.
Digitaliseringsdirektoratet signerer `install.ps1`, `studioctl.exe`, `studioctl-server.exe` og egne DLL-filer.
Biblioteker fra andre leverandører kan ha en annen utgiver eller mangle signatur. Hvis Windows blokkerer en DLL-fil, kan IT-avdelingen trenge en egen regel for filen. Send dem filnavnet og feilmeldingen.
