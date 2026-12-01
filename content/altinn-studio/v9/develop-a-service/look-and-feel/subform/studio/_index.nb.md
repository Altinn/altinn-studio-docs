---
hidden: true
---

{{< notice info >}}
I denne delen av veiledningen bruker du for det meste **Utforming**-siden i Designer.
Klikk på **Utforming** i toppmenyen for å gå dit.
{{< /notice >}}

1. **Lag underskjemaet**
   På **Utforming** ser du et kort for hver oppgave i appen. Klikk på kortet **Legg til underskjema**.
   - Skriv inn **Navn på underskjema**. Navnet blir navnet på mappen til underskjemaet, så bruk et kort navn uten mellomrom og æ, ø og å.
   - Har du allerede en datamodell for underskjemaet, velger du den på fanen **Velg**. Vil du lage en ny, går du til fanen **Lag ny** og skriver inn **Navn på datamodell**. En ny datamodell får tre felter fra start: `property1`, `property2` og `property3`.
   - Klikk på **Lagre**.

   Underskjemaet får sitt eget kort på **Utforming**, ved siden av kortet for oppgaven.

   ![Kortet på Utforming der du lager et underskjema, med navn og ny datamodell fylt ut](/nb/altinn-studio/v9/develop-a-service/look-and-feel/subform/studio/create-subform-studio.png "Lage et underskjema")

2. **Utform underskjemaet**
   Klikk på **Utform** på kortet for underskjemaet. Du kommer da til sidene i underskjemaet, og kan legge til komponenter som i hovedskjemaet. Koble hvert felt til et felt i datamodellen for underskjemaet, og gi det en ledetekst. Ellers kan du ikke vise feltet i tabellen.
   Designer legger automatisk til komponenten **Knapp for å lukke underskjema** på hver side. Knappen tar brukeren tilbake til hovedskjemaet. Du kan slette den på sider som ikke skal ha den, men pass på at brukeren alltid kommer seg tilbake.

3. **Legg til en tabell for underskjema**
   Gå tilbake til **Oversikt** og klikk på **Utform** på kortet for oppgaven. Gå til siden i hovedskjemaet der tabellen skal ligge. I listen over komponenter går du til **Avansert** og velger **Tabell for underskjema**. Designer ber deg om en **Komponent ID**. Skriv inn en ID, for eksempel `kjoretoy-tabell`, og klikk på **Legg til**.

4. **Velg underskjemaet**
   Når du velger tabellen, ser du **Velg underskjemaet du vil bruke** i panelet til høyre. Velg underskjemaet i listen **Velg et underskjema**, og klikk på **Lagre**.
   Har du ikke laget underskjemaet ennå, kan du også klikke på **Opprett et nytt underskjema** her. Da fyller du ut de samme feltene som i steg 1.

5. **Sett opp kolonnene**
   Under **Valg for tabell** klikker du på **Legg til kolonne**. For hver kolonne gjør du dette:
   - Velg en komponent under **Velg komponenten fra underskjemaet som skal vises her**. Listen viser bare komponenter som har en ledetekst og er koblet til datamodellen. Under **Celleinnhold** ser du hvilket felt i datamodellen kolonnen viser.
   - Har komponenten flere felter, velger du hvilket felt kolonnen skal vise under **Velg et felt**.
   - Skriv inn en **Kolonnetittel**.
   - Klikk på knappen med haken for å lagre kolonnen.

   Er knappen grå, finner ikke Designer hvilket datamodellfelt komponenten er koblet til, og **Celleinnhold** er tomt. Sjekk at komponenten i underskjemaet er koblet til et felt i datamodellen.

   Åpner du en lagret kolonne på nytt, kan listen over komponenter se tom ut. Kolonnen er likevel satt opp riktig så lenge **Celleinnhold** viser et felt.

   ![Valg for tabell i Designer: Kolonne 1 er åpen med komponenten regnr, kolonnetittelen Registreringsnummer og celleinnholdet property1](/nb/altinn-studio/v9/develop-a-service/look-and-feel/subform/studio/add-subform-column-studio.png "Sette opp kolonnene")

{{< notice info >}}
Når du lager en ny datamodell for underskjemaet, setter Designer både minste og største antall oppføringer til 1. Brukeren kan da bare legge inn én oppføring. Slik endrer du antallet:

1. Gå til **Datamodell** i toppmenyen og velg datamodellen for underskjemaet i nedtrekkslisten.
2. Klikk på navnet til datamodellen øverst i treet.
3. På fanen **Metadata** fyller du ut **Minste mulige antall** og **Største mulige antall**. Med 0 som minste antall trenger ikke brukeren legge inn noen oppføringer. Med 0 som største antall er det ingen øvre grense.

Designer lagrer endringene automatisk.
{{< /notice >}}
