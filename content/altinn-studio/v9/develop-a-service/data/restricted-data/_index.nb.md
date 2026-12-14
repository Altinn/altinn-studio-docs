---
title: Beskyttede data
description: Slik setter du opp ekstra tilgangskontroll for data i appen
tags: [Reviewed]

---

{{% insert "content/altinn-studio/v9/develop-a-service/data/restricted-data/shared/style.css.md" %}}

Beskyttede data er opplysninger som krever ekstra tilgangskontroll, for eksempel personopplysninger om andre enn brukeren, eller konfidensiell eller gradert informasjon.

Vanligvis trenger brukeren handlingene `read` og `write` i [autorisasjonspolicyen]({{< relref "/altinn-studio/v9/develop-a-service/reference/configuration/authorization" >}}) for å lese og endre dataene i appen. For en datatype med beskyttede data krever du i tillegg egne handlinger, som du bare gir til dem som skal ha tilgang. Datatypen beskriver én type data i appen, for eksempel skjemadataene eller vedleggene.

Du bør vurdere beskyttede data hvis appen

- har flere brukere som ikke skal se hverandres data
- samler inn sensitiv eller gradert informasjon om andre enn brukeren
- har data som brukeren skal kunne lese, men ikke endre

I eksempelet på denne siden henter appen opplysninger om ektefellen til brukeren fra et annet system. Appen bruker opplysningene i en utregning, men brukeren skal ikke se dem.

## Sette opp Maskinporten

Appen må kunne hente og lagre data på vegne av tjenesteeieren. Da må du sette opp Maskinporten. Se [Integrere Altinn-app med Maskinporten]({{< relref "/altinn-studio/v9/develop-a-service/integration/maskinporten" >}}).

## Sette opp datatypen

Du legger til datatypen i filen `applicationmetadata.json`, som beskriver alle [datatypene]({{< relref "/api/models/app-metadata" >}}#datatype) i appen. Med egenskapene `actionRequiredToRead` og `actionRequiredToWrite` oppgir du hvilke [handlinger]({{< relref "/altinn-studio/v9/develop-a-service/reference/configuration/authorization" >}}#action-attributter) som kreves for å lese og endre dataene.

I eksempelet heter datatypen `restrictedDataModel`, men du kan velge et annet navn. `autoCreate` er `false`, fordi appen skal lage dataelementet selv når steget starter, og fylle det med opplysninger fra et annet system.

{{% insert "content/altinn-studio/v9/develop-a-service/data/restricted-data/shared/Applicationmetadata.json.md" %}}

## Sette opp autorisasjonspolicyen

Ta utgangspunkt i [standardfilen `policy.xml`]({{< relref "/altinn-studio/v9/develop-a-service/reference/configuration/authorization" >}}), og legg til de nye handlingene i regel 2. Det er regelen for tjenesteeieren. Brukerne får ikke de nye handlingene, og kan derfor verken lese eller endre de beskyttede dataene.

{{% insert "content/altinn-studio/v9/develop-a-service/data/restricted-data/shared/Policy.xml.md" %}}

## Lese og skrive beskyttede data

Appen henter og lagrer vanligvis data med tilgangen til brukeren. Brukeren har ikke tilgang til de beskyttede dataene, så du må skrive kode som henter og lagrer dem med tilgangen til tjenesteeieren.

Først lager du en hjelpetjeneste. Deretter ser du hvordan appen lager, endrer og leser beskyttede data i en vanlig prosess.

### Lage en hjelpetjeneste

Hjelpetjenesten henter, lager og oppdaterer dataelementer med tilgangen til tjenesteeieren (`StorageAuthenticationMethod.ServiceOwner()`).

{{% insert "content/altinn-studio/v9/develop-a-service/data/restricted-data/shared/RestrictedDataHelper.cs.md" %}}

Du registrerer tjenesten i `Program.cs`. Da kan du bruke den i andre klasser ved å ta den inn i konstruktøren ([dependency injection](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection)).

{{% insert "content/altinn-studio/v9/develop-a-service/data/restricted-data/shared/Program.cs.md" %}}

### Skrive data

Appen lager dataelementet når prosessen går inn i steget `Task_1`.

Eksempelet under gjør dette i en [prosess-hook]({{< relref "/altinn-studio/v9/develop-a-service/reference/configuration/process/pre-post-hooks" >}}) som tar i bruk `IOnTaskStartingHandler`. Hooken henter opplysninger fra et tenkt API og lagrer dem i den beskyttede datamodellen. Hooken kjører med tilgangen til tjenesteeieren og skriver gjennom `context.InstanceDataMutator`. Appen lagrer endringene når hooken er ferdig, så du trenger ikke hjelpetjenesten her.

Hooken kan kjøre flere ganger, for eksempel hvis appen prøver på nytt etter en feil. Derfor oppdaterer eksempelet dataelementet hvis det finnes fra før.

{{% insert "content/altinn-studio/v9/develop-a-service/data/restricted-data/shared/ProcessTaskStartHandler.cs.md" %}}

### Lese data

Eksempelet under tar i bruk `IDataWriteProcessor` og regner ut en tenkt skattesats når brukeren endrer inntekten sin. Utregningen trenger opplysningene som hooken lagret i den beskyttede datamodellen, så eksempelet henter dem med [`RestrictedDataHelper.GetOrCreateData`](#lage-en-hjelpetjeneste). Les mer om `IDataWriteProcessor` i [Endre skjemadata automatisk]({{< relref "/altinn-studio/v9/develop-a-service/data/dataprocessing" >}}).

{{% insert "content/altinn-studio/v9/develop-a-service/data/restricted-data/shared/DataWriteHandler.cs.md" %}}
