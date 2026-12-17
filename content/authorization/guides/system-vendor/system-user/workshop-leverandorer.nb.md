---
title: "Systembruker – workshop med systemleverandører"
description: "Kort presentasjon av høyt sikkerhetsnivå og fullmaktssett for systembruker, med konseptskisser og spørsmål til systemleverandørene."
type: systemuser-discussion
arialabel: "Workshop om systembruker med systemleverandører"
hidden: true
outputs: [HTML]
build:
  list: never
  render: always
---
# Systembruker

## Høyt sikkerhetsnivå og fullmaktssett

Workshop med systemleverandører, 17. desember 2026

En nyhet som er klar, og en som kommer. Vi viser skisser og vil gjerne ha innspill.

---
## To nyheter for systembruker

| Nå: høyt sikkerhetsnivå | Kommer: fullmaktssett |
|---|---|
| Systembruker kan brukes på tjenester som krever sikkerhetsnivå 4, når tjenesteeieren har tillatt det. | Dere definerer flere fullmaktssett på én systembruker. Kunden velger sett når de legger til klienter. Virksomheten kan også bestemme fullmaktene selv. |

Det dere har laget i dag, virker som før. Fullmaktssett er under utvikling, og vi vil gjerne ha innspill nå.

---
## En systembruker er enten låst eller ikke låst

| Låst: leverandøren bestemmer | Ikke låst: virksomheten bestemmer |
|---|---|
| `vendorLocked: true` | `vendorLocked: false` |
| Dere bestemmer hvilke fullmakter systembrukeren skal ha. | Systembrukeren starter uten fullmakter. |
| Kunden godkjenner, men kan ikke legge til eller fjerne enkeltfullmakter. | Virksomheten gir og fjerner fullmakter selv, som for en person. |
| Slik er alle systembrukere i dag. | Dette er en ny mulighet. |

**I denne presentasjonen ser vi mest på låst systembruker.** Mot slutten viser vi kort en som ikke er låst.

---
## Fra «og» til «eller»

| I dag: klienten må ha gitt alt | Kommer: det holder å oppfylle ett sett |
|---|---|
| Tilgangspakke A **og** tilgangspakke B **og** tilgangspakke C | «Regnskapsfører» **eller** «Revisor» **eller** «Lønn og HR» |
| Byråer med ulike kundetyper trenger derfor flere systembrukere. | Én systembruker dekker alle kundetypene. Settene kan også ha enkelttjenester. |

Innenfor et sett må klienten fortsatt ha gitt alle fullmaktene. En klient kan være knyttet til flere sett.

---
## Dere lager settene, og kunden knytter klientene

| Dere som leverandør | Kunden |
|---|---|
| Definerer fullmaktssettene i forespørselen | Godkjenner forespørselen |
| Gir hvert sett et navn kunden forstår | Knytter klienter til settene |
| Kan legge til, endre og slette sett senere | Kan bruke **Legg til alle** for hvert sett |

Fullmaktene står i forespørselen, ikke i systemregisteret. Systemet må fortsatt være registrert.

---
## Regnskapsbyrået Tallmakerne bruker Personalportalen

Eksempel Programvare AS leverer Personalportalen og har laget to fullmaktssett.

| Fullmaktssett | Passer for | Innhold |
|---|---|---|
| **Registrert regnskapsfører** | Klienter som har registrert byrået som regnskapsfører | Regnskapsfører lønn<br>Lønn med personopplysninger av særlig kategori<br>Sykefravær med personopplysninger av særlig kategori |
| **Uten regnskapsførerrolle** | Klienter som gir fullmaktene direkte i Altinn | A-ordningen<br>Lønn<br>Lønn med personopplysninger av særlig kategori<br>Sykefravær med personopplysninger av særlig kategori |

I skissene heter et fullmaktssett «alternativ». Skissene viser hvordan løsningen virker. De er ikke ferdig design, og alle navn er fiktive.

---
## Systembrukere står sammen med andre brukere

<div style="display:flex;gap:32px;align-items:flex-start;flex-wrap:wrap"><a href="/images/authorization/systemuser/2026-12-17/workshop-brukere.png" title="Åpne skissen i full størrelse" style="flex:3 1 480px;min-width:0"><img src="/images/authorization/systemuser/2026-12-17/workshop-brukere.png" alt="Brukere for Tallmakerne AS: personer og systembrukerne Egen integrasjon, Personalportalen, Rapportrobot og SmartRegnskap i samme liste"></a><div style="flex:2 1 320px;min-width:0">

