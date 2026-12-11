---
title: Oppgavetyper
linktitle: Oppgavetyper
description: Oversikt over de forskjellige oppgavetypene i Altinn Studio
tags: [Reviewed]
weight: 10
aliases:
  - /altinn-studio/v9/develop-a-service/process/reference/task-types/
  - /altinn-studio/v9/develop-a-service/reference/process/tasks/
---

Du angir typen til en oppgave i `<altinn:taskType>` inne i `<altinn:taskExtension>` på oppgaven i `process.bpmn`.

## Brukeroppgaver
Brukeroppgaver er oppgaver der en bruker må gjøre noe, enten en person i nettleseren eller et system gjennom API-et. Brukeren kan være sluttbrukeren eller tjenesteeieren.

### Datainnsamling (`data`)

I en dataoppgave kan brukeren lese, skrive og endre data, enten i nettleseren eller gjennom API-et.

Før prosessen kan gå videre, må alle dataene i oppgaven være gyldige, og alt som er påkrevd, må være fylt ut.

Appen kontrollerer dataene som standard, og du kan legge til egne kontroller for hvert dataelement og hver oppgave.

{{< code-title >}}
App/config/process/process.bpmn
{{< /code-title >}}

```xml
<bpmn:task id="Task_1" name="Utfylling">
    <bpmn:incoming>Flow1</bpmn:incoming>
    <bpmn:outgoing>Flow2</bpmn:outgoing>
    <bpmn:extensionElements>
    <altinn:taskExtension>
        <altinn:taskType>data</altinn:taskType>
    </altinn:taskExtension>
    </bpmn:extensionElements>
</bpmn:task>
```

### Bekreftelse (`confirmation`)

I en bekreftelsesoppgave bekrefter brukeren dataene i prosessen, enten i nettleseren eller gjennom API-et.

Når brukeren bekrefter, går prosessen videre, og instansen får en hendelse som viser hvem som bekreftet.

Eksempel på en bekreftelsesoppgave:

{{< code-title >}}
App/config/process/process.bpmn
{{< /code-title >}}

```xml
<bpmn:task id="Task_2" name="Bekreftelse">
    <bpmn:incoming>Flow1</bpmn:incoming>
    <bpmn:outgoing>Flow2</bpmn:outgoing>
    <bpmn:extensionElements>
    <altinn:taskExtension>
        <altinn:actions>
            <altinn:action>confirm</altinn:action>
        </altinn:actions>
        <altinn:taskType>confirmation</altinn:taskType>
    </altinn:taskExtension>
    </bpmn:extensionElements>
</bpmn:task>
```

### Signering (`signing`)

I en signeringsoppgave signerer brukeren dataene i prosessen, enten i nettleseren eller gjennom API-et.

Når brukeren signerer, lager appen et signaturobjekt med informasjon om brukeren og en hash av dataelementene du har valgt i oppgaven. Samtidig får instansen en hendelse som viser hvem som signerte.

Eksempel på en signeringsoppgave:

{{< code-title >}}
App/config/process/process.bpmn
{{< /code-title >}}

```xml
<bpmn:task id="Task_1">
    <bpmn:incoming>Flow1</bpmn:incoming>
    <bpmn:outgoing>Flow2</bpmn:outgoing>
    <bpmn:extensionElements>
    <altinn:taskExtension>
        <altinn:actions>
            <altinn:action>sign</altinn:action>
        </altinn:actions>
        <altinn:taskType>signing</altinn:taskType>
        <altinn:signatureConfig>
        <altinn:dataTypesToSign>
            <altinn:dataType>MyDataModel</altinn:dataType>
        </altinn:dataTypesToSign>
        <altinn:signatureDataType>signature2</altinn:signatureDataType>
        <altinn:uniqueFromSignaturesInDataTypes>
            <altinn:dataType>signature1</altinn:dataType>
        </altinn:uniqueFromSignaturesInDataTypes>
        <altinn:runDefaultValidator>true</altinn:runDefaultValidator>
        </altinn:signatureConfig>
    </altinn:taskExtension>
    </bpmn:extensionElements>
</bpmn:task>
```

Som eksempelet viser, trenger en signeringsoppgave flere innstillinger. [Referansen for signeringsoppgaven]({{< relref "/altinn-studio/v9/develop-a-service/reference/configuration/process/task-types/signing" >}}) viser hvordan du setter opp oppgaven og hva innstillingene gjør. Siden om [signering]({{< relref "/altinn-studio/v9/develop-a-service/process/signing" >}}) viser hvilke måter brukerne kan signere på.

I **Prosess** i Altinn Studio finnes både **Lag signeringsoppgave** og **Lag brukerstyrt signeringsoppgave**. Begge lager en oppgave med typen `signing`. Den brukerstyrte varianten har flere innstillinger, fordi appen selv bestemmer hvem som skal signere mens prosessen pågår. Se [Brukerstyrt signering]({{< relref "/altinn-studio/v9/develop-a-service/process/signing#brukerstyrt-signering" >}}).

