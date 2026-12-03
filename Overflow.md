Overflow is de manier waarop de RuimteScanner omgaat met een claim die niet past in de regio waarvoor hij geldt. De allocatie van een sector loopt in rondes over steeds grotere regio's. Wat een regio in zijn eigen ronde niet kwijt kan, blijft restclaim, en de volgende ronde zet de claim van de grotere regio opnieuw tegen de stand.

<img src="overflow-restclaim.png" width="480" alt="Wat er per regio met de restclaim gebeurt en wat dat landelijk betekent">

De figuur vat de drie gevallen samen die hieronder worden uitgewerkt. Een regio met genoeg ruimte vult zijn restclaim; een regio met te weinig ruimte laat de rest over aan de volgende ronde; een regio die zijn claim al gehaald had, krijgt een negatieve restclaim die op nul wordt begrensd. Omdat het tekort doorschuift en het overschot blijft staan, kan de landelijke stand boven de som van de claims uitkomen.

## Wanneer treedt overflow op?

Overflow treedt op wanneer na alle iteraties van een ronde nog restclaim over is. Dat kan verschillende oorzaken hebben:

- De regio heeft onvoldoende beschikbare locaties (te veel restricties)
- De beschikbare locaties zijn onvoldoende geschikt (alle geschiktheden onder de drempel)
- De dichtheden zijn te laag om de claims binnen de beschikbare ruimte te realiseren
- Eerdere sectoren hebben de beschikbare ruimte al ingenomen

## Hoe werkt overflow?

De rondes staan in de tabel `ModelParameters/SectorAllocRegioTabel`: een regel per combinatie van sector en regio-indeling, met de regels van een sector direct na elkaar en van fijn naar grof. `ModelParameters/SectorAllocRegio` leidt daar de volgorde uit af (zie [[Tijdsdynamiek]]). In de tabel zoals hij in de repository staat, alloceren wonen en werken elk in drie rondes:

1. per stadregio
2. per pendelregio
3. per provincie

Een pendelregio is een stad met de gemeenten waarvan een groot deel van de werkende inwoners naar die stad pendelt; de drempel daarvoor is `Pendel_Drempel` in `ModelParameters/PendelregioIndeling`. Een stadregio is binnen een pendelregio de stad zelf of het ommeland eromheen. Beide indelingen bestaan uit hele gemeenten, en elke stadregio ligt binnen een pendelregio en elke pendelregio binnen een provincie, zodat elke ronde de regio's van de vorige ronde samenneemt. Wonen begint per stadregio, zodat de vraag van een stad eerst in de stad landt en pas daarna in de rest van de pendelregio. Werken gebruikt dezelfde indeling, omdat werken in een proefrun voor Noord-Brabant daarmee de claims per stadregio en per pendelregio het best haalde. Een toepassing kan in de tabel andere indelingen kiezen; welke indeling een toepassing gebruikt, staat op de pagina van die toepassing, zoals [[Toepassing NL2120|Toepassing-NL2120]].

Elke ronde rekent zelfstandig. De ronde per pendelregio neemt de claim van de pendelregio en trekt daar de stand aan het begin van de ronde van af, en de ronde per provincie doet hetzelfde met de claim van de provincie. Er wordt dus geen restclaim per stadregio doorgegeven en opgeteld naar de grotere regio.

Dat bepaalt wat een regio met een tekort kan verwachten. Een stadregio die zijn claim niet haalt, krijgt in de ronde per pendelregio alleen iets terug als die pendelregio als geheel nog een restclaim heeft. Zit een andere stadregio in dezelfde pendelregio boven zijn claim, dan streept dat overschot het tekort weg voordat de ronde begint. Wat een hogere ronde neerzet, landt op de geschiktste vrije cellen van de hele grotere regio, en dat hoeven niet de cellen van de stadregio met het tekort te zijn. Het model houdt daarbij de sectorvolgorde in stand: het gaat niet terug naar een sector die al gealloceerd is.

<img src="overflow-rondes.png" width="480" alt="Overflow op de kaart: wat niet past, gaat een ronde hoger">

Een voorbeeld uit een landelijke run met BAU en WLO hoog laat zien hoe ver dat kan gaan. Het ommeland van Rotterdam groeit van 2023 tot 2050 met 97.384 woningen, en het grootste deel daarvan komt uit de hogere rondes:

