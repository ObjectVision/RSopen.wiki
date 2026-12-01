Om $CO_2$ uitstoot van veengebieden te kunnen berekenen wordt het registratiesysteem SOMERS ([Subsurface Organic Matter Emission Registration System](https://www.nobveenweiden.nl/bevindingen-rekenregels/)) gebruikt. Dit is ontwikkeld om de landelijke CO2-uitstootreductie in het veenweidegebied jaarlijks bij te houden. Met SOMERS 2.0 zijn [rekenregels](https://www.nobveenweiden.nl/wp-content/uploads/2024/01/Rekenregels_excel_SOMERS_2.0-1.xlsx) opgesteld om de toekomstige uitstoot te bepalen onder gestandaardiseerde omstandigheden.

## Toepassing in de RuimteScanner

De rekenregels worden toegepast op de huidige veenpercelen, die vergrid zijn naar het 25-meter grid van het model. Elk perceel draagt in de brondata een basiscombinatie (kolom Basiscomb), die staat voor een combinatie van bodemtype, perceelsbreedte, kwelsituatie en weerregio. De SOMERS 2.0 datasheet kent 290 van zulke basiscombinaties.

Die 290 dekken 95 procent van het areaal. Voor de overige 5 procent was te weinig meetdata om een eigen rekenregel op te stellen, en heeft Deltares het perceel toegewezen aan een van de 290. Die toewijzing gaat in volgorde van de minst invloedrijke parameter (weerregio) naar de meest invloedrijke (perceelsbreedte). De kolom Koppeling laat zien of een perceel zijn eigen combinatie heeft (direct) of een toegewezen combinatie (indirect).

De RuimteScanner koppelt op die basiscombinatie en leidt hem dus niet zelf af uit de vier kenmerken. Zo heeft elk perceel dat in de datasheet staat een rekenregel, en is het areaal met uitstoot in elke variant hetzelfde, wat de emissietotalen onderling vergelijkbaar maakt. Samen met de infiltratiemaatregel, de winterdrooglegging en de zomerdrooglegging verwijst de basiscombinatie naar een regel in de datasheet, waar de bijbehorende jaarlijkse emissie per hectare staat.

## Drooglegging per variant

De zomer- en winterdrooglegging zijn medebepalend voor de emissie per perceel. Welke drooglegging een variant oplegt staat in de variantparameters `Zomerdrooglegging` en `Winterdrooglegging` in `VariantK`, met daarnaast `Infiltratiemaatregel` (Geen_infiltratiemaatregel, AWIS of PWIS). De zomerdrooglegging is uitgedrukt in meters onder maaiveld, de winterdrooglegging ten opzichte van de zomerdrooglegging, zoals de klassen van de datasheet.

Staat `Winterdrooglegging` op 'shp', dan rekent de variant met de gemeten drooglegging per perceel (`UseActualDroogleggingDataInThisVariant`). Die komt uit de peilvakken die Deltares heeft berekend, ingelezen als shapefile (Peilvakken_mv_drooglegging.shp); een perceel krijgt het peilvak waarin zijn zwaartepunt valt. De zomerdrooglegging is min dlz_med, de mediane zomerstand ten opzichte van het maaiveld, en de winterdrooglegging is die zomerdrooglegging min de drooglegging uit de mediane winterstand dlw_med (`winter_tov_zomer`). Beide worden geclassificeerd op de klassegrenzen van de datasheet.

Niet elk perceel heeft bruikbare peilvakdata. Percelen waarvan het zwaartepunt buiten elk peilvak valt, en peilvakken zonder mediane drooglegging, krijgen een terugvalwaarde uit de variantparameters `Zomerdrooglegging_ZonderPeilvak` en `Winterdrooglegging_ZonderPeilvak`. Daarnaast valt een deel van de gemeten peilvakken buiten het bereik van de rekenregels, doordat ze natter zijn dan de natste rekenregel. Die worden begrensd op de laagste klassegrens uit de datasheet en krijgen dus de natste rekenregel. Beide ingrepen spelen overal waar met de gemeten drooglegging wordt gerekend: in een variant op 'shp', in het basisjaar, en op de percelen die buiten de vernatting blijven (zie hieronder).

Een variant die niet op 'shp' staat gebruikt geen perceelsspecifieke drooglegging, maar een vaste klassewaarde uit de variantparameters, gelijk voor alle veenpercelen. De zomerdrooglegging staat dan bijvoorbeeld op _0_2 (0,2 m onder maaiveld) en de winterdrooglegging op min0_2 (min 0,2 m ten opzichte van de zomerdrooglegging). Ter illustratie: in de NL2120-toepassing rekent BAU met de gemeten drooglegging zonder infiltratiemaatregel, en rekenen BAU2 en de twee NbS-varianten met een vaste klassewaarde en AWIS; die indeling hoort bij het project en niet bij de methode.


In het basisjaar geldt die variantdrooglegging niet. Daar rekent elke variant met de gemeten drooglegging en zonder infiltratiemaatregel, ongeacht wat de variantparameters voorschrijven. De drooglegging uit de variantparameters is een eindtoestand voor het laatste zichtjaar en geen beschrijving van het basisjaar; zonder deze uitzondering verschilt de gerapporteerde basisjaaruitstoot per variant, in het jaar waarin er nog geen beleid is gevoerd en er nog geen tijd is verstreken. Voor een variant die de gemeten drooglegging toch al gebruikt verandert er niets.

## Bandbreedte van de emissieschatting

De SOMERS-rekenregels geven geen enkele waarde maar een bandbreedte per combinatie. Daarom wordt de hele berekening drie keer uitgevoerd, voor een minimum, een mediaan en een maximum schatting van de emissie (de klasse EmissieK). Alle hieronder beschreven grootheden (jaarlijkse emissie, emissie na landgebruiksverandering en de cumulatieve emissie) worden dus voor elk van deze drie niveaus geproduceerd. De mediaan is de meest gebruikte waarde; minimum en maximum geven de onzekerheidsmarge.

## Jaarlijkse emissie

De jaarlijkse emissie per cel (Jaarlijks) is de emissie per hectare uit de datasheet, vermenigvuldigd met het aantal hectare per cel. De eenheid is kg CO2 per jaar per cel. Na het basisjaar is deze waarde binnen een variant constant over de tijd voor een gegeven perceel: de drooglegging, de infiltratiemaatregel en de overige perceelskenmerken worden per variant vastgezet en veranderen niet tussen de zichtjaren. Alleen het basisjaar rekent met de gemeten drooglegging, zie hierboven.

## Effect van landgebruiksverandering

Bij het bepalen van de toekomstige emissie wordt verondersteld dat de uitstoot gelijk blijft zolang het landgebruik niet verandert naar stedelijk gebruik of naar water. Dit is geregeld in het attribuut NaLUC (na land use change):

- is een cel stedelijk, dan geldt in een variant waarvoor `IsNbS` in `VariantK` waar is de parameter `CO2_Uitstoot_StedelijkGebruik` (standaard 0 kg/ha/jaar), en blijft in de andere varianten de emissie gelijk aan Jaarlijks;
- is een cel water, dan geldt de parameter `CO2_Uitstoot_Water` (standaard 0 kg/ha/jaar);
- in alle andere gevallen blijft de jaarlijkse emissie gelijk aan Jaarlijks.

De landgebruiksstatus komt per zichtjaar uit de stand-administratie van dat zichtjaar. Stedelijk is een cel met een gealloceerde stedelijke sector, of een cel waarvan het landgebruikstype een bebouwde koolstofklasse heeft (`IsBebouwdeKlasse`): wegen, bebouwing, glastuinbouw en de kale, gras- en bosklassen in bebouwd gebied, maar niet de zonneparken. Water is een cel waarvan het landgebruikstype water is, of een cel met gealloceerde waterberging. Die laatste wordt herkend aan de sector, omdat een gealloceerde sector het type in de stand niet verandert. Een bergingsgebied telt dus als water en niet als stedelijk, en krijgt in elke variant de waterwaarde `CO2_Uitstoot_Water`: het is geen gedraineerd perceel, terwijl de stedelijke regel buiten de NbS-varianten de uitstoot van een gedraineerd perceel laat doorlopen. De koolstofindicator deelt waterberging op dezelfde manier in, als water. Dat water geen veenemissie meer geeft, ook geen restemissie, is door Deltares bevestigd (#657). Dat bebouwing de oxidatie alleen in de NbS-varianten stopt, volgt uit de inrichting: alleen daar wordt volgens Deltares zo gebouwd dat de oxidatie ophoudt, terwijl de emissiefactorentabel van Deltares bestaand stedelijk gebied op veen gewoon uitstoot geeft.

## Cumulatieve emissie en eenheden

De cumulatieve emissie wordt per zichtjaar opgebouwd en op twee niveaus gerapporteerd:

- per cel in kg CO2 (Cumulatief_sindsStartyear);
- gesommeerd over het studiegebied in mton (megaton) CO2 (Cumulatief_sindsStartyear_StGebied).

De kaart per cel heet `SOMERS_CO2_Emissies_kg_<emissieniveau>_Cumulatief_sindsStartyear_<zichtjaar>_<studiegebied>.tif`, en de regionale indicatorentabel telt hem per regio op in de kolommen `SOMERS_CO2_Cumulatief_Minimum`, `SOMERS_CO2_Cumulatief_Mediaan` en `SOMERS_CO2_Cumulatief_Maximum`.

De emissie over een periode is de jaarlijkse emissie na landgebruiksverandering maal de lengte van de periode in jaren (Cumulatief_overZichtjaar = NaLUC * Periode). Een periode loopt van het vorige zichtjaar tot het huidige zichtjaar; voor het eerste allocatiejaar is het vorige zichtjaar het basisjaar, zodat die eerste periode vanaf het basisjaar telt.

De opbouw over de tijd verloopt als volgt:

- Basisjaar: een losse rapportagewaarde gelijk aan de emissie van 1 jaar (Jaarlijks * 1 jaar). Dit cijfer staat op zichzelf en wordt niet in de oplopende reeks doorgeschoven.
- Eerste allocatiejaar: de emissie over de periode tussen het basisjaar en het eerste allocatiejaar. De volledige periode sinds het basisjaar telt dus mee.
- Volgende zichtjaren: de cumulatieve emissie van het vorige zichtjaar plus de emissie over de nieuwe periode.

Een periode wordt steeds gewaardeerd tegen het landgebruik van het huidige zichtjaar. Voor percelen waarvan het landgebruik niet verandert, levert dit precies de emissie over de hele horizon op. Voor percelen waarvan de emissie door de landgebruiksverandering op nul gaat, wordt de periode waarin die omzetting valt gewaardeerd tegen de parameterwaarde na omzetting; de emissie die in die periode voorafgaand aan de omzetting nog optrad, telt daardoor niet mee. Landgebruiksveranderingen werken dus transiënt door, vanaf het zichtjaar waarin zij optreden.

## Aannames en beperkingen

De indicator gaat uit van een constante jaarlijkse uitstoot per perceel en een oneindig dik veenpakket. Hij houdt dus geen rekening met uitputting van de veenlaag of met een dalende emissie naarmate het veen verdwijnt: die terugkoppeling zit volgens Deltares wel in de dynamische berekening van SOMERS, maar niet in de statische rekenregels die het model gebruikt. De reeks wordt bewust niet begrensd, want dit is wat SOMERS zegt. Hoe ver hij uitloopt boven wat de veenkolom kan leveren, rapporteert de koolstofindicator als ongedekte oxidatie; zie Relatie met de koolstofvoorraad. De drooglegging en de infiltratiemaatregel liggen per variant vast en veranderen niet dynamisch over de zichtjaren.

De koppeling met de allocatie loopt via de landbouw. Het landgebruik bepaalt de emissie via NaLUC. Andersom werkt het peilbeheer van een variant op de landbouwgeschiktheid. Elke infiltratiemaatregel behalve Geen_infiltratiemaatregel geeft onderwaterdrainage in het productiegrasland, met extra grasopbrengst en jaarkosten in het melkveesaldo, en de hydrologische levering stuurt de opbrengstderving (zie [[Landbouw methode|Landbouw-methode]]). Staat `CO2_DoorberekendAanBoer` in `VariantK` aan, dan gaat bovendien de SOMERS-uitstoot onder het perceel maal de CO2-prijs van de standaardreeks af van het saldo waarmee de boer kiest, met de emissieschatting uit `CO2_EmissieVariant_Boer`; de uitstoot hangt niet af van het gewas, dus elke landbouwklasse op de cel betaalt hetzelfde bedrag. Twee varianten die alleen op het peilbeheer verschillen kunnen dus een andere landbouwkaart geven; waar het model bouwt, sloopt of natuur maakt volgt er niet uit. De zomerdrooglegging per perceel wordt verder gelezen door de methaanindicator en, in de NbS-varianten, door het kentalregime van de [[koolstofindicator|Carbon-Storage-and-Sequestration]].

### Niet elke basiscombinatie kent een rekenregel met infiltratiemaatregel

Voor 86 van de 290 basiscombinaties bevat de datasheet geen rekenregel met een infiltratiemaatregel, AWIS noch PWIS. Het gaat om de vijf moerige bodemtypen vWz, Wo, zWp, kWp en iWp; de 204 basiscombinaties met AWIS en PWIS zijn de veengronden. In een variant die een infiltratiemaatregel voorschrijft blijven die percelen buiten de vernatting: ze houden hun gemeten drooglegging en rekenen zonder infiltratiemaatregel, en krijgen daarmee dezelfde uitstoot als in een variant zonder vernatting. Zo is het met Deltares afgesproken, omdat de vernatting in deze varianten op onderwaterdrainage berust en die op de betreffende gronden niet kan liggen (#619). De aanname is per variant uit te zetten met de variantparameter `VernattingUitsluitenZonderWIS`. Hoeveel percelen eronder vallen staat per variant en zichtjaar in `NrPercelenBuitenVernatting`; in een variant zonder infiltratiemaatregel is dat nul.

Deze keuze is niet neutraal voor de uitkomst. Bij gelijke drooglegging geeft de rekenregel zonder maatregel een mediaan 1,37 keer hogere uitstoot dan die met AWIS, met een 10e tot 90e percentiel van 1,03 tot 2,05. Ter illustratie: in de NL2120-toepassing staat de parameter in alle vier de varianten aan en raakt hij 28.242 van de 128.165 veenpercelen; die getallen horen bij dat project en niet bij de methode. PWIS is geen uitweg, want dat bestaat voor precies dezelfde 204 basiscombinaties als AWIS en mist dus dezelfde gronden.

## Monetarisering

Naast de fysieke emissie berekent het model de kosten van de uitstoot. De jaarlijkse emissie na landgebruiksverandering (NaLUC, in ton) wordt vermenigvuldigd met een $CO_2$-prijs. De prijzen zijn de efficiënte CO2-prijzen uit WLO 2025, in vier reeksen, een per WLO-scenario: LaagSnel, LaagVertraagd, HoogSnel en HoogVertraagd (de klasse `PrijsK`). Per reeks staat in `ModelParameters/Landbouw/CO2_Prijs` een prijs op de ankerjaren 2025, 2040, 2050 en 2060; daartussen loopt de prijs per jaar lineair, voor het eerste ankerjaar geldt de prijs van dat jaar en na het laatste die van het laatste. Gecombineerd met de drie emissieniveaus levert dit twaalf combinaties op (de klasse `EmissieXPrijsK`).

De kosten worden contant gemaakt naar het basisjaar met de MKBA-termijnstructuur. De emissiekosten zijn een jaarlijkse stroom, dus elk jaar van de periode krijgt zijn eigen contantewaardefactor en zijn eigen prijs uit de reeks. Zie [[Verdiscontering en netto contante waarde|Verdiscontering]]. Er zijn twee grootheden, allebei op dezelfde voeten en dezelfde peildatum.

| Grootheid | Wat het is | Waarvoor |
|---|---|---|
| `NPV` | de contante waarde van de emissiekosten over de periode sinds het vorige zichtjaar | De peiloptimalisatie leest hem terug en zet hem af tegen de NPV van de landbouw, die op dezelfde voeten en dezelfde peildatum staat |
| `NCW_Cumulatief` | de contante waarde van alle emissiekosten vanaf het basisjaar tot en met het zichtjaar, opgeteld omdat de uitstoot van eerdere perioden niet verdwijnt | Rapportage; het exportkengetal `Cumulatief_CO2_kosten` telt hem op voor de mediane uitstoot en de standaardreeks (`CO2_Prijs/Standaard`) |

Beide worden per emissie- en prijsniveau als kaart weggeschreven, als `SOMERS_CO2_Kosten_EUR_<emissieniveau>_<prijsreeks>_NPV_<zichtjaar>_<studiegebied>.tif` en met `NCW_Cumulatief` op de plaats van `NPV`.

## Relatie met de koolstofvoorraad

Deze indicator is gekoppeld aan [[Koolstofopslag en vastlegging|Carbon Storage and Sequestration]]. De oxidatie die hier per jaar wordt gerapporteerd (NaLUC), wordt daar van de koolstofvoorraad afgeschreven, eerst uit een veenreserve onder de bovenste 30 centimeter en daarna uit de bodemvoorraad zelf, tot een minerale ondergrens. Zo staat dezelfde koolstof niet in twee losse boekhoudingen naast elkaar. Wat reserve en voorraad niet kunnen dragen, boekt de koolstofindicator als ongedekte oxidatie.

Drie gevolgen voor het lezen. De emissie van deze indicator en de voorraadverandering van de koolstofindicator mogen niet bij elkaar worden opgeteld. De koolstofboekhouding gebruikt een van de drie emissievarianten, ingesteld met `ModelParameters/Koolstof/Koolstof_SOMERSEmissieVariant` (standaard Mediaan), terwijl deze indicator alle drie blijft rapporteren. En de twee lopen op sommige cellen bewust uit elkaar: de koolstofboekhouding boekt de SOMERS-stroom niet waar de ondergrondkaart geen veenpakket geeft, en in een variant waarvoor `IsNbS` waar is vervangt zij hem op de veenbodem door de kentallen van team Veen, terwijl deze indicator op die cellen zijn eigen getal blijft rapporteren.
