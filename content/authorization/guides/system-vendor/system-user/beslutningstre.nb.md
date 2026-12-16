---
title: "Beslutningstre for systembruker"
description: "Vedtatte regler for opprettelse, forespørsel og delegering, med avklaringer til og med 5. november 2026."
hidden: true
disablePagefind: true
toc: true
outputs: [HTML]
build:
  list: never
  render: always
---
Dette beslutningstreet er oppdatert 11. desember 2026. [Åpne presentasjonen med UI-illustrasjoner](../diskusjonsgrunnlag/).

Trærne under «Vedtatt» viser regler, ikke åpne alternativer. Punktene under «Fortsatt åpent» er ikke besluttet. Tidligere valg om implisitt deteksjon er erstattet av et eksplisitt flagg.

## Vedtatt: Hvor rettighetskravene kommer fra

{{< mermaid >}}
graph TD
  START["Opprette systembruker"] --> FLOW{"Hvordan starter opprettelsen?"}
  FLOW -->|Leverandørforespørsel| REQUESTLISTS["Bruk forespørselens lister for egen virksomhet og fullmaktssett for klienter"]
  REQUESTLISTS --> INDEPENDENT["Ingen utfylling eller begrensning fra systemets rettighetskrav"]
  FLOW -->|Brukeren oppretter selv| VISIBLE["Velg et synlig system i systemregisteret"]
  VISIBLE --> REGISTERLISTS["Bruk rettighetskravene på det valgte systemet"]
{{< /mermaid >}}

Listene på systemet i systemregisteret gjelder bare i versjon 1, og når brukeren selv oppretter systembruker for et synlig system. I forespørselsflyten i versjon 2 angir leverandøren listene og fullmaktssettene uavhengig av systemets lister. Forespørselens krav trenger ikke være en delmengde av disse.

Ved aksept og senere delegering gjelder de lagrede kravene fra forespørselen, også hvis systemets lister er tomme eller endres. Kontroll av gyldige rettigheter, systemeierskap og delegeringsmyndighet gjelder fortsatt. Systemregisteret er fortsatt kilde til systemets identitet og annen relevant metadata.

Synlig system i opprettelsesvalget er et annet begrep enn synlighet for opprettede systembrukere i bruker- og klientoversiktene.

## Vedtatt: Forespørsel og validering

Vi lager `POST /authentication/api/v2/systemuser/request/vendor` med den utvidede forespørselen og kaller brukeren systembruker. Versjon 1 virker som før og får ingen nye felt. Vi varsler minst seks måneder før vi slutter å støtte versjon 1 (vedtatt 25. november 2026). Leverandørene får god dokumentasjon, men ikke annen hjelp til overgangen. Systembrukere fra versjon 1 får `vendorLocked=true`. Autentisering ligger nå i `altinn-auth`.

Forespørselen har to lister for egen virksomhet, pakker og enkeltrettigheter, og fullmaktssett for klienter. Fullmaktssettene er et objekt der nøkkelen er en id leverandøren velger. Settene har ingen rekkefølge, og Klientadministrasjon sorterer radene alfabetisk etter navnet på brukerens språk (endret 1. og 4. desember 2026). Når virksomheten knytter en klient til systembrukeren, viser vi til settet med id-en (vedtatt 18. november 2026). Navnet på det nye klientfeltet er ikke endelig fastsatt.

Systembruker for eget system uten systemregisteret skal være uten forhåndsdefinerte rettigheter, og kunne brukes for både egen virksomhet og klienter. Den skal dermed ha `vendorLocked=false`, typisk uten krav i forespørselen. Direkte Maskinporten-tilknytning er fortsatt et eget teknisk arbeidspunkt.