### Tilbakemelding (`feedback`)

En tilbakemeldingsoppgave lar tjenesteeieren gi tilbakemelding til den som sendte inn. Brukeren venter mens et system hos tjenesteeieren oppdaterer instansen, og systemet flytter prosessen videre når det er ferdig.

Eksempel på en tilbakemeldingsoppgave:

{{< code-title >}}
App/config/process/process.bpmn
{{< /code-title >}}

```xml
<bpmn:task id="Task_2" name="Tilbakemelding">
    <bpmn:incoming>Flow1</bpmn:incoming>
    <bpmn:outgoing>Flow2</bpmn:outgoing>
    <bpmn:extensionElements>
    <altinn:taskExtension>
        <altinn:taskType>feedback</altinn:taskType>
    </altinn:taskExtension>
    </bpmn:extensionElements>
</bpmn:task>
```

### Betaling (`payment`)

En betalingsoppgave lar brukeren betale for tjenester direkte i app-flyten. Når brukeren kommer til betalingssteget, sender appen brukeren videre til en ekstern betalingsleverandør. Når betalingen er fullført, kommer brukeren tilbake til tjenesten. Se [Slik setter du opp betaling i appen]({{< relref "/altinn-studio/v9/develop-a-service/process/payment" >}}) for hele oppsettet.

Eksempel på en betalingsoppgave:

{{< code-title >}}
App/config/process/process.bpmn
{{< /code-title >}}

```xml
<bpmn:task id="Task_2" name="Betaling">
<bpmn:incoming>Flow_t1_t2</bpmn:incoming>
<bpmn:outgoing>Flow_t2_g1</bpmn:outgoing>
<bpmn:extensionElements>
<altinn:taskExtension>
    <altinn:taskType>payment</altinn:taskType>
    <altinn:actions>
    <altinn:action>confirm</altinn:action>
    <altinn:action>pay</altinn:action>
    <altinn:action>reject</altinn:action>
    </altinn:actions>
    <altinn:paymentConfig>
    <altinn:paymentDataType>paymentInformation</altinn:paymentDataType>
    <altinn:paymentReceiptPdfDataType>paymentReceiptPdf</altinn:paymentReceiptPdfDataType>
    </altinn:paymentConfig>
</altinn:taskExtension>
</bpmn:extensionElements>
</bpmn:task>
```

## Systemoppgaver
En systemoppgave er en prosessoppgave som kjører automatisk på serveren. Prosessen går som hovedregel videre til neste
steg når oppgaven har kjørt ferdig, men systemoppgaven kan bestemme noe annet.

Plattformen kjører systemoppgaven for seg: den prøver på nytt hvis noe utenfor appen svikter, og kan holde 
prosessen i steget mens oppgaven venter på svar fra et annet system.

Du kan også lage egne systemoppgaver og legge dem inn som steg i prosessen til appen. Se 
[Systemoppgaver]({{< relref "/altinn-studio/v9/develop-a-service/process/service-tasks" >}}).

### Generere PDF (`pdf`)
Lager en PDF ut fra oppsettet du har valgt, **Standard** eller **Eget oppsett**. Se [Slik setter du opp PDF-generering]({{< relref "/altinn-studio/v9/develop-a-service/process/pdf" >}}) for hele oppsettet.

Eksempel på PDF-systemoppgave:

{{< code-title >}}
App/config/process/process.bpmn
{{< /code-title >}}

```xml
<bpmn:serviceTask id="Activity_0amjsu7" name="Altinn pdf task">
    <bpmn:extensionElements>
    <altinn:taskExtension>
      <altinn:taskType>pdf</altinn:taskType>
      <altinn:pdfConfig>
        <altinn:filenameTextResourceKey>pdf-filename-2VsfneCM</altinn:filenameTextResourceKey>
        <altinn:autoPdfTaskIds>
          <altinn:taskId>Task_1</altinn:taskId>
        </altinn:autoPdfTaskIds>
      </altinn:pdfConfig>
    </altinn:taskExtension>
  </bpmn:extensionElements>
  <bpmn:incoming>SequenceFlow_1oot28q</bpmn:incoming>
  <bpmn:outgoing>Flow_03hp1dt</bpmn:outgoing>
</bpmn:serviceTask>
```

### Generere PDF for underskjema (`subformPdf`)
Oppgaven lager én PDF for hver oppføring i et underskjema. Se [PDF-generering for underskjema]({{< relref "/altinn-studio/v9/develop-a-service/look-and-feel/subform/subform-pdf" >}}) for hele oppsettet.

