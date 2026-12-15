---
title: Telemetri-register
linktitle: Telemetri-register
description: Oversikt over hvilken telemetri som er innebygd i Altinn-appen din.
weight: 13
tags: [needsReview]
---

{{% notice info %}}
Denne siden refererer til konfigurasjon når [OpenTelemetry (OTel)](https://opentelemetry.io/) er i bruk i appen fra v8 og nyere.
I v9 bruker appen fortsatt Application Insights SDK som standard. Du slår på OpenTelemetry ved å sette `UseOpenTelemetry` til `true`, som beskrevet i [Sette opp overvåking]({{< relref "/altinn-studio/v9/manage-a-service/monitoring/configuration" >}}).
{{% /notice %}}

## Hva er telemetri-registeret?

Dette registeret viser hvilken telemetri (målinger, sporing og logger) som automatisk følger med en Altinn-app. Du trenger ikke å skrive kode for å få tilgang til disse dataene. Når `UseOpenTelemetry` er `true`, samler appen dem inn automatisk mens den kjører.

**Eksempel:** Du kan se hvor mange skjemaer som er sendt inn, hvor lang tid det tok å behandle dem, og om noen feilet underveis – alt uten å måtte legge til ekstra kode.

{{<children />}}