| periode | ronde per stadregio | ronde per pendelregio | ronde per provincie |
|---|---:|---:|---:|
| 2023–2040 | 14.100 | 13.385 | 9.294 |
| 2040–2050 | 0 | 18.072 | 42.533 |
| 2050–2060 | 0 | 0 | 58.133 |

Na 2040 krijgt het ommeland in zijn eigen ronde niets meer, omdat het aan het begin van het zichtjaar 2050 al boven zijn claim staat. De ronde per pendelregio vangt het tekort van de stad Rotterdam op, en de ronde per provincie vooral dat van de pendelregio 's-Gravenhage, de enige pendelregio in Zuid-Holland die onder zijn claim blijft. Beide rondes kiezen uit de hele pendelregio of provincie, en daar hebben de dorpsranden in de Hoeksche Waard, Goeree-Overflakkee en Voorne aan Zee het beste saldo.

Bij wonen gelden in de hogere rondes dezelfde regels als in de eigen ronde van de stadregio. Het quotum per woningtype verdeelt de restclaim van eengezins in elke ronde opnieuw, naar het gebouwde aandeel van de regio's van die ronde, zodat de overloop niet vrij naar het pakket met het hoogste saldo gaat. De sociale huur volgt ook daar in haar rangorde de vrije-sectornieuwbouw van het zichtjaar, zodat de overloop van beide sectoren op dezelfde plekken landt. De omzetting van eengezins naar meergezins waar de grond tekortschiet, toetst in elke ronde opnieuw met de grond van de grotere regio, en zet daar minstens om wat de regio's van de fijnste indeling erin samen omzetten: de overloop van een stad neemt de omzetting van die stad mee. Zie [[Uitwerking wonen|Uitwerking-wonen]].

Wonen kan begrenzen wat een stadregio in de hogere rondes krijgt, met `ModelParameters/Wonen/OverloopFactorStadregio`. Staat daar een getal, dan zetten de rondes boven de stadregio per stadregio en subsector hooguit dat veelvoud van de groei van zijn eigen claim neer, en vallen de cellen daarboven uit de beschikbaarheid. De factor staat standaard leeg en de begrenzing dus uit, want wat dan niet in de andere stadregio's past, blijft als restclaim staan: in een regionale run voor Zuid-Holland met BAU en WLO hoog staan er met de factor op 1 in 2060 155.624 woningen minder in de provincie dan zonder begrenzing.

Wat overflow voor de uitkomsten betekent, is zichtbaar in de spreiding tussen regio's. In de landelijke run van het voorbeeld hierboven komen in het zichtjaar 2060 20 van de 95 stadregio's meer dan 5 procent boven hun claim voor wonen uit, de hoogste op 2,09 keer de claim, terwijl de landelijke realisatie op 0,9996 uitkomt. Een landelijke realisatie die klopt, zegt dus niets over de verdeling eronder, omdat tekorten en overschotten bij het optellen tegen elkaar wegvallen.

## De restclaim wordt op nul begrensd

De restclaim van een regio is zijn claim min de stand aan het begin van de ronde:

```
RestClaim     = Claim_in_regio - Stand_voor_ronde
allocatiedoel = max(RestClaim, 0)
```

Die `max` is klein maar bepalend. Een regio waar de stand al boven de claim ligt, krijgt geen negatief doel maar een doel van nul: het model bouwt daar niets bij en sloopt er ook niets om op de claim te komen. In `IterSubsector_T.dms` en `IterSubsector_T_Wonen.dms` staat dit als `max_elem(RestClaim, 0f)`.

Wonen en werken gaan verschillend om met het overschot van zo'n regio.

Bij werken gaat het overschot af van de restclaim van de andere regio's die in dezelfde regio van de volgende ronde liggen: de stadregio's verrekenen binnen hun pendelregio, de pendelregio's binnen hun provincie, en de ronde per provincie verrekent niets. Per subsector telt het model binnen de grotere regio het overschot en het tekort op, en elke regio onder zijn claim houdt van zijn restclaim het deel over dat het overschot niet dekt:

```
Overschot      = som over de regio's boven hun claim van (Stand - Claim)
Tekort         = som over de regio's onder hun claim van (Claim - Stand)
Verrekenfactor = max(1 - Overschot / Tekort, 0)
RestClaim      = RestClaim_Eigen * Verrekenfactor   (waar RestClaim_Eigen > 0)
```

