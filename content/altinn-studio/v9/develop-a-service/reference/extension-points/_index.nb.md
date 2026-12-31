---
title: Grensesnitt for egen kode
linktitle: Egen kode
description: Oversikt over grensesnittene appen kan implementere for å kjøre egen kode, og hvor de er beskrevet.
toc: true
tags: [Reviewed]
---

Appen kjører egen kode gjennom grensesnitt i applikasjonsbibliotekene. Du lager en klasse som implementerer grensesnittet, og registrerer den i `Program.cs`. Tabellene under viser alle grensesnittene, gruppert etter hva de gjelder. Navnet lenker til siden som beskriver grensesnittet, eller til kildekoden når det ikke finnes en egen side.

## Prosess

| Grensesnitt | Bruk det til |
| --- | --- |
| [`IOnTaskStartingHandler`]({{< relref "/altinn-studio/v9/develop-a-service/reference/configuration/process/pre-post-hooks" >}}#kjøre-kode-når-en-oppgave-starter) | kjøre kode når en oppgave starter |
| [`IOnTaskEndingHandler`]({{< relref "/altinn-studio/v9/develop-a-service/reference/configuration/process/pre-post-hooks" >}}#kjøre-kode-når-en-oppgave-blir-avsluttet) | kjøre kode når en oppgave avsluttes, før prosessen går videre |
| [`IOnTaskAbandoningHandler`]({{< relref "/altinn-studio/v9/develop-a-service/reference/configuration/process/pre-post-hooks" >}}#kjøre-kode-når-en-oppgave-blir-avbrutt) | kjøre kode når en oppgave avbrytes |
| [`IOnProcessEndedHandler`]({{< relref "/altinn-studio/v9/develop-a-service/reference/configuration/process/pre-post-hooks" >}}#kjøre-kode-etter-at-prosessen-er-avsluttet) | kjøre kode etter at prosessen er avsluttet og lagret |
| [`IProcessExclusiveGateway`]({{< relref "/altinn-studio/v9/develop-a-service/reference/configuration/process/flowcontrol" >}}#komplekse-gateways-som-krever-tilpasset-kode) | avgjøre hvilken vei prosessen tar ut av en gateway |
| [`IServiceTask`]({{< relref "/altinn-studio/v9/develop-a-service/process/service-tasks/custom" >}}) | lage en systemoppgave som gjør én ting, eller [en med flere steg]({{< relref "/altinn-studio/v9/develop-a-service/process/service-tasks/flere-steg" >}}), for eksempel en som sender noe og venter på svar |
| [`IProcessTask`]({{< relref "/altinn-studio/v9/develop-a-service/process/service-tasks/flere-steg" >}}#arbeidssteg-når-en-oppgave-starter-avsluttes-eller-avbrytes) | lage en egen oppgavetype med arbeidssteg som kjører når oppgaven starter, avsluttes og avbrytes, også for systemoppgaver |
| [`IUserAction`]({{< relref "/altinn-studio/v9/develop-a-service/reference/configuration/process/actions/serveraction" >}}) | kjøre kode når brukeren klikker på en knapp med en serverhandling |
| [`IUserActionAuthorizer`](https://github.com/Altinn/altinn-studio/blob/main/src/App/backend/src/Altinn.App.Core/Features/IUserActionAuthorizer.cs) | stille egne krav før brukeren får utføre en handling, i tillegg til policyen |

Hookene kjører i arbeidsflytmotoren, og det samme gjør systemoppgavene. Arbeidsflytmotoren kan kjøre dem flere ganger, så koden må tåle det.

## Opprette instanser

| Grensesnitt | Bruk det til |
| --- | --- |
| [`IInstantiationProcessor`]({{< relref "/altinn-studio/v9/develop-a-service/data/prefill/how-to/custom" >}}) | fylle ut data når appen oppretter en instans |
| [`IInstantiationValidator`]({{< relref "/altinn-studio/v9/develop-a-service/reference/configuration/instantiation-validation" >}}) | avgjøre om brukeren kan opprette en instans |
| [`IValidateQueryParamPrefill`]({{< relref "/altinn-studio/v9/develop-a-service/data/prefill/how-to/query-params" >}}) | kontrollere verdier som appen fyller ut fra spørringsparametere |
| [`ICopyInstanceValidator`]({{< relref "/altinn-studio/v9/develop-a-service/reference/configuration/messagebox/create-copy" >}}) | avgjøre om brukeren kan lage en kopi av en instans |
| [`ICancelInstantiationNotification`]({{< relref "/altinn-studio/v9/develop-a-service/reference/api/notifications" >}}#egendefinert-avbestillingslogikk) | bestemme om appen skal sende et planlagt varsel om en ny instans |

## Data

| Grensesnitt | Bruk det til |
| --- | --- |
| [`IDataWriteProcessor`]({{< relref "/altinn-studio/v9/develop-a-service/data/dataprocessing" >}}) | endre data når brukeren lagrer |
| [`IDataProcessor`]({{< relref "/altinn-studio/v9/develop-a-service/data/dataprocessing" >}}) | endre data når appen henter dem, før brukeren ser dem |
| [`IExternalApiClient`]({{< relref "/altinn-studio/v9/develop-a-service/integration/external-api" >}}) | hente data fra et eksternt API gjennom appen |

## Validering

| Grensesnitt | Bruk det til |
| --- | --- |
| [`IValidator`]({{< relref "/altinn-studio/v9/develop-a-service/data/validation/csharp" >}}#bruke-ivalidator) | validere dataene i oppgaven, også på tvers av datatyper (anbefalt for nye validatorer) |
| [`IFormDataValidator`]({{< relref "/altinn-studio/v9/develop-a-service/data/validation/csharp" >}}#eldre-valideringsgrensesnitt) | validere skjemadataene i én datatype, også mens brukeren fyller ut (eldre) |
| [`IDataElementValidator`]({{< relref "/altinn-studio/v9/develop-a-service/data/validation/csharp" >}}#eldre-valideringsgrensesnitt) | validere dataelementer av én datatype, for eksempel vedlegg (eldre) |
| [`ITaskValidator`]({{< relref "/altinn-studio/v9/develop-a-service/data/validation/csharp" >}}#eldre-valideringsgrensesnitt) | validere en oppgave før den kan avsluttes (eldre) |
| [`IFileAnalyzer`]({{< relref "/altinn-studio/v9/develop-a-service/data/validation/files" >}}) | analysere innholdet i en opplastet fil |
| [`IFileValidator`]({{< relref "/altinn-studio/v9/develop-a-service/data/validation/files" >}}) | validere en opplastet fil ut fra analysen |

En validator leser instansen og dataene den validerer, fra parameterne den får, ikke fra Storage med `IDataClient` eller `IInstanceClient`. Siden [Lage validatorer i C#]({{< relref "/altinn-studio/v9/develop-a-service/data/validation/csharp" >}}) forklarer hvorfor. Vil du validere én datamodell, kan du bruke den ferdige klassen [`GenericFormDataValidator<T>`]({{< relref "/altinn-studio/v9/develop-a-service/data/validation/csharp" >}}#bruke-genericformdatavalidator).

## Kodelister og datalister

| Grensesnitt | Bruk det til |
| --- | --- |
| [`IAppOptionsProvider`]({{< relref "/altinn-studio/v9/develop-a-service/look-and-feel/options/sources/dynamic" >}}) | lage en kodeliste i kode |
| [`IInstanceAppOptionsProvider`]({{< relref "/altinn-studio/v9/develop-a-service/look-and-feel/options/sources/dynamic" >}}) | lage en kodeliste ut fra dataene i instansen |
| [`IAppOptionsFileHandler`](https://github.com/Altinn/altinn-studio/blob/main/src/App/backend/src/Altinn.App.Core/Features/Options/IAppOptionsFileHandler.cs) | endre hvordan appen leser kodelister fra filer |
| [`IDataListProvider`]({{< relref "/altinn-studio/v9/develop-a-service/components/List#lage-en-åpen-dataliste" >}}) | lage en åpen dataliste i kode, som alle kan hente uten å logge inn |
| [`IInstanceDataListProvider`]({{< relref "/altinn-studio/v9/develop-a-service/components/List#lage-en-sikret-dataliste" >}}) | lage en dataliste ut fra dataene i instansen, som bare de med tilgang til instansen kan hente |

## Betaling og signering

| Grensesnitt | Bruk det til |
| --- | --- |
| [`IOrderDetailsCalculator`]({{< relref "/altinn-studio/v9/develop-a-service/process/payment/backend-manual/calculate-payment" >}}) | regne ut hva brukeren skal betale |
| [`IPaymentProcessor`]({{< relref "/altinn-studio/v9/develop-a-service/process/payment/backend-manual/calculate-payment" >}}) | bruke en annen betalingsløsning enn Nets Easy |
| [`ISigneeProvider`]({{< relref "/altinn-studio/v9/develop-a-service/process/signing/how-to/runtime-delegated-signing/backend-manual/signee-provider" >}}) | bestemme hvem som skal signere |

## Sende data til andre systemer

| Grensesnitt | Bruk det til |
| --- | --- |
| [`IEFormidlingMetadata`]({{< relref "/altinn-studio/v9/receive-data/eFormidling" >}}) | lage metadataene som appen sender med eFormidling |
| [`IEFormidlingReceivers`]({{< relref "/altinn-studio/v9/receive-data/eFormidling" >}}) | bestemme mottakerne av en eFormidling-forsendelse |
| [`IFiksArkivPayloadGenerator`]({{< relref "/altinn-studio/v9/receive-data/fiks-arkiv" >}}) | lage innholdet i meldingen til Fiks Arkiv |
| [`IFiksArkivMessageHandler`]({{< relref "/altinn-studio/v9/receive-data/fiks-arkiv" >}}) | behandle svarene arkivet sender tilbake |
