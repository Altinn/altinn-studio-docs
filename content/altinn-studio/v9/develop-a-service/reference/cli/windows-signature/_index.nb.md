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

## Tillate studioctl på administrerte Windows-maskiner

IT-avdelingen kan tillate at utviklerne oppdaterer studioctl uten å måtte godkjenne hver ny versjon manuelt. Ta utgangspunkt i en signert versjon som virksomheten har godkjent.

### Avgrense reglene til studioctl

En regel som bare sjekker utgiveren, kan også tillate andre programmer fra Digitaliseringsdirektoratet. Du kan avgrense reglene med opplysningene i tabellen.

| Egenskap | Verdi |
| --- | --- |
| Utgiver | `Digitaliseringsdirektoratet` |
| Produktnavn (`ProductName`) | `Altinn Studio` |
| Opprinnelig filnavn (`OriginalFilename`) | `studioctl.exe` og `studioctl-server.exe` |

- I **App Control for Business** kan du lage en [FilePublisher-regel](https://learn.microsoft.com/en-us/windows/security/application-security/application-control/app-control-for-business/design/select-types-of-rules-to-create) for hver av de to filene. Velg opprinnelig filnavn og den laveste filversjonen virksomheten godtar.
- I **AppLocker** kan du lage [utgiverregler](https://learn.microsoft.com/en-us/windows/security/application-security/application-control/app-control-for-business/applocker/understanding-the-publisher-rule-condition-in-applocker) for bestemte produktnavn, filnavn og versjoner.

Bruk filversjonen fra egenskapene til filen i Windows. For eksempel har `0.1.0-preview.37` filversjon `0.1.0.37`. Den stabile utgaven `0.1.0` har filversjon `0.1.0.65535`, slik at den kommer etter alle forhåndsversjonene av samme utgave.

Unngå å bruke sertifikatets fingeravtrykk i regelen. [Microsoft fornyer sertifikatene daglig](https://learn.microsoft.com/en-us/azure/artifact-signing/concept-certificate-management).

### Teste reglene før utrulling

Prøv reglene i revisjonsmodus på en utviklermaskin med virksomhetens vanlige oppsett. Hvis dere bruker `install.ps1`, må dere også sjekke om reglene for PowerShell tillater skriptet. Skriptet starter `studioctl.exe` fra en midlertidig mappe under installasjonen.

Installer studioctl, start en app lokalt og prøv `studioctl self update` hvis utviklerne skal kunne oppdatere selv. Før dere tar reglene i bruk, kan dere se i hendelsesloggen hvilke filer Windows ville ha blokkert.
