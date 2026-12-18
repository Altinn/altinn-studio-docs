---
title: Forhåndsutfylle data basert på spørringsparametere
linktitle: Spørringsparametere
description: Slik fyller du ut felt med verdier fra lenken brukeren åpner appen med.
tags: [Reviewed]
toc: false

---

Du kan fylle ut felt med verdier fra spørringsparametere i lenken til appen. Dette virker bare i stateless apper. Bruker du lenken i en annen app, får brukeren en feil.

## 1. Legg parameterne i prefill.json

Opprett filen `{stateless_datamodel}.prefill.json` i mappen `App/models`. Heter datamodellen `tax_return`, skal filen hete `tax_return.prefill.json`. Du kan også velge **Spørringsparameter** som kilde i Designer. Se [veiledningen for konfigurasjonsbasert oppsett]({{< relref "/altinn-studio/v9/develop-a-service/data/prefill/how-to/config" >}}).

I `QueryParameters` skriver du navnet på parameteren til venstre og feltet i datamodellen til høyre:

{{< code-title >}}
App/models/{stateless_datamodel}.prefill.json
{{< /code-title >}}

```json 
{
  "$schema": "https://altinncdn.no/schemas/json/prefill/prefill.schema.v1.json",
  "QueryParameters": {
    "jobTitle": "JobTitle"
  }
}
```

Her må datamodellen ha et felt som heter `JobTitle`. Da kan du fylle ut feltet med en lenke som denne:

https://ttd.apps.tt02.altinn.no/ttd/stateless-app/set-query-params?jobTitle=Developer

- Lenken må gå til stien `/{org}/{app}/set-query-params`, som i eksempelet.
- Appen bruker bare parametere som står i `prefill.json`, og hopper over resten. Har lenken ingen gyldige parametere, får brukeren en feil. Det skjer for eksempel med `set-query-params?somethingelse=designer`.

## 2. Ta med verdiene når brukeren starter en instans

Verdiene fyller bare ut skjemaet i den stateless delen av appen. Skal de følge med videre når brukeren starter en instans, må du sette opp det selv. Følg stegene i [Start instans fra et stateless skjema]({{< relref "/altinn-studio/v9/develop-a-service/reference/configuration/stateless#starte-instans-fra-et-stateless-skjema" >}}).

## 3. Kontroller verdiene (sterkt anbefalt)

Hvem som helst kan lage en lenke til appen, så du bør kontrollere verdiene før appen bruker dem. Lag en klasse som implementerer `IValidateQueryParamPrefill`, for eksempel i mappen `App/logic`. Nøklene i `prefill` er feltene i datamodellen, ikke navnene på parameterne. Returner `null` når verdiene er gyldige. Returnerer du en `ValidationIssue`, svarer appen med feilkoden 400 Bad Request og bruker ikke verdiene. Her er et enkelt eksempel:

{{< code-title >}}
App/logic/ValidateQueryParamPrefill.cs
{{< /code-title >}}

```c#
using System.Collections.Generic;
using System.Threading.Tasks;
using Altinn.App.Core.Features;
using Altinn.App.Core.Models.Validation;

namespace Altinn.App.AppLogic.DataProcessing
{
    public class ValidateQueryParamPrefill : IValidateQueryParamPrefill
    {
        public Task<ValidationIssue?> PrefillFromQueryParamsIsValid(Dictionary<string, string> prefill)
        {
            // For example, only "Developer", "Manager", or "Tester" are allowed for JobTitle
            if (prefill.TryGetValue("JobTitle", out var jobTitle))
            {
                var allowedJobTitles = new HashSet<string> { "Developer", "Manager", "Tester" };
                if (!allowedJobTitles.Contains(jobTitle))
                {
                    return Task.FromResult<ValidationIssue?>(
                        new ValidationIssue
                        {
                            Severity = ValidationIssueSeverity.Error,
                            Description = $"Invalid JobTitle '{jobTitle}'.",
                        }
                    );
                }
            }

            // No issues found
            return Task.FromResult<ValidationIssue?>(null);
        }
    }
}
```

Registrer klassen i `Program.cs`:

{{< code-title >}}
App/Program.cs
{{< /code-title >}}

```c#
using Altinn.App.AppLogic.DataProcessing;

// ...

void RegisterCustomAppServices(IServiceCollection services, IConfiguration config, IWebHostEnvironment env)
{
    services.AddTransient<IValidateQueryParamPrefill, ValidateQueryParamPrefill>();
}
```