- Hver systembruker er én rad, i samme liste som personer og virksomheter.
- Systembrukeren står på **Brukere** rett etter at kunden har godkjent.
- Kunden godkjenner forespørselen som i dag.

**Spørsmål til dere:** Hva må dere endre i veiledninger og lenker når systembrukerne står her?

*Konseptskisse, ikke ferdig design. Klikk på bildet for full størrelse.*

</div></div>

---
## Hvert sett er en rad i Klientadministrasjon

<div style="display:flex;gap:32px;align-items:flex-start;flex-wrap:wrap"><a href="/images/authorization/systemuser/2026-12-17/workshop-klientadm.png" title="Åpne skissen i full størrelse" style="flex:3 1 480px;min-width:0"><img src="/images/authorization/systemuser/2026-12-17/workshop-klientadm.png" alt="Klientadministrasjon, fanen Brukere: Personalportalen er åpen med radene Registrert regnskapsfører og Uten regnskapsførerrolle. Rapportrobot er én rad"></a><div style="flex:2 1 320px;min-width:0">

- Personalportalen er én systembruker med ett token, men har to rader.
- Navnet dere gir settet, er det kunden ser.
- Navnet må finnes på bokmål, nynorsk og engelsk.

**Spørsmål til dere:** Vil dere lage sett per kundetype, per produkt eller begge deler? Hvor mange trenger dere?

*Konseptskisse, ikke ferdig design. Klikk på bildet for full størrelse.*

</div></div>

---
## Raden viser hvilke klienter som passer

<div style="display:flex;gap:32px;align-items:flex-start;flex-wrap:wrap"><a href="/images/authorization/systemuser/2026-12-17/workshop-rad.png" title="Åpne skissen i full størrelse" style="flex:3 1 480px;min-width:0"><img src="/images/authorization/systemuser/2026-12-17/workshop-rad.png" alt="Raden Registrert regnskapsfører: Eksempelklient AS er lagt til, Fjellvik Bygg AS mangler noe av alternativet, og seks klienter har ikke gitt fullmaktene"></a><div style="flex:2 1 320px;min-width:0">

- Byrået ser hvem som er lagt til, hvem som mangler noe, og hva de mangler.
- Passer klienten i et annet sett, står det på klienten.
- En klient kan være lagt til i flere sett.

**Spørsmål til dere:** Hva trenger byråene å se her for å slippe å kontakte dere?

*Konseptskisse, ikke ferdig design. Klikk på bildet for full størrelse.*

</div></div>

---
## «Legg til alle» gjelder ett sett

<div style="display:flex;gap:32px;align-items:flex-start;flex-wrap:wrap"><a href="/images/authorization/systemuser/2026-12-17/workshop-leggtil.png" title="Åpne skissen i full størrelse" style="flex:3 1 480px;min-width:0"><img src="/images/authorization/systemuser/2026-12-17/workshop-leggtil.png" alt="Bekreftelse: Legge til 2 klienter i Personalportalen – Uten regnskapsførerrolle? Personalportalen får fullmaktene for Nordavind Bygg AS og Solvang Transport AS"></a><div style="flex:2 1 320px;min-width:0">

- Byrået legger til alle klientene som oppfyller settet.
- Systembrukeren får hele settet fra hver klient.
- Vi foreslår et API som gjør det samme, for mange klienter i ett kall.

**Spørsmål til dere:** Vil dere knytte klienter gjennom API-et, eller gjør byrået det selv?

*Konseptskisse, ikke ferdig design. Klikk på bildet for full størrelse.*

</div></div>

---
## Byrået ser hva klienten må gi

<div style="display:flex;gap:32px;align-items:flex-start;flex-wrap:wrap"><a href="/images/authorization/systemuser/2026-12-17/workshop-mangler.png" title="Åpne skissen i full størrelse" style="flex:3 1 480px;min-width:0"><img src="/images/authorization/systemuser/2026-12-17/workshop-mangler.png" alt="Elvebakken Kafé AS åpnet i alternativet Registrert regnskapsfører: tre fullmakter er merket Mangler, med forklaring på hva klienten må gjøre"></a><div style="flex:2 1 320px;min-width:0">

- Elvebakken Kafé har ikke gitt noe av settet, så byrået kan ikke legge dem til.
- Siden forklarer hva som mangler, og hvor fullmakten kommer fra.
- Klienten må gi fullmaktene selv.

**Spørsmål til dere:** Hvordan får dere klientene til å gi fullmaktene i dag? Hva stopper dem?

*Konseptskisse, ikke ferdig design. Klikk på bildet for full størrelse.*

