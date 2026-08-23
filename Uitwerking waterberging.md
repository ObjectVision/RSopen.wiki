Waterberging is sinds kort als nieuwe sector in RSopen opgenomen (issue [ObjectVision/RSopen #394](https://github.com/ObjectVision/RSopen/issues/394)). De sector wijst gebieden aan die ingezet kunnen worden voor het vasthouden van water, met als achterliggend doel het natter houden van veengebieden en het bufferen van water in het regionale watersysteem. Deze pagina beschrijft de opzet: de sectordefinitie, de geschiktheid, de allocatie, de koppeling met de landgebruikskaart, en de stand van zaken.

> Let op: waterberging is volop in ontwikkeling. Een aantal keuzes (definitieve kwel-wegzijgingskaart, exacte vraagbepaling, maximale gebiedsomvang) is nog voorlopig. Zie [Status en open punten](#status-en-open-punten).

---

## Sectordefinitie

Waterberging is een eigen sector (`Classifications/Actor/Sector/V/Waterberging`) met één subsector (`WaterbergingK`). De eenheid is volume: een gealloceerde cel levert bergingscapaciteit in m3, bijgehouden in de standvariabele `meter3_Waterberging`. Restricties worden gelezen onder de noemer `Waterbergingsgebied`.

In de sequentie van sectoren komt waterberging na wonen en werken aan bod en vóór wind, zon en landbouw. Het idee daarbij is dat de aangewezen waterbergingsgebieden voor de meeste latere sectoren "op slot" gaan, met uitzondering van windenergie.

De allocatieregio is de waterbergingsregio (`SourceData/RegioIndelingen/Waterbergingsregio`), niet het waterschap. Dat is een `union_unit` van de acht veen-deelgebieden waarvoor Deltares een opgave levert, plus een restregio "0. Rest van Nederland" die de rest van het land dekt en claim 0 krijgt. Die restregio maakt de indeling landsdekkend; zonder zou een cel buiten het veen geen allocatieregio hebben. De koppeling tussen de opgave en de indeling gaat op naam en niet op rijnummer, want de rijvolgorde in de aangeleverde shapefile wijkt af van die in de aanlevering.

## Geschiktheid

De geschiktheid voor waterberging wordt opgebouwd uit een aantal variant-onafhankelijke criteria (`BaseData/Suitabilities/Waterberging`) die per variant tot een gewogen som worden gecombineerd (`Templates/Suitabilities/Suitability_Zichtjaar_T/Waterberging`). Alle criteria worden naar 0..1 geschaald.

| Criterium | Bron | Richting | Gewicht (BAU) |
| --- | --- | --- | --- |
| Waterdiepte | dieptekaart (`SourceData/Water/Dieptekaart`) | dieper is beter, want meer m3 berging per m2 | 0,20 |
| Inverse urban attractivity index | `SourceData/Diversen/UAI_dynamisch` | minder aantrekkelijk voor stad is geschikter | 0,10 |
| Nabijheid bestaande meren | BBG-binnenwater, afstandsverval 1000 m | clustering rond bestaand water | 0,15 |
| Nabijheid veengebieden | BOFEK-veen, afstandsverval 5000 m | zo dicht mogelijk naast of in het veen | 0,35 |
| Kwel | kwel-wegzijgingskaart (positieve waarden) | meer kwel is geschikter | 0,20 |
| Wegzijging | kwel-wegzijgingskaart (negatieve waarden) | sterkere wegzijging is ongeschikter (negatieve term) | 0,20 |

De positieve gewichten tellen bij voorkeur op tot 1,0; wegzijging wordt als negatieve term afgetrokken. De gewichten staan per variant in `VariantParameters/VariantK` als `Weight_*_Waterberging`.

Een paar keuzes zitten in de criteria zelf:

- Minimale waterschijf. Cellen met een waterdiepte onder `ModelParameters/Waterberging/Minimum_Waterschijf` (standaard 1 m) zijn niet beschikbaar voor waterberging: ze worden in de zeef uitgesloten (`Zeef_T/Impl/TeOndiepVoorWaterberging`). Ze krijgen daarnaast geschiktheid 0 (`IsDiepGenoeg`), maar dat volstaat op zichzelf niet. De allocatie zet een geschiktheid van 0 om in undefined, en undefined sorteert vooraan in `index()`, dus zulke cellen komen onderaan de rangorde maar zijn daarmee niet uitgesloten. Voor 2030 verandert de zeefeis niets, omdat de opgave klein is ten opzichte van het aanbod en de rangorde het model vanzelf in diep genoeg gebied houdt.
- Veen-nabijheid telt alleen náást het veen, niet erop: veencellen zelf en bestaande meren worden bij dit criterium op 0 gezet.
- Bestaand binnenwater (spaarbekken, vloei- en slibveld, overig binnenwater, exclusief grote wateren als IJsselmeer en Markermeer) wordt uitgesloten van allocatie, zodat bestaand water niet de landgebruiksklasse waterberging krijgt, maar telt wel mee als nabijheidscriterium.
- Kwel en wegzijging worden afgekapt op voorlopige grenzen (`Kwel_AfkapBoven`, `Wegzijging_AfkapOnder`, beide in mm/d) en daarna lineair geschaald.

## De opgave

De opgave komt van Deltares en staat in `ModelParameters/Waterberging/Claims`: benodigde berging in m3 per maand, berekend voor de maand juli, per veen-deelgebied. De tabel bevat alle aangeleverde kolommen, namelijk twee scenario's (BAU en BAU2) maal twee zichtjaren (2050 en 2100) maal wel of geen peilopzet van 15 cm op bestaand oppervlaktewater. Welke kolom een RS-variant gebruikt bepalen `VariantK/WaterbergingClaimBron` en `VariantK/WaterbergingOpBestaandWater`.

De tussenliggende zichtjaren worden geinterpoleerd: lineair opgebouwd vanaf nul in het basisjaar naar de waarde van 2050, en daarna lineair door naar die van 2100. Kiest een variant de kolom met peilopzet, dan is de resterende opgave voor nieuwe berging kleiner, en staan drie van de acht deelgebieden op nul.

## Allocatie

Waterberging wordt gealloceerd met dezelfde procedure als de andere sectoren (zie [[Allocatie procedure in formules]]): per waterbergingsregio bepaalt de [weighted nth element](https://github.com/ObjectVision/GeoDMS/wiki/Nth_element_weighted) een afkapgrens op de geschiktheid, waarna `arg_max` de winnende cellen kiest. Het gewicht in die nth element is de bergingscapaciteit per cel, dus de zaaglijn zakt tot het opgetelde volume de opgave haalt.

Versnippering wordt tegengegaan met [geclusterd alloceren](https://github.com/ObjectVision/RSopen/wiki/Allocatie-procedure-in-formules#geclusterd-alloceren). Voor waterberging geldt een eigen, uniforme minimale clustergrootte (`ModelParameters/Minimum_alloc_group_size_Waterberging`, 2 ha), zonder het binnen- versus buitenstedelijke onderscheid dat de stedelijke sectoren hebben.

### Waarom een bergingsgebied een object is en geen verzameling cellen

Een waterbergingsgebied is een laagte die je in de zomer kunt inunderen. Dat is een object met een omvang en een vorm, en niet een verzameling los gekozen cellen. Bij de controle van zichtjaar 2030 bleek dat het standaardalgoritme daar op twee punten niet op aansluit, waardoor de opgave maar voor 89 procent werd ingevuld terwijl er 14 tot 214 keer zoveel bergingsvolume beschikbaar was als geclaimd. Zie [ObjectVision/RSopen #575](https://github.com/ObjectVision/RSopen/issues/575).

Het eerste punt zit in de vormtoetsen. De erosiestap eist dat een cel minstens zes van zijn acht buren gealloceerd heeft, en telde daarbij alleen de cellen van de lopende iteratie mee. Een bestaand bergingsgebied kon daardoor nooit aangroeien: de randcellen halen die eis niet, worden afgewezen en worden vanaf een instelbare iteratie blijvend uitgesloten. Elke iteratie moest zo op eigen kracht een compleet nieuw gebied van minimaal 2 ha vormen, en verloor daarbij opnieuw zijn eigen rand. `ModelParameters/ClusterToetsCumulatief` laat de erosie, de dilatie en de districtenbepaling meekijken naar wat er in eerdere iteraties al ligt, waarmee een gebied wel kan aangroeien. Deze schakelaar werkt op alle sectoren.

Het tweede punt zit in de rangorde. De zaaglijn rangschikt op de geschiktheid van de losse cel. Omdat de opgave klein is ten opzichte van het aanbod snijdt hij een dunne schil van de top af, en de top van een golvend geschiktheidsoppervlak bestaat uit losse toppen en niet uit aaneengesloten gebieden. `ModelParameters/Waterberging/GeschiktheidGeclusterd` rangschikt daarom op de gemiddelde geschiktheid over een schijf met straal `ClusterPotentiaal` (standaard 100 m, dus 3,1 ha, ruim boven de minimale clustergrootte). Deze schakelaar raakt alleen waterberging.

Met beide schakelaars aan komt de claimrealisatie voor 2030 op 99,99 procent in plaats van 89,0 procent, daalt het aantal afgewezen cellen van 23.689 naar 2.917, en convergeert de allocatie ook echt: op iteratie 13 wordt nog een cel gealloceerd, op iteratie 14 geen enkele meer. De eis van minimaal 2 ha blijft daarbij ongewijzigd. Beide schakelaars staan standaard aan. Let op dat `ClusterToetsCumulatief` op alle sectoren werkt en dus ook de uitkomst van wonen en werken verandert.

### Waarom de uitsluiting van afgewezen cellen nodig blijft

Het ligt voor de hand te denken dat `IterVanafWaarWeAfgewezenCellenUitsluitenInAlloc` de rem is. Het omgekeerde is waar: het is de motor. In iteratie 1 tot en met 4 kiest de allocatie steeds dezelfde 1.992 cellen en wijst ze steeds weer af, zonder er ook maar een te alloceren. Dat zijn de losliggende toppen uit iteratie 0. Die hebben geen gealloceerde buren, dus ze halen de erosie-eis nooit, ook niet met de cumulatieve vormtoets. Pas als ze blijvend worden uitgesloten kan de allocatie verder, en dan gaat het snel: iteratie 5 levert 1.336 cellen op, iteratie 6 nog 327, en daarna dooft het uit tot nul.

De parameter staat op 5. Dat kost vier lege iteraties, maar het eindresultaat wordt binnen de vijftien beschikbare iteraties gehaald. Op 1 zetten geeft exact dezelfde eindstand, alleen al op iteratie 9.

## Vraag en aanbod

De regionale opgave per waterbergingsregio stuurt hoeveel waterberging wordt aangewezen. Het potentiële aanbod per locatie volgt uit de dieptekaart: de waterdiepte maal het celoppervlak geeft de bergingscapaciteit in m3. Die dieptekaart is de maximale waterdiepte bij overstroming, dus een afgeleide van een overstromingskaart en niet van een bergingsontwerp.

De vraag-aanbodboekhouding wordt als indicator bijgehouden (`Indicatoren/.../Waterberging` met `#include Aanbod`), zowel per grid als per provincie:

- Vraag: de benodigde bergingscapaciteit.
- Aanbod: de gerealiseerde capaciteit (som van de dieptekaart waar is gealloceerd).
- Restvraag: vraag min aanbod; het positieve deel is de nog niet ingevulde opgave.

## Koppeling met de landgebruikskaart

De aangewezen waterbergingsgebieden worden via het exogeen-opleggen-mechanisme in de [[landgebruikskaart]] verwerkt (`VariantParameters/VariantK/ExogeenOpleggen`, standaard TRUE). In het zichtjaar krijgt een cel die als waterberging is aangewezen daarmee het bijbehorende `LU_ModelType` opgelegd, vóór de dominantiebepaling van de bebouwde omgeving en het overige allocatieresultaat.

## Status en open punten

- De kwel-wegzijgingskaart en de bijbehorende afkapgrenzen zijn voorlopig; de definitieve kaart volgt van Deltares.
- De opgave per deelgebied is geleverd voor 2050 en 2100; de tussenliggende zichtjaren worden geinterpoleerd. Enkele detaileisen uit de issue-uitwerking (waterschijf tussen 1 en 2 m, maximale gebiedsomvang) zijn voorlopig geparkeerd.
- De dieptekaart als maat voor de bergbare schijf is een proxy. Is er een betere maat voor het bergbare volume, dan is dat de plek om die in te hangen.
- Een minimale beukmaat (breedte) is als eis benoemd maar nog niet als aparte toets ingebouwd; samenhang wordt nu via clustergrootte en morfologische opschoning afgedwongen.
