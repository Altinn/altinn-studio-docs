---
title: "Systembruker – endringer for systemleverandører og virksomheter"
description: "Hva den utvidede systembrukermodellen betyr for systemleverandører og virksomhetene som godkjenner og forvalter systembrukere. Eksisterende integrasjoner virker som før."
type: systemuser-discussion
arialabel: "Endringer i systembruker for systemleverandører og virksomheter"
hidden: true
outputs: [HTML]
build:
  list: never
  render: always
---
# Systembruker

## Hva endrer seg for systemleverandører og virksomheter?

Oppdatert 11. desember 2026

**Det du har laget i dag, virker som før.** Endringene gir nye muligheter som du kan ta i bruk når du vil.

Funksjonaliteten er under utvikling og er ikke tilgjengelig ennå. Vi sender endringene på høring og vil gjerne ha innspill. Navnet på `clientAccessSets` kan endre seg før lansering.

---
## Hvorfor endrer vi systembruker nå?

Systembruker er ganske nytt, og vi endrer det allerede. Det har tre grunner:

- **Vi lytter til tilbakemeldingene.** Vi utvikler systembruker stegvis og vil gi dere fordelene så fort som mulig.
- **Systembruker kom før mye av tilgangsstyringen var på plass.** Nå flytter vi systembruker over på den vanlige funksjonaliteten i Altinn.
- **Det gir et bedre utgangspunkt for veien videre.**

Det du har laget i dag, virker som før. Du tar i bruk det nye når du er klar.

---
## Det viktigste

- **Ingen endring for eksisterende integrasjoner.** Versjon 1 av API-et og dagens systembrukere virker uendret. De nye feltene kommer i versjon 2.
- **Du velger hvem som bestemmer fullmaktene.** Versjon 2 krever flagget `vendorLocked`. Med `false` kan virksomheten justere fullmaktene etter at den har godkjent. Versjon 1 gir alltid `true`, som i dag.
- **Én systembruker for alle kundetyper.** Med fullmaktssett kan ett selskap bruke samme systembruker for regnskapsfører-, revisor- og uregistrerte kunder. Du trenger ikke vite kundeforholdet for å hente token.
- **Én systembruker for egen virksomhet og klienter.** Du trenger ikke lenger velge mellom systembruker for eget system og for klientsystem.
- **Enkeltrettigheter også for klienter.** I dag kan du bare be om tilgangspakker for klientsystem.
- **Forespørselen bestemmer rettighetene.** I versjon 2 trenger du ikke registrere hver rettighet på systemet først.
- **Du kan legge til, endre og slette fullmaktssett og be om flere fullmakter.** Du slipper å opprette en ny systembruker når det for eksempel kommer nye tilgangspakker. For egen virksomhet kan du be kunden om flere fullmakter med en forespørsel.
- **Et API for klienter og fullmaktssett, som forslag.** Systemet ditt kan gi systembrukeren et sett fra mange klienter i ett kall, og se hva som mangler for hver klient.
- **Tomme lister for egen virksomhet er lov.** Forespørselen må da ha fullmaktssett eller `vendorLocked: false`. Kunden trenger bare å være tilgangsstyrer for å godkjenne.

---
## Det du har laget i dag, virker som før

| Det du bruker i dag | Etter endringen |
|---|---|
| Forespørsel om systembruker for eget system med `rights` og `accessPackages` | Virker som før i versjon 1. De nye feltene finnes bare i versjon 2. |
| Forespørsel om systembruker for klientsystem (`/request/vendor/agent`) | Virker som før. Systembrukeren får `vendorLocked: true` og ett fullmaktssett med id-en `standard` og navnet «Standard», med pakkene i `accessPackages`. Vi stenger ikke ruten før du kan gjøre det samme med `clientAccessSets` i versjon 2, og vi varsler før vi stenger den. |
| Endringsforespørsel (`/changerequest/vendor`) | Virker som før når leverandøren bestemmer. Den virker ikke på fullmaktssett. Når virksomheten bestemmer, gir den 400. |
| Klientdelegerings-API-et i Authentication (`/authentication/api/v1/enduser/systemuser/clients`) | Virker som før for systembrukere med ett fullmaktssett, også dem kundene dine allerede har godkjent. For en systembruker med flere sett gir det 400 og viser til det nye API-et (se «Forbedring 8»). |
| Klientdelegerings-API-et i Access Management (`/accessmanagement/api/v2/enduser/clientdelegations`) | Lesing virker som før. Når leverandøren bestemmer, gir kall som gir eller fjerner fullmakter 400 og viser til det nye API-et. Det gjelder også systembrukerne kundene dine allerede har godkjent. |
| Systembrukere kundene dine allerede har godkjent | Beholder fullmaktene og oppførselen sin, og får `vendorLocked: true`. Ingen systembruker går over til «Virksomheten bestemmer» av seg selv. Pakkelisten på en klientsystembruker blir et fullmaktssett med id-en `standard` og navnet «Standard». Klientene som har gitt alle pakkene, står som komplette, og ingen fullmakter endres. |
| Klienter som er knyttet til systembrukerne dine | Blir der de er. Altinn flytter dem ikke automatisk. |
| Brukerstyrt opprettelse fra systemer i systemregisteret | Virker som før, med rettighetene som er registrert på systemet. |

Systembrukere du ber om i versjon 1, får alltid `vendorLocked: true`. Det gir samme oppførsel som i dag.

---
## Forbedring 1: Kunden kan styre fullmaktene selv

Det nye flagget `vendorLocked` bestemmer hvem som forvalter fullmaktene etter at kunden har godkjent. Flagget er påkrevd i versjon 2, så du må velge for hver forespørsel. Vi kaller de to måtene «Leverandøren bestemmer» og «Virksomheten bestemmer».

Når virksomheten bestemmer, blir systembrukeren likere vanlige brukere. Virksomheten gir og fjerner fullmakter i Tilgangsstyring, slik de gjør for personer og virksomheter.

| | Leverandøren bestemmer | Virksomheten bestemmer |
|---|---|---|
| `vendorLocked` | `true`, som i dag | `false` |
| Listene for egen virksomhet | Bindende | Ikke lov. Systembrukeren starter uten fullmakter |
| Fullmaktssett for klienter | Bindende | Ikke lov. Virksomheten velger hva hver klient gir |
| Hvem endrer fullmaktene etterpå | Du, med endringsforespørsel eller endepunktet for fullmaktssett | Kunden selv, i Tilgangsstyring |
| Kan kunden fjerne én fullmakt | Nei, bare slette hele systembrukeren | Ja |
| Kan kunden legge til fullmakter | Nei | Ja, men bare det de selv har lov til å gi |
| Kan du be om flere fullmakter for egen virksomhet | Ja, med en endringsforespørsel | Ja, med en forespørsel om fullmakt |

Du kan fjerne låsen etter at systembrukeren er opprettet, altså gå fra `vendorLocked: true` til `false`. Virksomheten trenger ikke godkjenne det. Bare du som leverandør kan fjerne låsen. Virksomheten kan ikke fjerne den selv, med mindre den selv er leverandør av systemet. Altinn sletter da fullmaktssettene, men klientene beholder det de har gitt systembrukeren, og virksomheten kan endre det fritt. Du fjerner låsen med et eget endepunkt. Altinn logger at du har gjort det, og tilgangsstyreren hos virksomheten får et varsel. Du kan ikke låse en systembruker som har vært åpen. En endringsforespørsel som venter når du fjerner låsen, blir ugyldig, og kunden kan ikke godkjenne den. Låsen hører til hver systembruker, så samme system kan ha systembrukere med `vendorLocked: true` og systembrukere med `vendorLocked: false`. Flagget gjelder bare forespørsler du sender selv. Forespørsler til versjon 1 får alltid `true`.

Fullmaktssett forklarer vi på de neste lysbildene.

---
## Forbedring 2: Én systembruker for alle kundetyper

**I dag** har hver systembruker ett fast sett tilgangspakker. Et regnskapsselskap trenger derfor én systembruker per kundetype. Du må vite kundeforholdet til klienten for å velge riktig systembruker før du henter token.

**Etter endringen** holder det med én systembruker. Du beskriver hva som er gyldig for hver kundetype, og henter token på samme måte for alle klienter.

| Kundetype | Slik oppstår kundeforholdet | Selskapet får |
|---|---|---|
| Registrert regnskapsfører | Klienten melder inn selskapet i Samordnet registermelding. Enhetsregisteret får rollen REGN. | Regnskapsførerpakkene, automatisk |
| Registrert revisor | Klienten melder inn selskapet i Samordnet registermelding. Enhetsregisteret får rollen REVI. | Revisorpakkene, automatisk |
| Uregistrert kunde | Klienten delegerer direkte i Altinn. | Det klienten gir, typisk A-ordningen |

---
## Slik virker fullmaktssett

Et **fullmaktssett** er tilgangspakker og enkeltrettigheter som hører sammen. Du lager ett sett for hver måte en klient kan gi fullmakt på.

**Det betyr for deg som bruker API-et:**

- Du sender fullmaktssettene i `clientAccessSets` i forespørselen. Hvert sett har en id du velger selv, og id-en er nøkkelen til settet.
- Rekkefølgen på settene betyr ingenting. Klientadministrasjon sorterer radene alfabetisk etter navnet på brukerens språk, og **Alle fullmakter** står alltid sist.
- Du kan legge til, endre og slette sett etter at kunden har godkjent forespørselen. Fullmaktene klientene har gitt, blir stående (se «Forbedring 6»).
- Altinn lagrer ikke hvilket sett en klient er knyttet til. Altinn ser på fullmaktene systembrukeren har fra klienten, og regner ut hvilke sett som er komplette.
- Du henter token på samme måte for alle klienter.
- Settene trenger ikke dekke de samme tjenestene. Du kan for eksempel bruke ett sett per produkt eller modul du har solgt til kundene. Da må systemet ditt vite hvilke sett systembrukeren har fra klienten.
- Fortell oss gjerne hvordan du vil bruke settene: for ulike kundetyper, for ulike produkter, eller begge deler.

**Det skjer når virksomheten legger til en klient:**

- Når leverandøren bestemmer, må klienten ha gitt alt i minst ett sett. Ellers kan ikke virksomheten legge til klienten, og flaten viser hva som mangler.
- På **Brukere** er systembrukeren én rad. I Klientadministrasjon står hvert sett som en egen rad under systembrukeren, for eksempel «Registrert regnskapsfører» under «Personalportalen». Det er fortsatt én systembruker og ett token.
- Virksomheten åpner raden og knytter klienter til settet, én og én eller med **Legg til alle**. En klient kan være knyttet til flere sett.
- Fullmaktssett krever `vendorLocked: true`. Når virksomheten bestemmer, finnes det ingen sett, og virksomheten velger blant det klienten har gitt.

---
## Forbedring 3: Én systembruker for egen virksomhet og klienter

**I dag** må du velge type når du ber om systembruker. Et regnskapssystem som både leverer for regnskapsbyrået selv og for kundene deres, trenger to systembrukere.

**Etter endringen** finnes det ingen typer systembrukere, bare om leverandøren eller virksomheten bestemmer fullmaktene. Alle systembrukere kan få fullmakter fra klienter.

Én forespørsel til versjon 2 kan inneholde begge deler:

| Felt | Gjelder | Status |
|---|---|---|
| `accessPackages` | Tilgangspakker for egen virksomhet | Finnes i dag |
| `rights` | Enkeltrettigheter for egen virksomhet | Finnes i dag |
| `clientAccessSets` | Fullmaktssett for klienter, med id som nøkkel. Rekkefølgen betyr ingenting | Nytt, foreløpig navn |
| `vendorLocked` | Hvem som bestemmer fullmaktene etter godkjenning | Nytt, påkrevd |
| `name` i hvert fullmaktssett | Navnet virksomheten ser, på bokmål, nynorsk og engelsk. Alle tre er påkrevd | Nytt, påkrevd |

Kunden godkjenner én systembruker. Fullmaktene for egen virksomhet får systembrukeren når kunden godkjenner. Fullmaktene for klienter får den når virksomheten knytter klienter til systembrukeren.