Er gaan geen banen weg; de regio's onder hun claim krijgen alleen minder bij. Het model verrekent binnen de pendelregio en niet meteen binnen de provincie, omdat de ronde per pendelregio anders weer zou aanvullen wat de verrekening bij de stadregio's weghaalt. Welke indeling de volgende ronde heeft, staat in `VerrekenRegio_path` van `ModelParameters/SectorAllocRegio`.

Bij wonen gaat het overschot van een regio nergens van af. Wel telt binnen de regio mee wat het andere woningtype (eengezins of meergezins) van dezelfde sector boven zijn claim heeft, ten hoogste zoveel als er van eengezins naar meergezins is omgezet (`Meegeteld`). Een overschot dat al in de startstand stond, telt daarin niet mee (`BestaandOverschot`), want dat heeft de allocatie niet gebouwd:

```
RestClaim = Claim_in_regio - Stand_voor_ronde - Meegeteld
```

Het gevolg is asymmetrisch. Een tekort komt terug in de volgende ronde en kan daar alsnog worden ingevuld; een overschot blijft staan waar het staat, en bij werken dekt het hooguit de restclaim van de andere regio's in dezelfde grotere regio. Alleen waar de claim van werken in een regio daalt, vertrekken er banen voordat werken alloceert, en dan niet meer dan de daling (zie [[Uitwerking werken|Uitwerking-werken]]). De landelijke stand is daarmee de som van de claims plus de overschotten die blijven staan, min wat ook in de ronde per provincie niet is ingevuld:

```
stand_NL = som(claims) + som(overschotten die blijven staan) - onvervulde claims
```

Een landelijke realisatiegraad boven 1 hoeft dus niet te betekenen dat het model te veel bouwt.

## Waarom regio's al boven hun claim liggen

Een regio kan om verschillende redenen al boven zijn claim liggen voordat de ronde begint.

De eerste is de vintage van de claims. De TIGRIS-claims voor wonen en werken zijn opgesteld op een peildatum die achterloopt op de BAG en op LISA. De waargenomen voorraad en de pijplijn hebben de regionale verdeling van die claims in een deel van de regio's ingehaald. Zie [[Claimrealisatie]] voor de toets die deze regio's apart zet.

De tweede is dat de stand aan het begin van het eerste zichtjaar meer bevat dan het basisjaar: de exogeen opgelegde BAG-nieuwbouw uit `StartState_metBAGnieuwbouw` (gerealiseerd tot de BAG-datum plus vergund en in aanbouw) zit er al in. In het eerste zichtjaar is dat het grootste deel van wat er tussen basisjaar en zichtjaar bijkomt.

De derde is overloop uit een eerder zichtjaar. Een regio die in de hogere rondes veel overloop kreeg, begint het volgende zichtjaar met een stand die boven zijn nieuwe claim kan liggen, en krijgt dan in zijn eigen ronde niets meer. Het ommeland van Rotterdam hierboven is daar een voorbeeld van.

De vierde geldt voor werken. Wonen alloceert eerder, en een woonontwikkelpakket brengt verzorgende banen mee; die staan er al als werken begint.

In de landelijke run van het voorbeeld hierboven hebben bij zakelijke dienstverlening in het zichtjaar 2040 88 van de 95 stadregio's hun claim al gehaald voordat er iets gealloceerd wordt, en in 2060 nog 4. Voor die regio's zegt de claimrealisatie van dat zichtjaar niets over de allocatie.

## Diagnose

Per zichtjaar staat de opbouw klaar in `StateVoorAllocatie/RestClaims`, voor wonen per `WP2xVSSH` en voor werken per `Jobs6`-subsector, telkens per regio van de fijnste ronde van de sector:

| Item | Betekenis |
|---|---|
| `Claim` | De claim voor deze regio en subsector |
| `Stand` | De stand aan het begin van dit zichtjaar, dus voor de allocatie |
| `RestClaim` | Het verschil, negatief waar de claim al gehaald was |
| `Totaal_RestClaim` | Idem, over alle subsectoren samen |
| `NrRegiosAlGehaald` | Het aantal regio's met een negatieve restclaim |

Loopt `NrRegiosAlGehaald` op, dan zegt de claimrealisatie van dat zichtjaar minder over de allocatie en meer over de claims.

