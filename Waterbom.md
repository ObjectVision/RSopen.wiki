Terug naar [[Effectmodules en indicatoren]]

------

De Waterbom verdeelt bij een extreme bui het water dat de polders niet kwijt kunnen over de polders, volgens een verdeelregel, en zet de waterdiepte die daaruit volgt af tegen de inwoners, de waarde en de schade van het basisjaar en van een zichtjaar. Hij vergelijkt zo voor dezelfde bui vijf manieren om wateroverlast tussen polders te verdelen, op een vraag vanuit Deltares (#950). Alle regels rekenen met dezelfde bui, hetzelfde tijdvenster, dezelfde uitgangstoestand en dezelfde capaciteiten, zodat een verschil uit de regel komt.

Het is een statische volumeboekhouding met een vertaling naar waterdiepte per cel van 25 meter, geen hydrodynamisch model. De Waterbom staat op de tak `Waterbom` van RSopen en draait niet mee in de allocatie: hij leest de stand van een jaar, maar verandert die niet. Niet te verwarren met de sector waterberging, die gebieden aanwijst om water vast te houden ([[Uitwerking waterberging]]), en met de indicator [[Piekbuiberging in bebouwd gebied|Piekbuiberging]], waarvan hij wel het schadesjabloon deelt.

Waar een gegeven ontbreekt of niet bruikbaar is, rekent de Waterbom met een testwaarde die in de code en in de uitvoer gemarkeerd is (zie Testwaarden). Welke waarden er staan en wat eruit komt, staat op de toepassingspagina [[Toepassing: Waterbom Centraal-Holland|Toepassing-Waterbom-Centraal-Holland]].

---

## Plaats in de boom

| Onderdeel | Plek | Wat er staat |
|---|---|---|
| parameters | `ModelParameters/Waterbom` | de dijkringen van het rekengebied, de bui, de gemalen en de inlaat, de sets van de boezem, de grenzen van de waterstand en de parameters van R1 |
| codelijsten | `Classifications/Waterbom` | het type vlak, de functie van een gemaal, de verdeelregels, de kaartsoort en het type verbinding |
| bronnen | `SourceData/Water/Polders` | de polderkaart, de gemalen van de waterschappen en het maaiveld uit het AHN op 25 meter |
| afleidingen | `BaseData/Water/Waterbom` | de polders van het rekengebied, het uitgangspeil, de gemaalcapaciteit per polder, de gesorteerde cellen, de balans en R0, de volledige vulling |
| rekenregels | `Templates/Waterbom` | `Balans_T`, `Inundatie_T`, `Verdeling_T` en `Rangorde_T` |
| verdeling | `Templates/Indicatoren_T/Basisjaar/WaterbomVerdeling` | onder `/Indicatoren/<casus>/Basisjaar/WaterbomVerdeling`: de verdeling per set van de boezem, de effecten bij volledige vulling en de uitvoer die niet van het jaar afhangt |
| effecten en uitvoer | `Templates/Indicatoren/Waterbom_T` | onder `/Indicatoren/<casus>/Basisjaar/Waterbom` en `/Indicatoren/<casus>/Zichtjaren/<jaar>/Waterbom` |

In elk doorgerekend jaar staat de container `Waterbom`, met daarin:

| Container | Wat er staat |
|---|---|
| `Kaarten` | per dieptekaart de waterdiepte, de getroffen inwoners en de schade per cel, en per set en verdeelregel de cellen van de polders die in de gewenste verdeling als bergingsgebied tellen (`Reservering`) |
| `PerPolder` | per dieptekaart en polder de rol van de polder, het volume, de waterstand en de effecten |
| `PerBoezem` | de effecten per dieptekaart, opgeteld per boezem |
| `PerRekengebied` | de effecten per dieptekaart over het hele rekengebied, het verplaatste volume, de nieuwbouw in bergingsgebied en het ruimtebeslag |
| `Effecten` | de berekening per dieptekaart, per cel en opgeteld |
| `Invoer` | wat de Waterbom uit het jaar leest: `Calc` levend, `Write` en `Read_T` voor de tifs, en `Bron` wijst op `IndicatorenOntkoppeld` naar een van beide |
| `Write` | de tabellen en de polderlaag van het jaar |
| `Impl` | de hulpitems |

Onder `PerPolder`, `PerBoezem` en `PerRekengebied` staan dezelfde effecten in het basisjaar (`Basisjaar`) en het verschil daarmee (`TovBasisjaar`). De diepte en de reservering zijn in elk jaar gelijk; de inwoners en de schade horen bij de stand van het jaar. Met `IndicatorenOntkoppeld` op TRUE staan die er pas als de invoer van dat jaar is weggeschreven, zie [Draaien](#draaien).

De verdeling staat in `Basisjaar/WaterbomVerdeling` en niet in een eigen container in de root, omdat V1 en V2 de getroffen inwoners en de schade van het basisjaar nodig hebben. Een zichtjaar neemt de dieptekaarten van het basisjaar over en legt ze op zijn eigen stand. De verdeling wordt dus op het basisjaar gekozen en in het zichtjaar aangehouden, zodat het verschil tussen de jaren alleen uit de bebouwing komt.

## De verdeelregels

| Regel | Wat hij doet |
|---|---|
| R0 | referentie: elke polder houdt het water dat hij in het tijdvenster niet kwijt kan |
| R1 | een aandeel diepste polders bergt het water van de andere |
| V1 | eerst de polders met de minste getroffen inwoners per m³ bergingscapaciteit |
| V2 | eerst de polders met de laagste schade per m³ bergingscapaciteit |
| V3 | elke polder vult tot dezelfde vulgraad van zijn bergingscapaciteit, voor zover die binnen het tijdvenster bereikbaar is |

In de code heten ze verdeelregels en niet varianten, omdat Variant in RSopen de toekomstvariant is, zoals BAU. Elke regel geeft twee dieptekaarten (`Kaartsoort`): de gewenste verdeling, als de regel helemaal zou lukken, en de verdeling na transport, met wat de boezem binnen het tijdvenster werkelijk kan verplaatsen. Dat gebeurt voor elke set van de boezem, dus het aantal dieptekaarten is het aantal sets maal tien. `BaseData/Water/Waterbom/Dieptekaart` nummert ze, in dezelfde volgorde in elk jaar.

## Afbakening

Het rekengebied bestaat uit de vlakken van de polderkaart waarvan het middelpunt in een van de dijkringen uit `ModelParameters/Waterbom/Dijkringen` ligt. Een vlak kan over de grens van zijn dijkring liggen en telt dan helemaal mee. Elke cel van 25 meter hoort bij het vlak waarin zijn middelpunt ligt, en elk vlak bij het waterschap waarin zijn middelpunt ligt; elk waterschap heeft in de Waterbom een boezem. Overlappen twee vlakken, dan bepaalt de leesvolgorde welk vlak een cel krijgt.

Het type vlak uit de polderkaart (kolom `TYPEAE`) bepaalt hoe het meerekent:

| Type vlak | Gemaal en eigen waterstand | Watert vrij af | Kan in R1 gereserveerd worden |
|---|---|---|---|
| polder | ja | nee | ja |
| gemengd gerioleerd | ja, zonder riool | nee | nee |
| zonder type | ja | nee | ja |
| fake | ja | nee | ja |
| hoge gronden | nee | ja | nee |

Een deelgebied wordt niet apart gerekend: het waterschap in `ModelParameters/Waterbom/Deelgebied` geeft de kolom `IsDeelgebied` in de uitvoer, zodat dat deel los na te lopen is.

De dieptes en effecten rekenen op een uitsnede van het raster van 25 meter om het rekengebied (`BaseData/Water/Waterbom/Uitsnede`), met dezelfde cellen en nummering als het landelijke raster. Buiten het rekengebied komt geen water, dus de rest van Nederland hoeft niet mee.

## Maaiveld en uitgangspeil

Het maaiveld per cel komt uit het AHN op 25 meter: het gemiddelde van het maaiveld op 0,5 meter uit de nieuwste inwinning op die plek (AHN4, AHN5 of AHN6), zonder de pixels onder BAG-panden. Een cel die helemaal onder panden ligt, krijgt het gemiddelde van zijn buren. Een cel zonder maaiveldpixel en zonder pand, zoals open water, blijft leeg. Het gemiddelde maaiveld van een polder is het gemiddelde over zijn cellen.

Het uitgangspeil is het peil waarop een polder bij het begin van de bui staat. Elke cel krijgt het streefpeil van het peilvak waarin hij ligt (`SourceData/Landbouw/SOMERS/Peilvakken`), zomer of winter volgens `ModelParameters/Waterbom/Systeem/Peil`, en het uitgangspeil van de polder is het gemiddelde over de cellen met een peil. Een polder waarvan geen enkele cel een peil heeft, krijgt zijn gemiddelde maaiveld min de gemiddelde drooglegging van de polders met een peil (`Drooglegging_Gemiddeld`, een testwaarde). Een polder heeft dus een peil, ook als hij uit meer peilvakken met verschillende peilen bestaat.

## Van volume naar waterstand en diepte

`Inundatie_T` vult een polder met een volume boven het uitgangspeil als een badkuip zonder kades binnen de polder: het water staat vlak en vult eerst de laagste delen. Elke cel heeft twee delen. Het waterdeel is het wateroppervlak van de cel in de BGT (`BaseData/Grondgebruik/BGT`), zoals sloten en plassen, en bergt vanaf het uitgangspeil: een peilstijging vult eerst de sloten. Het landdeel is de rest van de cel en bergt vanaf het maaiveld, maar niet lager dan het uitgangspeil. Een cel zonder maaiveld is helemaal water. De bodem van de polder bergt niets meer dan `Bodemberging`.

De delen van elke polder staan gesorteerd op hun bodem (`BaseData/Water/Waterbom/Gesorteerd`), met per deel het volume dat in de polder past tot die bodem. `Oppervlak(k)` is het oppervlak van alle delen tot en met deel k:

```
Volume(k) = Oppervlak(k) x Bodem(k) - som van het oppervlak x de bodem van deel 1 tot en met k
```

Bij een opgegeven volume is de waterstand exact: het laatste deel waarvan het volume tot zijn bodem binnen het opgegeven volume past, plus het restvolume verdeeld over het oppervlak van alle delen tot en met dat deel.

```
Waterstand = Bodem(k) + (Volume - Volume(k)) / Oppervlak(k)
Diepte(cel) = max(Waterstand - Bodem van het landdeel(cel), 0)
```

De diepte is die op het land van de cel en telt vanaf de bodem van het landdeel. Waar het maaiveld lager ligt dan het uitgangspeil, telt hij vanaf het uitgangspeil, zodat er op de kaart niet meer water staat dan er in de polder is. Een polder heeft één gemiddeld uitgangspeil; in zijn laagste delen is het peil van het eigen peilvak meestal lager, en daar is de diepte waarschijnlijk te klein.

Een cel zonder maaiveld krijgt diepte nul: daar staat geen inundatie op land. Twee controles laten de berekening falen: het volume dat uit de waterstand volgt, mag niet meer dan een promille afwijken van het opgegeven volume, en het water op de dieptekaart mag in geen polder meer dan een promille boven zijn volume uitkomen.

Daarnaast staat per polder een tabel van waterstand tegen volume en nat oppervlak in stappen van `TabelStap` (`BaseData/Water/Waterbom/Tabel`). Die is er om te lezen; het rekenen gebruikt de exacte weg hierboven.

## Gemaalcapaciteit

Elke polder heeft een eigen capaciteit waarmee hij op de boezem maalt, als afvoer in mm per dag over zijn oppervlak (`BaseData/Water/Waterbom/Gemalen`). Die komt waar mogelijk uit de openbare gemalenkaart van de waterschappen (Kunstwerken IMWA, via PDOK), met per gemaal een punt, zijn naam, zijn functie en zijn maximale capaciteit (`SourceData/Water/Polders/Gemaal`). De kaart noemt geen eenheid. De Waterbom leest m³ per minuut, want dan tellen de boezemgemalen van Rijnland op tot de afvoer die Rijnland zelf noemt.

Niet elk gemaal in de kaart maalt van een polder op de boezem. Een gemaal telt mee als aan deze voorwaarden is voldaan:

- zijn functie is afvoeren of af- en aanvoeren, of is niet ingevuld, want niet elk waterschap vult de functie in (`Classifications/Waterbom/GemaalFunctie`);
- zijn capaciteit is bekend en het staat in de legger niet als verwijderd;
- zijn naam wijst niet op een boezemgemaal, een inlaat of een gemaal van een peilvak (`Gemaal_GeenPoldergemaal`);
- het staat in een polder, hooguit `Gemaal_AfstandBinnen` van de rand, of buiten de polders, hooguit `Gemaal_AfstandBuiten` van de dichtstbijzijnde polder.

De laatste voorwaarde bepaalt ook bij welke polder het gemaal hoort. Een gemaal staat vaak in de kade, net buiten het vlak van de polderkaart; een gemaal ver binnen de polder verplaatst waarschijnlijk water binnen die polder.

```
Opgave(p)           = som van de capaciteit van de gemalen van p / Oppervlak(p)
Gemaalcapaciteit(p) = Opgave(p) tussen Gemaalcapaciteit_Min en Gemaalcapaciteit_Max, anders de testwaarde Gemaalcapaciteit
```

Onder de ondergrens ontbreekt er waarschijnlijk een gemaal in de kaart, en boven de bovengrens bemaalt een gemaal waarschijnlijk meer dan die polder. In beide gevallen, en als de kaart niets geeft, geldt de testwaarde `Gemaalcapaciteit`. De polderlaag in de uitvoer geeft per polder de capaciteit en of die uit de kaart komt.

## Waterbalans en R0

`Balans_T` rekent per polder en per boezem over het tijdvenster, een keer per set van de boezem (`ModelParameters/Waterbom/Systeem/BoezemSet`):

```
Neerslag(p)   = (Neerslag - Bodemberging) x Oppervlak(p)
Gemaal(p)     = Gemaalcapaciteit(p) x Tijdvenster x Oppervlak(p)
Aanbod(p)     = Neerslag(p) bij vrije afwatering, anders min(Neerslag(p), Gemaal(p))
Capaciteit(b) = AandeelAanvoer x (AanbodVrij(b) + AanbodGemalen(b))
Maalfactor(b) = min(max(Capaciteit(b) - AanbodVrij(b), 0) / AanbodGemalen(b), 1)
Afgevoerd(p)  = Neerslag(p) bij vrije afwatering, anders Aanbod(p) x Maalfactor(b)
Rest(p)       = Neerslag(p) - Afgevoerd(p)
```

Een gemaal pompt hooguit zijn capaciteit naar de boezem van zijn waterschap; een vrij afwaterend vlak levert alles. De boezem kan het aandeel `AandeelAanvoer` van wat de polders aanbieden naar buiten afvoeren of zelf bergen. Wat vrij afwatert gaat voor, en in de ruimte die overblijft pompen alle gemalen van dat waterschap naar rato minder: de maalstop. Met een aandeel van een is er geen maalstop. Het verschil tussen het aanbod en wat afgevoerd wordt, staat als `Maalstop` per polder in de balans en bepaalt later wat het transport kan verplaatsen.

`Rest` is het water dat na het tijdvenster in de polder staat. Via `Inundatie_T` geeft het de waterstand en de diepte van R0. De balans hangt niet van het jaar af, dus R0 is in het basisjaar en in elk zichtjaar gelijk. Een controle laat de berekening falen als de balans per boezem niet sluit tot op een tienduizendste.

## Bergingscapaciteit

De verdeelregels mogen een polder vullen tot een maximale waterstand (`BaseData/Water/Waterbom/VolledigeVulling`):

```
MaxWaterstand(p) = min(Maaiveld(p) + MaxWaterstandBovenMaaiveld, Uitgangspeil(p) + MaxPeilstijging)
```

De eerste grens hangt aan het gemiddelde maaiveld. In een polder met grote hoogteverschillen ligt dat ver boven het peil, en zou het water op de lage delen meters diep komen; de tweede grens houdt die polders tegen. Het volume van het uitgangspeil tot de maximale waterstand is de volledige vulling. Voor R1, V1 en V2 is de capaciteit van een polder de volledige vulling min het water dat er in R0 al staat; V3 rekent met de volledige vulling vanaf het uitgangspeil.

Een vlak doet mee in de verdeelregels als het als polder rekent en een maaiveld, een uitgangspeil en cellen op het raster heeft. De hoge gronden en de vlakken zonder een van die drie houden hun eigen water.

De dieptekaart bij volledige vulling krijgt in het basisjaar de effecten (zie Effecten). De getroffen inwoners en de schade daarvan per polder zijn de maat waarop V1 en V2 de polders rangschikken. Ze tellen alleen de cellen die nat worden, en niet alle inwoners of alle waarde in de polder, want woningen staan vaak op de hogere delen.

## De verdeling

`Verdeling_T` verdeelt per set van de boezem het water dat in R0 in de meedoende polders staat over het hele rekengebied, tot de capaciteit van elke polder. Wat nergens past, blijft in de polder waar het viel. Een polder bergt in een regel als hij in de gewenste verdeling meer krijgt dan in R0, en geeft af als hij minder krijgt. Als bergingsgebied telt hij pas als hij meer ontvangt dan een laag van `Berging_Ondergrens` over zijn oppervlak (`ModelParameters/Waterbom/Verdeling`). De reserveringslaag, het aantal polders in berging en de nieuwbouw in bergingsgebied tellen alleen die polders, zodat een regel die veel polders een paar millimeter laat bergen niet het halve rekengebied als bergingsgebied telt. Een controle laat de berekening falen als een regel meer of minder water verdeelt dan er in R0 staat.

De gewenste verdeling kijkt niet naar de boezems: hij kan water van het ene waterschap naar het andere sturen. Het transport gaat wel alleen binnen een boezem, dus een deel van het verschil tussen gewenst en verplaatst kan water zijn dat de andere boezem niet kan bereiken.

### R1

De kandidaten zijn de meedoende polders die volgens hun type gereserveerd kunnen worden, dus geen gemengd gerioleerd gebied en geen hoge gronden. R1 rangschikt ze op hun gemiddelde maaiveld, de diepste eerst, en reserveert ze tot het aandeel `R1_Aandeel` bereikt is, geteld naar aantal of naar oppervlak (`R1_Telwijze`). Het verplaatste volume is het kleinste van de capaciteit van de reservering en het water van de andere polders. De reservering ontvangt naar rato van de capaciteit, de andere polders geven naar rato van hun water af.

### V1 en V2

`Rangorde_T` rangschikt de polders op een score, de laagste eerst. V1 neemt de getroffen inwoners bij volledige vulling per m³ capaciteit, V2 de schade bij volledige vulling per m³ capaciteit. Inwoners staan in V1 voor de weerstand tegen verhuizen en zijn daar geen gemeten maat voor. Bij een gelijke score gaat het diepste gemiddelde maaiveld voor, en daarna het nummer van de polder.

De grens van de rangorde ligt bij de polder waar de capaciteit tot en met die polder en het water van de polders erna samen het meeste verplaatsen:

```
Verplaatsbaar(p) = min(CapaciteitTotEnMet(p), WaterNa(p))
```

De polders tot en met de grens vullen in volgorde tot hun capaciteit; de polders erna geven hun water af, naar rato als niet alles past. In dat geval houdt elke afgevende polder een dunne laag water. Een polder zonder capaciteit komt achteraan.

### V3

V3 zoekt een gemeenschappelijke vulgraad van de volledige vulling waarbij al het water past. Een polder krijgt daarbij hooguit wat bereikbaar is: zijn eigen water plus wat de inlaat in het tijdvenster aanvoert.

```
Gewenst(p) = min(Vulgraad x VolledigeVulling(p), Rest(p) + min(Capaciteit(p), Inlaat(p)))
```

De vulgraad volgt exact uit de punten waar de grens van de inlaat voor een polder gaat gelden. Een polder die in R0 boven de vulgraad staat, geeft water af.

## Transport via de boezem

De container `Transport` in `Verdeling_T` rekent uit hoeveel van de gewenste verdeling binnen het tijdvenster te verplaatsen is. Polders wisselen alleen water uit via de boezem van hun waterschap. Een polder die moet afgeven, kan hooguit pompen wat zijn gemaal in R0 door de maalstop niet kwijt kon. Een polder die moet bergen, kan opnemen wat zijn gemaal in R0 afvoerde en nu binnen houdt, plus wat de inlaat aanvoert.

```
Inlaat(p)      = Inlaatcapaciteit x Tijdvenster x Oppervlak(p)
KanAfgeven(p)  = min(Afgestaan(p), Maalstop(p))
KanOpnemen(p)  = min(Ontvangen(p), Afgevoerd(p) + Inlaat(p))
Verplaatst(b)  = min(som KanAfgeven, som KanOpnemen) over de polders van boezem b
```

Aan beide kanten wordt het verplaatste volume naar rato verdeeld, dus niet volgens de verdeelregel. Wat niet verplaatst kan worden, blijft bij de gever en staat als `NietVerplaatst` in de uitvoer, zodat geen water ongemerkt verdwijnt. De boezem ontvangt in elke regel hetzelfde als in R0. Een controle laat de berekening falen als de balans per regel en per boezem niet sluit tot op een tienduizendste.

Hieruit volgt dat zonder maalstop geen polder meer kwijt kan dan in R0, en dat dan geen regel iets verplaatst: de regels verschillen dan alleen in de gewenste verdeling. Herverdelen binnen het tijdvenster kan pas als de boezem de beperking is. De capaciteit van de boezem en van de verbindingen bepaalt dus wat de kaarten na transport laten zien.

De verbindingen zijn generiek: elke polder heeft een gemaal naar de boezem en een inlaat terug. De inlaat heeft voor elke polder dezelfde capaciteit per oppervlak (`Inlaatcapaciteit`, een testwaarde). Er zijn geen overlaten tussen polders en geen noodpompen. Er is geen optimalisatie van de gemaalinzet en geen tijdstap.

## Effecten

`Waterbom_T` legt elke dieptekaart op de stand van het jaar waarin hij staat. Per kaart, per polder en per boezem telt hij:

| Indicator | Definitie |
|---|---|
| nat oppervlak | het oppervlak van de cellen met een diepte van minstens `NatteCel_Ondergrens` |
| getroffen inwoners | de inwoners van de cellen waar het water, na aftrek van de bouwwijze, boven het vloerpeil komt (`ModelParameters/Piekbuiberging/VloerpeilBovenMaaiveld`) |
| blootgestelde waarde | het maximale schadebedrag van alles in de natte cellen, ongeacht de diepte |
| schade | het schadebedrag bij de diepte van de cel, voor wonen, bedrijven en overig |
| woningen boven de drempel | de woningen op de begane grond die water binnen krijgen |
| ruimtebeslag | het natte oppervlak naar het landgebruik van het jaar |
| nieuwbouw in bergingsgebied | de woningen en banen die er sinds het basisjaar bij zijn gekomen in de polders die in de gewenste verdeling als bergingsgebied tellen |

De schade komt uit `Templates/Indicatoren/SchadeBijDiepte_T`, hetzelfde sjabloon als de piekbuischade. Dat volgt de Standaardmethode 2017 Schade en Slachtoffers met de tabel voor het regionale watersysteem: 26 categorieën, elk met een maximaal bedrag en een schadefunctie naar diepte, lineair tussen hele centimeters, met de restschade bij waterrobuust bouwen. Bedrijven tellen alleen het vloeroppervlak op de begane grond. De tabel rekent geen bedrijfsuitval en geen indirecte schade. Blootgestelde waarde en schade staan apart, zodat te zien is hoeveel van wat er staat de diepte werkelijk raakt.

Voor de effecten is een cel van 25 meter helemaal nat of helemaal droog: de waterstand van de polder min de bodem van het landdeel geeft een diepte, en die geldt voor de hele cel, ook voor het deel dat in de BGT water is. Een cel telt als nat als die diepte minstens `NatteCel_Ondergrens` is (`ModelParameters/Waterbom/Verdeling`); het natte oppervlak en de blootgestelde waarde tellen alleen die cellen, zodat een laag van een paar millimeter geen nat oppervlak geeft. De getroffen inwoners tellen pas boven het vloerpeil.

## Uitvoer

`Generate` in `Waterbom_T` schrijft de uitvoer naar `%LocalDataProjDir%/Indicatoren/<casus>/`:

| Bestand | Wat erin staat |
|---|---|
| `Waterbom_Vergelijking_<jaar>_<gebied>.csv` | per dieptekaart het verplaatste en het niet verplaatste volume, het aantal polders dat als bergingsgebied telt, en de effecten in het basisjaar, het jaar en het verschil |
| `Waterbom_VergelijkingPerBoezem_<jaar>_<gebied>.csv` | de effecten per dieptekaart en boezem, in het basisjaar, het jaar en het verschil |
| `Waterbom_Ruimtebeslag_<jaar>_<gebied>.csv` | het natte oppervlak per dieptekaart en landgebruiksklasse, in het basisjaar, het jaar en het verschil |
| `Waterbom_Polders_<jaar>_<gebied>.gpkg` en `.parquet` | per dieptekaart en polder de rol (geeft water af, bergt water, ongewijzigd of doet niet mee), het volume in R0 en in de kaart, de bergingscapaciteit, de score en de plaats in de rangorde van de regel, de waterstand, de peilstijging, de gemaalcapaciteit en of die uit de gemalenkaart komt, en de effecten, met de geometrie. De score is in R1 het gemiddelde maaiveld, in V1 de getroffen inwoners en in V2 de schade per m³ bergingscapaciteit; R0 en V3 hebben geen score en geen rangorde |
| `Waterbom_Diepte_<set>_<regel>_<kaartsoort>_<gebied>.tif` | de diepte per cel van 25 meter, met tfw |
| `Waterbom_Reservering_<set>_<regel>_<gebied>.tif` | een voor de cellen van de polders die in de gewenste verdeling als bergingsgebied tellen, met tfw |
| `Waterbom_Testwaarden_Basisjaar_<gebied>.csv` | per testwaarde de waarde, het aantal vlakken dat ermee rekent en de bron |

Naast elk bestand staat een xml met de commit en de parameters van de Waterbom. De dieptekaarten, de reservering en de testwaarden hangen niet van het jaar af en worden via het basisjaar geschreven. De dieptekaarten hebben buiten het rekengebied NaN zonder nodata-tag; GDAL en QGIS lezen dat als leeg. De reserveringslaag ligt op het raster van RSopen en laat zich op het allocatieraster samenvatten; hoe hij als randvoorwaarde in de allocatie komt, valt buiten de Waterbom.

## Draaien

Een run gaat in drie processen. `Write_Invoer` schrijft wat de Waterbom uit het jaar leest (inwoners, woningen, banen, landgebruik en de blootstelling per schadecategorie) als tifs op de uitsnede weg, eerst voor het basisjaar en dan voor het zichtjaar, elk in een eigen proces. Daarna schrijft `Generate` per jaar de uitvoer, met de omgevingsvariabele `IndicatorenOntkoppeld` op TRUE, zodat hij die tifs terugleest in plaats van de landelijke ketens opnieuw te rekenen. Er is geen fingerprint op de teruggelezen invoer: na een nieuwe allocatie hoort `Write_Invoer` opnieuw. Zie ook [[Ontkoppelde bestanden|Ontkoppelde-bestanden]].

## Testwaarden

Een testwaarde is een parameter waarvan de property `Source` begint met "Testwaarde van Object Vision". De tabel `Testwaarde` in `WaterbomVerdeling` somt ze op, met de keuzes voor het peil en voor de namen van gemalen erbij, en `Write/Testwaarden` schrijft per regel de waarde, het aantal vlakken van het rekengebied dat ermee rekent en de bron weg. Zo zegt elke run hoeveel polders nog op een aanname rekenen.

| Testwaarde | Plek in `cfg/main` |
|---|---|
| `Neerslag`, `Duur`, `Tijdvenster`, `Bodemberging` | `ModelParameters/Waterbom.dms`, container `Gebeurtenis` |
| `Gemaalcapaciteit`, `Gemaalcapaciteit_Min`, `Gemaalcapaciteit_Max` | `ModelParameters/Waterbom.dms`, container `Systeem` |
| `Gemaal_AfstandBuiten`, `Gemaal_AfstandBinnen` | `ModelParameters/Waterbom.dms`, container `Systeem` |
| `Inlaatcapaciteit` | `ModelParameters/Waterbom.dms`, `Systeem/Inlaatcapaciteit` |
| `MaxWaterstandBovenMaaiveld`, `MaxPeilstijging` | `ModelParameters/Waterbom.dms`, container `Systeem` |
| `AandeelAanvoer` | `ModelParameters/Waterbom.dms`, `Systeem/BoezemSet/AandeelAanvoer` |
| `Drooglegging_Gemiddeld` | `BaseData/Water.dms`, `Waterbom/Uitgangspeil/Drooglegging_Gemiddeld` |
| `Berging_Ondergrens` | `ModelParameters/Waterbom.dms`, `Verdeling/Berging_Ondergrens` |
| `NatteCel_Ondergrens` | `ModelParameters/Waterbom.dms`, `Verdeling/NatteCel_Ondergrens` |

`Duur` staat alleen in de metadata; de balans rekent met `Tijdvenster`. Van de capaciteiten komt alleen die van het gemaal per polder uit een bron; een levering per polder of per boezem kan de Waterbom nog niet lezen. Een testwaarde vervangen is dus een andere waarde van de parameter op de plek in de tabel. Een lezer voor een levering hoort in `SourceData/Water`, met per polder een kolom die zegt of de waarde uit de levering, uit een openbare bron of uit de testwaarde komt.

## Beperkingen

- Een statische balans en geen hydrodynamica. Er zijn geen tijdstappen, geen stroming en geen verloop van de bui; de Waterbom rekent wat na het tijdvenster waar staat, en het gemaal pompt het hele tijdvenster op volle capaciteit.
- Een badkuip per polder zonder kades binnen de polder. Het water staat vlak over de hele polder en bereikt elke lage cel, ook achter een kade of weg.
- Een boezem per waterschap. De boezem is een bak zonder peil, met als enige grens het aandeel van de aanvoer dat hij aankan. Verbindingen tussen boezems, boezemkaden en het peil op de boezem zitten er niet in, en ook niet het water van het boezemland, dat rechtstreeks op de boezem afwatert.
- Geen getrapte bemaling. Elke polder loost rechtstreeks op de boezem van zijn waterschap, ook een polder die in werkelijkheid op een andere polder of op een tussenboezem loost.
- De inlaat kijkt niet naar het boezempeil. Een inlaat werkt onder vrij verval en kan een polder niet tot boven het boezempeil vullen; het transport houdt daar geen rekening mee.
- De gemaalcapaciteit uit de gemalenkaart is een benadering. Ontbreekt een gemaal in de kaart, dan is de capaciteit van die polder te laag, en een gemaal dat meer polders bemaalt, telt helemaal bij een polder.
- Stedelijk gebied zonder riool. Gemengd gerioleerd gebied rekent als een polder met een gemaal; berging en afvoer via het riool zitten er niet in.
- Geen bedrijfsuitval in de schade. De schadetabel voor het regionale watersysteem rekent alleen directe schade, dus de schade is een ondergrens.
- Een schadetabel voor doorbraken. De tabel uit paragraaf 4.3 van de Standaardmethode 2017 is gemaakt voor overstromingen vanuit het regionale watersysteem na een doorbraak van een regionale kering; voor regenwater dat in de polder blijft staan is hij een benadering.
- De gewenste verdeling stuurt water over de grens van een boezem, het transport niet.
- Binnen een boezem verdeelt het transport naar rato en niet volgens de verdeelregel.
- Een polder heeft een uitgangspeil en een gemiddeld maaiveld; peilvakken met verschillende peilen vallen samen.
- Voor de effecten is een cel van 25 meter helemaal nat of helemaal droog; het wateroppervlak uit de BGT telt alleen mee in de berging. Een cel zonder maaiveld in het AHN rekent als water.
- V1 en V2 rangschikken op het basisjaar en houden die rangorde in het zichtjaar.