---
## Forbedring 4: Enkeltrettigheter også for klienter

**I dag** kan systembruker for klientsystem bare få tilgangspakker. Har kunden din fått en enkelttjeneste fra klienten sin, kan de ikke gi den videre til systemet ditt.

**Etter endringen** kan et fullmaktssett inneholde enkeltrettigheter. Virksomheten kan da klientdelegere enkelttjenester til systembrukeren, sammen med tilgangspakkene i settet.

Tre regler gjelder:

- Virksomheten kan bare gi videre enkelttjenester den har fått som enkelttjeneste fra klienten. Tjenester den har fått gjennom en tilgangspakke, kan den ikke gi videre én og én.
- Altinn sammenligner tilgangspakkene i settet med pakkene klienten har gitt byrået, ikke tjenestene pakkene gir tilgang til. Skal en annen pakke også godtas, legger du til et eget sett med den pakken.
- Du oppgir ikke `action` i fullmaktssett i første versjon. Sender du `action`, svarer Altinn 400. Trenger du finere styring, bruker du tilgangspakker.
- Utelater du `clientAccessSets` eller sender `null`, har systembrukeren ingen fullmaktssett. Et tomt objekt, et sett uten tilganger, et sett som mangler navn på bokmål, nynorsk eller engelsk, samme tilgangspakke to ganger i ett sett og to sett med samme navn eller samme innhold gir 400.
- Systembrukeren får de samme handlingene, for eksempel lese og skrive, som klienten har gitt virksomheten.

---
## Forbedring 5: Forespørselen bestemmer rettighetene

**I dag** avviser Altinn en forespørsel som inneholder rettigheter du ikke har registrert på systemet i systemregisteret. Vil du be om en ny rettighet, må du først oppdatere systemet.

**Etter endringen** er det listene og fullmaktssettene i forespørselen som bestemmer rettighetene i versjon 2. Systemregisteret verken fyller ut, erstatter eller begrenser dem. Versjon 1 virker som før.

Det betyr at du kan

- be om ulike rettigheter for ulike kunder av samme system
- be om bare det kunden faktisk trenger, i stedet for alt systemet kan gjøre
- legge til en ny tjeneste uten å oppdatere systemregisteret først

Altinn kontrollerer fortsatt at rettighetene finnes, at det går an å delegere dem, og at kunden har myndighet til å gi dem.

**Systemregisteret består.** Du må fortsatt registrere systemet. Det er bare rettighetene som er frikoblet fra registeret. Listene over rettigheter på systemet gjelder bare i versjon 1, og når brukeren selv oppretter en systembruker fra et system i registeret.

---
## Forbedring 6: Du kan legge til, endre og slette fullmaktssett

**I dag** kan du ikke endre en systembruker for klientforhold. Du må slette den og opprette den på nytt.

**Etter endringen** kan du legge til, endre og slette fullmaktssett på en systembruker, for eksempel når det kommer nye tilgangspakker. Foreløpig forslag til adresse for å legge til et sett:

```http
POST /authentication/api/v2/systemuser/vendor/{systemUserId}/clientaccesssets
```

Foreløpig forslag til adresser for å endre og slette et sett:

```http
PUT /authentication/api/v2/systemuser/vendor/{systemUserId}/clientaccesssets/{setId}
DELETE /authentication/api/v2/systemuser/vendor/{systemUserId}/clientaccesssets/{setId}
```

- **Legger du til en fullmakt i et sett, mangler klientene den.** Altinn gir ingen fullmakt av seg selv. Klientene står som ufullstendige i raden til byrået legger dem til i settet på nytt.
- **Fjerner du en fullmakt fra et sett, eller sletter settet, blir fullmaktene stående.** Byrået ser dem i raden **Alle fullmakter** under systembrukeren i Klientadministrasjon. Det som ikke lenger er i noe sett, kan byrået slette der (se «Scenario: fullmakter som ikke er i noe alternativ»).
- **Du kan endre navnet på et sett.** Send samme id med de samme tilgangene og det nye navnet. Altinn endrer navnet og svarer 200.
- **Hvert sett har et versjonsnummer.** Det øker hver gang du endrer navnet eller innholdet. Du kan sende versjonen i headeren `If-Match` på `PUT` og `DELETE`. Er settet endret siden du leste det, svarer Altinn 412 og endrer ingenting. `If-Match` er valgfri.
- **Du kan trygt sende samme kall på nytt.** Sender du en id som finnes fra før, med likt innhold, svarer Altinn 200 og endrer ingenting. Er tilgangene ulike, svarer `POST` 409. Vil du endre tilgangene, bruker du `PUT`.
- **Et nytt sett kan ikke ha samme navn eller samme innhold som et sett du har fra før.** Da svarer Altinn 409. Det gjelder også når du endrer navnet.
- **Det nye settet blir en ny rad under systembrukeren i Klientadministrasjon.**
- **Det er ingen grense for hvor mange sett du kan legge til.** Men hvert sett er en rad i Klientadministrasjon hos byrået, og mange rader gjør listen tung å bruke. Legg derfor bare til et nytt sett når du må.
- **Kunden trenger ikke godkjenne et nytt, endret eller slettet sett.** Et sett gir ingen fullmakt før virksomheten knytter klienter til det, og en endring gir eller fjerner ingen fullmakt (vedtatt 24. november og 3. desember 2026).
- **Vil du at byrået skal slutte å bruke et sett, sletter du det.** Klientene beholder fullmaktene, og byrået ser dem i raden **Alle fullmakter**, der de kan slettes.
- **Du kan ikke si at et nytt sett erstatter et gammelt.** Altinn har ingen kobling mellom settene, så bare navnene kan vise byrået hvilket sett som er det nye.
- **Altinn knytter ingen klienter til det nye settet.** Virksomheten åpner raden og legger klientene til, én og én eller med **Legg til alle**.
- **Klientene i de gamle settene beholder det de har.** Altinn verken gir eller fjerner fullmakter. Virksomheten kan selv fjerne klienter fra et gammelt sett.
- **Byrået får ikke varsel om nye, endrede eller slettede sett i første versjon.** Byrået ser endringene i radene under systembrukeren i Klientadministrasjon.
- **Endepunktet gjelder bare når leverandøren bestemmer.** Med `vendorLocked: false` gir det valideringsfeil. Endringsforespørselen virker heller ikke på fullmaktssett. Når virksomheten bestemmer og systemet trenger nye fullmakter for klienter, må du selv gi virksomheten beskjed. Virksomheten gir fullmaktene i Tilgangsstyring.
- **Systemet ditt må tåle at klientene står i ulike sett.** Til virksomheten har lagt klienten til i det nye settet, kan kall til den nye tjenesten bli avvist for klienten.
- **Du kan ikke be klientene om fullmaktene gjennom API-et.** Det er ikke planlagt i denne endringen. Virksomheten må be klientene om det som mangler.

---
## Forbedring 7: Du kan be om flere fullmakter for egen virksomhet

**I dag** kan du bare be om nye fullmakter til en systembruker med en endringsforespørsel.

**Etter endringen** kan du be kunden om flere fullmakter for egen virksomhet med API-et for forespørsler om fullmakt når virksomheten bestemmer. Sluttbrukersystemer bruker det samme API-et i dag. Det er systembrukeren selv som sender forespørselen: systemet ditt logger på med Maskinporten og bruker tokenet til systembrukeren.

```http
/accessmanagement/api/v1/enduser/request
```

- Du kan be om tilgangspakker og enkeltrettigheter.
- Det gjelder bare når virksomheten bestemmer (`vendorLocked: false`). Når leverandøren bestemmer, avviser Altinn forespørselen, og du bruker endringsforespørselen som i dag (endret 3. desember 2026).
- Når virksomheten bestemmer, er dette den eneste måten å be om flere fullmakter på. En endringsforespørsel gir da 400.
- Kunden godkjenner eller avviser forespørselen i Altinn.
- Du kan ikke be om fullmakter for klienter på denne måten. Det er ikke planlagt i denne endringen.

---
## Forbedring 8: API for å knytte klienter til fullmaktssett

**Foreløpig forslag.** Vi vil gjerne ha innspill før vi bestemmer det.

**I dag** knytter systemet ditt klienter til en systembruker med klientdelegerings-API-et. Det kjenner bare én pakkeliste per systembruker og tar én klient per kall.

**Etter endringen** får du et API i Access Management som kan det samme som Klientadministrasjon gjør med fullmaktssett. Den som kaller, må være klientadministrator hos byrået, enten en person eller en systembruker.

```http
/accessmanagement/api/v2/enduser/systemusers/{systemUserId}
```

| Kall | Hva det gjør |
|---|---|
| `GET /clientaccesssets` | Viser settene, og hvor mange klienter som har hele eller deler av hvert sett |
| `GET /clients` | Viser hver klient og status for hvert sett, med det som mangler |
| `POST /clientaccesssets/{setId}/clients` | Gir systembrukeren hele settet fra mange klienter i ett kall |
| `DELETE /clientaccesssets/{setId}/clients/{clientId}` og `POST …/clients/delete` | Fjerner settet for én eller mange klienter |
| `DELETE /clients/{clientId}/accesspackages` og `…/resources` | Sletter én fullmakt som ikke er i noe sett |

- **Altinn lagrer ikke hvilket sett en klient er knyttet til.** Altinn regner ut status fra fullmaktene systembrukeren har fra klienten: `complete`, `incomplete`, `available`, `partial` eller `none`.
- **Hver klient får hele settet eller ingenting.** Mangler klienten noe, svarer Altinn hva som mangler for den klienten, og gir ingenting.
- **Å legge en klient til på nytt gir bare det som mangler.**
- **Fjerner du en klient fra et sett, fjerner Altinn alle fullmaktene i settet,** også dem som ligger i andre sett. Påvirker det andre sett, må du sende `confirm=true`. Uten det svarer Altinn hvilke sett det påvirker, og endrer ingenting.
- **Fullmakter som ikke er i noe sett,** for eksempel etter at du har slettet et sett, kan byrået slette én og én. En fullmakt som er i et sett, kan ikke slettes på den måten. Ingen kan gi fullmakter utenfor settene.
- **`GET /clients` viser alle klientene til byrået,** også dem som ikke har gitt det systembrukeren trenger. Svaret deler seg i sider. Følg lenken i `links.next` til den mangler.
- **Du kan søke og filtrere.** `search` finner klienter på navn eller starten av organisasjonsnummeret, og `client` tar imot både id og organisasjonsnummer. Vil du filtrere på `status`, må du også oppgi settet i `clientAccessSet`. Klienter som er slettet i Enhetsregisteret, får du bare med `includeDeleted=true`.
- **Du kan sende høyst 100 klienter i hvert kall.** API-et har ingen «Legg til alle». Hent klientene med `GET /clients?clientAccessSet={setId}&completable=true`, side for side, og send dem i flere kall. Filteret gir klientene som kan få hele settet: dem som ikke har noe av settet ennå, og dem som mangler noe klienten allerede har gitt byrået, for eksempel etter at klienten har gitt en fullmakt på nytt.
- **Altinn svarer `200 OK` med et resultat for hver klient,** også når noen eller alle blir avvist: `completed`, `alreadyComplete` eller `rejected` med grunnen i `reason`. Feil i selve kallet, for eksempel et ukjent sett eller for mange klienter, gir 400, 403 eller 404, og Altinn endrer ingenting.
- **Det gamle klientdelegerings-API-et i Access Management avviser endringer** når leverandøren bestemmer. Da gir og fjerner du fullmakter fra klienter med dette API-et.

Et svar fra `GET /clients` for én klient, forkortet:

```json
{
  "client": { "id": "0195c3a2-2222-7000-8000-000000000001", "name": "Eksempelklient AS" },
  "clientAccessSets": [
    { "id": "regnskapsforer", "status": "complete" },
    {
      "id": "uregistrert",
      "status": "partial",
      "notGrantedByClient": { "accessPackages": ["urn:altinn:accesspackage:lonn"], "resources": [] }
    }
  ]
}
```