{{< mermaid >}}
graph TD
  REQUEST["Forespørsel om systembruker: lister og fullmaktssett"] --> FLAG{"vendorLocked?"}
  FLAG -->|Mangler| ERROR1["Valideringsfeil: vendorLocked er påkrevd i versjon 2"]
  FLAG -->|false| SETS{"Har forespørselen fullmaktssett?"}
  SETS -->|Ja| ERROR3["Valideringsfeil: fullmaktssett krever vendorLocked=true"]
  SETS -->|Nei| EMPTY{"Er listene for egen virksomhet tomme?"}
  EMPTY -->|Ja| FREE["Gyldig: Virksomheten bestemmer, ingen fullmakter ved aksept"]
  EMPTY -->|Nei| ERROR4["Valideringsfeil: lister krever vendorLocked=true"]
  FLAG -->|true| CONTENT{"Minst én pakke, rettighet eller ett fullmaktssett?"}
  CONTENT -->|Ja| PRESET["Gyldig: Leverandøren bestemmer, bindende krav"]
  CONTENT -->|Nei| ERROR2["Valideringsfeil: mangler fullmakter"]
{{< /mermaid >}}

Fullmaktssett (`clientAccessSets`) er bare lov med `vendorLocked=true` (vedtatt 23. november 2026). Det samme gjelder innhold i listene for egen virksomhet, `rights` og `accessPackages`. Tomme lister er lov (endret 2. desember 2026, erstatter vedtaket 26. oktober om initialt forslag). Når virksomheten bestemmer, velger byrået selv hva hver klient gir, så settene har ingen funksjon.

Gyldig kombinasjon betyr at reglene for flagg og lister er oppfylt. Øvrig validering og autorisasjon gjelder fortsatt.

For fullmaktssettene gjelder dette (vedtatt 24. november 2026):

- Utelatt `clientAccessSets` og `null` betyr ingen fullmaktssett. Et tomt objekt, et sett uten tilganger og samme tilgangspakke to ganger i ett sett gir 400.
- `action` i et fullmaktssett gir 400.
- Id-en kan ha små bokstaver, tall og bindestrek, og høyst 50 tegn.

Behandling av `null` og utelatte lister for egen virksomhet må beskrives i kontrakten.

## Vedtatt: Aksept og senere klientdelegering

{{< mermaid >}}
graph TD
  APPROVE["Forespørselen aksepteres"] --> CREATE["Systembrukeren opprettes"]
  CREATE --> LINKED["Systembrukeren knyttes til eieren med Rightholder, Agent eller begge, etter flagget og kravene i forespørselen"]
  CREATE --> OWN["Forespurte fullmakter for egen virksomhet delegeres"]
  CREATE --> CLIENTCONFIG["Fullmaktssettene lagres på systembrukeren som ramme for senere delegering"]
  CLIENTCONFIG --> LINK["En klient knyttes til systembrukeren"]
  LINK --> CHECK["Klienten står i en gruppe for hvert sett den oppfyller fullt ut. Brukeren knytter den til ett sett om gangen, eller med Legg til alle for settet"]
  CHECK --> DELEGATE["Deleger hele settet samlet"]
{{< /mermaid >}}

Ved `vendorLocked=false` har forespørselen verken innhold i listene eller fullmaktssett, og aksepten oppretter systembrukeren uten fullmakter (endret 2. desember 2026). Klienttilgangene delegerer virksomheten først når den knytter en klient til systembrukeren og velger dem. Aksept er alt eller ingenting på listene. Den som godkjenner, må alltid være tilgangsstyrer, uansett flagg. Er listene for egen virksomhet tomme, er det eneste Altinn kontrollerer ved aksept. Pakker og enkeltrettigheter kan deretter legges til og fjernes i GUI. Flagget gjelder både egen virksomhet og klienter.

Ved aksept lager Altinn assignment fra eieren til systembrukeren etter flagget og kravene (vedtatt 8. desember 2026, erstatter vedtaket 2. desember om Rightholder og Agent for alle):

