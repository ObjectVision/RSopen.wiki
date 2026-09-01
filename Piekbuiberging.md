Deze indicator zet de bergingsopgave bij hevige neerslag in bestaand bebouwd gebied af tegen de blauw-groene bergingscapaciteit die in het zichtjaar beschikbaar komt. Hij wordt per casus en per zichtjaar berekend, gerapporteerd op een grid van 500 meter en geaggregeerd naar de indicatorregio en voor heel Nederland.

> Let op: dit is de indicator die de stedelijke bergingsopgave en de gerealiseerde retentie boekhoudt. Niet te verwarren met de sector waterberging, de landgebruiksklasse die per waterbergingsregio wordt gealloceerd om het veen nat te houden. Die staat beschreven in [[Uitwerking waterberging]].

> De indicator heette tot [#720](https://github.com/ObjectVision/RSopen/issues/720) waterberging, precies zoals die sector, en stond onder die naam ook in de opleveringstabel. Sindsdien heet hij piekbuiberging, in de configuratie en in de kolomnamen. Wie een oudere uitdraai leest vindt daar nog `Waterberging_Vraag`, `Waterberging_RestvraagPositief` en `Waterberging_Afname`.

---

## Plaats in de boom

De indicator hangt onder elke casus en elk zichtjaar:

```
/Indicatoren/<casus>/Zichtjaren/<jaar>/Piekbuiberging
```

De definitie erft van het basisjaar (`container Piekbuiberging := Basisjaar/Piekbuiberging`, `cfg/main/Templates/Indicatoren/Piekbuiberging.dms`) en voegt via `#include<Aanbod.dms>` het zichtjaar-aanbod toe. De opgave wordt op het AdminDomain van 25 meter bepaald en daarna gesommeerd naar het rapportagegrid van 500 meter (`Grid_ref = '500m'`, `Geography/rdc_500m`).

## Opgave

De opgave is de bergingsopgave bij een hevige neerslaggebeurtenis. Hij wordt eenmalig in het basisjaar bepaald (`Basisjaar/Piekbuiberging` in `cfg/main/Templates/Indicatoren_T/Basisjaar.dms`) en per zichtjaar overgenomen:

```
Opgave = WaterdiepteBijHevigeNeerslag x NrMeter2PerCell x BestaandBebouwdGebied
```

De waterdieptekaart komt van Deltares en staat in `SourceData/Water`. Welke kaart wordt gebruikt bepaalt de parameter `Kans_ref`: die stond tot augustus 2026 op 100 en staat sindsdien op 1000, dus de indicator rekent nu met `WaterdiepteBijHevigeNeerslag_T1000` in plaats van de T100-kaart. Beide zijn rasters van 25 meter; de T100-kaart is van december 2025, de T1000-kaart van januari 2026. Bij een zwaardere bui staat er meer water, dus de opgave is met die omzetting groter geworden en de ingevulde fractie navenant kleiner. Een openstaand punt daarbij: de omschrijving in de configuratie noemt bij allebei de kaarten een bui van 70 mm in twee uur, en dat kan voor een 1/1000-gebeurtenis niet kloppen. De kaartinhoud zelf is niet nagerekend.

Het masker `BestaandBebouwdGebied` is de eigen begrenzing bebouwd gebied (`BaseData/Omgeving/BBGSamengesteld`), met het peiljaar uit `ModelParameters/BegrenzingBebouwdGebied_jaar`. Dat zijn vlakken op volle resolutie, dus dorpen en dorpsranden vallen erbinnen en verspreide bebouwing erbuiten. Buiten die begrenzing is de opgave nul.

In het basisjaar geldt `Restopgave = Opgave`. Dat is een bewuste aanname: eventueel al aanwezige bergingscapaciteit telt als verbruikt, en alles wat de indicator in een zichtjaar aan aanbod optelt komt daar bovenop.

## Aanbod

Het aanbod is de extra bergingscapaciteit in m3 die door blauw-groene maatregelen in het zichtjaar beschikbaar komt (`Aanbod.dms`). Het wordt per cel van 25 meter bepaald en gesplitst naar cellen waar de allocatie wel of niet heeft toegeslagen:

```
Aanbod/Totaal = WaarAllocatieHeeftPlaatsgevonden/Totaal + WaarGeenAllocatieHeeftPlaatsgevonden/Totaal
```

De scheidslijn is `Stand/Sector_rel`. Die is gevuld zodra de allocatie de cel sinds het basisjaar heeft aangeraakt, dus de tweede tak gaat over alles wat sindsdien onaangeroerd is gebleven.

### Maatregelen en bergingscapaciteit

Elke maatregel is een oppervlak maal een fractie maal een bergingscapaciteit in m3 per m2. Die capaciteiten staan in `Classifications/WaterretentieK`, met als bron de [tabellen aanleg- en beheerkosten](https://publicwiki.deltares.nl/spaces/AST/pages/160236837/Tabellen+aanleg-+en+beheerkosten) van Deltares.

| Maatregel | m3/m2 | Bij nieuwe ontwikkeling | In bestaand gebied |
| --- | --- | --- | --- |
| GroenDak | 0,01 | wonen, werken, verblijfsrecreatie | ja, op de bestaande daken |
| BlauwDak | 0,10 | alleen wonen | ja, op de bestaande daken |
| Halfverharding | 0,05 | wonen, werken, verblijfsrecreatie | ja, via de BGT |
| Wadi | 0,30 | wonen, werken, verblijfsrecreatie | ja, via de BGT |
| HolleWeg | 0,10 | nee | ja, via de BGT |
| DoorlatendGroen | 0,05 | alleen wonen, alleen op hoge gronden | ingebouwd, bron nog leeg |
| BergingOpWater | 0,50 | alleen wonen | ingebouwd, bron nog leeg |
| Waterplein | 0,75 | nee | nee |
| InfiltratieveldMetOpslag | 0,80 | nee | nee |
| Infiltratiekratten | 0,40 | nee | nee |

De onderste drie staan in de klassificatie maar worden nergens toegepast: er is geen kaart die zegt waar ze liggen of kunnen liggen. Dat is precies wat de vlag `HeeftBenodigdeVelddata` regelt. De subset `MetBenodigdeVelddata` bevat de vijf maatregelen die in bestaand gebied uit een oppervlaktekaart kunnen worden afgeleid, en de bestaand-gebied-tak loopt daaroverheen. De klassificatie draagt ook aanleg- en onderhoudskosten per m2; die worden door deze indicator niet gebruikt, want er is nog geen kostenindicator voor waterberging.

Naast `WaterretentieK` staat er een ongebruikte `WaterretentieKOrg` in de configuratie: de oorspronkelijke aanlevering van acht maatregelen, in 2025 door Deltares geleverd voor het PBL-project Herijking klimaatrisico's NAS. Verschil met de reeks die nu gebruikt wordt: DoorlatendGroen en BergingOpWater zijn erbij gekomen, en de wadi is van 0,35 naar 0,30 m3/m2 gegaan.

### Waar (her)ontwikkeling heeft plaatsgevonden

Voor cellen waar wonen, werken of verblijfsrecreatie is gealloceerd wordt het aanbod uit het ontwikkelpakket afgeleid. Bij wonen telt het aanbod op uit zeven onderdelen:

- Groene en blauwe daken op de nieuwe panden, over de pandfootprint uit de stand, afgekapt op het celoppervlak.
- Halfverharding op het verharde uitgeefbare terrein en, met een eigen fractie, op het verharde openbare terrein.
- Wadi's op het uitgeefbare en het openbare gras.
- Doorlatend groen op het deel van het gras dat geen wadi wordt, en op het overige groen, dus het niet-gras deel.
- Berging op het wateroppervlak van het ontwikkelpakket, via peilopzet.

De terreinaandelen komen uit het ontwikkelpakket van de cel (`OP_Buurt/Terreinoppervlakte`, uitgesplitst naar uitgeefbaar en openbaar en naar verhard, gras, overig groen en water). Voor gealloceerde BAG-nieuwbouw is er geen ontwikkelpakkettypologie om op te steunen en valt de berekening terug op de werkelijke pandfootprint plus de standaardaannames uit `ModelParameters/Wonen`: de helft van het restterrein is uitgeefbaar, tien procent daarvan is verhard en veertig procent van het groen is gras. BAG-nieuwbouwcellen worden herkend aan de expliciete vlag `IsBAGnieuwbouwWonen` en niet meer aan een lege `OP_rel`, want sinds [#550](https://github.com/ObjectVision/RSopen/issues/550) hebben ook BAG-cellen een gematchte OP. In de BAG-tak zit geen water; dat staat als aandachtspunt in de code.

Twee begrenzingen zitten in de wonen-tak zelf. Doorlatend groen telt alleen op de hoge gronden (`NbSOPToepassingsgebied/Hoog_NL`, sinds [#698](https://github.com/ObjectVision/RSopen/issues/698) de pleistocene helft van de Basiskaart Natuurlijk Systeem Nederland en niet langer de cellen zonder overstromingsdiepte, zie [[Beschikbaarheid]] onder Hoge en lage gronden), want infiltreren in de laaggelegen delen levert geen berging op. En de fractie doorlatend groen wordt begrensd op wat er na de wadi-fractie overblijft, zodat hetzelfde gras niet twee keer wordt ingezet.

Werken en verblijfsrecreatie lopen via een gedeeld sjabloon (`WerkenEnVerblijfsrecreatie`) en kennen vier termen: groene daken, halfverharding op uitgeefbaar en openbaar verhard terrein, en wadi's op uitgeefbaar en openbaar gras. Geen blauwe daken, geen doorlatend groen en geen berging op water. Zij hebben geen ontwikkelpakketten, dus de terreinaandelen komen uit `VariantParameters/FractiesGroenInWerken` en `FractiesGroenInVerblijfsrecreatie`. Verblijfsrecreatie telt alleen mee wanneer die sector in `ModelParameters/SectorAllocRegio` actief is; staat hij uit, dan valt de term uit de som.

### Waar geen (her)ontwikkeling heeft plaatsgevonden

Voor de overige cellen zijn er twee termen.

Groene daken op de bestaande bebouwing: het dakoppervlak maal `FractieGroenDakBestaandeBouwIn2050` maal de bergingscapaciteit van een groen dak. Het dakoppervlak is de som van de pandfootprint van wonen en werken in het basisjaar. De footprint van verblijfsrecreatie telt daar niet bovenop, ook al bestaat die uit echte panden. Logiespanden vallen via `vbo_gebruiksdoel_plus_ref` onder de Jobs6-subsector Ov_consumentendiensten en zitten daarmee al in de werken-footprint. Wonen plus werken dekt zo de hele BAG-pandfootprint, op de restcategorie overige gebruiksfunctie na.

Maatregelen op overig terrein: voor elk van de vijf maatregelen met velddata levert de BGT een capaciteitskaart in m2 (`SourceData/Grondgebruik/BGT`), die maal de variantfractie en maal de bergingscapaciteit gaat. De kaarten voor halfverharding, wadi en holle weg worden op 2,5 meter uit de BGT-vlakken afgeleid en naar 25 meter opgeteld. De kaarten voor doorlatend groen en berging op water staan nog op nul, in afwachting van de invoer voor de bestaande stad; hun variantfracties staan op dit moment ook op nul, dus die twee maatregelen zijn nu alleen in nieuwe ontwikkeling actief.

### Fracties per variant

Welk deel van elk oppervlak daadwerkelijk als maatregel wordt uitgevoerd staat per variant in `VariantParameters/VariantK`. Welke varianten er zijn hoort bij de toepassing en niet bij het model; ter illustratie de waarden van de vier varianten uit [[Toepassing NL2120|Toepassing-NL2120]], waar BAU en BAU2 een terughoudende inschatting hanteren en de twee NbS-varianten een ambitieuze.

| Parameter | BAU | BAU2 | NbSMax | NbSGenuanceerd |
| --- | --- | --- | --- | --- |
| `FractieGroenDakNieuwbouw` | 0,30 | 0,30 | 0,00 | 0,00 |
| `FractieBlauwDakNieuwbouw` | 0,00 | 0,00 | 1,00 | 0,70 |
| `FractieHalfverhardingNieuwbouwUitgeefbaar` | 0,10 | 0,10 | 0,30 | 0,30 |
| `FractieHalfverhardingNieuwbouwOpenbaar` | 0,10 | 0,10 | 0,50 | 0,50 |
| `FractieWadiNieuwbouwUitgeefbaarGras` | 0,05 | 0,05 | 0,30 | 0,30 |
| `FractieWadiNieuwbouwOpenbaarGras` | 0,10 | 0,10 | 0,50 | 0,50 |
| `FractieDoorlatendGroenNieuwbouw` | 0,00 | 0,00 | 1,00 | 1,00 |
| `FractieBergingOpWaterNieuwbouw` | 0,00 | 0,00 | 1,00 | 1,00 |
| `FractieGroenDakBestaandeBouwIn2050` | 0,30 | 0,30 | 0,00 | 0,00 |
| `FractieBlauwDakBestaandeBouwIn2050` | 0,00 | 0,00 | 1,00 | 0,70 |
| `FractieWaterretentieCapaciteitHalfVerharding` | 0,01 | 0,01 | 0,50 | 0,50 |
| `FractieWaterretentieCapaciteitHolleWeg` | 0,10 | 0,10 | 0,30 | 0,30 |
| `FractieWaterretentieCapaciteitWadi` | 0,10 | 0,10 | 0,50 | 0,50 |
| `FractieWaterretentieCapaciteitDoorlatendGroen` | 0,00 | 0,00 | 0,00 | 0,00 |
| `FractieWaterretentieCapaciteitBergingOpWater` | 0,00 | 0,00 | 0,00 | 0,00 |

De bovenste acht gelden bij nieuwe ontwikkeling, de onderste zes in bestaand gebied. Groen en blauw dak wisselen elkaar af: in de NbS-varianten gaat het nieuwbouwdak van groen naar blauw, en dat is een tienvoudige bergingscapaciteit per m2. De laatste twee regels horen bij de kaarten die nog op nul staan.

## Wegstrepen per blok

Op het grid van 500 meter worden opgave en aanbod tegen elkaar weggestreept. De namen hieronder gelden sinds [#720](https://github.com/ObjectVision/RSopen/issues/720); daarvoor heetten ze `Vraag`, `Restvraag`, `RestvraagPositief`, `Afname` en `Relatief`.

| Attribuut | Formule | Betekenis |
| --- | --- | --- |
| `Restopgave` | Opgave min Aanbod | resterende opgave, kan negatief zijn bij overcapaciteit |
| `Ongedekt` | max(Restopgave, 0) | nog niet ingevulde opgave |
| `AanbodZonderOpgave` | max(Aanbod min Opgave, 0) | aanbod dat in zijn blok geen opgave tegenkomt en dus uit de dekkingsgraad valt |
| `Gedekt` | Opgave min Ongedekt | deel van de opgave dat is ingevuld, begrensd op de opgave |
| `Dekkingsgraad` | Gedekt gedeeld door Opgave | fractie van de opgave die is ingevuld, 0 tot 1 |
| `Dekkingsgraad_Ongeklemd` | min(Aanbod, Opgave) gedeeld door Opgave | dezelfde fractie zonder de klemming per blok, alleen op regio- en NL-niveau |

De begrenzing op nul is de zwaarste keuze in deze indicator, en hij werkt twee kanten op.

Aanbod boven de opgave in hetzelfde blok vervalt. Het kan niet naar een naburig blok stromen, want er zit geen afstroming in het model. Die post is groot: in de NL2120-toepassing, variant NbSGenuanceerd, zichtjaar 2120, valt 176,0 van 361,3 miljoen m3 weg, oftewel 48,7 procent van het aanbod. Het aandeel groeit met het aanbod, dus de indicator beoordeelt latere zichtjaren stelselmatig strenger dan vroege. Daarom staat de post sinds #720 als `AanbodZonderOpgave` in de uitdraai, met de ongeklemde dekkingsgraad ernaast.

Andersom telt aanbod dat buiten bestaand bebouwd gebied ligt wel degelijk mee, zolang het in hetzelfde blok van 500 meter valt als een cel met opgave. De opgave is namelijk op bebouwd gebied gemaskeerd en het aanbod niet. In dezelfde run is de gedekte opgave in BAU 26,0 miljoen m3 terwijl er binnen bebouwd gebied maar 17,1 miljoen m3 aanbod ligt; minstens 8,9 miljoen m3 van de dekking komt dus van maatregelen buiten de begrenzing. Dat is 34 procent van de gemelde dekking in die variant, en het is een ondergrens. Een uitleglocatie tegen de dorpsrand streept zo de plassen in de oude kern weg. Tot #720 stond hier het omgekeerde, namelijk dat nieuwbouw buiten bebouwd gebied geen zichtbare afname oplevert; dat was onjuist.

## Wat de blokmaat doet met de uitkomst

`Grid_ref` heeft twee standen, 100m en 500m, en staat op 500m. Deltares zette hem in januari 2026 van 100 naar 500 meter. Er is geen onderbouwing in de configuratie voor welke afstand de goede is, en de keuze bepaalt een groot deel van de uitkomst. Gemeten op dezelfde stand, NL2120, NbSGenuanceerd, zichtjaar 2120:

| blokmaat | gedekt (mln m3) | aanbod zonder opgave (mln m3) | dekkingsgraad |
| --- | --- | --- | --- |
| 100 meter | 148,3 | 213,0 | 29,8 procent |
| 500 meter | 185,3 | 176,0 | 37,3 procent |
| geen klemming, heel Nederland | 361,3 | 0,0 | 72,7 procent |

De opgave (497,0 mln m3) en het aanbod (361,3 mln m3) zijn in alle drie de regels dezelfde getallen; alleen de afstand waarover ze elkaar mogen vinden verschilt. Lees de dekkingsgraad daarom als een bandbreedte en niet als een puntgetal, en vergelijk varianten onderling in plaats van het niveau te citeren. De klemming pakt bovendien meer van een ambitieuze variant dan van een terughoudende, dus ze maakt het verschil tussen varianten kleiner en niet groter.

## Kaarten

Twee rasters gaan mee in de oplevering, allebei op de blokmaat en niet op het AdminDomain van 25 meter:

- `Piekbuiberging_Ongedekt_m3_per500m`, het deel van de opgave dat niet wordt gedekt.
- `Piekbuiberging_Gedekt_m3_per500m`, de keerzijde daarvan.

De blokmaat staat sinds #720 in de bestandsnaam. Dat is geen cosmetiek: vierhonderd cellen van de andere kaarten passen in een cel van deze twee, dus wie ze cel voor cel met de 25-meterkaarten combineert krijgt onzin. `Piekbuiberging_Gedekt` bestond tot #720 alleen op papier. Het item had wel een `StorageName`, maar stond in geen enkele `ExplicitSuppliers`, dus het bestand werd nooit geschreven.

Lees een blok niet als een uitspraak over een wijk. Een blok op nul betekent niet dat het daar droog blijft, maar dat er in dat blok ergens meer capaciteit dan opgave is geteld.

## Per provincie en voor heel Nederland

`PerRegio` aggregeert het grid van 500 meter naar de regio-indeling die `ModelParameters/Advanced/IndicatorRegio_ref` aanwijst, en `PerNL` telt het hele land op. Elk blok van 500 meter krijgt sinds [#705](https://github.com/ObjectVision/RSopen/issues/705) de meest voorkomende regio van de onderliggende cellen (`modus`) in plaats van een eigen `poly2grid` op de regiogeometrie, zodat het blok dezelfde kaart volgt als de celaggregaties en ook een indeling zonder geometrie mee kan doen. Beide geven `Opgave`, `Aanbod`, `Restopgave`, `Ongedekt`, `AanbodZonderOpgave`, `Gedekt`, `Dekkingsgraad` en `Dekkingsgraad_Ongeklemd`. Let op dat `Dekkingsgraad` per regio uit de opgetelde opgave en dekking wordt berekend en dus niet het gemiddelde is van de gridwaarden.

## Aannames en beperkingen

- De opgave is een basisjaargrootheid. De waterdieptekaart en de begrenzing bebouwd gebied zijn die van het basisjaar en veranderen niet mee met het zichtjaar, dus stedelijke uitbreiding vergroot de opgave niet en verdichting binnen de begrenzing evenmin. Alleen het aanbod is dynamisch.
- Bestaande bergingscapaciteit telt als verbruikt. De indicator meet de verandering ten opzichte van het basisjaar en niet het absolute tekort.
- Opgave en aanbod worden pas op 500 meter tegen elkaar weggestreept. Binnen die 500 meter doet de ligging van maatregel en plas niet mee, en er is geen afstroming tussen gridcellen. Zie hierboven wat die keuze met de uitkomst doet.
- Het aanbod is een rekensom van oppervlakken maal fracties maal kentallen, geen hydrologische berekening. Er zit geen leegloop, geen verzadiging en geen buiverloop in.
- Een cel die aan de sector waterberging wordt toegewezen valt in geen van beide takken: hij telt niet als nieuwe stedelijke ontwikkeling en niet meer als onaangeroerd bestaand gebied. In bebouwd gebied komt dat zelden voor, want de bergingsclaim landt in het veen.
- Doorlatend groen en berging op water zijn wel ingebouwd maar in bestaand gebied nog niet gevuld. Zolang die kaarten leeg zijn is het verschil tussen de varianten in bestaand gebied kleiner dan de parameters suggereren.

## Historie

Tot augustus 2026 telde de dakensom in de bestaand-gebied-tak ook de footprint van verblijfsrecreatie mee, boven op wonen en werken. Logiespanden zaten daardoor twee keer in het dakoppervlak. Landelijk ging het in basisjaar 2023 om 10,8 miljoen m2 op een dakensom van 971 miljoen m2, oftewel 1,11 procent, verspreid over ruim 96.000 cellen van 25 bij 25 meter. Omdat de restopgave per gridcel op nul wordt afgekapt, woog die overschatting lokaal zwaarder dan het landelijke percentage suggereert. De achtergrond staat bij [#364](https://github.com/ObjectVision/RSopen/issues/364).

In dezelfde maand is de vraagkant van de 1/100-bui naar de 1/1000-bui gegaan, zie hierboven.

## Configuratie

- Indicator: `/Indicatoren/<casus>/Zichtjaren/<jaar>/Piekbuiberging` (`cfg/main/Templates/Indicatoren/Piekbuiberging.dms`, met `Piekbuiberging/Aanbod.dms` en `Piekbuiberging/Aanbod/WaarAllocatieHeeftPlaatsgevonden.dms`).
- Opgave-basis: `Basisjaar/Piekbuiberging` (`cfg/main/Templates/Indicatoren_T/Basisjaar.dms`), met `Grid_ref = '500m'` en `Kans_ref = '1000'`.
- Waterdieptekaarten: `SourceData/Water/WaterdiepteBijHevigeNeerslag_T100` en `_T1000` (`cfg/main/SourceData/Water.dms`).
- Maatregelen en bergingscapaciteit: `Classifications/WaterretentieK` (`cfg/main/Classifications.dms`).
- Capaciteitskaarten bestaand gebied: `SourceData/Grondgebruik/BGT` (`cfg/main/SourceData/Grondgebruik/bgt.dms`).
- Fracties per variant: `VariantParameters/VariantK` (`cfg/main/VariantParameters/VariantK.dms`).
- Export: `Piekbuiberging_Gedekt_m3_per500m` en `Piekbuiberging_Ongedekt_m3_per500m` als raster, plus zeven kolommen `Piekbuiberging_*` in `RegionaleIndicatoren.csv` (`Templates/Indicatoren_T/Export.dms`).
- Uitdraai voor de toets: `/Diagnose/Ongemeten/uitdraaiWB` schrijft `piekbuiberging_<casus>_<jaar>.txt`, gelezen door `batch/ToetsOplevering.ps1`.

Zie ook [[Uitwerking waterberging]] voor de sector waterberging, [[Verharding]] voor de verhardingsgraad die mede bepaalt hoeveel hemelwater niet kan infiltreren, en [[Ontkoppelde bestanden|Ontkoppelde-bestanden]] voor de BGT-capaciteitskaarten die als tif worden weggeschreven en teruggelezen.