Hele forslaget, med eksempler på alle kall og svar, står i [Altinn/altinn-auth#5137](https://github.com/Altinn/altinn-auth/issues/5137). Kommenter gjerne der.

---
## Kunden godkjenner som i dag

Kunden godkjenner forespørselen på samme måte som i dag, med lenken fra `confirmUrl`.

- **Alt eller ingenting.** Kunden godkjenner hele forespørselen eller avviser den. Kunden kan ikke fjerne enkelte rettigheter mens de godkjenner.
- **Den som godkjenner, må være tilgangsstyrer for virksomheten.** Det gjelder alle forespørsler, som i dag, og uansett flagg.
- **Fullmakter for egen virksomhet krever myndighet til hver fullmakt.** Mangler kunden myndighet til én av dem, kan de ikke godkjenne.
- **Systembrukeren vises med en gang.** Den står på **Brukere** rett etter godkjenningen, også før den har fått noen fullmakter. I Klientadministrasjon står den hvis virksomheten bestemmer fullmaktene, eller hvis du har bedt om fullmaktssett. Legger du til det første fullmaktssettet senere, eller fjerner du låsen, kommer systembrukeren inn i Klientadministrasjon da (vedtatt 8. desember 2026, erstatter vedtaket fra 2. desember).
- **Kunden kan fjerne systembrukeren fra en liste og legge den til igjen.** Klientadministratoren kan fjerne den fra Klientadministrasjon. Da mister systembrukeren alle klientene, og systemet ditt mister tilgangen til dem. Legger byrået systembrukeren til igjen, har den ingen klienter, og byrået må legge dem til på nytt. Når virksomheten bestemmer fullmaktene, kan tilgangsstyreren på samme måte fjerne systembrukeren fra **Brukere**. Når du bestemmer, kan ingen fjerne den fra **Brukere**, bare slette hele systembrukeren. Systembrukeren blir stående når den siste fullmakten, klienten eller det siste fullmaktssettet er borte (vedtatt 11. desember 2026, erstatter vedtaket fra 8. desember).
- **Underenheter får de samme fullmaktene som hovedenheten.** Kunden kan ikke legge en systembruker til en underenhet i Tilgangsstyring. Fullmakter kunden gir systembrukeren på hovedenheten, gjelder også alle underenhetene, så alle underenhetene får de samme fullmaktene. Trenger en underenhet andre fullmakter enn resten, må du sende en egen forespørsel for underenheten. Da får underenheten sin egen systembruker.

Eventuelle endringer gjør kunden etterpå, og bare når virksomheten bestemmer fullmaktene.

---
## Hva Altinn kontrollerer når kunden godkjenner

Du kan nå be om tomme lister for egen virksomhet. Da er det eneste Altinn kontrollerer ved godkjenning, at den som godkjenner er tilgangsstyrer.

| Forespørselen inneholder | Altinn kontrollerer ved godkjenning |
|---|---|
| Ingen fullmakter, med `vendorLocked: false` | At den som godkjenner er tilgangsstyrer |
| Bare fullmaktssett for klienter | At den som godkjenner er tilgangsstyrer |
| Fullmakter for egen virksomhet | At den som godkjenner er tilgangsstyrer, og har myndighet til å gi hver av fullmaktene |

Fullmaktssettene kontrollerer Altinn først når virksomheten knytter en klient til systembrukeren. Da må virksomheten ha fått fullmaktene fra klienten.

Flagget `vendorLocked` endrer ikke hva Altinn kontrollerer ved godkjenning.

---
## Fire kombinasjoner av flagg og fullmakter

Fullmakter betyr her noe i `accessPackages` eller `rights`, eller minst ett fullmaktssett.

| `vendorLocked` | Fullmakter i forespørselen | Resultat | Typisk bruk |
|---|---|---|---|
| `true` | Minst én | Gyldig. Fullmaktene er bindende, som i dag. | Systemet trenger et fast sett fullmakter. |
| `false` | Ingen | Gyldig. Systembrukeren starter uten fullmakter, og kunden trenger bare å være tilgangsstyrer for å godkjenne. | Kunden vil gi alle fullmakter selv. |
| `false` | Minst én | Avvist (endret 2. desember 2026) | – |
| `true` | Ingen | Avvist | – |

I versjon 2 avviser Altinn forespørselen hvis `vendorLocked` mangler. Altinn avviser også lister og fullmaktssett sammen med `vendorLocked: false`, og et fullmaktssett uten fullmakter. Flagget gir aldri fullmakter av seg selv. Kunden kan bare gi fullmakter de har myndighet til å gi.

---
## Dette er som i dag for virksomhetene

- Virksomheten godkjenner forespørselen fra lenken du sender, som i dag.
- Virksomheten kan alltid slette systembrukeren. Hvem hos virksomheten som kan gjøre det, er nytt (R6).
- Trekker klienten tilbake en fullmakt, fjerner Altinn de tilhørende klientdelegeringene til systembrukeren automatisk. Det gjelder både tilgangspakker og enkeltrettigheter.

---
## Spørsmål vi regner med

**Trenger vi ikke systemregisteret lenger?** Jo, registeret består, og du må fortsatt registrere systemet. Det er bare rettighetene som er frikoblet. I versjon 2 begrenser ikke listene over rettigheter på systemet forespørslene dine.

**Må vi gå over til versjon 2?** Ikke nå. Versjon 1 virker som før. Vi varsler minst seks måneder før vi slutter å støtte den.

**Hjelper dere oss med å gå over fra versjon 1 til versjon 2?** Vi lager god dokumentasjon for overgangen. Utover det må du gjøre overgangen selv. Lysbildet «Slik går du over til én systembruker» viser stegene.

**Kan vi be alle klientene om nye fullmakter gjennom API-et?** Nei. Det er ikke planlagt i denne endringen. Du kan be om flere fullmakter for egen virksomhet.

**Hvordan ser systemet hvilke fullmakter systembrukeren har?** Systembrukeren kaller `GET /accessmanagement/api/v1/enduser/authorizedparties?includeAccessPackages=true&includeResources=true` med sitt eget systembrukertoken, vekslet til et Altinn-token, og scopet `altinn:accessmanagement/authorizedparties`. Se [slik henter du autoriserte parter med tilgangsstyrings-API-et](/nb/authorization/guides/system-vendor/access-management/#api-hente-autoriserte-parter). Svaret viser egen virksomhet og klientene systembrukeren har fullmakt fra, med tilgangspakker og enkelttjenester. Systembrukeren trenger ikke være klientadministrator. Vil du se fullmaktssettene og status for hver klient, må systembrukeren være klientadministrator hos byrået (se «Forbedring 8»).

**Får vi varsel når fullmaktene endrer seg?** Ikke i første versjon. Systemet må lese fullmaktene selv.

---
## Dette er ikke avklart ennå

- Endelig navn på `clientAccessSets`.
- Om grensesnittet skal bruke navnet «systembruker» i stedet for «systemtilgang», nå som systembrukeren står i brukerlisten. Det kan påvirke tekstene i dine egne flyter.
- Hvordan grensesnittet viser om leverandøren eller virksomheten bestemmer fullmaktene.
- Når de gamle rutene i Authentication for å knytte klienter (`/authentication/api/v1/enduser/systemuser/clients`) slutter å virke for endringer. Etter overgangen virker de videre for systembrukere med ett fullmaktssett, og alle systembrukerne kundene dine har godkjent for klienter i dag, får ett sett. Har systembrukeren flere sett, må du bruke API-et i «Forbedring 8». Det gamle klientdelegerings-API-et i Access Management avviser endringer for systembrukere der leverandøren bestemmer (vedtatt 1. og 3. desember 2026). Vi varsler før de gamle rutene stenges, og ikke før du kan gjøre det samme med det nye API-et.
- Når funksjonaliteten blir tilgjengelig i testmiljøet og i produksjon.

Vi oppdaterer veiledningene for systemleverandører og virksomheter før funksjonaliteten blir tilgjengelig.

---
## Slik går du over til én systembruker

Har selskapet i dag én systembruker per kundetype, kan du gå over på to måter.

**Bruk systembrukeren selskapet har.** En klientsystembruker selskapet allerede har godkjent, får et fullmaktssett med id-en `standard` og de pakkene den har i dag. Du kan gi settet et bedre navn, endre det og legge til flere sett (se «Forbedring 6»). Fullmakter for egen virksomhet ber du om med en endringsforespørsel, og kunden godkjenner. Da trenger selskapet ikke godkjenne en ny systembruker eller knytte klientene på nytt.

**Be om en ny systembruker.** Selskapet beholder de gamle systembrukerne til de er klare. En klient kan være knyttet til mange systembrukere samtidig, siden selskapet får fullmakten fra klienten og gir den videre til så mange systembrukere det trenger. Selskapet kan derfor gå over gradvis.

1. Du ber om en ny systembruker med `clientAccessSets` i versjon 2, og selskapet godkjenner.
2. Selskapet knytter klientene til den nye systembrukeren. Altinn flytter dem ikke automatisk.
3. Du bytter til den nye systembrukeren når du ber om token.
4. Selskapet sletter de gamle systembrukerne.

Kombinasjonen av `systemId`, organisasjonsnummer og `externalRef` må være unik, og uten `externalRef` bruker Altinn organisasjonsnummeret. Den nye systembrukeren må derfor ha en egen `externalRef`, som du oppgir når du ber om token.

---
## Slik ber du om klientsystem i dag

Denne forespørselen virker som før, og du trenger ikke endre den. Systembrukeren får `vendorLocked: true` og ett fullmaktssett med id-en `standard` og navnet «Standard», med pakkene i `accessPackages`. Den blir lik systembrukerne kundene dine allerede har godkjent.

```json
POST /authentication/api/v1/systemuser/request/vendor/agent

{
  "systemId": "912345678_regnskapssystem",
  "partyOrgNo": "310000001",
  "externalRef": "kunde-4711",
  "accessPackages": [
    { "urn": "urn:altinn:accesspackage:regnskapsforer-med-signeringsrettighet" }
  ],
  "redirectUrl": "https://regnskap.example.no/altinn/callback"
}
```

Organisasjonsnumre, system-ID og URL-er i eksemplene er fiktive.

---
## Slik bruker byråene systembrukere i dag

Tall fra produksjon i november 2026, avrundet. Tallene gjelder systembrukere for klientforhold.

- **Rundt 1,9 millioner koblinger** mellom systembruker og klient.
- **99 % bruker bare pakker fra regnskapsfører- eller revisorrollen.** Regnskapsfører står for nesten 80 %, revisor for rundt 20 %.
- **Ingen systembruker har både regnskapsfører- og revisorpakker.** Har selskapet begge kundetypene, trenger det i dag én systembruker for hver. Det er det fullmaktssett løser.
- **Regnskapsfører med signeringsrettighet er langt vanligere enn uten signeringsrettighet.**
- **Lønnssystemer blander rollepakker og pakker klienten gir selv,** for eksempel Regnskapsfører lønn sammen med Lønn og Sykefravær med personopplysninger av særlig kategori. Der kan en klient mangle noe.

Eksemplene i presentasjonen bruker kombinasjoner som finnes i produksjon i dag.

---
## Brukstilfelle: regnskapsbyrå med a-melding og sykmelding

Et regnskapsbyrå sender a-melding og henter sykmeldinger for klientene sine med samme lønnssystem. Noen klienter har registrert byrået som regnskapsfører. Andre gir fullmaktene direkte.

- **A-meldingen følger av kundeforholdet.** Regnskapsfører lønn dekker den, og det gjør også A-ordningen.
- **Sykmeldingen gjør ikke det.** Ingen av disse pakkene dekker den, så klienten må gi den i tillegg.

| Fullmakt | A-melding | Sykmelding |
|---|---|---|
| `regnskapsforer-lonn` (fra rollen REGN) | Ja | Nei |
| `a-ordning` (gitt direkte) | Ja | Nei |
| `sykefravaer-personopplysninger-saerlig-kategori` (gitt direkte) | Nei | Ja |
| Enkelttjenesten `nav_sykepenger_sykmelding` (gitt direkte) | Nei | Ja |

Lønnssystemer ber i tillegg ofte om `lonn` og `lonn-personopplysninger-saerlig-kategori`. Tilgangspakkene og tjenestene er slik de ligger i produksjon i dag. Vi har ikke bekreftet at tjenestene er klare for systembruker.

---
## Scenario 1: bare tilgangspakker

Du beskriver de to kundetypene som hvert sitt sett. Begge settene dekker både a-melding og sykmelding.

```json
POST /authentication/api/v2/systemuser/request/vendor

{
  "systemId": "912345678_lonnssystem",
  "partyOrgNo": "310000001",
  "externalRef": "kunde-4711",
  "vendorLocked": true,
  "clientAccessSets": {
    "regnskapsforer": {
      "name": {
        "nb": "Registrert regnskapsfører",
        "nn": "Registrert rekneskapsførar",
        "en": "Registered accountant"
      },
      "accessPackages": [
        { "urn": "urn:altinn:accesspackage:regnskapsforer-lonn" },
        { "urn": "urn:altinn:accesspackage:lonn-personopplysninger-saerlig-kategori" },
        { "urn": "urn:altinn:accesspackage:sykefravaer-personopplysninger-saerlig-kategori" }
      ]
    },
    "uregistrert": {
      "name": {
        "nb": "Uten regnskapsførerrolle",
        "nn": "Utan rekneskapsførarrolle",
        "en": "No accountant role"
      },
      "accessPackages": [
        { "urn": "urn:altinn:accesspackage:a-ordning" },
        { "urn": "urn:altinn:accesspackage:lonn" },
        { "urn": "urn:altinn:accesspackage:lonn-personopplysninger-saerlig-kategori" },
        { "urn": "urn:altinn:accesspackage:sykefravaer-personopplysninger-saerlig-kategori" }
      ]
    }
  },
  "redirectUrl": "https://lonn.example.no/altinn/callback"
}
```

Organisasjonsnumre, system-ID og URL-er er fiktive. Nøklene `regnskapsforer` og `uregistrert` er id-ene du velger for settene. Med `vendorLocked: true` er dette «Leverandøren bestemmer»: settene er bindende. Du kan legge til, endre og slette sett senere.

---
## Scenario 2: tilgangspakker og enkelttjeneste

Settene er like, men sykmeldingen er en enkelttjeneste. Systemet får da fullmakt til sykmeldingen uten alt det andre som ligger i pakken.

```json
"clientAccessSets": {
  "regnskapsforer": {
    "name": {
      "nb": "Registrert regnskapsfører",
      "nn": "Registrert rekneskapsførar",
      "en": "Registered accountant"
    },
    "accessPackages": [
      { "urn": "urn:altinn:accesspackage:regnskapsforer-lonn" },
      { "urn": "urn:altinn:accesspackage:lonn-personopplysninger-saerlig-kategori" }
    ],
    "rights": [
      { "resource": [ { "id": "urn:altinn:resource", "value": "nav_sykepenger_sykmelding" } ] }
    ]
  },
  "uregistrert": {
    "name": {
      "nb": "Uten regnskapsførerrolle",
      "nn": "Utan rekneskapsførarrolle",
      "en": "No accountant role"
    },
    "accessPackages": [
      { "urn": "urn:altinn:accesspackage:a-ordning" },
      { "urn": "urn:altinn:accesspackage:lonn" },
      { "urn": "urn:altinn:accesspackage:lonn-personopplysninger-saerlig-kategori" }
    ],
    "rights": [
      { "resource": [ { "id": "urn:altinn:resource", "value": "nav_sykepenger_sykmelding" } ] }
    ]
  }
}
```

Id-en er nøkkelen og ligger fast. Den kan ha små bokstaver, tall og bindestrek, og høyst 50 tegn. Feltet `name` er navnet virksomheten ser, og det er påkrevd. Det er et objekt med navnet på bokmål (`nb`), nynorsk (`nn`) og engelsk (`en`), slik navn er i systemregisteret. Alle tre er påkrevd. Altinn viser navnet på språket brukeren har valgt i Altinn. Navnet på feltet er foreløpig.

En klient som har gitt Sykefravær-pakken, oppfyller ikke disse settene. Virksomheten kan ikke gi videre en tjeneste alene når den har fått tjenesten gjennom en pakke.

---
## Slik går det med klientene i scenario 1

I tabellen er «Lønn med særlig kategori» og «Sykefravær med særlig kategori» forkortelser for pakkene med personopplysninger av særlig kategori.

| Klienten har gitt byrået | Sett | Resultat |
|---|---|---|
| Regnskapsførerrollen, Lønn med særlig kategori og Sykefravær med særlig kategori | 1 | Virksomheten kan knytte klienten til systembrukeren |
| A-ordningen, Lønn, Lønn med særlig kategori og Sykefravær med særlig kategori | 2 | Virksomheten kan knytte klienten til systembrukeren |
| Regnskapsførerrollen og Lønn med særlig kategori | Ingen | Flaten viser at Sykefravær med særlig kategori mangler, og at klienten må gi den |
| Regnskapsførerrollen, Lønn med særlig kategori og pakken Sykefravær | Ingen | Flaten viser at klienten har gitt en annen sykefraværspakke, og at Sykefravær med særlig kategori mangler |
| Lønn, Lønn med særlig kategori og Sykefravær med særlig kategori | Ingen | Flaten viser at klienten mangler én fullmakt til hvert sett: Regnskapsfører lønn til sett 1 og A-ordningen til sett 2 |
| Revisorrollen og Sykefravær med særlig kategori | Ingen | Flaten viser hva som mangler. Lønnssystemet har ikke noe sett for revisorkunder |
| Bare en annen pakke, for eksempel Merverdiavgift | Ingen | Flaten viser at klienten ikke har gitt noe av det alternativet krever |

Klienten kan ikke delegere Regnskapsfører lønn direkte. En klient uten regnskapsførerrolle kan derfor bare oppfylle sett 2.

---
## Når klienten passer med flere sett

Klienten kan ha gitt nok til at flere sett er oppfylt. Da kan virksomheten legge klienten til i raden for hvert av settene, og velger selv hvilke sett den knytter klienten til. Systembrukeren får alle fullmaktene i settene klienten er knyttet til.

Eksempel fra scenario 1: Fjellvik Bygg AS har regnskapsførerrollen, og har også gitt A-ordningen, Lønn og begge pakkene med særlig kategori direkte.

| Sett | Oppfylt | Dette skjer |
|---|---|---|
| 1. Registrert regnskapsfører | Ja | Virksomheten kan legge klienten til i raden for settet |
| 2. Uten regnskapsførerrolle | Ja | Virksomheten kan legge klienten til i raden for settet |

**Virksomheten velger.** Legger byrået klienten til i begge radene, får systembrukeren både Regnskapsfører lønn og A-ordningen og Lønn. I hver rad ser byrået at systembrukeren også har fullmakter fra klienten gjennom det andre settet.

**Altinn velger ikke for virksomheten.** Settene har ingen rekkefølge, og ingenting hindrer at systemet får mer fullmakt enn det trenger. I dag dekker Regnskapsfører lønn 700 tjenester og A-ordningen 8. Vil du gi systemet minst mulig fullmakt, må du lage settene så smale du kan.

---
## Slik lar du kunden styre fullmaktene selv

Sett `vendorLocked` til `false`, og send ingen lister og ingen fullmaktssett. Systembrukeren starter uten fullmakter. Virksomheten gir fullmaktene selv, både for egen virksomhet og for hver klient.

```json
POST /authentication/api/v2/systemuser/request/vendor

{
  "systemId": "912345678_regnskapssystem",
  "partyOrgNo": "310000001",
  "externalRef": "kunde-4712",
  "vendorLocked": false,
  "redirectUrl": "https://regnskap.example.no/altinn/callback"
}
```

Sender du pakker eller enkeltrettigheter i listene, eller fullmaktssett, sammen med `vendorLocked: false`, avviser Altinn forespørselen (endret 2. desember 2026). Tomme lister er lov. Fortell kunden hvilke fullmakter systemet trenger, slik at de kan gi dem etter at de har godkjent.

Når virksomheten bestemmer, har byrået ikke **Legg til alle klienter**. Byrået åpner hver klient og velger fullmakter. Trenger byrået å legge til mange klienter samtidig, bør du bruke `vendorLocked: true`.

---
## Hva du må tenke på når virksomheten bestemmer

Når kunden styrer fullmaktene, kan de fjerne noe systemet ditt trenger. Det kan også skje lenge etter godkjenningen.

- **Ikke anta at godkjent betyr at systemet har fullmakter.** Systembrukeren starter uten fullmakter, og kunden kan endre dem når som helst.
- **Håndter avvist fullmakt i systemet ditt.** Får du `403` fra en tjeneste, bør du vise kunden hvilken fullmakt som mangler.
- **Fortell kunden hva systemet trenger.** Dokumenter hvilke tilgangspakker og enkeltrettigheter de ulike funksjonene i systemet ditt bruker.
- **Be om det som mangler.** Mangler systembrukeren en fullmakt for egen virksomhet, kan du sende kunden en forespørsel om fullmakt.

Vi vurderer et API og varsling slik at du kan se hvilke fullmakter systembrukeren faktisk har. Det er ikke avklart ennå.

---
## Hvilken måte bør du velge?

| Situasjon | Anbefaling |
|---|---|
| Systemet trenger alltid de samme fullmaktene, og bare du skal kunne endre dem | Leverandøren bestemmer, som i dag |
| Byrået har mange klienter og vil legge dem til samtidig | Leverandøren bestemmer. Bare da finnes **Legg til alle** |
| Kundene trenger ulike fullmakter, eller behovet endrer seg ofte | Virksomheten bestemmer |
| Kunden har egen kompetanse på tilgangsstyring og vil bestemme alt selv | Virksomheten bestemmer |
| Du vil unngå mange endringsforespørsler for små justeringer | Virksomheten bestemmer. Kunden gir og justerer fullmaktene selv |

Er du i tvil, velg `vendorLocked: true`. Da virker systembrukeren som i dag. Du kan fjerne låsen senere, men ikke låse en systembruker som har vært åpen.

---
## Om skissene

De neste lysbildene viser hvordan virksomhetene kan se og forvalte systembrukere i Tilgangsstyring.

- Dette er skisser for å forstå problemet, ikke designforslag. Både utformingen og funksjonaliteten kan endre seg, og vi vil gjerne ha innspill.
- Alle skissene følger oppsettet UX-teamet har foreslått. Innholdet står i grupper, byrået åpner en klient i listen, og siden har ingen dialoger bortsett fra bekreftelser.
- På **Brukere** er en systembruker én rad, også hos klienten. I Klientadministrasjon står hvert fullmaktssett som en rad under systembrukeren.
- Når byrået åpner raden for et sett, viser siden bare det settet, med én **Legg til alle**. Altinn krysser ikke av for noe sett på forhånd.
- Når virksomheten bestemmer, finnes det ingen fullmaktssett. For klientene er systembrukeren lik en ansatt med klienttilganger.
- Skissene bruker navnene fra scenario 2: «Registrert regnskapsfører» og «Uten regnskapsførerrolle».
- Reglene bak skissene står til slutt i presentasjonen.

Alle navn, organisasjonsnumre og eksempeltilganger er fiktive.

---
## Virksomhetene finner systembrukerne under Brukere

Systembrukerne står i den samme listen som personer og virksomheter på den vanlige brukersiden, og i fanen **Brukere** i Klientadministrasjon. Det skal gå fram hvem som bestemmer fullmaktene, men vi har ikke bestemt hvordan. Klientadministrasjon viser bare en liste over brukere med klienttilgang, som i dag, og radene for systembrukeren står i den listen.

- På **Brukere** er en systembruker én rad med systemnavnet, for eksempel «Personalportalen». Raden går til siden for systembrukeren.
- I Klientadministrasjon står hvert fullmaktssett som en rad under systembrukeren, for eksempel «Registrert regnskapsfører» og «Uten regnskapsførerrolle» under «Personalportalen». En systembruker uten sett, som Rapportrobot, er én rad.
- Systembrukerne står alltid på **Brukere**, også når **Vis brukere med klienttilgang** er slått av.
- I Klientadministrasjon står systembrukere der virksomheten bestemmer, og systembrukere med fullmaktssett. Sletter leverandøren det siste settet, blir systembrukeren stående med raden **Alle fullmakter**.
- **Slett bruker** på siden for systembrukeren sletter hele systembrukeren, med alle settene og klientkoblingene. Bekreftelsen sier det. Har brukeren ikke lov til å slette systembrukeren (R6), er knappen slått av, med en forklaring.
- Ved siden av står en knapp som bare fjerner systembrukeren fra listen, med alle fullmaktene som hører til siden. I Klientadministrasjon finnes den for alle systembrukere. På **Brukere** finnes den bare når virksomheten bestemmer fullmaktene. Navnet er ikke bestemt (vedtatt 11. desember 2026, R26).

<div style="display:flex;gap:16px;align-items:flex-start"><a href="/images/authorization/systemuser/2026-11-09/ux-brukere.png" title="Åpne skissen i full størrelse" style="flex:1 1 0;min-width:0"><img src="/images/authorization/systemuser/2026-11-09/ux-brukere.png" alt="Brukere for Tallmakerne AS: én liste der personer og systembrukere står sammen. Hver systembruker er én rad med systemnavnet: Egen integrasjon, Personalportalen, Rapportrobot og SmartRegnskap"></a><a href="/images/authorization/systemuser/2026-11-09/ux-klientadm-brukere.png" title="Åpne skissen i full størrelse" style="flex:1 1 0;min-width:0"><img src="/images/authorization/systemuser/2026-11-09/ux-klientadm-brukere.png" alt="Klientadministrasjon, fanen Brukere: Kari Nordmann og Ada Eksempel, Personalportalen åpen med radene Registrert regnskapsfører og Uten regnskapsførerrolle under, og Rapportrobot som én rad. Fullmakter for egen virksomhet står ikke her"></a><a href="/images/authorization/systemuser/2026-11-09/ux-slett-systembruker.png" title="Åpne skissen i full størrelse" style="flex:1 1 0;min-width:0"><img src="/images/authorization/systemuser/2026-11-09/ux-slett-systembruker.png" alt="Bekreftelsen Slette systembrukeren Personalportalen? Alle radene for Personalportalen forsvinner, og Personalportalen mister alle fullmaktene for 2 klienter"></a></div>

*Konseptskisser, ikke designforslag. Klikk på et bilde for full størrelse.*

---
## Brukersiden når leverandøren bestemmer

Virksomheten ser fullmaktene, men kan ikke slette eller gi enkelte fullmakter. Det eneste virksomheten kan gjøre på denne siden, er å slette hele systembrukeren med **Slett bruker**. Har systembrukeren klienttilgang, som Personalportalen, må du være hovedadministrator for å slette den her (R6). Et blått varsel øverst i fanen **Tilgangspakker** sier at leverandøren bestemmer fullmaktene. Leverandøren endrer dem med en endringsforespørsel.

Siden for systembrukeren er bygget som dagens side for en bruker, med fanene **Tilgangspakker**, **Enkelttjenester**, **Delt fra innboks** og **Roller**, og med tilgangspakkene gruppert i fullmaktsområder. Varselet er det eneste nye. Siden viser fullmaktene for byrået selv. Har systembrukeren klienttilgang, står merket **Har klienttilgang** under navnet, og merket åpner en dialog med lenke til Klientadministrasjon. Fullmaktssettene står ikke på siden, bare under systembrukeren i Klientadministrasjon.

<div style="display:flex;gap:16px;align-items:flex-start"><a href="/images/authorization/systemuser/2026-11-09/ux-lb-systembruker.png" title="Åpne skissen i full størrelse" style="flex:1 1 0;min-width:0"><img src="/images/authorization/systemuser/2026-11-09/ux-lb-systembruker.png" alt="SmartRegnskap (systemtilgang) for Tallmakerne AS: informasjonsvarselet om at Eksempel Programvare AS bestemmer fullmaktene, og fanen Tilgangspakker med området Skatt, avgift, regnskap og toll åpent. Skattegrunnlag står uten knapp, og øverst til høyre står Slett bruker"></a><a href="/images/authorization/systemuser/2026-11-09/ux-systembruker-mor-begge.png" title="Åpne skissen i full størrelse" style="flex:1 1 0;min-width:0"><img src="/images/authorization/systemuser/2026-11-09/ux-systembruker-mor-begge.png" alt="Personalportalen (systemtilgang): merket Har klienttilgang under navnet, informasjonsvarselet om at Eksempel Programvare AS bestemmer fullmaktene, og Skattegrunnlag i området Skatt, avgift, regnskap og toll. Siden viser ingen fullmaktssett"></a></div>

<div style="display:flex;gap:16px;align-items:flex-start;margin-top:16px"><a href="/images/authorization/systemuser/2026-11-09/ux-systembruker-mor.png" title="Åpne skissen i full størrelse" style="flex:1 1 0;min-width:0"><img src="/images/authorization/systemuser/2026-11-09/ux-systembruker-mor.png" alt="Personalportalen uten fullmakter for egen virksomhet: merket Har klienttilgang, informasjonsvarselet og teksten Denne brukeren har ingen tilgangspakker"></a><a href="/images/authorization/systemuser/2026-11-09/ux-systembruker-klienttilgang.png" title="Åpne skissen i full størrelse" style="flex:1 1 0;min-width:0"><img src="/images/authorization/systemuser/2026-11-09/ux-systembruker-klienttilgang.png" alt="Dialogen Har klienttilgang med dagens tekst: brukeren har tilgang til en eller flere av virksomhetens klienter, med lenke til klientadministrasjon og en lukkeknapp"></a></div>

<div style="max-width:720px;margin-top:16px"><a href="/images/authorization/systemuser/2026-11-09/ux-slett-bruker.png" title="Åpne skissen i full størrelse" style="display:block"><img src="/images/authorization/systemuser/2026-11-09/ux-slett-bruker.png" alt="Bekreftelsen etter Slett bruker på siden for Personalportalen: Slette systembrukeren Personalportalen? Personalportalen mister alle fullmaktene for Tallmakerne AS og alle fullmaktene for 2 klienter. Du kan ikke angre. For å bruke systemet igjen må leverandøren sende en ny forespørsel. Knappene Slett systembruker og Avbryt"></a></div>

*Konseptskisser, ikke designforslag. Antall tjenester per tilgangspakke er eksempler. Klikk på et bilde for full størrelse.*

---
## Klienter når leverandøren bestemmer

Byrået åpner raden for ett alternativ i Klientadministrasjon. Siden viser bare det alternativet, med fire grupper: **Har disse klientene**, **Mangler noe av alternativet**, **Kan få disse klientene** og **Du mangler fullmakter fra disse klientene**. Har systembrukeren noe, men ikke alt, av alternativet, står klienten under **Mangler noe av alternativet**, også når det er fordi to alternativer har fullmakter felles. Den siste gruppen skiller ikke mellom en rolle som mangler og en fullmakt som mangler. Altinn krysser ikke av for noe alternativ på forhånd.

- Byrået legger en klient til alternativet, eller bruker **Legg til alle**.
- Systembrukeren får alle fullmaktene i alternativet, både tilgangspakker og enkelttjenester, eller ingen av dem.
- Byrået vil se et annet alternativ, går de tilbake til listen og åpner en annen rad.
- Altinn vurderer hvert alternativ for seg. En klient kan være komplett i ett alternativ og mangle noe i et annet.

<div style="display:flex;gap:16px;align-items:flex-start"><a href="/images/authorization/systemuser/2026-11-09/ux-havbris.png" title="Åpne skissen i full størrelse" style="flex:1 1 0;min-width:0"><img src="/images/authorization/systemuser/2026-11-09/ux-havbris.png" alt="Raden Personalportalen – Registrert regnskapsfører åpnet: Eksempelklient AS under Har disse klientene, Fjellvik Bygg AS under Mangler noe av alternativet med linjen Personalportalen har 2 av 3 fullmakter. Mangler Regnskapsfører lønn, og seks klienter under Du mangler fullmakter fra disse klientene, for eksempel Nordavind Bygg AS med linjen Mangler Regnskapsfører lønn. Kan legges til i «Uten regnskapsførerrolle»."></a><a href="/images/authorization/systemuser/2026-11-09/ux-eksempelklient.png" title="Åpne skissen i full størrelse" style="flex:1 1 0;min-width:0"><img src="/images/authorization/systemuser/2026-11-09/ux-eksempelklient.png" alt="Eksempelklient AS åpen i raden for «Registrert regnskapsfører»: de tre fullmaktene i alternativet har heltrukken kant, fordi Personalportalen har dem, og knappen Fjern klienten fra alternativet"></a></div>

*Konseptskisser, ikke designforslag. Klikk på et bilde for full størrelse.*

---
## Klienten oppfyller flere alternativer

Fjellvik Bygg AS oppfyller begge alternativene, så byrået kan legge klienten til i begge radene. Klienten er knyttet til «Uten regnskapsførerrolle». I raden for «Registrert regnskapsfører» står den under **Mangler noe av alternativet**, fordi Personalportalen allerede har to av de tre fullmaktene gjennom det andre alternativet. Byrået fullfører med **Legg klienten til**. Byrået knytter klienten til ett alternativ om gangen, og kan knytte den til begge.

- Er klienten knyttet til flere alternativer, får systembrukeren alle fullmaktene i dem.
- Uansett hvilken rad byrået åpner, viser klienten fullmakter systembrukeren har fra klienten utenfor alternativet. Det gjelder fullmakter fra andre alternativer. Ingen fullmakt skal være skjult.

<div style="max-width:720px"><a href="/images/authorization/systemuser/2026-11-09/ux-nordavind.png" title="Åpne skissen i full størrelse" style="display:block"><img src="/images/authorization/systemuser/2026-11-09/ux-nordavind.png" alt="Fjellvik Bygg AS åpen under Mangler noe av alternativet i raden for «Registrert regnskapsfører», med linjen Personalportalen har 2 av 3 fullmakter og knappen Legg klienten til. Regnskapsfører lønn har stiplet kant, fordi byrået har den, men ikke har gitt den til Personalportalen. De to pakkene med særlig kategori har heltrukken kant, fordi Personalportalen har dem gjennom «Uten regnskapsførerrolle»"></a></div>

*Konseptskisse, ikke et designforslag. Klikk på bildet for full størrelse.*

---
## Klienten har allerede et annet alternativ

**Situasjon:** Eksempelklient AS er knyttet til «Registrert regnskapsfører», så Personalportalen har de tre fullmaktene i det alternativet. Klienten har også gitt Tallmakerne AS A-ordningen, men ikke Lønn. Byrået åpner raden for «Uten regnskapsførerrolle».

**Det byrået ser:** Klienten står under **Mangler noe av alternativet**, med linjen «Personalportalen har 2 av 4 fullmakter. Mangler A-ordningen og Lønn. Klienten har ikke gitt Lønn.» Når byrået åpner klienten, viser fargen hvor hver fullmakt står:

- **Blå:** Lønn med personopplysninger av særlig kategori og Sykefravær med personopplysninger av særlig kategori. Personalportalen har dem allerede, gjennom «Registrert regnskapsfører».
- **Grå:** A-ordningen. Byrået har den fra klienten, men har ikke gitt den til Personalportalen.
- **Rød, med merket Mangler:** Lønn. Klienten har ikke gitt den til byrået.

**Det byrået gjør:** Ingenting, så lenge klienten er komplett i «Registrert regnskapsfører». Skal klienten også inn i «Uten regnskapsførerrolle», må klienten gi Lønn først.

<div style="max-width:720px"><a href="/images/authorization/systemuser/2026-11-09/ux-eksempelklient-annet-alternativ.png" title="Åpne skissen i full størrelse" style="display:block"><img src="/images/authorization/systemuser/2026-11-09/ux-eksempelklient-annet-alternativ.png" alt="Eksempelklient AS åpen under Mangler noe av alternativet i raden for «Uten regnskapsførerrolle», med linjen Personalportalen har 2 av 4 fullmakter. Mangler A-ordningen og Lønn. Klienten har ikke gitt Lønn. A-ordningen har stiplet kant, Lønn har tykk kant og merket Mangler, og Lønn med personopplysninger av særlig kategori og Sykefravær med personopplysninger av særlig kategori har heltrukken kant, fordi Personalportalen har dem gjennom «Registrert regnskapsfører»"></a></div>

*Konseptskisse, ikke et designforslag. Klikk på bildet for full størrelse.*

---
## Scenario: fullmakter som ikke er i noe alternativ

**Situasjon:** Eksempel Programvare AS har slettet alternativet «Merverdiavgift» på Personalportalen. Eksempelklient AS var lagt til i både «Merverdiavgift» og «Registrert regnskapsfører», så Personalportalen har fortsatt Merverdiavgift fra klienten. Pakken finnes ikke i noe alternativ lenger.

**Det byrået ser:** Under Personalportalen i Klientadministrasjon står alltid en rad etter alternativene, **Alle fullmakter**. Raden viser alle klientene og alle fullmaktene Personalportalen har fra hver av dem.

- En fullmakt som ikke er i noe alternativ, har knappen **Slett fullmakt**. Byrået sletter én tilgangspakke eller enkelttjeneste om gangen.
- En fullmakt som er i et alternativ, har teksten «I bruk i et alternativ» i stedet for knappen. Den fjerner byrået ved å fjerne klienten fra alternativet.
- Teksten står til høyre, der knappen ellers står (vedtatt 4. desember 2026).
- Byrået kan ikke gi nye fullmakter her. Siden ligner siden for en systembruker der virksomheten bestemmer, men uten **Gi fullmakt**.
- Vi har ikke bestemt hva raden skal hete.

**Når det skjer:** Fullmakter havner utenfor alternativene når leverandøren sletter et alternativ eller tar en fullmakt ut av et. Det gjelder bare fullmakter som ikke finnes i et annet alternativ. Legger leverandøren noe til i et alternativ, mangler klientene det i stedet.

<div style="display:flex;gap:16px;align-items:flex-start"><a href="/images/authorization/systemuser/2026-11-09/ux-klientadm-alle-fullmakter.png" title="Åpne skissen i full størrelse" style="flex:1 1 0;min-width:0"><img src="/images/authorization/systemuser/2026-11-09/ux-klientadm-alle-fullmakter.png" alt="Klientadministrasjon, fanen Brukere: Personalportalen åpen med radene Registrert regnskapsfører, Uten regnskapsførerrolle og Alle fullmakter, der den siste har linjen Alle fullmaktene Personalportalen har fra klientene · 2 klienter"></a><a href="/images/authorization/systemuser/2026-11-09/ux-alle-fullmakter.png" title="Åpne skissen i full størrelse" style="flex:1 1 0;min-width:0"><img src="/images/authorization/systemuser/2026-11-09/ux-alle-fullmakter.png" alt="Personalportalen – Alle fullmakter: Eksempelklient AS åpen med fire fullmakter med heltrukken kant. Regnskapsfører lønn og de to pakkene med særlig kategori har teksten I bruk i et alternativ til høyre, og Merverdiavgift har knappen Slett fullmakt. Fjellvik Bygg AS står lukket under"></a></div>

*Konseptskisser, ikke designforslag. Klikk på et bilde for full størrelse.*

---
## Byrået sletter fullmakter som ikke er i noe alternativ

Byrået åpner raden **Alle fullmakter** og sletter én fullmakt om gangen. Bekreftelsen sier hva systembrukeren mister, og at fullmaktene i alternativene blir stående.

<div style="max-width:720px"><a href="/images/authorization/systemuser/2026-11-09/ux-slett-fullmakt-alle.png" title="Åpne skissen i full størrelse" style="display:block"><img src="/images/authorization/systemuser/2026-11-09/ux-slett-fullmakt-alle.png" alt="Bekreftelsen Slette Merverdiavgift fra Eksempelklient AS? Personalportalen mister Merverdiavgift fra klienten. Fullmaktene i alternativene blir stående. Knappene Slett fullmakt og Avbryt"></a></div>

*Konseptskisse, ikke et designforslag. Klikk på bildet for full størrelse.*

---
## Scenario: klienten står i et alternativ som er en del av et annet

**Situasjon:** Personalportalen har fått et nytt alternativ, «Registrert regnskapsfører, med nærmeste leder», med alt i «Registrert regnskapsfører» pluss Oppgi nærmeste leder. Byrået har lagt Eksempelklient AS til i det nye alternativet. Siden Altinn regner ut status fra fullmaktene, står klienten også som komplett i «Registrert regnskapsfører».

**Det byrået gjør:** Byrået åpner «Registrert regnskapsfører» og fjerner klienten der. Altinn fjerner alle fullmaktene i alternativet fra systembrukeren, også dem det nye alternativet trenger. Da blir klienten ufullstendig i det nye alternativet.

**Det byrået ser:** Før Altinn fjerner noe, viser bekreftelsen

- hvilke fullmakter systembrukeren mister
- hvilke andre alternativer som mister noe, og at klienten blir ufullstendig der
- at byrået ikke trenger fjerne klienten for å beholde det andre alternativet

Påvirker fjerningen ingen andre alternativer, er bekreftelsen som før. Forslaget til API krever at systemet ditt bekrefter på samme måte, med `confirm=true` (se «Forbedring 8»).

<div style="max-width:720px"><a href="/images/authorization/systemuser/2026-11-09/ux-fjern-pavirker-andre.png" title="Åpne skissen i full størrelse" style="display:block"><img src="/images/authorization/systemuser/2026-11-09/ux-fjern-pavirker-andre.png" alt="Bekreftelsen Fjerne Eksempelklient AS fra «Registrert regnskapsfører»? Personalportalen mister Regnskapsfører lønn og de to pakkene med særlig kategori. En advarsel sier at «Registrert regnskapsfører, med nærmeste leder» også blir ufullstendig, og at Personalportalen beholder Oppgi nærmeste leder. Knappene Fjern klienten likevel og Avbryt"></a></div>

*Konseptskisse, ikke et designforslag. Klikk på bildet for full størrelse.*

---
## Fullmaktssettene må ha navn

Hvert fullmaktssett må ha et navn. I Klientadministrasjon står navnet på settet som en rad under systembrukeren, og siden for settet heter systemet og navnet, for eksempel «Personalportalen – Registrert regnskapsfører».

- **Navnet må finnes på bokmål, nynorsk og engelsk** (`nb`, `nn` og `en`), som navn i systemregisteret. Mangler ett av dem, eller sender du et annet språk, svarer Altinn 400.
- **Altinn viser navnet på språket brukeren har valgt.**
- **Høyst 100 tegn per språk.** Navnet er ren tekst uten linjeskift og HTML, og kan ikke være tomt.
- **Hold navnet kort likevel.** Et langt navn kan bli kuttet i Klientadministrasjon.
- **To sett kan ikke ha samme navn.** Altinn skiller ikke mellom store og små bokstaver, og sammenligner hvert språk for seg.
- **To sett kan ikke ha det samme innholdet.** Har to sett de samme tilgangspakkene og enkeltrettighetene, svarer Altinn 400 i forespørselen og 409 når du legger til et sett. Rekkefølgen spiller ingen rolle.
- **Du kan endre navnet senere.** Send samme id med de samme tilgangene og det nye navnet.

```json
"name": {
  "nb": "Registrert regnskapsfører",
  "nn": "Registrert rekneskapsførar",
  "en": "Registered accountant"
}
```

Navnet på feltet er foreløpig. Si gjerne fra om 100 tegn er nok.

---
## Virksomheten legger til mange klienter samtidig

Raden for hvert alternativ har sin egen **Legg til alle**. Knappen knytter klientene som oppfyller alternativet, hvis de ikke er knyttet til det fra før. Har byrået fått tre nye klienter som oppfyller alternativet, legger knappen til de tre. Siden spør først.

En klient som oppfyller flere alternativer, blir bare knyttet til alternativet byrået bruker knappen for.

<div style="max-width:720px"><a href="/images/authorization/systemuser/2026-11-09/ux-legg-til-alle.png" title="Åpne skissen i full størrelse" style="display:block"><img src="/images/authorization/systemuser/2026-11-09/ux-legg-til-alle.png" alt="Bekreftelsen Legge til 2 klienter i Personalportalen – Uten regnskapsførerrolle? Personalportalen får fullmaktene i «Uten regnskapsførerrolle» for Nordavind Bygg AS og Solvang Transport AS"></a></div>

*Konseptskisse, ikke et designforslag. Klikk på bildet for full størrelse.*

---
## Brukersiden når virksomheten bestemmer

Siden er dagens side for en bruker. Hver tilgangspakke har knappen **Slett fullmakt**, og virksomheten kan slette alle, også dem som ble gitt før låsen ble fjernet. Siden viser ikke hvor en fullmakt kom fra.

**Gi fullmakt** åpner dagens dialog, «Hva skal Egen integrasjon jobbe med?». Den viser alle fullmaktsområdene, og hver tilgangspakke har **Gi fullmakt** eller **Slett fullmakt**. Vi har ikke skissert hvordan dialogen viser fullmakter virksomheten ikke har lov til å gi.

<div style="display:flex;gap:16px;align-items:flex-start"><a href="/images/authorization/systemuser/2026-11-09/ux-vb-systembruker.png" title="Åpne skissen i full størrelse" style="flex:1 1 0;min-width:0"><img src="/images/authorization/systemuser/2026-11-09/ux-vb-systembruker.png" alt="Egen integrasjon (systemtilgang) der virksomheten bestemmer: knappen Gi fullmakt, og områdene Skatt, avgift, regnskap og toll og Personale åpne med Skattegrunnlag og A-ordningen, begge med knappen Slett fullmakt"></a><a href="/images/authorization/systemuser/2026-11-09/ux-vb-gi-tilganger.png" title="Åpne skissen i full størrelse" style="flex:1 1 0;min-width:0"><img src="/images/authorization/systemuser/2026-11-09/ux-vb-gi-tilganger.png" alt="Dialogen Hva skal Egen integrasjon jobbe med? med søk, filteret Alle tjenesteeiere og alle fullmaktsområdene. Skatt, avgift, regnskap og toll er åpent med tolv tilgangspakker: Skattegrunnlag har Slett fullmakt, og de andre har Gi fullmakt"></a></div>

*Konseptskisser, ikke designforslag. Antall tjenester per tilgangspakke er eksempler. Klikk på et bilde for full størrelse.*

---
## Systembruker uten fullmakter

Sender du `vendorLocked: false`, starter systembrukeren alltid uten fullmakter. Virksomheten ser at systemet ikke kan gjøre noe før de gir fullmakter.

<div style="max-width:720px"><a href="/images/authorization/systemuser/2026-11-09/ux-vb-uten-tilganger.png" title="Åpne skissen i full størrelse" style="display:block"><img src="/images/authorization/systemuser/2026-11-09/ux-vb-uten-tilganger.png" alt="Rapportrobot (systemtilgang) med Fullmakt til 0 tilgangspakker, teksten Denne brukeren har ingen tilgangspakker og knappen Gi fullmakt"></a></div>

*Konseptskisse, ikke et designforslag. Klikk på bildet for full størrelse.*

---
## Klienter når virksomheten bestemmer

Når virksomheten bestemmer, har systembrukeren ingen fullmaktssett. På **Brukere** er systembrukeren én rad, og i Klientadministrasjon er den én rad uten sett. For klientene er systembrukeren lik en vanlig ansatt som byrået har gitt klienttilganger, og siden følger samme mønster som for en ansatt i Klientadministrasjon i dag. Byrået åpner en klient og gir én og én fullmakt med **Gi fullmakt**, eller alt klienten har gitt, med **Gi alle**. Endringen gjelder med en gang. Klienten står under **Har disse klientene** så snart systembrukeren har fått én fullmakt fra den.

- Tjenester klienten har gitt gjennom en tilgangspakke, kan virksomheten ikke gi alene.
- Trekker en klient tilbake en fullmakt, mister systembrukeren den samtidig.
- **Gi alle** gjelder én klient. Siden har ikke **Legg til alle klienter**, som bare finnes når leverandøren bestemmer.

<div style="display:flex;gap:16px;align-items:flex-start"><a href="/images/authorization/systemuser/2026-11-09/ux-uten-forslag-liste.png" title="Åpne skissen i full størrelse" style="flex:1 1 0;min-width:0"><img src="/images/authorization/systemuser/2026-11-09/ux-uten-forslag-liste.png" alt="Rapportrobot der virksomheten bestemmer, i samme mønster som en ansatt i Klientadministrasjon: søket Søk etter klient, Vis slettede, og gruppene Har disse klientene og Kan få disse klientene, uten knapp for å legge til alle klienter"></a><a href="/images/authorization/systemuser/2026-11-09/ux-uten-forslag-apen.png" title="Åpne skissen i full størrelse" style="flex:1 1 0;min-width:0"><img src="/images/authorization/systemuser/2026-11-09/ux-uten-forslag-apen.png" alt="Rapportrobot med Nordavind Bygg AS åpen under Kan få disse klientene: de fire fullmaktene klienten har gitt, hver med Gi fullmakt, og knappene Gi alle og Slett alle"></a></div>

*Konseptskisser, ikke designforslag. Klikk på et bilde for full størrelse.*

---
## Klientens side viser systembrukerne

På siden for en klient ser virksomheten hvilke brukere som har fullmakt fra klienten, og hvilke som kan få det, som i Klientadministrasjon i dag. Systembrukerne står i de samme listene som personene. En systembruker med flere fullmaktssett står med én rad per sett, med det fulle navnet, for eksempel «Personalportalen – Registrert regnskapsfører». En rad som ikke kan få klienten, viser det som mangler, på samme måte som siden for raden.

- Solvang Transport AS: «Personalportalen – Uten regnskapsførerrolle» kan få klienten. Raden for «Registrert regnskapsfører» viser at Regnskapsfører lønn mangler. Rapportrobot kan også få klienten.
- Elvebakken Kafé AS har bare gitt Merverdiavgift. Rapportrobot kan få klienten, fordi virksomheten bestemmer. Begge radene for Personalportalen viser hva som mangler, og byrået må kontakte klienten.

<div style="display:flex;gap:16px;align-items:flex-start"><a href="/images/authorization/systemuser/2026-11-09/ux-klient-havbris.png" title="Åpne skissen i full størrelse" style="flex:1 1 0;min-width:0"><img src="/images/authorization/systemuser/2026-11-09/ux-klient-havbris.png" alt="Siden for Solvang Transport AS: ingen brukere har fullmakt fra klienten ennå. Under Brukere som kan få fullmakt viser Personalportalen – Registrert regnskapsfører at Regnskapsfører lønn mangler, og Personalportalen – Uten regnskapsførerrolle er åpen med Legg klienten til og de fire fullmaktene med stiplet kant, fordi byrået har dem, men ikke har gitt dem videre"></a><a href="/images/authorization/systemuser/2026-11-09/ux-klient-elvebakken.png" title="Åpne skissen i full størrelse" style="flex:1 1 0;min-width:0"><img src="/images/authorization/systemuser/2026-11-09/ux-klient-elvebakken.png" alt="Siden for Elvebakken Kafé AS: ingen brukere har fullmakt fra klienten. Raden Personalportalen – Registrert regnskapsfører er åpen med alle tre fullmaktene med tykk kant og merket Mangler, og begge radene for Personalportalen viser at klienten ikke har gitt noe av det alternativet krever"></a></div>

*Konseptskisser, ikke designforslag. Klikk på et bilde for full størrelse.*

---
## Scenario: klienten har gitt en helt annen pakke

**Situasjon:** Elvebakken Kafé AS har bare gitt Merverdiavgift. Klienten har ikke gitt noe av det alternativene krever, og Altinn kan ikke vite hvilket kundeforhold klienten skal ha. Derfor står klienten under **Du mangler fullmakter fra disse klientene** i raden for hvert alternativ.

**Det byrået gjør:** Åpner klienten i en av radene, avklarer kundeforholdet, og ber klienten gi det som mangler. Merverdiavgift-pakken påvirker ikke Personalportalen.

<div style="max-width:720px"><a href="/images/authorization/systemuser/2026-11-09/ux-elvebakken.png" title="Åpne skissen i full størrelse" style="display:block"><img src="/images/authorization/systemuser/2026-11-09/ux-elvebakken.png" alt="Elvebakken Kafé AS åpen i raden for «Registrert regnskapsfører»: klienten har bare gitt Merverdiavgift, og alle tre fullmaktene i alternativet har tykk kant og merket Mangler"></a></div>

*Konseptskisse, ikke et designforslag. Klikk på bildet for full størrelse.*

---
## Scenario: pakke med nesten likt navn

**Situasjon:** Byrået ba Fjordbakeriet AS gi Sykefravær med personopplysninger av særlig kategori, men klienten ga pakken Sykefravær. Dette er to ulike pakker.

**Det byrået gjør:** Åpner klienten i listen, ser hva klienten ga, og ber klienten gi riktig pakke. Da slipper byrået å gå via support. Når pakken er gitt, kan byrået legge til klienten.

<div style="max-width:720px"><a href="/images/authorization/systemuser/2026-11-09/ux-fjordbakeriet.png" title="Åpne skissen i full størrelse" style="display:block"><img src="/images/authorization/systemuser/2026-11-09/ux-fjordbakeriet.png" alt="Fjordbakeriet AS åpen i raden for «Registrert regnskapsfører»: Regnskapsfører lønn og Lønn med personopplysninger av særlig kategori har stiplet kant, og Sykefravær med personopplysninger av særlig kategori har tykk kant og merket Mangler, fordi klienten har gitt Sykefravær, som er en annen tilgangspakke"></a></div>

*Konseptskisse, ikke et designforslag. Klikk på bildet for full størrelse.*

---
## Scenario: klienten mangler like mye til flere alternativer

**Situasjon:** Kystlinjen Eiendom AS har gitt Lønn og begge pakkene med særlig kategori. Hvert alternativ mangler én fullmakt: Regnskapsfører lønn til «Registrert regnskapsfører» og A-ordningen til «Uten regnskapsførerrolle». Klienten står blant dem som mangler noe i begge radene. Listen viser hva som mangler for hvert alternativ, og Altinn peker ikke på et bestemt alternativ.

**Det byrået gjør:** Avklarer kundeforholdet. Er byrået regnskapsfører, registrerer klienten det i Enhetsregisteret. Ellers kan klienten gi A-ordningen direkte.

<div style="max-width:720px"><a href="/images/authorization/systemuser/2026-11-09/ux-kystlinjen.png" title="Åpne skissen i full størrelse" style="display:block"><img src="/images/authorization/systemuser/2026-11-09/ux-kystlinjen.png" alt="Kystlinjen Eiendom AS åpen i raden for «Registrert regnskapsfører»: Regnskapsfører lønn har tykk kant og merket Mangler og kommer fra regnskapsførerrollen, de to pakkene med særlig kategori har stiplet kant, og klienten mangler også A-ordningen til «Uten regnskapsførerrolle»"></a></div>

*Konseptskisse, ikke et designforslag. Klikk på bildet for full størrelse.*

---
## Scenario: klienten står ikke i listen

**Situasjon:** Byrået finner ikke Granly Hage. Det kan skyldes en skrivefeil, at virksomheten ikke har gitt noe, eller at de har gitt fullmakten til en annen virksomhet. Listen viser bare virksomheter som har gitt byrået en fullmakt, så siden viser ikke noe om virksomheten.

**Det byrået gjør:** Sjekker søket, og ber virksomheten sjekke at de har gitt fullmakten til riktig organisasjonsnummer.

<div style="max-width:720px"><a href="/images/authorization/systemuser/2026-11-09/ux-sok-uten-treff.png" title="Åpne skissen i full størrelse" style="display:block"><img src="/images/authorization/systemuser/2026-11-09/ux-sok-uten-treff.png" alt="Søk etter Granly Hage uten treff, med forklaring om at en virksomhet vises først når den har gitt Tallmakerne AS en fullmakt"></a></div>

*Konseptskisse, ikke et designforslag. Klikk på bildet for full størrelse.*

---
## Scenario: klienten er slettet i Enhetsregisteret

**Situasjon:** Siden skjuler slettede klienter til byrået slår på **Vis slettede**. Byrået kan ikke legge dem til. Enhetsregisteret slettet Gamle Verksted AS mens klienten var knyttet til Personalportalen.

**Det byrået gjør:** Fjerner klienten fra systembrukeren når byrået ikke trenger klienten lenger. Til da har systembrukeren fortsatt fullmakten, fordi det kan være behov for å rapportere for klienten.

<div style="max-width:720px"><a href="/images/authorization/systemuser/2026-11-09/ux-slettede.png" title="Åpne skissen i full størrelse" style="display:block"><img src="/images/authorization/systemuser/2026-11-09/ux-slettede.png" alt="Gruppen Slettede klienter med to klienter. Gamle Verksted AS har Personalportalen fortsatt, og kan fjernes"></a></div>

*Konseptskisse, ikke et designforslag. Klikk på bildet for full størrelse.*

---
## Scenario: byrået fjerner fullmakter når virksomheten bestemmer

**Situasjon:** Rapportrobot har «Virksomheten bestemmer», og har fått Sykefravær-pakken og Lønn for Havbris Fiskeoppdrett AS. Byrået åpner klienten i raden for klientene og klikker **Slett fullmakt** på Sykefravær-pakken og Lønn. Endringen gjelder med en gang, som for en ansatt i dag.

**Det byrået ser etterpå:** Har systembrukeren ingen fullmakter igjen fra klienten, står klienten under **Kan få disse klientene**. **Slett alle** fjerner alle fullmaktene fra klienten på én gang.

Når virksomheten bestemmer, finnes det ikke noe forslag fra leverandøren, verken for egen virksomhet eller for klienter. De tidligere scenariene der byrået velger noe annet enn forslaget, er derfor tatt ut.

<div style="max-width:720px"><a href="/images/authorization/systemuser/2026-11-09/ux-vb-endre.png" title="Åpne skissen i full størrelse" style="display:block"><img src="/images/authorization/systemuser/2026-11-09/ux-vb-endre.png" alt="Rapportrobot med Havbris Fiskeoppdrett AS åpen under Har disse klientene: Sykefravær med personopplysninger av særlig kategori og Lønn med Slett fullmakt, de to andre fullmaktene med Gi fullmakt, og knappene Gi alle og Slett alle"></a></div>

*Konseptskisse, ikke et designforslag. Klikk på bildet for full størrelse.*

---
## Klienten ser systembrukerne hos byrået

Klienten ser systembrukere hos byrået på samme måte som byråets ansatte, uansett om leverandøren eller virksomheten bestemmer. De står i den vanlige listen under **Brukere** når klienten slår på **Vis brukere med klienttilgang**, ikke under byrået. Linjen under navnet viser hvilket byrå fullmakten går gjennom.

- Klienten kan ikke fjerne fullmakter fra en ansatt eller en systembruker hos byrået, verken enkelte fullmakter eller alle.
- Klienten kan fjerne en fullmakt de har gitt byrået direkte. Da mister både ansatte og systembrukere den.
- Fullmakter fra revisor- eller regnskapsførerrollen forsvinner bare hvis klienten endrer rollen i Enhetsregisteret.
- Klienten ser én rad for systembrukeren, også når klienten er knyttet til flere fullmaktssett. Siden viser alle fullmaktene systembrukeren har fra klienten, uten sett.

<div style="display:flex;gap:16px;align-items:flex-start"><a href="/images/authorization/systemuser/2026-11-09/ux-klienten-ser-byraa.png" title="Åpne skissen i full størrelse" style="flex:1 1 0;min-width:0"><img src="/images/authorization/systemuser/2026-11-09/ux-klienten-ser-byraa.png" alt="Brukere hos Fjellvik Bygg AS med Vis brukere med klienttilgang slått på: én flat liste med to ansatte i Fjellvik, Tallmakerne AS med merket Regnskapsfører, Ola Nordmann og Personalportalen med merket Systembruker, der de to siste har linjen Regnskapsfører for Tallmakerne AS"></a><a href="/images/authorization/systemuser/2026-11-09/ux-klienten-ser-systembruker.png" title="Åpne skissen i full størrelse" style="flex:1 1 0;min-width:0"><img src="/images/authorization/systemuser/2026-11-09/ux-klienten-ser-systembruker.png" alt="Siden for Personalportalen sett fra Fjellvik Bygg AS: området Personale åpent med de fire tilgangspakkene systembrukeren har fra klienten gjennom Tallmakerne AS, uten sett og uten knapper for å slette dem"></a></div>

*Konseptskisser, ikke designforslag. Antall tjenester per tilgangspakke er eksempler. Klikk på et bilde for full størrelse.*

---
## Mer informasjon

- [Slik ber du om systembruker i dag](/nb/authorization/guides/system-vendor/system-user/systemuserrequest/)
- [Slik endrer du rettighetene til en systembruker](/nb/authorization/guides/system-vendor/system-user/changerequest/)
- [Klientdelegering for systemleverandører](/nb/authorization/guides/system-vendor/system-user/client-delegation/)
- [Slik ber du om fullmakt fra en annen part med tilgangsstyrings-API-et](/nb/authorization/guides/system-vendor/access-management/#be-om-fullmakt-fra-en-annen-part)
- [Slik godkjenner virksomheten en systembruker](/nb/authorization/guides/end-user/system-user/accept-request/)
- [Vedtakene og de åpne valgene, presentasjonen for teamet](../diskusjonsgrunnlag/)
- [Arbeidet på GitHub, epic for systembrukermodellen](https://github.com/Altinn/altinn-auth/issues/4510)

---
## Reglene bak skissene: synlighet

| Regel | Hva den betyr |
|---|---|
| R1 | **Brukere** viser alle systembrukere virksomheten eier, i samme liste som personer og virksomheter. Systembrukerne står der alltid, også når **Vis brukere med klienttilgang** er slått av. |
| R2 | **Klientadministrasjon** og klientens side viser også systembrukere som kan få klienter: alle der virksomheten bestemmer, og dem med fullmaktssett (R26). |
| R3 | Det går fram at raden er en systembruker, og hvilket system og hvilken leverandør den tilhører. |
| R3a | På **Brukere** er en systembruker én rad med systemnavnet, også hos klienten. Siden for systembrukeren ligner siden for en ansatt: den viser fullmaktene for egen virksomhet og merket **Har klienttilgang**, men ikke settene. I Klientadministrasjon står hvert fullmaktssett som en rad under systembrukeren, og siden for raden heter system + navnet på settet. En systembruker uten sett er én rad også der. Klienten ser alle fullmaktene systembrukeren har fra klienten, uten sett. |
| R4 | Virksomheten oppretter ikke systembrukere med **Ny bruker**. De kommer fra en forespørsel fra leverandøren, eller fra siden **Systembrukere** når virksomheten velger et system selv. |

---
## Reglene bak skissene: leverandøren bestemmer

| Regel | Hva den betyr |
|---|---|
| R5 | Siden viser tilgangspakker og enkelttjenester uten knapper for å fjerne eller legge til enkelte fullmakter. |
| R6 | Virksomheten kan slette hele systembrukeren, med alle fullmakter og klientdelegeringer. Knappen heter **Slett bruker** på siden for systembrukeren, som for andre brukere, og **Slett systembruker** på siden for hvert sett. Bekreftelsen sier hva systembrukeren mister for virksomheten selv og for klientene, at alle settene og klientkoblingene forsvinner, og at leverandøren må sende en ny forespørsel. Hvem som kan slette, avhenger av siden (vedtatt 11. desember 2026). På **Brukere** holder det å være tilgangsstyrer når systembrukeren ikke har klienttilgang (Agent). Har den klienttilgang, må du være hovedadministrator. I Klientadministrasjon holder det å være klientadministrator når systembrukeren ikke har forholdet for egen virksomhet (Rightholder). Har den det, må du være hovedadministrator. Hovedadministrator betyr tilgangspakken Hovedadministrator, og det holder ikke å være både tilgangsstyrer og klientadministrator. Har brukeren ikke lov, er knappen slått av, med en forklaring. Systembrukeren forsvinner fra listen med en gang, og Altinn fjerner resten av fullmaktene noen minutter senere. |
| R7 | Siden forklarer at leverandøren bestemmer fullmaktene, og at endringer kommer som en endringsforespørsel. |
| R8 | Siden for en rad viser bare det fullmaktssettet. Virksomheten knytter klienten til settet og gir hele settet. En klient kan være knyttet til flere sett, altså flere rader. |
| R8a | Leverandøren kan legge til, endre og slette fullmaktssett. Et nytt sett blir en ny rad under systembrukeren, uten klienter, sortert alfabetisk etter navnet som de andre radene. Når leverandøren endrer eller sletter et sett, blir fullmaktene klientene har gitt, stående. Sletter leverandøren det siste settet, blir systembrukeren stående i Klientadministrasjon med raden **Alle fullmakter**. Når leverandøren fjerner låsen, sletter Altinn alle settene (R25). |
| R8b | Etter settene står alltid en rad, **Alle fullmakter**. Navnet er ikke bestemt. Raden viser alle fullmaktene systembrukeren har fra hver klient. Fullmakter som ikke er i noe sett, kan virksomheten slette én og én. Fullmakter som er i et sett, har teksten «I bruk i et alternativ» i stedet for knappen, men raden sier ikke hvilket sett de er i. Teksten står til høyre, der knappen ellers står (vedtatt 4. desember 2026). Virksomheten kan ikke gi fullmakter her. Alle fullmaktene er blå, som i R9a, fordi systembrukeren har dem. |
| R9 | Virksomheten kan ikke knytte en klient til et sett klienten ikke oppfyller. Siden for raden viser klienten likevel. Når byrået åpner klienten, ser de hva klienten har gitt, og hva som mangler til settet. Altinn vurderer hvert sett for seg. |
| R9a | Når byrået åpner en klient i en rad, har hver fullmakt i alternativet én av tre farger. Blå: systembrukeren har den fra klienten, også gjennom et annet alternativ. Grå: byrået har den fra klienten, men har ikke gitt den til systembrukeren. Rød med merket **Mangler**: klienten har ikke gitt den til byrået. Tekstene under forklarer fargene, så de kan leses uten farge. |
| R9b | Trekker klienten tilbake en del av settet, beholder systembrukeren resten. Klienten står under **Mangler noe av alternativet**, med det som mangler. Altinn fjerner ikke resten og flytter ikke klienten til et annet sett. Gir klienten fullmakten igjen, kan byrået legge klienten til på nytt, og da gis bare det som mangler (vedtatt 3. desember 2026). |
| R10 | Virksomheten kan fjerne en klient fra settet i raden. Altinn fjerner alle fullmaktene i settet fra systembrukeren, også dem som ligger i et annet sett. Har klienten et annet sett med de samme fullmaktene, blir det settet ufullstendig. |
| R10a | Påvirker fjerningen andre sett, sier bekreftelsen hvilke sett som mister noe, og hvilke fullmakter systembrukeren mister. Altinn fjerner ingenting før virksomheten bekrefter. Forslaget til API krever `confirm=true` på samme måte. Påvirker fjerningen ingen andre sett, er bekreftelsen som før. |
| R11 | Virksomheten kan knytte mange klienter til settet i raden samtidig, med **Legg til alle**. Knappen gjelder bare klienter som ikke har hele settet fra før. |
| R11a | Uansett hvilken rad virksomheten åpner, viser klienten fullmakter systembrukeren har fra klienten gjennom andre sett. Ingen fullmakt skal være skjult. |
| R12 | Siden skjuler slettede klienter som standard, med et valg for å vise dem. |

---
## Reglene bak skissene: virksomheten bestemmer

| Regel | Hva den betyr |
|---|---|
| R13 | Virksomheten kan fjerne hver tilgangspakke og enkelttjeneste for seg. For klienter skjer det med **Slett fullmakt** og **Slett alle**, som for en ansatt i Klientadministrasjon i dag. |
| R14 | Virksomheten kan gi nye fullmakter, men bare det de selv har lov til å gi. Siden viser resten med en forklaring. |
| R15 | Det finnes ikke noe forslag fra leverandøren (endret 2. desember 2026). Fullmakter for egen virksomhet er gitt av virksomheten, direkte eller etter en forespørsel om fullmakt. Har leverandøren fjernet låsen, kan systembrukeren også ha fullmakter fra forespørselen kunden godkjente mens den var låst. Virksomheten kan fjerne alle. |
| R16 | En systembruker uten fullmakter forklarer at systemet ikke kan gjøre noe ennå, og har en tydelig inngang til å gi fullmakter. |
| R17 | Virksomheten kan slette hele systembrukeren, som i R6. Tilgangsstyreren kan også fjerne systembrukeren fra **Brukere** og legge den til igjen (R26). |
| R18 | For klientene er systembrukeren lik en vanlig ansatt med klienttilganger. For hver klient velger virksomheten tilgangspakker og enkelttjenester én og én, blant fullmaktene klienten har gitt. |
| R19 | Virksomheten kan bare gi en enkelttjeneste videre hvis klienten har gitt den som enkelttjeneste. Handlingene, for eksempel lese og skrive, følger det klienten har gitt. |
| R20 | Systembrukeren har ingen fullmaktssett, så den har ingen fullmakter fra en ny klient før virksomheten gir dem, med **Gi fullmakt** eller **Gi alle** for klienten. Siden har ikke **Legg til alle klienter** når virksomheten bestemmer. |

---
## Reglene bak skissene: felles

| Regel | Hva den betyr |
|---|---|
| R21 | Trekker en klient tilbake en fullmakt, forsvinner klientdelegeringene til systembrukeren automatisk, og virksomheten får vite det. |
| R22 | Bare den som har myndighet, ser handlingene. Den som ikke er tilgangsstyrer eller klientadministrator, ser det samme som i dag. |
| R23 | Lenker fra siden **Systembrukere** leder til de nye sidene, ikke til den gamle klientsiden. |
| R24 | Systembrukerens side viser hvem som bestemmer fullmaktene. Hvordan, har vi ikke bestemt. |
| R25 | Leverandøren kan fjerne låsen uten at virksomheten må godkjenne det. Da bestemmer virksomheten fullmaktene, og Altinn sletter fullmaktssettene uten å fjerne fullmakter. En systembruker som har vært åpen, kan ikke bli låst igjen. Bare leverandøren kan fjerne låsen. Virksomheten kan ikke fjerne den selv, med mindre den selv er leverandør av systemet. |
| R26 | Forespørselen bestemmer hvor systembrukeren står. Med `vendorLocked: false` står den på **Brukere** og i Klientadministrasjon fra godkjenningen. Med `vendorLocked: true` står den på **Brukere**, og i Klientadministrasjon hvis forespørselen har fullmaktssett. Legger leverandøren til det første settet eller fjerner låsen, kommer systembrukeren inn i Klientadministrasjon. Systembrukeren blir stående når den siste fullmakten, klienten eller det siste settet er borte (vedtatt 8. desember 2026). Klientadministratoren kan fjerne systembrukeren fra Klientadministrasjon, med alle klientene, og legge den til igjen. Det gjelder alle låste systembrukere med fullmaktssett og alle åpne. En låst systembruker som klientadministratoren legger til igjen, har ingen klienter. Tilgangsstyreren kan fjerne systembrukeren fra **Brukere**, med alle fullmaktene for egen virksomhet, og legge den til igjen, men bare når virksomheten bestemmer fullmaktene. Når leverandøren bestemmer, kan ingen fjerne den fra **Brukere**, bare slette den (vedtatt 11. desember 2026, erstatter vedtaket 8. desember om at ingen kan fjerne systembrukeren fra en liste). Kunden kan ikke legge en systembruker til en underenhet, så en underenhet får enten de samme fullmaktene som hovedenheten, eller sin egen systembruker fra en egen forespørsel. |
