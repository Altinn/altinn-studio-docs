---
title: Utvidet filvalidering
description: Slik sjekker du innholdet i filer brukeren laster opp, før appen lagrer dem
toc: false
weight: 40
tags: [Reviewed]
---

{{% notice info %}}
Bruk versjon 9 eller nyere av Altinn.FileAnalyzers-pakken. Versjon 8 av pakken virker bare med v8-apper.
{{% /notice %}}


## Innledning

Som standard gjør appen bare enkle sjekker av en fil før den lagrer filen. Sjekkene kontrollerer at filen følger innstillingene for datatypen og opplastingskomponenten, altså at

- filutvidelsen er gyldig i henhold til de konfigurerte MIME-typene
- filstørrelsen er under den konfigurerte grensen
- antall opplastede filer er under den konfigurerte grensen

Med utvidet filvalidering kan du analysere innholdet i filene før appen lagrer dem, og gi brukeren en feilmelding hvis noe er galt. Som standard følger det med en MIME-typekontroller som skanner filen for å se om den er av den typen den hevder å være. Du kan lage og legge til egenutviklede valideringer for å validere ulike typer filer og metadata. Du kan for eksempel skrive en analyse som sjekker om en PNG-fil har en minimumsoppløsning før systemet godtar den, eller om en PDF-fil er av en bestemt versjon.