- Med `vendorLocked=false` får systembrukeren alltid både Rightholder og Agent.
- Med `vendorLocked=true` gir lister for egen virksomhet Rightholder, også med bare enkeltrettigheter, og fullmaktssett gir Agent.
- Senere gir det første settet Agent, og den første fullmakten fra en endringsforespørsel gir Rightholder. Fjerner leverandøren låsen, får systembrukeren den som mangler.
- Rightholder eller Agent gir **Brukere**, og Agent gir Klientadministrasjon.
- Klientadministratoren kan fjerne Agent og legge den til igjen. Det fjerner alle klientene, og en låst systembruker som får Agent igjen, har ingen klienter. Tilgangsstyreren kan fjerne Rightholder og legge den til igjen, men bare med `vendorLocked=false`. Med `vendorLocked=true` kan ingen fjerne Rightholder. Alt forsvinner når noen sletter systembrukeren (vedtatt 11. desember 2026, erstatter vedtaket 8. desember om at ingen kan fjerne Rightholder eller Agent).
- Kunden kan ikke legge en systembruker til en underenhet, så en underenhet kan ikke få andre fullmakter enn hovedenheten gjennom systembrukeren til hovedenheten. Fullmakter gitt på hovedenheten gjelder alle underenhetene. Trenger en underenhet egne fullmakter, må leverandøren sende en egen forespørsel for underenheten, så den får sin egen systembruker.

Agent for systembrukere som ikke er agent-systembrukere i dag, krever at sikkerhetsvurderingen av klientfullmakter er godkjent.

## Vedtatt: Vanlige bruker- og klientflater

Alle systembrukere vises i brukeroversikten og den relevante klientdelegeringsoversikten, uavhengig av flagget.

{{< mermaid >}}
graph TD
  OPEN["Åpne systembrukeren på vanlig bruker- eller klientflate"] --> MODE{"vendorLocked?"}
  MODE -->|false| CHOOSE["Velg pakker og enkeltrettigheter innenfor virksomhetens fullmakter. Ingen fullmaktssett"]
  MODE -->|true| CONTEXT{"Hvilke forhåndsdefinerte fullmakter håndteres?"}
  CONTEXT -->|Klient| SET["Brukeren åpner raden for ett fullmaktssett i Klientadministrasjon og knytter klienter som oppfyller settet"]
  SET --> ALL["Deleger hele settet samlet"]
  SET --> NONE["Velg ingen av fullmaktene"]
  CONTEXT -->|Egen virksomhet| VIEW["Se forhåndsdefinerte fullmakter på vanlig brukerside"]
  VIEW --> DELETE["Eneste endringshandling her: slett bruker og rettigheter samlet"]
{{< /mermaid >}}

Et fullmaktssett kan inneholde både pakker og enkeltrettigheter. Virksomheten kan ikke dele det opp, og leverandøren kan ikke utvide det. Oppfyller klienten flere sett, kan brukeren knytte den til flere av dem (vedtatt 10. november 2026). Fullmaktssett støtter ikke `action` i første versjon. Den særskilte klientdelegeringssiden for disse systembrukerne fjernes, slik at delegeringen håndteres ett sted.

Når virksomheten bestemmer, har systembrukeren ingen fullmaktssett, og flaten tilbyr ikke **Legg til alle klienter**. Det finnes ikke noe som sier hva klientene skal gi, og flaten skal ikke legge til alt klienten har gitt (10. og 23. november 2026).

For forhåndsdefinerte fullmakter for egen virksomhet kan enkeltpakker eller enkeltrettigheter ikke fjernes separat på brukersiden.

## Vedtatt: Leverandøren legger til nye fullmaktssett

{{< mermaid >}}
graph TD
  ADD["Leverandøren legger til et nytt fullmaktssett med eget endepunkt"] --> STORED["Altinn lagrer settet på systembrukeren"]
  STORED --> ROW["Settet blir en ny rad under systembrukeren i Klientadministrasjon, uten klienter"]
  ROW --> CLIENTS["Virksomheten legger klientene til selv"]
{{< /mermaid >}}