Welke ronde wat neerzet, staat in `Herkomst`. De kaart daarin geeft per nieuwe cel van wonen en werken het zichtjaar en de regel van de tabel waarin de cel zijn pakket kreeg. Per sector komt daar een tabel bij met de groei per regio van de fijnste ronde, verdeeld over de regels (`SectorAllocRegio_Wonen` en `SectorAllocRegio_Werken`, als csv naast de standkaarten). Wat een ronde na zijn laatste iteratie nog niet kwijt kon, staat per subsector en regio in `OverflowNaLastIter`; dat bestand wordt alleen geschreven als iemand erom vraagt.

## Implicaties

Ruimtelijke verschuiving: claims die in hun eigen stadregio niet passen, worden over de pendelregio en de provincie herverdeeld. De uitkomst per stadregio kan daardoor ver van de claim uit TIGRIS liggen, terwijl de totalen per provincie beter overeenkomen. Omdat een hogere ronde kiest uit de geschiktste cellen van de hele grotere regio, kan de overloop zich ophopen in een stadregio met veel vrije grond met een goed saldo, zoals het ommeland van Rotterdam hierboven.

Grenzen op de kaart: een stad die zijn claim in de eigen ronde binnen zijn stadregio haalt, bouwt vol tot op de grens van die stadregio, en daar kan de nieuwbouw in een rechte lijn stoppen. Die grens is een gemeentegrens en geen planologische keuze.

Padafhankelijkheid: de RuimteScanner rekent de zichtjaren na elkaar door, vanaf `Model_FirstZichtjaar` in stappen van `Model_ZichtjaarInterval`, en elk zichtjaar begint met de stand van het vorige. Overflow in een vroeg zichtjaar kan daardoor locaties benutten die in een later zichtjaar niet meer beschikbaar zijn, en een regio boven zijn claim brengen voor de rest van de reeks.

Signaalfunctie: substantiële overflow is een signaal dat de regionale claims, de restrictieconfiguratie of de dichtheidsinstellingen bijstelling behoeven. De [[Claimrealisatie]]-indicatoren maken het mogelijk om per regio en per subsector te monitoren in welke mate claims zijn gerealiseerd.

## Relatie met sequences

Overflow verschilt van het sequence-mechanisme. Bij overflow gaat het om restclaims die in een kleinere regio niet konden worden gerealiseerd en in een grotere regio een nieuwe kans krijgen. Bij sequences gaat het om verdringing: actoren die door een latere sector van hun locatie zijn verdrongen en in een volgende doorloop opnieuw moeten worden gealloceerd. Beide mechanismen kunnen in dezelfde modelrun voorkomen.

De vervolgsequenties draaien alleen de regels met `UseInLaterSeq` op TRUE. In de tabel zoals hij in de repository staat, zijn dat de rondes per stadregio: wat in een vervolgsequentie opnieuw gealloceerd moet worden, krijgt geen ronde per pendelregio of provincie meer.

## Configuratie

De gebruiker bepaalt in `ModelParameters/SectorAllocRegioTabel`:

- in welke rondes een sector alloceert, met een regel per regio-indeling, van fijn naar grof; de verrekening bij werken gaat ervan uit dat elke regio binnen een regio van de volgende ronde ligt
- of een ronde meedoet in de vervolgsequenties (`UseInLaterSeq`)
- hoeveel iteraties een ronde krijgt (`AantalIters` en `AantalItersInLaterSeq`)
- wat een ronde doet in de late zichtjaren (`RolNaXZichtjaar`)

Vanaf `ModelParameters/Advanced/Skeleton/VanafZichtjaar` draait een regel met de rol `Niet` niet meer, en een regel met de rol `Beperkt` met minder iteraties. In de tabel zoals hij in de repository staat, vallen dan de rondes per pendelregio en per provincie weg, en vangt niets meer de overloop van een stadregio op. Dat kan omdat de claim na `ModelParameters/Advanced/FromWhichDoWeKeepTIGRISconstant` bevriest terwijl de stand alleen groeit, zodat er weinig te verdelen valt.

De begrenzing van wat een stadregio bij wonen in de hogere rondes krijgt, staat in `ModelParameters/Wonen/OverloopFactorStadregio`.

Claims die na de laatste ronde nog niet zijn gerealiseerd, blijven als onvervulde claims staan en komen terug in de claimrealisatie-indicatoren.
