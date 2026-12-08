---
title: Formatere tekster
description: Slik bruker du markdown til å lage uthevet tekst, linjeskift, lenker og overskrifter.
weight: 20
toc: true
tags: [Reviewed, translate]
---

Du kan formatere de fleste tekstene i appen med markdown. Noen tekster kan du ikke formatere, for eksempel titlene på e-post, telefon og lenker i [bunnteksten]({{< relref "/altinn-studio/v9/develop-a-service/look-and-feel/footer" >}}). Under ser du de vanligste formateringene.

Se [Markdown Cheatsheet](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet) for flere formateringer og tips.

## Uthevede tekster

Slik gjør du ord eller setninger fete eller kursive:

```markdown
Dette er en _kursiv tekst_ laget med understrek.
Dette er også en *kursiv tekst* laget med stjerne.
```

```markdown
Dette er __fet tekst__ laget med understrek.
Dette er også **fet tekst**, men laget med stjerner!
```

## Linjeskift

Et enkelt `\n` gir ikke synlig linjeskift. Appen viser teksten på én linje. Vil du at teksten skal fortsette på en ny linje, bruker du to linjeskift etter hverandre (`\n\n`). Da lager appen et nytt avsnitt, men uten ekstra mellomrom, så teksten ser ut som den fortsetter på neste linje:

```markdown
Dette er en tekst.\n\nDette er en tekst på neste linje.
```

Alternativt kan du bruke HTML:
```markdown
Dette er en tekst.<br/>Dette er en tekst på neste linje.
```

Du kan lage en tom linje med `<br><br role="presentation">`. Rollen på det andre linjeskiftet kan hindre at skjermleseren leser den tomme linjen som «blank» når brukeren navigerer linje for linje.

## Lenker

For enkle lenker kan du bruke markdown-syntaks:

```markdown
Åpne [forsiden av Altinn](https://altinn.no).
```

Lenker åpner i en ny fane som standard. Vil du at lenken skal åpne i samme fane, bruker du HTML med klassen `same-window`:

```html
Gå til <a href="https://altinn.no" class="same-window">forsiden av Altinn</a>.
```

Når du velger at lenken skal åpne i samme fane, forlater brukerne skjemaet idet de klikker på lenken. Appen lagrer tilstanden til skjemaet i instansen, slik at brukerne kan vende tilbake senere.

## Overskrifter

Slik lager du overskrifter:

```markdown
# Dette er en stor heading (H1)

## Dette er en litt mindre heading (H2)

### Og enda litt mindre (H3)

#### Bitteliten heading (H4)
```