Altinn.App.Core NuGet-pakken definerer grensesnittene som kreves, i tillegg til å sikre at systemet kaller koden. Analyseimplementeringene er tilgjengelige som en separat [NuGet-pakke](https://www.nuget.org/packages/Altinn.FileAnalyzers) som du kan importere i appen din. Slik blir kjernen i appen så liten som mulig, og du kan ta i bruk nye analyser uten å oppgradere appen.


## Konfigurer og aktiver standard MIME-type-validering i appen din

1. **Legg til en referanse til [Altinn.FileAnalyzers NuGet-pakken](https://www.nuget.org/packages/Altinn.FileAnalyzers)**
   Åpne kommandolinjen til applikasjonsrepoet og naviger til mappen App der App.csproj-filen er plassert. Kjør følgende kommando:
   ```shell
   dotnet add package Altinn.FileAnalyzers
   ```
   Så lenge versjon 9 bare finnes som forhåndsversjon, legger du til `--prerelease` på slutten av kommandoen.
2. **Registrer tjenesten for MIME-type-valideringen slik at den blir tilgjengelig**

   {{< code-title >}}
   App/Program.cs
   {{< /code-title >}}

   ```csharp
   services.AddMimeTypeValidation();
   ```
3. **Konfigurer validatoren for den datatypen den skal brukes for**
   Konfigurer validatoren per datatype. Den kjører bare mot den konfigurerte datatypen. Eksempelet nedenfor konfigurerer MIME-type-analysen og den tilhørende valideringskomponenten.

   {{< code-title >}}
   App/config/applicationmetadata.json
   {{< /code-title >}}

   ```json
      {
         "id": "08112113-cc3a-4d35-a8d2-bfba53a1ddfd",
         "allowedContentTypes": ["image/jpeg", "application/pdf"],
         "taskIds": ["Task_1"],
         "maxSize": 25,
         "maxCount": 1,
         "minCount": 1,
         "enabledFileAnalysers": [ "mimeTypeAnalyser" ],
         "enabledFileValidators": [ "mimeTypeValidator" ]
      }
   ```

## Skriv din egen analyse

Hvis du vil skrive din egen validator, må du implementere to grensesnitt: `IFileAnalyzer` og `IFileValidator`. `IFileAnalyzer` analyserer filen for eventuelle metadata du vil validere på og returnerer disse i en `FileAnalysisResult`. Systemet sender deretter resultatet til valideringslogikken. Resultatet inneholder noen navngitte egenskaper som filnavn, MIME-type og ID-en til analysatoren som opprettet resultatet. Du sender eventuelle tilleggsmetadata som nøkkel/verdi-par i Metadata-propertyen. Denne separasjonen gjør det mulig å gjenbruke analysatoren for å ekstrahere metadata om filen for andre formål.

1. **Implementer grensesnittet `IFileAnalyzer`**
   Grensesnittet har en egenskap `Id` og en metode `Analyze` som du må implementere.
    `Id`-egenskapen skal være unik og brukes når du konfigurerer analysatoren i filen `applicationmetadata.json`. Dette er hvordan implementasjonen din blir valgt når appen bestemmer hvilken analyse som skal kjøres for en gitt datatype.
    Eksempel fra standardimplementeringen av MIME-type-analysatoren:
    ```csharp
    public string Id { get; private set; } = "mimeTypeAnalyser";
    ```
    Metoden `Analyze` får bytestrømmen som representerer filen og et filnavn hvis tilgjengelig (vanligvis er det tilgjengelig). Strømmen er allerede satt til posisjon 0 og kan leses direkte.
    Eksempelet bygger på MIME-type-analysatoren som følger med pakken:
    ```csharp
      public Task<FileAnalysisResult> Analyze(Stream stream, string? filename = null)
        {
            var results = _inspector.Inspect(stream);

            var match = results.OrderByDescending(match => match.Points).FirstOrDefault(match => match.Percentage == 1);

            // Du oppgir ID-en til analysatoren i resultatet for å kunne skille mellom resultater fra forskjellige analysatorer.
            var fileAnalysisResult = new FileAnalysisResult(Id);
            // Sett filnavnet også når analysen ikke finner filtypen, slik at feilmeldingen kan vise det.
            fileAnalysisResult.Filename = filename;
            if (match != null)
            {
                fileAnalysisResult.Extensions = match.Definition.File.Extensions.ToList();
                fileAnalysisResult.MimeType = match.Definition.File.MimeType;
                fileAnalysisResult.Metadata.Add("key", "value"); //Dette viser bare hvordan du legger til egendefinerte metadata.
            }

            return Task.FromResult(fileAnalysisResult);
        }
      ```
2. **Implementer grensesnittet `IFileValidator`**
   Basert på analyseresultatet kan du skrive valideringslogikken. Valideringen er tett knyttet til metadataegenskapene du vil validere mot, noe som betyr at du må vite nøkkelen og typen verdier du kan forvente.
   Grensesnittet har en egenskap `Id` og en metode `Validate` som du må implementere.
   `Id`-egenskapen skal være unik og brukes når du konfigurerer analysatoren i filen `applicationmetadata.json`. Dette er hvordan implementasjonen din blir valgt når appen bestemmer hvilken validering som skal kjøres for en gitt datatype.
   Eksempel fra standardimplementeringen av MIME-type-validatoren:
   ```csharp
   public string Id { get; private set; } = "mimeTypeValidator";
   ```
   Metoden `Validate` får datatypen den kjører for, og resultatene fra analysen. Den returnerer om valideringen gikk bra, og en liste med feil hvis den ikke gjorde det.

   Eksempelet under bygger på MIME-type-validatoren. Det avviser filen hvis innholdet ikke er av en av filtypene som er tillatt for datatypen, med mindre `application/octet-stream` står blant de tillatte filtypene. Feilmeldingen er en tekstnøkkel i tekstressursene, og filnavnet sendes med som parameter. Se [Tekster og flere språk]({{< relref "/altinn-studio/v9/develop-a-service/data/validation/csharp" >}}#tekster-og-flere-språk).
   ```csharp
   public Task<(bool Success, IEnumerable<ValidationIssue> Errors)> Validate(
       DataType dataType,
       IEnumerable<FileAnalysisResult> fileAnalysisResults)
   {
       List<ValidationIssue> errors = [];

       var fileMimeTypeResult = fileAnalysisResults.FirstOrDefault(x => x.MimeType is not null);
       var filename = fileAnalysisResults.FirstOrDefault(x => x.Filename is not null)?.Filename ?? "";

       // Sjekk om filtypen er tillatt for datatypen.
       // Står application/octet-stream i allowedContentTypes, godtar validatoren alle filtyper,
       // på samme måte som MIME-type-validatoren i pakken.
       if (!dataType.AllowedContentTypes.Contains(fileMimeTypeResult?.MimeType, StringComparer.InvariantCultureIgnoreCase)
           && !dataType.AllowedContentTypes.Contains("application/octet-stream"))
       {
           errors.Add(new ValidationIssue
           {
               Code = ValidationIssueCodes.DataElementCodes.ContentTypeNotAllowed,
               Severity = ValidationIssueSeverity.Error,
               CustomTextKey = "validering.fil.feil-filtype",
               CustomTextParameters = new() { ["filnavn"] = filename },
           });

           return Task.FromResult<(bool, IEnumerable<ValidationIssue>)>((false, errors));
       }

       return Task.FromResult<(bool, IEnumerable<ValidationIssue>)>((true, errors));
   }
   ```
3. **Registrer implementasjonen i appens DI-kontainer**
   Når koden din er på plass, må du registrere implementasjonen for at koden skal kjøre når brukeren laster opp filer.

   {{< code-title >}}
   App/Program.cs
   {{< /code-title >}}

   ```csharp
    services.AddTransient<IFileAnalyzer, YourAnalyzerImplementation>();
    services.AddTransient<IFileValidator, YourValidatorImplementation>();
   ```
4. **Konfigurer analysen og validatoren**
   Når du har implementert analysatoren og valideringslogikken, må du konfigurere dem i filen _applicationmetadata.json_. I konfigurasjonen av datatypen må du legge til analysatoren og valideringskomponenten med riktig ID.

   {{< code-title >}}
   App/config/applicationmetadata.json
   {{< /code-title >}}

   ```json
       {
      "id": "08112113-cc3a-4d35-a8d2-bfba53a1ddfd",
      "allowedContentTypes": [
        "image/jpeg", "application/pdf"
      ],
      "taskIds": ["Task_1"],
      "maxSize": 25,
      "maxCount": 1,
      "minCount": 1,
      "enabledFileAnalysers": [ "mimeTypeAnalyser" ],
      "enabledFileValidators": [ "mimeTypeValidator" ]
    }
    ```
