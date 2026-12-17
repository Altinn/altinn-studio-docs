---
title: Slette instanser og data automatisk når prosessen er avsluttet
linktitle: Automatisk sletting
description: Slik får du appen til å slette instansen eller enkelte datatyper når prosessen er avsluttet, og slik fjerner Altinn dataene etterpå.
toc: true
tags: [Reviewed]
weight: 70
---

Vil du begrense hva brukeren har tilgang til etter innsending, kan du la appen slette instansen eller dataene automatisk. Sletter appen hele instansen, har tjenesteeieren fremdeles tilgang i tråd med tjenestens autorisasjonsregler, helt til Altinn fjerner dataene fra databasen. Sletter appen bare en datatype, er dataene borte med en gang, også for tjenesteeieren.

Du konfigurerer automatisk sletting i `applicationmetadata.json` med flagget `"autoDeleteOnProcessEnd": true`. Hva flagget gjør, avhenger av om du setter det på instansen eller på en datatype.

| | Hele instansen | Én datatype |
|---|---|---|
| Hvor du slår det på | `"autoDeleteOnProcessEnd": true` på øverste nivå | `"autoDeleteOnProcessEnd": true` under `appLogic` for datatypen |
| Hva appen sletter | Instansen med alle dataelementer og hendelser | Dataelementene av denne datatypen. Instansen og andre data blir værende. |
| Brukeren | Ser ikke instansen i innboksen eller i lister. Rett etter slettingen har brukeren fortsatt tilgang, slik at appen kan vise kvitteringen | Får `404 - Not found` på dataelementene, også med direkte lenke |
| Tjenesteeieren | Har tilgang helt til Altinn fjerner instansen | Får `404 - Not found` på dataelementene |
| Når Altinn fjerner dataene | Tidligst sju dager etter slettingen og sju dager etter at tjenesteeieren har bekreftet mottak | Med en gang prosessen er avsluttet |

## Slik virker de to nivåene

**På instansen** (øverste nivå i `applicationmetadata.json`) markerer appen instansen som slettet når prosessen er avsluttet. Da skjer dette:

- Instansen forsvinner fra innboksen og fra lister i API-et. Brukeren kan ikke gjenopprette den.
- Rett etter slettingen har brukeren fortsatt tilgang til instansen og dataene, slik at appen kan vise kvitteringen.
- Kvitteringssiden viser en kort tekst om at innholdet ikke er tilgjengelig i Altinn etterpå, uten lenke til innboksen. Se [Tilpasse tekster for enkel kvittering]({{< relref "/altinn-studio/v9/develop-a-service/reference/configuration/process/customize" >}}#tilpasse-tekster-for-enkel-kvittering).
- Tjenesteeieren ser fortsatt instansen. Vil du bare finne slettede instanser når du søker i Storage, bruker du `status.isHardDeleted=true`.

**På en datatype** (`appLogic.autoDeleteOnProcessEnd`) sletter appen alle dataelementer av denne typen når prosessen er avsluttet. Da skjer dette:

- Brukeren får `404 - Not found` hvis de prøver å hente et slettet dataelement, også med direkte lenke.
- Brukeren ser ikke lenger dataelementet i instansen.
- Instansen er fortsatt synlig i innboksen, med mindre du også setter flagget på instansen.
- Tjenesteeieren kan heller ikke hente dataelementet.

{{% notice warning %}}
Trenger du dataene, må du hente eller levere dem før prosessen er avsluttet. Etterpå kan du ikke hente dem fra Altinn.
{{% /notice %}}

Skal instansen bli værende i innboksen mens brukeren mister tilgangen til enkelte data, setter du flagget bare på de datatypene du vil skjule.

{{% notice info %}}
Sletter du alle datatypene, også `ref-data-as-pdf` og vedlegg, har kvitteringssiden ingen vedlegg å vise.
{{% /notice %}}

## Når Altinn fjerner dataene

Dette gjelder når appen sletter hele instansen. Da markerer appen instansen som slettet, men dataene blir ikke fjernet fra databasen med en gang. Altinn fjerner instansen og dataelementene først når alle disse punktene er oppfylt:

- Tjenesteeieren har bekreftet at instansen er mottatt (*complete confirmation*). Se [Bekrefte at dataene er mottatt]({{< relref "/altinn-studio/v9/receive-data" >}}#bekrefte-mottak) for hvordan du bekrefter.
- Det har gått minst sju dager siden bekreftelsen.
- Det har gått minst sju dager siden appen markerte slettingen.

Bekreftelsen må komme fra tjenesteeieren som eier appen. Bekrefter du mottak med en gang prosessen er avsluttet, fjerner Altinn dataene natten etter at sju dager har gått. Bekrefter du etter 30 dager, fjerner Altinn dataene tidligst sju dager etter det.

Bekrefter tjenesteeieren aldri mottak, blir dataene liggende i databasen uten tidsgrense. Du bør derfor bekrefte mottak så snart du har hentet dataene.

Du kan også be appen bekrefte mottak selv når prosessen er avsluttet, med `"onProcessEnd": { "confirm": true }` i `applicationmetadata.json`. Da fjerner Altinn dataene sju dager etter at prosessen er avsluttet, enten du har hentet dem eller ikke.

## Slette instansen automatisk

{{% notice warning %}}
Ikke kombiner `autoDeleteOnProcessEnd` for hele appen med `preventInstanceDeletionForDays`. Da kan du ikke bygge appen. Se [ALTINNAPP0902]({{< relref "/altinn-studio/v9/develop-a-service/reference/analysis/rules/ALTINNAPP0902" >}}).
{{% /notice %}}

Appen sletter instansen på vegne av tjenesteeieren, så tjenesteeieren må ha handlingen `delete` i `App/config/authorization/policy.xml`. Mangler handlingen, kan du ikke bygge appen. Se [ALTINNAPP0800]({{< relref "/altinn-studio/v9/develop-a-service/reference/analysis/rules/ALTINNAPP0800" >}}).

Du kan slå på innstillingen i Altinn Studio. Gå til **Innstillinger**, velg **Oppsett** og slå på **Slett dataene etter at de er hentet ut**. Bryteren setter `autoDeleteOnProcessEnd` for hele instansen. Appen sletter instansen når prosessen er avsluttet, også hvis du ikke har hentet dataene ennå.

Slik slår du på sletting av hele instansen:

{{< code-title >}}
App/config/applicationmetadata.json
{{< /code-title >}}

```json {linenos=false,hl_lines=[48]}
{
  "id": "ttd/apps-test-prod",
  "org": "ttd",
  "title": {
    "nb": "apps-test-prod"
  },
  "dataTypes": [
    {
      "id": "default",
      "allowedContentTypes": [
        "application/xml"
      ],
      "appLogic": {
        "autoCreate": true,
        "classRef": "Altinn.App.Models.Skjema"
      },
      "taskIds": ["Task_1"],
      "maxCount": 1,
      "minCount": 1
    },
    {
      "id": "ref-data-as-pdf",
      "allowedContentTypes": [
        "application/pdf"
      ],
      "maxCount": 0,
      "minCount": 0
    },
    {
      "id": "6aa7d237-f20f-4d42-9361-0c84cf1a8ed0",
      "allowedContentTypes": [],
      "taskIds": ["Task_1"],
      "maxSize": 1,
      "maxCount": 3,
      "minCount": 1
    }
  ],
  "partyTypesAllowed": {
    "bankruptcyEstate": false,
    "organisation": false,
    "person": false,
    "subUnit": false
  },
  "created": "2020-06-04T12:11:36.9601284Z",
  "createdBy": "someone",
  "lastChanged": "2020-06-04T12:11:36.9601305Z",
  "lastChangedBy": "someone",
  "autoDeleteOnProcessEnd": true
}
```

## Slette data automatisk

Har datatypen `taskIds`, sletter appen dataene likevel når prosessen er avsluttet. `preventInstanceDeletionForDays` stopper heller ikke slettingen, fordi sperren bare gjelder instansen.

Slik slår du på sletting for enkelte datatyper:

{{< code-title >}}
App/config/applicationmetadata.json
{{< /code-title >}}

```json {linenos=false,hl_lines=[11, 32]}
"dataTypes":[
	{
		"id": "Skjema",
		"allowedContentTypes": [
			"application/xml"
		],
		"appLogic": {
			"autoCreate": true,
			"classRef": "Altinn.App.Models.skjema",
			"allowAnonymousOnStateless": false,
			"autoDeleteOnProcessEnd": true
		},
		"taskIds": ["Task_1"],
		"maxCount": 1,
		"minCount": 1
	},
	{
		"id": "ref-data-as-pdf",
		"allowedContentTypes": [
			"application/pdf"
		],
		"maxCount": 0,
		"minCount": 0
	},
	{
		"id": "vedleggA",
		"taskIds": ["Task_1"],
		"maxSize": 25,
		"maxCount": 1,
		"minCount": 1,
		"appLogic": {
			"autoDeleteOnProcessEnd": true
		}
  }
]
```