### Overføre data via eFormidling (`eFormidling`)
Sender instansdata via eFormidling når prosessen når oppgaven. Oppgaven venter deretter på at integrasjonspunktet bekrefter at meldingen er levert, og prosessen går først videre når bekreftelsen har kommet. Du skal derfor ikke legge en tilbakemeldingsoppgave etter den. All konfigurasjon for meldingen ligger på selve oppgaven, i `<altinn:eFormidlingConfig>`. Plasser oppgaven der du vil at meldingen skal sendes, vanligvis etter oppgaven som produserer dataene du vil sende. Se [Slik setter du opp eFormidling]({{< relref "/altinn-studio/v9/receive-data/eFormidling" >}}) for hele oppsettet.

Eksempel på eFormidling-systemoppgave:

{{< code-title >}}
App/config/process/process.bpmn
{{< /code-title >}}

```xml
<bpmn:serviceTask id="Task_eFormidling" name="eFormidling">
    <bpmn:extensionElements>
        <altinn:taskExtension>
            <altinn:taskType>eFormidling</altinn:taskType>
            <altinn:eFormidlingConfig>
                <altinn:disabled env="development">true</altinn:disabled>
                <altinn:receiver>991825827</altinn:receiver> <!-- Bytt ut med organisasjonsnummeret til mottakeren du faktisk sender til. -->
                <altinn:process>urn:no:difi:profile:arkivmelding:administrasjon:ver1.0</altinn:process>
                <altinn:standard>urn:no:difi:arkivmelding:xsd::arkivmelding</altinn:standard>
                <altinn:typeVersion>2.0</altinn:typeVersion>
                <altinn:type>arkivmelding</altinn:type>
                <altinn:securityLevel>3</altinn:securityLevel>
                <altinn:dpfShipmentType>digital</altinn:dpfShipmentType>
                <altinn:dataTypes>
                    <altinn:dataType>ref-data-as-pdf</altinn:dataType>
                </altinn:dataTypes>
            </altinn:eFormidlingConfig>
        </altinn:taskExtension>
    </bpmn:extensionElements>
    <bpmn:incoming>Flow_1uewkmg</bpmn:incoming>
    <bpmn:outgoing>Flow_0c1ure8</bpmn:outgoing>
</bpmn:serviceTask>
```

### Overføre data via Fiks Arkiv (`fiksArkiv`)
Sender en NOARK 5-arkivmelding med dokumentene fra instansen til et arkivsystem gjennom KS Fiks når prosessen når oppgaven. Oppgaven venter deretter på svar fra arkivet, og prosessen går først videre når svaret har kommet. Du skal derfor ikke legge en tilbakemeldingsoppgave etter den. Prosessen går alltid videre når arkiveringen er avgjort, enten arkivet har bekreftet meldingen eller arkiveringen ikke kan lykkes. Hvis den ikke kan lykkes, går prosessen videre med `reject`, med mindre du har valgt en annen handling under `errorHandling` i `appsettings.json`. Derfor må du legge en eksklusiv gateway rett etter oppgaven, som skiller de to utfallene. Uten den starter ikke appen. All konfigurasjon av meldingen ligger i `appsettings.json`, ikke i prosessen. Oppgaven ligger i en egen NuGet-pakke, `Altinn.App.Clients.Fiks`, som du legger til i appen. Se [Slik setter du opp Fiks Arkiv]({{< relref "/altinn-studio/v9/receive-data/fiks-arkiv" >}}) for hele oppsettet.

Eksempel på Fiks Arkiv-systemoppgave:

{{< code-title >}}
App/config/process/process.bpmn
{{< /code-title >}}

```xml
<bpmn:serviceTask id="Task_FiksArkiv" name="Fiks Arkiv">
    <bpmn:extensionElements>
        <altinn:taskExtension>
            <altinn:taskType>fiksArkiv</altinn:taskType>
        </altinn:taskExtension>
    </bpmn:extensionElements>
    <bpmn:incoming>Flow_2</bpmn:incoming>
    <bpmn:outgoing>Flow_3</bpmn:outgoing>
</bpmn:serviceTask>
```

### Egendefinert systemoppgave

Trenger du arbeid plattformen ikke har en innebygd oppgave for, lager du en egen systemoppgave. Da velger du selv navnet på 
oppgavetypen. Det samme navnet må stå tre steder: i `Type`-egenskapen på C#-klassen, i `<altinn:taskType>` i prosessen, og 
som handling i tilgangsregelen. Klassenavnet har ingenting å si. Se 
[Lage en egendefinert systemoppgave]({{< relref "/altinn-studio/v9/develop-a-service/process/service-tasks/custom" >}}).

Eksempel på en egendefinert systemoppgave:

{{< code-title >}}
App/config/process/process.bpmn
{{< /code-title >}}

```xml
<bpmn:serviceTask id="ExampleServiceTask" name="Example service task">
    <bpmn:extensionElements>
        <altinn:taskExtension>
            <altinn:taskType>exampleServiceTask</altinn:taskType>
        </altinn:taskExtension>
    </bpmn:extensionElements>
    <bpmn:incoming>Flow_1yq6g64</bpmn:incoming>
    <bpmn:outgoing>Flow_1xowpt0</bpmn:outgoing>
</bpmn:serviceTask>
```