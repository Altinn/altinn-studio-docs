---
title: Komponenter
weight: 25
description: Oversikt over komponentene du kan bruke i appen.
toc: false
tags: [needsReview]
---

Her ser du komponentene du kan bruke i appen. Klikk på en komponent for å se innstillingene den har.

{{< jump-links >}}

## Skjema

Komponenter for datainnsamling.

{{< component-cards >}}
{{< component-card name="Lite tekstfelt" type="Input" >}}
`Input` gir brukere muligheten til å skrive fritekst eller tall.
{{< /component-card >}}
{{< component-card name="Stort tekstfelt" type="TextArea" >}}
`TextArea` brukes når brukeren skal kunne skrive inn tekst som går over flere linjer.
{{< /component-card >}}
{{< component-card name="Datovelger" type="Datepicker" >}}
`Date`-komponenten lar brukeren legge til strukturert formatert dato.
{{< /component-card >}}
{{< component-card name="Tidsvelger" type="TimePicker" >}}
`TimePicker` lar brukeren velge eller skrive inn et klokkeslett.
{{< /component-card >}}
{{< component-card name="Finn virksomhet" type="OrganizationLookup" >}}
`OrganizationLookup`-komponenten bruker organisasjonsnummer til å slå opp en organisasjon i Enhetsregisteret.
{{< /component-card >}}
{{< component-card name="Finn person" type="PersonLookup" >}}
`PersonLookup`-komponenten søker i det nasjonale folkeregisteret basert på fødselsnummer og etternavn.
{{< /component-card >}}
{{< /component-cards >}}

## Tekst

Komponenter for å vise tekst og informasjon.

{{< component-cards >}}
{{< component-card name="Tittel" type="Heading" >}}
`Heading` brukes til å strukturere innhold og skape hierarki på siden.
{{< /component-card >}}
{{< component-card name="Avsnitt" type="Paragraph" >}}
`Paragraph` brukes til løpende tekst og benyttes typisk i artikler, komponenter, hjelpetekster og lignende.
{{< /component-card >}}
{{< component-card name="Informativ melding" type="Panel" >}}
`Panel` kan brukes til å vise viktig informasjon til brukeren i ulike varianter (info, success, warning). Komponenten dekker hele bredden til siden.
{{< /component-card >}}
{{< component-card name="Varsel" type="Alert" >}}
`Alert` gir brukeren informasjon som det er ekstra viktig at de ser og forstår. Komponenten er designet for å fange brukernes oppmerksomhet. Teksten i varselet skal være kort og tydelig.
{{< /component-card >}}
{{< component-card name="Delelinje" type="Divider" >}}
`Divider` brukes for å skape et visuelt skille mellom innhold. Det er en enkel horisontal linje som strekker seg over tilgjengelig bredde.
{{< /component-card >}}
{{< component-card name="Tekst" type="Text" >}}
`Text`-komponenten viser tekst med eller uten ledetekst. Tekstverdien som vises kan f.eks. settes dynamisk via uttrykk.
{{< /component-card >}}
{{< component-card name="Tall" type="Number" >}}
`Number` viser et formatert tall med eller uten ledetekst.
{{< /component-card >}}
{{< component-card name="Dato" type="Date" >}}
`Date` er en komponent som viser formatert dato med eller uten ledetekst.
{{< /component-card >}}
{{< component-card name="Valgt alternativ" type="Option" >}}
`Option` viser teksten til et svaralternativ med eller uten ledetekst.
{{< /component-card >}}
{{< /component-cards >}}

## Flervalg

Komponenter for valg fra forhåndsdefinerte alternativer.

{{< component-cards >}}
{{< component-card name="Avmerkingsbokser" type="Checkboxes" >}}
`Checkboxes` gir brukerne mulighet til å velge ett eller flere alternativer. Den kan også brukes i tilfeller der brukeren skal bekrefte noe.
{{< /component-card >}}
{{< component-card name="Radioknapper" type="RadioButtons" >}}
`RadioButtons` er er ett eller fleer alternativ brukeren kan velge. Brukeren kan bytte mellom alternativene, men kan kun velge ett.
{{< /component-card >}}
{{< component-card name="Nedtrekksliste" type="Dropdown" >}}
`Dropdown` lar brukeren velge ett alternativ fra en liste.
{{< /component-card >}}
{{< component-card name="Nedtrekksliste med flere valg" type="MultipleSelect" >}}
`MultipleSelect` lar brukeren velge flere alternativer fra en liste.
{{< /component-card >}}
{{< component-card name="Likert-skala" type="Likert" >}}
`Likert` lar brukeren svare på flere påstander på samme skala.
{{< /component-card >}}
{{< /component-cards >}}

