---
hidden: true
tags: [Reviewed]
---

> Her ser du hvordan du setter opp en betalingsoppgave i prosessen. Det krever endringer i flere konfigurasjonsfiler.
> Hvis du bruker Altinn Studio Designer, setter Altinn Studio opp alt dette automatisk når du legger til betalingsoppgaven i prosessen.

### Opprette to datatyper for å lagre betalingsinformasjon

Betalingssteget bruker den første datatypen for å lagre informasjon og status om betalingen. Legg den i `dataTypes`-arrayen i `App/config/applicationmetadata.json`. 

{{< code-title >}}
App/config/applicationmetadata.json
{{< /code-title >}}

```json
{
    "id": "paymentInformation",
    "allowedContentTypes": [
      "application/json"
    ],
    "allowedContributors": [
      "app:owned"
    ],
    "maxCount": 1,
    "minCount": 0
}
```

Systemet bruker den andre datatypen for å lagre PDF-kvittering for betalingen. Legg den inn på samme sted.

{{< code-title >}}
App/config/applicationmetadata.json
{{< /code-title >}}

```json
{
    "id": "paymentReceiptPdf",
    "allowedContentTypes": [
        "application/pdf"
    ],
    "allowedContributors": [
      "app:owned"
    ],
    "maxCount": 1,
    "minCount": 0
}
```

Sett `allowedContributors` til `"app:owned"`. Da kan bare appen selv endre dataene, ikke andre gjennom API-et til appen.

Du kan bruke andre ID-er, men de må være de samme som ID-ene du legger inn i `paymentDataType` og `paymentReceiptPdfDataType` i prosessteget, som vist i punktet under.

### Utvide prosessen med en betalingsoppgave

Du må legge til et prosessteg og en gateway i `App/config/process/process.bpmn`, som i eksemplet nedenfor.

Betalingssteget bruker tre handlinger. Bruker appen Altinn-brukergrensesnittet, sender appen dem for deg. Bruker du bare API-et, sender du `pay` til `/actions`-endepunktet, og `confirm` og `reject` til `process/next`-endepunktet med handlingen i `action`.
- `pay`: Starter betalingen, vanligvis med et API-kall til betalingsbehandleren. Appen lagrer informasjon om betalingen og statusen i JSON-datatypen du angir i betalingssteget.
- `confirm`: Flytter prosessen videre til neste steg når betalingen er fullført.
- `reject`: Ser brukeren noe feil i bestillingen, kan de klikke **Tilbake** i betalingssteget. Da avbryter appen betalingen og sletter informasjonen om den. En gateway bestemmer hvilket steg prosessen går til etterpå, som i eksempelet under.

{{< code-title >}}
App/config/process/process.bpmn
{{< /code-title >}}

```xml
    <bpmn:startEvent id="StartEvent_1">
      <bpmn:outgoing>Flow_start_t1</bpmn:outgoing>
    </bpmn:startEvent>

    <bpmn:sequenceFlow id="Flow_start_t1" sourceRef="StartEvent_1" targetRef="Task_1" />

    <bpmn:task id="Task_1" name="Utfylling">
      <bpmn:incoming>Flow_start_t1</bpmn:incoming>
      <bpmn:incoming>Flow_g1_t1</bpmn:incoming>
      <bpmn:outgoing>Flow_t1_t2</bpmn:outgoing>
      <bpmn:extensionElements>
        <altinn:taskExtension>
          <altinn:taskType>data</altinn:taskType>
        </altinn:taskExtension>
      </bpmn:extensionElements>
    </bpmn:task>

    <bpmn:sequenceFlow id="Flow_t1_t2" sourceRef="Task_1" targetRef="Task_2" />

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

    <bpmn:sequenceFlow id="Flow_t2_g1" sourceRef="Task_2" targetRef="Gateway_1" />

    <bpmn:exclusiveGateway id="Gateway_1">
      <bpmn:incoming>Flow_t2_g1</bpmn:incoming>
      <bpmn:outgoing>Flow_g1_t1</bpmn:outgoing>
      <bpmn:outgoing>Flow_g1_end</bpmn:outgoing>
    </bpmn:exclusiveGateway>

    <bpmn:sequenceFlow id="Flow_g1_t1" sourceRef="Gateway_1" targetRef="Task_1">
      <bpmn:conditionExpression>["equals", ["gatewayAction"], "reject"]</bpmn:conditionExpression>
    </bpmn:sequenceFlow>
    <bpmn:sequenceFlow id="Flow_g1_end" sourceRef="Gateway_1" targetRef="EndEvent_1">
      <bpmn:conditionExpression>["equals", ["gatewayAction"], "confirm"]</bpmn:conditionExpression>
    </bpmn:sequenceFlow>

    <bpmn:endEvent id="EndEvent_1">
      <bpmn:incoming>Flow_g1_end</bpmn:incoming>
    </bpmn:endEvent>
```
Verdien i `<altinn:paymentDataType>` må være den samme som ID-en til datatypen fra forrige steg. Det samme gjelder datatypen for betalingskvitteringen.

### Legge til sider for betalingssteget

- Legg til en mappe under `App/ui` med samme navn som ID-en til betalingsoppgaven. I eksempelet over er ID-en `Task_2`, så mappen må hete `Task_2`.
- Legg til `Settings.json` i mappen. Sett `defaultDataType` til datamodellen som betalingssteget skal bruke:

  {{< code-title >}}
  App/ui/Task_2/Settings.json
  {{< /code-title >}}

  ```json
  {
    "$schema": "https://altinn.studio/designer/app-dist/{{< app-dist-version-v9 >}}/schemas/json/layout/layoutSettings.schema.v1.json",
    "defaultDataType": "model",
    "pages": {
      "order": ["payment"]
    }
  }
  ```

- Opprett mappen `App/ui/Task_2/layouts`, og legg til layoutfilen `payment.json` med dette innholdet:

  {{< code-title >}}
  App/ui/Task_2/layouts/payment.json
  {{< /code-title >}}

  ```json
  {
    "$schema": "https://altinn.studio/designer/app-dist/{{< app-dist-version-v9 >}}/schemas/json/layout/layout.schema.v1.json",
    "data": {
      "layout": [
        {
          "id": "payment-test-component",
          "type": "Payment",
          "textResourceBindings": {
            "title": "Oppsummering"
          }
        }
      ]
    }
  }
  ```

  Uten denne filen viser betalingssteget bare en hvit side.
