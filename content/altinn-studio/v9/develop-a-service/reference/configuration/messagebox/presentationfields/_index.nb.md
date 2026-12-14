---
title: Presentasjonsfelter
linktitle: Presentasjonsfelter
description: Slik viser du verdier fra skjemadataene i tittelen på dialogen i innboksen
weight: 200
tags: [Reviewed]
---

Har en bruker flere instanser av samme app, kan det være vanskelig å skille dem fra hverandre i innboksen. Med presentasjonsfelter kan du legge verdier fra skjemadataene til i tittelen, for eksempel navnet på en ansatt eller et årstall.

Appen henter verdiene fra skjemadataene og lagrer dem som presentasjonstekster på instansen. Den oppdaterer tekstene hver gang den lagrer skjemadataene. Dialogporten legger tekstene til etter tittelen på dialogen i innboksen.

## Konfigurasjon

Du setter opp presentasjonsfelter i listen `presentationFields` i `App/config/applicationmetadata.json`. Hvert felt har disse egenskapene:

| Navn | Beskrivelse |
| --- | --- |
| `id` | Navnet på presentasjonsteksten på instansen. Du kan bare bruke hver ID én gang per datatype. Bruker to datatyper samme ID, deler de én presentasjonstekst, og du kan ikke styre hvilken av verdiene som vises. Skal begge verdiene vises, gir du feltene ulike ID-er. Se [ALTINNAPP0900]({{< relref "/altinn-studio/v9/develop-a-service/reference/analysis/rules/ALTINNAPP0900" >}}). |
| `path` | Stien til feltet i datamodellen. Den har samme format som `dataModelBindings` på en komponent. |
| `dataTypeId` | ID-en til datatypen som verdien skal hentes fra, slik den står i `dataTypes`. |

Slik ser det ut med to presentasjonsfelter:

{{< code-title >}}
App/config/applicationmetadata.json
{{< /code-title >}}

```json
"presentationFields": [
  {
    "id": "Ansettelse",
    "path": "Arbeidsforhold.AnsattAar",
    "dataTypeId": "model"
  },
  {
    "id": "Navn",
    "path": "Arbeidstaker.Navn",
    "dataTypeId": "model"
  }
]
```

## Resultat

I innboksen ser brukeren tittelen på appen, og deretter presentasjonstekstene i en liste skilt med komma. Tomme verdier blir ikke vist. Blir tittelen for lang, kutter Dialogporten den.

Bildet under er fra den gamle meldingsboksen i Altinn 2, men viser hvordan tekstene havner i tittelen.

![Instanser med presentasjonsfelter i den gamle meldingsboksen](./presentationtexts-msgbox.png "Instanser med presentasjonsfelter i den gamle meldingsboksen i Altinn 2")