Leverandøren kan legge til, endre og slette fullmaktssett (endret 30. november 2026, erstatter vedtaket 23. november om at sett ikke kan endres eller slettes). Det som er delegert, endrer seg ikke. Kunden trenger ikke godkjenne et nytt, endret eller slettet sett (vedtatt 24. november og 3. desember 2026), et sett kan ikke stoppes for bruk, og modellen har ingen måte å si at et nytt sett erstatter et gammelt. Det er ingen grense for hvor mange sett en systembruker kan ha, så flaten må tåle mange rader. Legger leverandøren til et sett med en id som finnes på systembrukeren fra før, gir `POST` 200 uten endring når innholdet er likt, og 409 når innholdet er ulikt (vedtatt 24. november 2026). Endepunktet gjelder bare `vendorLocked=true`. Mot en systembruker med `vendorLocked=false` gir det valideringsfeil. Altinn vurderer «komplett» per sett: en klient kan være komplett i ett sett og mangle noe i et annet (vedtatt 23. november 2026). Mangler en klient like mye til flere sett, viser listen hva som mangler for hvert sett, uten å fremheve ett av dem. Listen viser bare virksomheter som har gitt byrået en fullmakt. Systembrukeren har fortsatt fullmakten for en klient som er slettet i Enhetsregisteret, fordi det kan være behov for å rapportere for klienten. Byrået kan fjerne klienten fra systembrukeren. Byrået får ikke varsel om nye sett eller endrede navn i første versjon (vedtatt 25. november 2026). Settene trenger ikke dekke de samme tjenestene. En leverandør kan for eksempel bruke ett sett per produkt eller modul den har solgt til kundene. Oftest vil settene trolig gjelde ulike kundetyper, men det har vi ikke fått tilbakemelding på ennå (vedtatt 25. november 2026). Klienten kan ikke fjerne fullmakter fra en ansatt eller en systembruker hos byrået, verken enkelte fullmakter eller alle. Klienten kan bare trekke fullmakten fra byrået. Altinn har en sperre mot det, men flaten ser i dag ut som om det går (vedtatt 25. november 2026). Altinn sammenligner tilgangspakkene i settet med pakkene klienten har gitt byrået, ikke tjenestene pakkene gir tilgang til. En annen pakke som gir tilgang til de samme tjenestene, teller ikke. Enkelttjenester i settet må klienten ha gitt som enkelttjenester. Grunnen er at Altinn gir klientfullmakter videre per pakke, og at innholdet i pakkene kan endre seg over tid (vedtatt 24. november 2026). Hvert fullmaktssett må ha et navn i feltet `name`. Navnet er et objekt med språkene `nb`, `nn` og `en`. Alle tre språkene er påkrevd (endret 25. november 2026 etter diskusjon). Andre språkkoder gir 400. Hvert navn kan ha høyst 100 tegn. Det er ren tekst uten linjeskift og HTML, og det kan ikke være tomt. Altinn fjerner mellomrom først og sist. Altinn viser navnet på språket brukeren har valgt. To sett på samme systembruker kan ikke ha samme navn på samme språk, og ikke det samme innholdet. Altinn skiller ikke mellom store og små bokstaver i navnet, og ser bort fra rekkefølgen på tilgangspakkene og enkeltrettighetene. I en forespørsel gir det 400, og mot et sett som finnes fra før, gir det 409. Navnet kan endres. Sender leverandøren en id som finnes fra før, med de samme tilgangene og et annet navn, endrer Altinn navnet og svarer 200. Tilgangene i settet kan endres med `PUT` (endret 30. november 2026). Endringsforespørselen virker ikke på fullmaktssett, og leverandøren kan ikke be om fullmakt for klienter. Når virksomheten bestemmer, må leverandøren derfor selv gi virksomheten beskjed når systemet trenger nye fullmakter for klienter, og virksomheten gir dem i Tilgangsstyring (vedtatt 25. november 2026). Når virksomheten bestemmer, gir endringsforespørselen 400. Leverandøren ber i stedet om flere fullmakter for egen virksomhet med API-et for forespørsler om fullmakt. Systembrukeren sender forespørselen selv, med et token leverandøren henter fra Maskinporten (vedtatt 25. november 2026).

