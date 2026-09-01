Om $CO_2$ uitstoot van veengebieden te kunnen berekenen wordt het registratiesysteem SOMERS ([Subsurface Organic Matter Emission Registration System](https://www.nobveenweiden.nl/bevindingen-rekenregels/)) gebruikt. Dit is ontwikkeld om de landelijke CO2-uitstootreductie in het veenweidegebied jaarlijks bij te houden. Met SOMERS 2.0 zijn [rekenregels](https://www.nobveenweiden.nl/wp-content/uploads/2024/01/Rekenregels_excel_SOMERS_2.0-1.xlsx) opgesteld om de toekomstige uitstoot te bepalen onder gestandaardiseerde omstandigheden.

## Toepassing in RSopen

De rekenregels worden toegepast op de huidige veenpercelen, die vergrid zijn naar het 25-meter grid van het model. Elk perceel draagt in de brondata een basiscombinatie (kolom Basiscomb), die staat voor een combinatie van bodemtype, perceelsbreedte, kwelsituatie en weerregio. De SOMERS 2.0 datasheet kent 290 van zulke basiscombinaties.

Die 290 dekken 95 procent van het areaal. Voor de overige 5 procent was te weinig meetdata om een eigen rekenregel op te stellen, en heeft Deltares het perceel toegewezen aan een van de 290. Die toewijzing gaat in volgorde van de minst invloedrijke parameter (weerregio) naar de meest invloedrijke (perceelsbreedte). De kolom Koppeling laat zien of een perceel zijn eigen combinatie heeft (direct) of een toegewezen combinatie (indirect).

RSopen koppelt op die basiscombinatie en leidt hem dus niet zelf af uit de vier kenmerken. Samen met de infiltratiemaatregel, de winterdrooglegging en de zomerdrooglegging verwijst de basiscombinatie naar een regel in de datasheet, waar de bijbehorende jaarlijkse emissie per hectare staat.

## Drooglegging per variant

De zomer- en winterdrooglegging zijn medebepalend voor de emissie per perceel. De bron van deze drooglegging verschilt per variant en wordt geregeld via de variantparameters WinterdroogleggingK_ref en ZomerdroogleggingK_ref.

In het NL2120-project komt in de variant BAU de drooglegging uit de door Deltares berekende peilvakken. Deze worden als shapefile ingelezen (Peilvakken_mv_drooglegging.shp) en geclassificeerd. De zomerdrooglegging volgt uit dlz_med ten opzichte van het maaiveld; de winterdrooglegging wordt uitgedrukt ten opzichte van de zomerdrooglegging (het verschil dlz_med minus dlw_med). De variantparameter staat in dit geval op 'shp', waarmee de schakelaar UseActualDroogleggingDataInThisVariant op waar komt te staan.

Niet elk perceel heeft bruikbare peilvakdata. Percelen waarvan het zwaartepunt buiten elk peilvak valt, en peilvakken zonder mediane drooglegging, krijgen een terugvalwaarde uit de variantparameters ZomerdroogleggingK_fallback_ref en WinterdroogleggingK_fallback_ref. Daarnaast valt een deel van de gemeten peilvakken buiten het bereik van de rekenregels, doordat ze natter zijn dan de natste rekenregel. Die worden begrensd op de laagste klassegrens uit de datasheet en krijgen dus de natste rekenregel. Beide ingrepen spelen alleen in varianten die de gemeten drooglegging gebruiken, in het NL2120-project dus alleen in BAU.

In de overige varianten (zoals BAU2 en NbSMax) wordt geen perceelsspecifieke drooglegging gebruikt, maar een vaste klassewaarde uit de variantparameters, gelijk voor alle veenpercelen. De zomerdrooglegging staat dan bijvoorbeeld op _0_2 (0,2 m onder maaiveld) en de winterdrooglegging op min0_2 (0,2 m minder diep dan de zomerdrooglegging, dus natter in de winter).


In het basisjaar geldt die variantdrooglegging niet. Daar rekent elke variant met de gemeten drooglegging en zonder infiltratiemaatregel, ongeacht wat de variantparameters voorschrijven. De drooglegging uit de variantparameters is een eindtoestand voor het laatste zichtjaar en geen beschrijving van het basisjaar; zonder deze uitzondering verschilt de gerapporteerde basisjaaruitstoot per variant, in het jaar waarin er nog geen beleid is gevoerd en er nog geen tijd is verstreken. Voor een variant die de gemeten drooglegging toch al gebruikt verandert er niets. Zie [#725](https://github.com/ObjectVision/RSopen/issues/725).

## Bandbreedte van de emissieschatting

De SOMERS-rekenregels geven geen enkele waarde maar een bandbreedte per combinatie. Daarom wordt de hele berekening drie keer uitgevoerd, voor een minimum, een mediaan en een maximum schatting van de emissie (de klasse EmissieK). Alle hieronder beschreven grootheden (jaarlijkse emissie, emissie na landgebruiksverandering en de cumulatieve emissie) worden dus voor elk van deze drie niveaus geproduceerd. De mediaan is de meest gebruikte waarde; minimum en maximum geven de onzekerheidsmarge.

## Jaarlijkse emissie

De jaarlijkse emissie per cel (Jaarlijks) is de emissie per hectare uit de datasheet, vermenigvuldigd met het aantal hectare per cel. De eenheid is kg CO2 per jaar per cel. Deze waarde is binnen een variant constant over de tijd voor een gegeven perceel: de drooglegging (zie hierboven) en de overige perceelskenmerken worden per variant vastgezet en veranderen niet tussen zichtjaren.

## Effect van landgebruiksverandering

Bij het bepalen van de toekomstige emissie wordt verondersteld dat de uitstoot gelijk blijft zolang het landgebruik niet verandert naar stedelijk gebruik of naar water. Dit is geregeld in het attribuut NaLUC (na land use change):

- wordt een cel stedelijk, dan geldt de parameter CO2_Uitstoot_StedelijkGebruik (nu ingesteld op 0 kg/ha/jaar);
- wordt een cel water, dan geldt de parameter CO2_Uitstoot_Water (nu ook 0 kg/ha/jaar);
- in alle andere gevallen blijft de jaarlijkse emissie gelijk aan Jaarlijks.

De landgebruiksstatus wordt per zichtjaar bepaald op basis van de dan geldende landgebruikskaart.

## Cumulatieve emissie en eenheden

De cumulatieve emissie wordt per zichtjaar opgebouwd en op twee niveaus gerapporteerd:

- per cel in kg CO2 (Cumulatief_sindsStartyear);
- gesommeerd over het studiegebied in mton (megaton) CO2 (Cumulatief_sindsStartyear_StGebied).

De emissie over een periode is de jaarlijkse emissie na landgebruiksverandering maal de lengte van de periode in jaren (Cumulatief_overZichtjaar = NaLUC * Periode). Een periode loopt van het vorige zichtjaar tot het huidige zichtjaar; voor het eerste allocatiejaar is het vorige zichtjaar het basisjaar, zodat die eerste periode vanaf het basisjaar telt.

De opbouw over de tijd verloopt als volgt:

- Basisjaar: een losse rapportagewaarde gelijk aan de emissie van 1 jaar (Jaarlijks * 1 jaar). Dit cijfer staat op zichzelf en wordt niet in de oplopende reeks doorgeschoven.
- Eerste allocatiejaar: de emissie over de periode tussen het basisjaar en het eerste allocatiejaar. De volledige periode sinds het basisjaar telt dus mee.
- Volgende zichtjaren: de cumulatieve emissie van het vorige zichtjaar plus de emissie over de nieuwe periode.

Een periode wordt steeds gewaardeerd tegen het landgebruik van het huidige zichtjaar. Voor percelen waarvan het landgebruik niet verandert, levert dit precies de emissie over de hele horizon op. Voor percelen die naar stedelijk gebruik of water omklappen, wordt de periode waarin die omzetting valt gewaardeerd tegen de parameterwaarde na omzetting (nu 0); de emissie die in die periode voorafgaand aan de omzetting nog optrad, telt daardoor niet mee. Landgebruiksveranderingen werken dus transiënt door, vanaf het zichtjaar waarin zij optreden.

## Aannames en beperkingen

De huidige implementatie gaat uit van een constante jaarlijkse uitstoot per perceel en een oneindig dik veenpakket. Er wordt dus geen rekening gehouden met uitputting van de veenlaag of met een dalende emissie naarmate het veen verdwijnt. De drooglegging en infiltratiemaatregelen zijn per variant vastgezet (uit de Deltares-peilvakken in BAU, anders een vaste klassewaarde) en veranderen niet dynamisch over de tijd. Deze punten staan op de lijst voor verdere uitwerking.

De koppeling met de allocatie loopt maar een kant op. Het landgebruik bepaalt de emissie, maar de drooglegging en de infiltratiemaatregel bepalen niet waar het model bouwt, sloopt of natuur maakt: die twee komen in de configuratie alleen bij deze indicator uit. Twee varianten die alleen daarop verschillen leveren dus dezelfde kaarten en alleen een ander emissiecijfer. In de NL2120-toepassing geldt dat voor het paar BAU en BAU2; op de productierun van 1 september 2026 waren hun standkaarten over alle negen zichtjaren bit voor bit gelijk, zie #730. Dat is een eigenschap van de huidige koppeling en geen uitspraak over de vraag of zo'n terugkoppeling er zou moeten zijn.

### Niet elke basiscombinatie kent een AWIS-rekenregel

Voor 86 van de 290 basiscombinaties bevat de datasheet geen rekenregel met AWIS. Het gaat vooral om moerige gronden en waardgronden. In varianten die AWIS voorschrijven blijven die percelen buiten de vernatting: ze houden hun gemeten drooglegging en rekenen zonder infiltratiemaatregel, en krijgen daarmee dezelfde uitstoot als in een variant zonder vernatting. Zo is het met Deltares afgesproken, omdat de vernatting in deze varianten op onderwaterdrainage berust en die op de betreffende gronden niet kan liggen. De aanname is per variant uit te zetten met de variantparameter VernattingUitsluitenZonderWIS; in de toepassing NL2120 staat die in alle vier de varianten op TRUE, wat een keuze van dat project is en geen eigenschap van de methode. Hoeveel percelen eronder vallen staat per variant en zichtjaar in NrPercelenBuitenVernatting.

Deze keuze is niet neutraal voor de uitkomst. Bij gelijke drooglegging geeft de rekenregel zonder maatregel een mediaan 1,37 keer hogere uitstoot dan die met AWIS, met een 10e tot 90e percentiel van 1,03 tot 2,05. In het NL2120-project raakt dit 28.242 van de 128.165 veenpercelen. PWIS is geen alternatief, want dat bestaat voor precies dezelfde 204 basiscombinaties als AWIS en mist dus dezelfde gronden. Bevestiging van deze aanname door Deltares staat nog open, zie [issue 619](https://github.com/ObjectVision/RSopen/issues/619).

### Historie

Tot augustus 2026 leidde RSopen de basiscombinatie zelf af uit bodemtype, perceelsbreedte, kwel en weerregio, in plaats van de kolom Basiscomb te gebruiken. Percelen waarvan die zelf afgeleide combinatie niet in de datasheet voorkwam, kregen geen rekenregel en verschenen als lege cel op de emissiekaart, niet als lage uitstoot. Omdat dat per variant anders uitpakte, hadden varianten een verschillend areaal met uitstoot en waren hun emissietotalen niet onderling vergelijkbaar. De analyse en de oplossing staan in [issue 619](https://github.com/ObjectVision/RSopen/issues/619).

## Monetarisering

Naast de fysieke emissie berekent het model de contante waarde van de uitstoot. De jaarlijkse emissie (in ton) wordt vermenigvuldigd met een $CO_2$-prijs. Er worden twee prijsniveaus gebruikt, een minimum en een maximum, afkomstig uit de modelparameters (CO2_prijs_minimum en CO2_prijs_maximum). Gecombineerd met de drie emissieniveaus levert dit zes varianten op (de klasse EmissieXPrijsK).

Die jaarlijkse kosten worden op twee manieren contant gemaakt, en de twee zijn niet uitwisselbaar.

| Grootheid | Voet | Peildatum | Waarvoor |
|---|---|---|---|
| `NPV` | landbouwrentevoet uit de modelparameters (nu 5,5 procent) | het begin van de periode | Vergelijking met de landbouw-NPV in de peiloptimalisatie, die op dezelfde voet en dezelfde peildatum staat |
| `NCW_Cumulatief` | de MKBA-termijnstructuur | het basisjaar | Rapportage naast de andere kosten-indicatoren |

De maatschappelijke variant kwam er met [#651](https://github.com/ObjectVision/RSopen/issues/651) bij. De emissiekosten zijn een jaarlijkse stroom, dus elk jaar van de periode krijgt zijn eigen contantewaardefactor, en de uitkomst wordt cumulatief opgeteld omdat de uitstoot van eerdere perioden niet verdwijnt. Zie [[Verdiscontering en netto contante waarde|Verdiscontering]]. Beide kaarten worden per emissie- en prijsniveau weggeschreven; de cumulatieve variant heeft `_NCW` in de bestandsnaam.

## Relatie met de koolstofvoorraad

Sinds [#657](https://github.com/ObjectVision/RSopen/issues/657) is deze indicator gekoppeld aan [[Koolstofopslag en vastlegging|Carbon Storage and Sequestration]]. De oxidatie die hier per jaar wordt gerapporteerd, wordt daar van de koolstofvoorraad afgeschreven, eerst uit een veenreserve onder de bovenste 30 centimeter en daarna uit de bodemvoorraad zelf. Daarvoor stonden er twee boekhoudingen naast elkaar die dezelfde koolstof beschreven, en telde op Y2030 3,3 van de 11,5 Mton CO2 in NbSGenuanceerd dubbel.

Twee gevolgen voor het lezen. De emissie van deze indicator en de voorraadverandering van de koolstofindicator mogen niet bij elkaar worden opgeteld. En de koolstofboekhouding gebruikt een van de drie emissievarianten, ingesteld met `ModelParameters/Advanced/Koolstof_SOMERSEmissieVariant` (standaard Mediaan), terwijl deze indicator alle drie blijft rapporteren.