## Informasjon

Komponenter for å vise tilleggsinformasjon.

{{< component-cards >}}
{{< component-card name="Informasjon om eksemplaret" type="InstanceInformation" >}}
`InstanceInformation` viser informasjon om innsendingen, som dato, avsender og referansenummer.
{{< /component-card >}}
{{< component-card name="Bilde" type="Image" >}}
`Image` viser et bilde som er lastet opp til appen eller lastet inn fra en URL.
{{< /component-card >}}
{{< component-card name="Lyd" type="Audio" >}}
`Audio` spiller av en lydfil.
{{< /component-card >}}
{{< component-card name="Video" type="Video" >}}
`Video` spiller av en video.
{{< /component-card >}}
{{< component-card name="Lenke" type="Link" >}}
`Link` er en lenke til annet innhold. Komponenten kan vises som en klassisk lenke, eller som en knapp.
{{< /component-card >}}
{{< component-card name="IFrame" type="IFrame" >}}
`IFrame` viser HTML-innhold i en egen ramme i skjemaet.
{{< /component-card >}}
{{< component-card name="Oppsummering" type="Summary2" >}}
`Summary2` lar deg vise en oppsummering av enten en komponent, side eller layoutSet, enten i nåværende eller tidligere oppgaver. Den kan tilpasses for å dekke dine behov, og brukes også for å generere PDF.
{{< /component-card >}}
{{< /component-cards >}}

## Knapper

Handlingsknapper og navigasjon.

{{< component-cards >}}
{{< component-card name="Send inn" type="Button" >}}
`Button` brukes til å sende inn data, og flytte brukeren videre i prosessen.
{{< /component-card >}}
{{< component-card name="Egendefinert knapp" type="CustomButton" >}}
`CustomButton` brukes til å trigge egendefinerte handlinger på serveren.
{{< /component-card >}}
{{< component-card name="Navigasjonslinje" type="NavigationBar" >}}
`NavigationBar` viser sidene i skjemaet som en meny, så brukeren kan hoppe mellom dem.
{{< /component-card >}}
{{< component-card name="Navigasjonsknapper" type="NavigationButtons" >}}
`NavigationButtons` brukes til å navigere frem/tilbake mellom sider. Denne komponenten legges automatisk til når du legger til en ny side i Altinn Studio verktøyet.
{{< /component-card >}}
{{< component-card name="Utskrift" type="PrintButton" >}}
`PrintButton` brukes til å trigge utskriftsvisning av skjema.
{{< /component-card >}}
{{< component-card name="Forhåndsvis PDF" type="PDFPreviewButton" >}}
`PDFPreviewButton` lar brukeren se PDF-en før de sender inn.
{{< /component-card >}}
{{< component-card name="Start eksemplar" type="InstantiationButton" >}}
`InstantiationButton` brukes til å starte et eksemplar av en app ved bruk av [stateless-oppsettet.]({{<relref "/altinn-studio/v9/develop-a-service/process/stateless">}})
{{< /component-card >}}
{{< component-card name="Handlingsknapp" type="ActionButton" >}}
`ActionButton` starter en bestemt handling knyttet til den oppgaven i prosessen som brukerne er på. Oppgaven kan for eksempel være signering, bekreftelse eller avvisning.
{{< /component-card >}}
{{< /component-cards >}}

## Vedlegg

Komponenter for filopplasting.

{{< component-cards >}}
{{< component-card name="Liste over vedlegg" type="AttachmentList" >}}
`AttachmentList` viser en liste over vedlegg som er lastet opp i skjemaet, for den oppgaven de jobber på. Velg om alle vedlegg skal vises, eller kun et utvalg.
{{< /component-card >}}
{{< component-card name="Vedlegg" type="FileUpload" >}}
`FileUpload` lar brukeren laste opp vedlegg. Du kan styre hvilke filtyper som kan lastes opp, og legge til svaralternativer hvis brukeren skal merke hvert vedlegg med en forhåndsdefinert etikett.
{{< /component-card >}}
{{< component-card name="Bildeopplaster" type="ImageUpload" >}}
`ImageUpload` lar brukeren laste opp og ev. beskjære bilder.
{{< /component-card >}}
{{< /component-cards >}}

