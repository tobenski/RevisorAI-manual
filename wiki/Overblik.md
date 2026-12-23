# Overblik: kapacitetsplan, frem til en dato og chefoverblik

Vælg **Overblik** i venstremenuen for at se, om teamet har tid nok til opgaverne de kommende uger. Siden har fanerne **Kapacitetsplan** og **Frem til en dato**, som alle kan se, og fanen **Chefoverblik**, som kun teamledere kan se.

## Kapacitetsplan

Kapacitetsplanen viser fire uger ad gangen. Vælg en anden startdato under **Planperiode fra**, eller brug **Forrige periode** og **Næste periode** under skemaet.

Øverst står fire tal:

- **Arbejdstid**: teamets samlede arbejdstid i perioden efter fravær og lukkedage.
- **Opgavetimer**: den tid, opgaverne forventes at tage.
- **Reserve**: et ekstra tillæg til opgavetimerne, som firmaet har valgt, fx 10 %.
- **Frister i fare**: frister, der ikke kan nås med den tid, der er til rådighed.

### Kapacitet pr. medarbejder

Skemaet har én række pr. medarbejder og én kolonne pr. uge. Tallet i hver boks er **saldoen**: arbejdstid minus opgavetimer og reserve.

| Farve på tal og bjælke | Betydning |
| --- | --- |
| Rød, minus foran | Tidsmangel. Medarbejderen har flere opgaver end tid i ugen. |
| Gul | Højst 10 % af tiden er ledig. |
| Grøn | Der er ledig tid. |

Klik på en boks for at se ugens opgaver og frister for medarbejderen. Står der **Arbejdsuge mangler** under et navn, har medarbejderen ingen arbejdsuge, og planen regner med nul timer. Se [Arbejdstid og fravær](https://github.com/tobenski/RevisorAI-manual/wiki/Arbejdstid-og-fravær).

Planen medregner både oprettede opgaver og kommende perioder, der endnu ikke er oprettet. De står med **(forventet)** efter navnet.

### Frister i fare

Listen under skemaet viser kunden, opgaven, den ansvarlige, fristen og hvor mange timer der mangler for at nå den. Vælg en medarbejder i listen for kun at se vedkommendes frister.

### For teamledere

- Ret firmaets **Reserve (%)** øverst, og vælg **Gem reserve**.
- Vælg **Med ekstra timer** i stedet for **Normal arbejdstid** for at se planen med registreret overarbejde.
- Klik på en medarbejders uge, og brug **Afprøv ekstra timer** for at se, om fx 5 ekstra timer løser tidsmanglen. Vælg **Gem scenarie**, hvis det skal med i planen.
- Klik på medarbejderens navn for at rette arbejdstid og fravær.

## Frem til en dato

Vælg fanen **Frem til en dato** for at se, om teamet kan nå opgaverne til og med en bestemt dato, eller hvor mange timers overarbejde der mangler. Alle medarbejdere kan bruge fanen.

1. Vælg datoen under **Til og med**. Datoen tæller med. Skal I være færdige inden en ferie, så vælg den sidste arbejdsdag før ferien.
2. Vælg **Beregn**.

Beregningen tager alle opgaver, der har frist til og med datoen, også overskredne opgaver og kommende perioder af bogføring, moms, årsregnskab og andre opgaver, der gentages. Har en opgave både en intern og en officiel frist, bruges den tidligste. Opgaver, der er til godkendelse, er ikke med. Reserven lægges oven i opgavetiden.

Under **Pr. medarbejder** står der **Kan nås** eller, hvor mange timer medarbejderen **Mangler**. Det er det mindste antal ekstra timer, der skal til for at holde fristerne undervejs og blive færdig til datoen. Planlagt overarbejde er allerede regnet med. Ledig tid hos en kollega er ikke trukket fra. En teamleder kan vælge **Planlæg overarbejde** og se et forslag, hvor timerne er fordelt jævnt på arbejdsdagene. Intet gemmes, før du vælger **Gem overarbejde for perioden**.

**Vær opmærksom på** viser, hvad der kan gøre resultatet usikkert: medarbejdere uden arbejdsuge, opgaver, der stadig står til standardtiden på 30 minutter, og opgaver, der venter på materiale. Beregningen går ud fra, at materialet kommer i tide. Møder i Outlook er ikke trukket fra. Den næste acontofakturering, acontoskat, selvangivelse, budgetudkast og forbrugsregnskab fra kundens aftaler tæller først med, når opgaven er oprettet.

## Chefoverblik

**Chefoverblik** samler alle firmaets aktive opgaver **Pr. medarbejder** og **Pr. opgavetype** og viser de **Nærmeste frister**.

Under **Hent overblik** kan du hente lister som Excel-fil eller udskrive dem, fx **Alle aktive opgaver**, **Til godkendelse** eller **Afsluttet i år**.

Ved **Alle aktive opgaver** vælger du først en **Periode**: frist inden 30, 60, 90 eller 180 dage eller **Alle frister**. Antallet af opgaver står ved hvert valg, og 60 dage er valgt på forhånd. Overskredne opgaver og opgaver uden frist er altid med. Listen skriver, hvor mange opgaver med senere frist der ikke er med.

**Afventer materiale** viser opgaver, hvor perioden er slut, og materialet ikke er modtaget, ligesom **Rykkerliste** på Kontoroverblik. Den ældste står øverst. Antallet af opgaver står ved hver liste.

- **Udskriv / PDF** åbner listen i en ny fane. Vælg **Udskriv eller gem som PDF**. **Alle aktive opgaver** begynder med et resumé med sumlinjen **I alt**, og derefter følger hver medarbejders opgaver på en ny side.
- **Excel** henter de samme opgaver. Brug filterknapperne i overskriften til at sortere og filtrere. **Alle aktive opgaver** har også et resumé og en fane pr. medarbejder.

PDF og Excel er uden **Acontoskat**, **Acontofakturering** og **Engagementsforespørgsler**, så listerne ikke bliver for lange. Tallene i resuméet kan derfor være lavere end i Chefoverblik, som viser alle opgaver.

Opgaver med overskredet frist er røde, og opgaver med frist inden for 7 dage er gule.

[Brugermanualens startside](https://github.com/tobenski/RevisorAI-manual/wiki)
