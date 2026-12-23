Terug naar [[Home]]

------

De toepassing Waterbom Centraal-Holland is een proof of concept op een vraag vanuit Deltares (#950): voor dezelfde extreme bui in Centraal-Holland vijf manieren vergelijken om wateroverlast tussen polders te verdelen, met de gevolgen voor inwoners, waarde en schade nu en in 2060, en een kaartlaag van bergingsgebieden die later als reservering in de allocatie kan dienen. Hoe de Waterbom rekent, staat op de methodepagina [[Waterbom]]; deze pagina geeft de instellingen, de testwaarden en de uitkomsten.

Instellingen en getallen op deze pagina zijn die van de run van 23 december 2026 met de rekenregels van commit `e91ac90e` van de tak `Waterbom`, casus `WLO_hoog_BAU`. Waar Deltares nog niet geleverd of besloten heeft, rekent de toepassing met testwaarden van Object Vision. De getallen laten zien wat de rekenketen doet en zijn geen uitspraak over de werkelijke verdeling.

## Rekengebied

Het rekengebied is dijkring 14 (`Dijkringen` op 14): de 467 vlakken van de polderkaart van Rijkswaterstaat (Waterstaatkundig Informatiesysteem, schaal 1:50.000, levering 4 december 2026) met hun middelpunt in die dijkring, samen 190.807 ha op het raster van 25 meter. Of de dijkringen 15 en 44 erbij horen, zoals in het Deltaprogramma, is gevraagd aan Deltares.

| Type vlak | Vlakken | Oppervlak (ha) |
|---|---|---|
| polder | 249 | 99.775 |
| zonder type | 106 | 24.901 |
| gemengd gerioleerd | 100 | 63.583 |
| fake | 8 | 1.781 |
| hoge gronden | 4 | 766 |

| Waterschap, en dus boezem | Vlakken | Oppervlak (ha) |
|---|---|---|
| Hoogheemraadschap van Rijnland | 221 | 81.289 |
| Waterschap Amstel, Gooi en Vecht | 50 | 33.557 |
| Hoogheemraadschap van Delfland | 111 | 33.149 |
| Hoogheemraadschap De Stichtse Rijnlanden | 46 | 23.047 |
| Hoogheemraadschap van Schieland en de Krimpenerwaard | 39 | 19.764 |

Het deelgebied voor de eerste toets is het Hoogheemraadschap van Schieland en de Krimpenerwaard (`Deelgebied`), met 39 vlakken en 19.764 ha. Het rekent mee in het hele rekengebied en is na te lopen met de kolom `IsDeelgebied` in de polderlaag.

Van de 467 vlakken doen er 461 mee in de verdeelregels. 2 vlakken hebben geen peilvak met een peil en krijgen hun uitgangspeil uit het maaiveld. In het rekengebied hebben 85.286 van de 3.052.906 cellen geen maaiveld in het AHN (2,8 procent); ze rekenen als water en hebben samen 4 inwoners. De cellen met een maaiveld hebben samen 17.462 ha wateroppervlak in de BGT, dat ook vanaf het uitgangspeil bergt. Samen is dat 11,9 procent van het rekengebied.

## Testwaarden

De parameters staan in `ModelParameters/Waterbom.dms`, tenzij de plek een ander bestand noemt. De kolom Vlakken is het aantal vlakken van het rekengebied dat met de waarde rekent, uit `Waterbom_Testwaarden_Basisjaar_Nederland.csv`.

| Testwaarde | Waarde | Vlakken | Plek | Vervangen door |
|---|---|---|---|---|
| `Neerslag` | 200 mm | 467 | `Gebeurtenis/Neerslag` | de keuze van de bui door Deltares |
| `Duur` | 48 uur | 467 | `Gebeurtenis/Duur` | de keuze van de bui; de balans rekent met het tijdvenster |
| `Tijdvenster` | 48 uur | 467 | `Gebeurtenis/Tijdvenster` | de keuze van Deltares |
| `Bodemberging` | 0 mm | 467 | `Gebeurtenis/Bodemberging` | de startcondities van Deltares |
| `Gemaalcapaciteit` | 14 mm per dag | 463 | `Systeem/Gemaalcapaciteit` | de levering van de gemaalcapaciteit per polder |
| `Inlaat` | gelijk aan de gemaalcapaciteit | 461 | `Templates/Waterbom/Verdeling_T.dms`, `Inlaat` | de levering van de verbindingen |
| `MaxWaterstandBovenMaaiveld` | 1 m | 461 | `Systeem/MaxWaterstandBovenMaaiveld` | een hydrologisch oordeel van Deltares |
| `MaxPeilstijging` | 3 m | 461 | `Systeem/MaxPeilstijging` | een hydrologisch oordeel van Deltares |
| `AandeelAanvoer` | Onbeperkt 1, Helft 0,5 | 467 | `Systeem/BoezemSet/AandeelAanvoer` | de levering van de afvoercapaciteit per boezem |
| `Drooglegging_Gemiddeld` | 1,04 m | 2 | `BaseData/Water.dms`, `Waterbom/Uitgangspeil` | een peil voor de polders zonder peilvak |
| `Berging_Ondergrens` | 100 mm | 461 | `Verdeling/Berging_Ondergrens` | een oordeel van Deltares over wanneer een polder een bergingsgebied is |
| `NatteCel_Ondergrens` | 10 mm | 467 | `Verdeling/NatteCel_Ondergrens` | een oordeel van Deltares over de waterdiepte vanaf waar een cel als nat telt |

De bui is de basisgebeurtenis van de bovenregionale stresstesten van 2025, volgens het kaartverhaal Grootschalige extreme regen van de Klimaateffectatlas: 200 mm in 48 uur, gelijk over het gebied, met een natte uitgangssituatie. De gemaalcapaciteit is dezelfde aanname als achter de waterdieptekaarten van de Klimaateffectatlas die RSopen leest, en ligt binnen de 12 tot 20 mm per dag die Deltares als orde van grootte noemt (#950). De boezem rekent met twee sets: Onbeperkt volgt de inschatting van Deltares dat de boezem niet beperkt zolang de boezemgemalen draaien, Helft laat zien wat een maalstop doet.

## Keuzes

| Parameter | Waarde | Wat het vastlegt |
|---|---|---|
| `Peil` | zomer | het zomerpeil als uitgangspeil, omdat de bui is afgeleid van die van juli 2021 |
| `R1_Aandeel` | 0,1 | de 10 procent diepste polders, de beleidsregel uit de vraag van Deltares (#950) |
| `R1_Telwijze` | aantal | het aandeel van R1 naar aantal polders; naar oppervlak kiest minder en diepere polders |
| toekomst | BAU, WLO hoog | de stand van 2060 met alleen wonen en werken; of dat de toekomstvariant is, is gevraagd aan Deltares |

## Uitkomsten

De bui brengt 381,6 miljoen m³ op het rekengebied (het rasteroppervlak maal 200 mm). Na 48 uur staat daarvan in R0 nog 326,9 miljoen m³ in de polders bij de boezem Onbeperkt en 354,2 miljoen m³ bij de boezem Helft.

Wat elke regel wil verplaatsen en wat binnen 48 uur via de boezem verplaatst wordt, in miljoen m³:

| Boezem | Regel | Gewenst | Verplaatst | Niet verplaatst | Polders als bergingsgebied |
|---|---|---|---|---|---|
| Onbeperkt | R1 | 226,5 | 0,0 | 226,5 | 36 |
| Onbeperkt | V1 | 275,1 | 0,0 | 275,1 | 109 |
| Onbeperkt | V2 | 274,8 | 0,0 | 274,8 | 99 |
| Onbeperkt | V3 | 11,3 | 0,0 | 11,3 | 0 |
| Helft | R1 | 223,3 | 8,7 | 214,6 | 36 |
| Helft | V1 | 293,5 | 12,4 | 281,1 | 117 |
| Helft | V2 | 291,2 | 12,6 | 278,6 | 104 |
| Helft | V3 | 12,1 | 7,5 | 4,6 | 0 |

Met de boezem Onbeperkt is er geen maalstop en verplaatst geen regel iets, zoals de methode verwacht. Met de boezem Helft komt van wat R1, V1 en V2 willen verplaatsen maar een klein deel binnen 48 uur aan. V3 wil weinig verplaatsen, waarschijnlijk omdat het water in R0 al ongeveer naar verhouding van de bergingscapaciteit over de polders verdeeld staat. Een polder telt als bergend als hij meer ontvangt dan een laag van `Berging_Ondergrens` (100 mm) over zijn oppervlak. Bij V3 ontvangen met de boezem Helft 158 polders water, met een laag van ten hoogste 28 mm, dus geen ervan telt.

De effecten bij de boezem Helft, met het nat oppervlak in ha (de cellen met minstens `NatteCel_Ondergrens`, 10 mm, water), de waarde en de schade in miljard euro, en de woningen die tot 2060 bijkomen in de polders die in de gewenste verdeling als bergend tellen:

| Dieptekaart | Nat (ha) | Inwoners 2023 | Inwoners 2060 | Waarde 2023 | Schade 2023 | Schade 2060 | Woningen erbij |
|---|---|---|---|---|---|---|---|
| R0 | 87.054 | 476.940 | 828.110 | 117,2 | 6,3 | 8,5 | 0 |
| R1 gewenst | 46.940 | 285.299 | 422.004 | 56,0 | 9,9 | 12,4 | 52.011 |
| V1 gewenst | 29.674 | 6.212 | 52.158 | 8,8 | 2,8 | 4,1 | 23.763 |
| V2 gewenst | 30.514 | 11.599 | 48.828 | 3,9 | 1,0 | 1,9 | 20.137 |
| V3 gewenst | 86.857 | 497.835 | 860.284 | 120,0 | 6,5 | 8,7 | 0 |
| R1 na transport | 86.964 | 458.267 | 803.626 | 114,0 | 6,2 | 8,4 | 52.011 |
| V1 na transport | 86.580 | 446.995 | 786.814 | 111,6 | 6,0 | 8,1 | 23.763 |
| V2 na transport | 86.791 | 446.450 | 784.717 | 111,4 | 6,0 | 8,0 | 20.137 |
| V3 na transport | 86.702 | 481.738 | 837.784 | 117,4 | 6,4 | 8,6 | 0 |

- Als de gewenste verdeling helemaal zou lukken, treffen V1 en V2 een fractie van de inwoners van R0, en geeft V2 de laagste schade. Na transport blijft daar weinig van over, omdat de boezem in 48 uur weinig verplaatst.
- R1 gewenst geeft meer schade dan R0 op minder nat oppervlak. In de 36 polders die bergen gaat de schade in 2023 van 0,70 miljard euro in R0 naar 9,29 miljard, in de andere polders van 5,63 naar 0,65 miljard. Hetzelfde water staat in die polders op minder oppervlak en dus dieper.
- V3 heeft geen polder boven de ondergrens en dus geen bergingsgebied: de reserveringslaag van V3 is leeg en er tellen geen woningen erbij.
- Met de boezem Onbeperkt past bij V1 niet al het water in de polders die bergen. De rest, 0,3 miljoen m³, blijft naar rato in de 351 afgevende polders staan (een peilstijging van 1,7 mm in de middelste polder). Waar die laag onder `NatteCel_Ondergrens` blijft, telt hij niet mee in het natte oppervlak en de blootgestelde waarde.

De dieptekaarten, de polderlaag en de reserveringslagen staan in `%LocalDataProjDir%/Indicatoren/WLO_hoog_BAU/`, met de bestandsnamen van de methodepagina.

## Leveringen van Deltares

Deltares levert volgens de offerte de verbindingen en capaciteitsregels, de bui en de startcondities (#950). Hoogte, landgebruik, inwoners en waarde hoeven niet geleverd te worden: de hoogte komt uit het AHN en de rest uit RSopen. De afgesproken formaten (#951):

| Levering | Vorm | Kolommen en eenheden |
|---|---|---|
| gemaalcapaciteit per polder | tabel (csv of xlsx) | het veld `idd` van het vlak in de polderkaart, of een punt in RD-coördinaten in de polder; capaciteit (m³/min) |
| boezems | tabel | naam, waterschap, afvoercapaciteit naar buiten (m³/min), bergend oppervlak (ha), toelaatbare peilstijging (m) |
| verbindingen | tabel | van en naar (polder of boezem), type (gemaal, inlaat, overlaat, noodpomp), richting (een of twee), capaciteit (m³/min), maalstop mogelijk (ja of nee), beschikbaar deel van het tijdvenster (0 tot 1) |
| waterbeelden als toets op R0 | GeoTIFF in RD New | waterdiepte in m bij de basisgebeurtenis van de bovenregionale stresstest |

Het veld `idd` is niet helemaal uniek (3.462 waarden op 3.464 vlakken in heel Nederland), dus een punt in de polder werkt ook als sleutel. Een lezer voor deze leveringen komt er bij de eerste levering.

## Vergelijking van R0 met de stresstest

R0 komt naast de waterbeelden van de bovenregionale stresstest te liggen: per polder het volume op het maaiveld uit de waterdieptekaart van de stresstest tegenover het volume uit de balans. Dat is een toets op de orde van grootte en geen ijking, want de waterbeelden komen per waterschap uit een ander model. De vergelijking wacht op de levering van de waterbeelden.

## Open vragen aan Deltares

1. Is BAU met alleen wonen en werken tot 2060 de toekomstvariant, of moet het een andere variant zijn of moeten er meer sectoren mee?
2. Is Centraal-Holland hier dijkring 14, of horen de dijkringen 15 en 44 erbij, zoals in het Deltaprogramma?
3. De levering van de afvoercapaciteit per boezem en van de verbindingen, die bepalen wat de regels na transport laten zien.
4. De levering van de waterbeelden van de stresstest voor de regio's die Centraal-Holland dekken.
5. Mag de gewenste verdeling water van de boezem van het ene waterschap naar die van een ander sturen, of moet ook de gewenste verdeling binnen de boezem blijven?
6. Zijn de maximale waterstand van 1 m boven het gemiddelde maaiveld en ten hoogste 3 m boven het uitgangspeil verdedigbaar als grens voor een bergingspolder?