Fullmaktene skal aldri bli usynlige. Uansett hvilket sett virksomheten åpner, viser flaten på klienten at systembrukeren har fullmakter fra klienten gjennom andre sett.

Eksisterende klientkoblinger flyttes ikke automatisk til nye systembrukere. Klientene må knyttes til de nye systembrukerne som opprettes med fullmaktssett. En klient kan være knyttet til mange systembrukere samtidig.

## Vedtatt: Forespørsel om flere fullmakter for egen virksomhet

Leverandøren kan be kunden om flere fullmakter for egen virksomhet med `/accessmanagement/api/v1/enduser/request`, det samme API-et som sluttbrukersystemer bruker i dag. Det gjelder bare med `vendorLocked=false`. For en systembruker med `vendorLocked=true` avviser Altinn forespørselen, og leverandøren bruker endringsforespørselen (endret 3. desember 2026 etter diskusjon i teamet). Forespørsel om fullmakter for klienter er ikke planlagt i denne endringen. Vedtatt 9. november 2026.

## Vedtatt: Tilbakekalling følger rettighetsgrunnlaget

{{< mermaid >}}
graph TD
  CLIENT["Klient delegerer til eiervirksomheten"] --> FORWARD["Eiervirksomheten videredelegerer til systembrukeren"]
  FORWARD --> REVOKE["Klientens delegering til eiervirksomheten slettes"]
  REVOKE --> CASCADE["Tilhørende videredelegeringer slettes"]
{{< /mermaid >}}

Dette gjelder både enkeltrettigheter og tilgangspakker, uavhengig av systembrukertype og flagg.

## Vedtatt: Flagget heter vendorLocked

Vedtatt 9. november 2026, og vi sender det på høring. Flagget heter `vendorLocked` og er påkrevd i versjon 2 av forespørselen, så det har ingen standardverdi. Forespørsler til versjon 1 gir alltid `vendorLocked=true`. Navnet erstatter forslaget `ownerControlledAccess`.

## Vedtatt: Legg til alle per sett

Vedtatt 23. november 2026. Klientlisten har én gruppe per fullmaktssett, og en klient står i gruppen for hvert sett den oppfyller fullt ut. Brukeren knytter klienter til ett sett om gangen, én og én eller med **Legg til alle** for settet. Knappen knytter bare klienter i gruppen som ikke er knyttet til settet fra før. En klient kan være knyttet til flere sett. **Legg til alle** finnes bare med `vendorLocked=true`. Se #5055, #5056 og #5057 i altinn-auth.

## Vedtatt: Én rad for systembrukeren, og en rad per sett i Klientadministrasjon

Vedtatt 23. november 2026, endret 25. november 2026. På **Brukere** er en systembruker én rad med systemnavnet, hos byrået og hos klienten. Siden for systembrukeren viser fullmaktene for egen virksomhet, merket **Har klienttilgang** når systembrukeren har klienter, og **Slett bruker**, men ikke settene (endret 1. desember 2026). I **Klientadministrasjon** står hvert fullmaktssett som en rad under systembrukeren. En systembruker uten sett, for eksempel med `vendorLocked=false`, er én rad også der. Klienten ser alle fullmaktene systembrukeren har fra klienten, uten sett.

{{< mermaid >}}
graph TD
  SU["Én systembruker, ett token, én externalRef"] --> USERS["Brukere: én rad. Siden viser egen virksomhet og settene"]
  SU --> ROW1["Klientadministrasjon: rad for sett 1"]
  SU --> ROW2["Klientadministrasjon: rad for sett 2"]
  ROW1 --> OPEN["Åpnet rad viser bare det settet: klienter som er lagt til, klienter virksomheten kan legge til og klienter som mangler noe, og én Legg til alle"]
{{< /mermaid >}}