</div></div>

---
## Ikke låst: virksomheten gir fullmakter selv

<div style="display:flex;gap:32px;align-items:flex-start;flex-wrap:wrap"><a href="/images/authorization/systemuser/2026-12-17/workshop-vb-bruker.png" title="Åpne skissen i full størrelse" style="flex:3 1 480px;min-width:0"><img src="/images/authorization/systemuser/2026-12-17/workshop-vb-bruker.png" alt="Siden for systembrukeren Egen integrasjon: Skattegrunnlag og A-ordningen har knappen Slett fullmakt, og siden har knappen Gi fullmakt"></a><div style="flex:2 1 320px;min-width:0">

- Systembrukeren starter uten fullmakter.
- Virksomheten bruker **Gi fullmakt** og **Slett fullmakt**.
- De kan bare gi fullmakter de selv har lov til å gi.
- Dere kan be om flere fullmakter for egen virksomhet med en forespørsel.

**Spørsmål til dere:** Når passer det for dere at kunden bestemmer selv? Hva må systemet da tåle?

*Konseptskisse, ikke ferdig design. Klikk på bildet for full størrelse.*

</div></div>

---
## Ikke låst: byrået velger fullmakter for hver klient

<div style="display:flex;gap:32px;align-items:flex-start;flex-wrap:wrap"><a href="/images/authorization/systemuser/2026-12-17/workshop-vb-klient.png" title="Åpne skissen i full størrelse" style="flex:3 1 480px;min-width:0"><img src="/images/authorization/systemuser/2026-12-17/workshop-vb-klient.png" alt="Siden for Rapportrobot i Klientadministrasjon: klienten Nordavind Bygg AS er åpen, med knappen Gi fullmakt på hver pakke og Gi alle for klienten"></a><div style="flex:2 1 320px;min-width:0">

- Det finnes ingen fullmaktssett.
- Byrået åpner klienten og gir én og én fullmakt, eller bruker **Gi alle**.
- Byrået må gjøre dette for hver klient.

**Spørsmål til dere:** Er dette aktuelt for kunder med mange klienter, eller bør de bruke fullmaktssett?

*Konseptskisse, ikke ferdig design. Klikk på bildet for full størrelse.*

</div></div>

---
## Hvilken måte bør dere velge?

| Situasjon | Anbefaling |
|---|---|
| Systemet trenger alltid de samme fullmaktene, og bare dere skal kunne endre dem | **Låst**, som i dag |
| Byrået har mange klienter og vil legge dem til samtidig | **Låst**. Bare da finnes **Legg til alle** |
| Kundene trenger ulike fullmakter, eller behovet endrer seg ofte | **Ikke låst** |
| Kunden kan tilgangsstyring godt og vil bestemme alt selv | **Ikke låst** |
| Dere vil unngå mange endringsforespørsler for små justeringer | **Ikke låst**. Kunden justerer fullmaktene selv |

Er dere i tvil, velg låst. Dere kan fjerne låsen senere, men ikke låse en systembruker som har vært åpen.

---
## Det dere har laget i dag, virker som før

| Versjon 1: dagens API blir værende | Versjon 2: nytt API for det nye |
|---|---|
| Dagens systembrukere beholder fullmakter og klienter. | Støtter fullmaktssett og `vendorLocked`. |
| Altinn gjør pakkelisten på klientsystembrukere om til ett sett, «Standard». | Én systembruker kan ha fullmakter både for egen virksomhet og for klienter. |
| Vi varsler minst seks måneder før vi slutter å støtte versjon 1. | Dere tar det i bruk når dere trenger det. |

Ikke bestemt ennå: når versjon 2 kommer i testmiljøet og i produksjon, og når versjon 1 eventuelt stenges.

---
## Dette vil vi gjerne snakke om

1. **Fullmaktssettene:** Hvilke sett ville dere laget, og hva ville dere kalt dem?
2. **Hvem bestemmer:** Hvilke kunder bør bestemme fullmaktene selv?
3. **Klientene:** Hvem knytter klienter: dere gjennom API-et, eller byrået i Altinn?
4. **Endringer:** Hva skal skje hos kundene når dere trenger en ny fullmakt?
5. **Overgangen:** Hva må være på plass før dere kan ta i bruk versjon 2?
6. **Skissene:** Hva er uklart, og hva mangler for kundene deres?

Flere innspill etterpå? Bruk kanalen produkt-altinn-autorisasjon på Digdir Samarbeid i Slack.

[Se alle endringene for systemleverandører og virksomheter](../endringer-for-leverandorer/)