## Betaling

Komponenter for betalingsflyt.

{{< component-cards >}}
{{< component-card name="Betaling" type="Payment" >}}
`Payment` lar brukeren betale i betalingssteget.
{{< /component-card >}}
{{< component-card name="Betalingsdetaljer" type="PaymentDetails" >}}
`PaymentDetails` viser en oversikt over hva brukeren skal betale.
{{< /component-card >}}
{{< /component-cards >}}

## Signering

Komponenter for signeringsflyt.

{{< component-cards >}}
{{< component-card name="Signatarliste" type="SigneeList" >}}
`SigneeList` viser hvem som skal signere, og om de har signert.
{{< /component-card >}}
{{< component-card name="Signeringshandlinger" type="SigningActions" >}}
`SigningActions` viser knappene brukeren trenger for å signere eller sende inn.
{{< /component-card >}}
{{< component-card name="Signeringsdokumenter" type="SigningDocumentList" >}}
`SigningDocumentList` viser dokumentene brukeren skal signere.
{{< /component-card >}}
{{< /component-cards >}}

## Gruppering

Komponenter for å strukturere skjemaet.

{{< component-cards >}}
{{< component-card name="Gruppe" type="Group" >}}
`Group` brukes til å gruppere komponenter visuelt eller logisk.
{{< /component-card >}}
{{< component-card name="Rutenett" type="Grid" >}}
`Grid` brukes til å visuelt oppstille komponenter i en tabellvisning.
{{< /component-card >}}
{{< component-card name="Trekkspilliste" type="Accordion" >}}
`Accordion` er en sammenleggbar komponent som lar brukeren vise eller skjule innhold.
{{< /component-card >}}
{{< component-card name="Nestet trekkspilliste" type="AccordionGroup" >}}
`AccordionGroup` samler flere trekkspillister.
{{< /component-card >}}
{{< component-card name="Knappegruppe" type="ButtonGroup" >}}
`ButtonGroup` viser flere knapper ved siden av hverandre.
{{< /component-card >}}
{{< component-card name="Liste" type="List" >}}
`List` brukes til å presentere innholdsrike data til bruker i tabellformat. Hver rad i tabellen er velgbar. Komponenten støtter søk, sortering og paginering.
{{< /component-card >}}
{{< component-card name="Repeterende gruppe" type="RepeatingGroup" >}}
`RepeatingGroup` lar brukeren fylle ut de samme feltene flere ganger.
{{< /component-card >}}
{{< component-card name="Enkel tabell" type="SimpleTable" >}}
`SimpleTable` viser data fra datamodellen i en enkel tabell.
{{< /component-card >}}
{{< component-card name="Cards" type="Cards" >}}
`Cards` brukes til å vise ulike typer innhold (andre komponenter), i en kort-basert layout. Den kan brukes til å vise informasjon, bilder, lydklipp, videoer, og skjemakomponenter.
{{< /component-card >}}
{{< component-card name="Faner" type="Tabs" >}}
`Tabs` lar deg organisere og bytte mellom ulike innholdsseksjoner ved å klikke på overskriftene. Dette gir en plasseffektiv og ryddig måte å presentere informasjon på.
{{< /component-card >}}
{{< /component-cards >}}

## Avansert

Spesialiserte komponenter for avanserte bruksområder.

{{< component-cards >}}
{{< component-card name="Adresse" type="Address" >}}
`Address` lar brukeren fylle inn adresse, og appen finner poststedet ut fra postnummeret.
{{< /component-card >}}
{{< component-card name="Stedfeste i kart" type="Map" >}}
`Map` lar brukeren markere et sted i et kart.
{{< /component-card >}}
{{< component-card name="Egendefinert" type="Custom" >}}
`Custom` viser en komponent som utviklerne har laget selv.
{{< /component-card >}}
{{< component-card name="Tabell for underskjema" type="Subform" >}}
`Subform` viser oppføringene i et underskjema som en tabell i hovedskjemaet. Brukeren kan legge til, endre og slette oppføringer. [Slik setter du opp et underskjema]({{< relref "/altinn-studio/v9/develop-a-service/look-and-feel/subform" >}}).
{{< /component-card >}}
{{< /component-cards >}}