- Radene er bare visning. Datamodellen er uendret: én systembruker, ett token og summen av fullmaktene i settene klienten er knyttet til.
- BFF-en i frontend deler systembrukeren i rader. Vi endrer ikke API-et i Authentication for listene.
- Siden for et sett heter system + `name` på settet. `name` er påkrevd (vedtatt 25. november 2026).
- Virksomheten kan knytte samme klient til flere rader. Systembrukeren får summen.
- **Slett systembruker** sletter hele systembrukeren, med alle settene. Bekreftelsen sier det. Ved siden av står en knapp som bare fjerner systembrukeren fra Klientadministrasjon, med alle klientene (se «Fjerne og slette systembrukere»).
- API-et for å knytte en klient viser til systembrukeren, id-en til settet og klienten.
- Altinn vurderer «komplett» per rad.
- Uansett hvilken rad virksomheten åpner, viser flaten på klienten fullmakter systembrukeren har fra klienten utenfor settet.

## Vedtatt: Fjerne og slette systembrukere

Vedtatt 11. desember 2026. Erstatter vedtaket 8. desember om at ingen kan fjerne Rightholder eller Agent. Hvem som kan slette systembrukeren, avhenger av siden og av forholdene systembrukeren har til virksomheten.

{{< mermaid >}}
graph TD
  START["Brukeren åpner systembrukeren"] --> PAGE{"Hvilken side?"}
  PAGE -->|Brukere| B_ACT{"Fjerne fra listen eller slette?"}
  PAGE -->|Klientadministrasjon| K_ACT{"Fjerne fra listen eller slette?"}
  B_ACT -->|Fjerne| B_LOCK{"vendorLocked?"}
  B_LOCK -->|false| B_REM["Tilgangsstyreren fjerner Rightholder med fullmaktene for egen virksomhet, og kan legge den til igjen"]
  B_LOCK -->|true| B_NO["Ikke lov. Bare sletting"]
  B_ACT -->|Slette| B_AGENT{"Har systembrukeren Agent?"}
  B_AGENT -->|Nei| B_TS["Tilgangsstyrer kan slette"]
  B_AGENT -->|Ja| B_HADM["Hovedadministrator kan slette"]
  K_ACT -->|Fjerne| K_REM["Klientadministratoren fjerner Agent med alle klientene, og kan legge den til igjen uten klienter"]
  K_ACT -->|Slette| K_RH{"Har systembrukeren Rightholder?"}
  K_RH -->|Nei| K_KA["Klientadministrator kan slette"]
  K_RH -->|Ja| K_HADM["Hovedadministrator kan slette"]
  B_TS --> DEL["Authentication setter systembrukeren som slettet. Deretter fjerner Access Management forholdet på siden, og raden forsvinner"]
  B_HADM --> DEL
  K_KA --> DEL
  K_HADM --> DEL
  DEL --> SYNC["Når Register får statusen, fjerner Access Management resten"]
{{< /mermaid >}}

- **To knapper på begge sidene.** Den ene fjerner systembrukeren fra listen, med alle fullmaktene som hører til siden. Den andre sletter hele systembrukeren. Knappen for sletting heter **Slett bruker** på **Brukere** og **Slett systembruker** i Klientadministrasjon. Navnet på den andre knappen er ikke bestemt.
- **Knappen er slått av når brukeren ikke har lov**, med en forklaring. Authentication får et endepunkt som svarer på om den innloggede brukeren kan slette systembrukeren, og hvorfor ikke.
- **Hovedadministrator** betyr tilgangspakken Hovedadministrator. Det holder ikke å være både tilgangsstyrer og klientadministrator.
- **Authentication sletter først.** Feiler det, fjerner ikke GUI-et forholdet, og systembrukeren blir stående. Fra slettingen får systembrukeren ikke token.
- **Legge til igjen.** Klientadministratoren kan legge til alle låste systembrukere med fullmaktssett og alle åpne. Tilgangsstyreren kan legge til åpne systembrukere. UX har ikke tegnet funksjonen ennå.

Ikke avklart:

- Hvordan brukeren får vite at slettingen gikk bra, når ryddingen tar noen minutter.
- Om leverandørene trenger en tydeligere feilmelding når systembrukeren er slettet.
- Forslag fra tråden, ikke bekreftet av produkteierne: Et nytt fullmaktssett gir ikke Agent igjen, og settene blir stående når Agent fjernes.

Se #5259 og #4637 i altinn-auth.

## Vedtatt: Ingen fullmaktssett når virksomheten bestemmer

Vedtatt 23. november 2026.

- En forespørsel med `vendorLocked=false` og `clientAccessSets` gir valideringsfeil. Listene for egen virksomhet er fortsatt lov.
- Samme system kan ha systembrukere med `vendorLocked=true` og systembrukere med `vendorLocked=false`. Låsen hører til hver systembruker (vedtatt 25. november 2026).
- Bare leverandøren kan fjerne låsen. Virksomheten kan ikke fjerne den, med mindre virksomheten selv er leverandør av systemet. Da fjerner den låsen som leverandør (vedtatt 24. november 2026). En systembruker som har vært åpen, kan ikke låses igjen (vedtatt 10. november 2026).
- Fjerner leverandøren låsen (fra `true` til `false`), sletter Altinn fullmaktssettene. Klientene beholder det som er delegert, og virksomheten kan deretter endre fritt. Ingen fullmakter forsvinner. En endringsforespørsel som venter når leverandøren fjerner låsen, blir ugyldig, og kunden kan ikke godkjenne den (vedtatt 25. november 2026).
- Endepunktet for å legge til fullmaktssett gir valideringsfeil når `vendorLocked=false`.

## Fortsatt åpent: Ett valg om gangen

| Valg | Alternativer som må avklares |
|---|---|
| Fjerne låsen | Vedtatt 26. oktober, 10. november og 24. november 2026: bare leverandøren kan fjerne låsen, bare fra `vendorLocked=true` til `false`, og en åpen systembruker kan ikke låses igjen. Vedtatt 25. november 2026: leverandøren fjerner låsen med et eget endepunkt. Altinn logger det som en handling fra leverandøren, og tilgangsstyreren hos virksomheten får et varsel |
| Eksisterende Agent-brukere | Intern representasjon: videreføre med kompatibilitet eller overføre til utvidet modell. Klientene flyttes ikke automatisk |
| Navn og merker i grensesnittet | Om grensesnittet skal si «systembruker» i stedet for «systemtilgang», og hvordan det viser om leverandøren eller virksomheten bestemmer. Kom fra UX 24. november 2026 |
| Delvis tilbakekalling | Vedtatt 3. desember 2026, etter diskusjon i teamet og tilbakemelding fra en leverandør: systembrukeren beholder resten, og klienten står i raden med det som mangler. Altinn fjerner ikke resten og flytter ikke klienten til et annet sett. Alternativene var å fjerne hele klienttilknytningen, beholde resten eller bytte til et annet sett |
| Bytte Maskinporten-klient | Tillate bytte eller kreve ny bruker |

Presentasjonen har ett åpent valg per lysbilde. Fjerne låsen og delvis tilbakekalling er vedtatt, og radene viser vedtaket. De andre valgene er åpne.

## Tekniske detaljer som må beskrives videre

- Behandling av utelatte lister og `null` for egen virksomhet, og endrede forespørsler med samme eksterne referanse.
- Innholdsvalidering av lister og fullmaktssett ved forespørsel og aksept, uten sammenligning mot systemets rettighetskrav.
- Lagring, svarmodeller, godkjenningsbilde og kobling til standard bruker- og klientflater.
- Direkte Maskinporten-tilknytning, tokeninnhold og sporing av rettighetsgrunnlaget.
- Intern enum og kompatibilitet: betegnelsen systembruker avgjør ikke alene den tekniske migreringen.

Vedtak: avklaringer med RUNLAR etter møtet 16. oktober og oppfølgingen 19. oktober 2026. Oppdatert med Codex og Claude Code; teamet skal gjennomgå innholdet. UI-detaljene i presentasjonen er illustrasjoner, ikke dokumentasjon av implementert produkt.
