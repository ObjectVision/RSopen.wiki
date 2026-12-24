Terug naar [[Home]]

------

De toepassing Waterbom Centraal-Holland is een proof of concept op een vraag vanuit Deltares (#950): voor dezelfde extreme bui in Centraal-Holland vijf manieren vergelijken om wateroverlast tussen polders te verdelen, met de gevolgen voor inwoners, waarde en schade nu en in 2060, en een kaartlaag van bergingsgebieden die later als reservering in de allocatie kan dienen. Hoe de Waterbom rekent, staat op de methodepagina [[Waterbom]]; deze pagina geeft de instellingen, de testwaarden en de uitkomsten.

Instellingen en getallen op deze pagina zijn die van de run van 24 december 2026 met de rekenregels van commit `97078c65` van de tak `Waterbom`, casus `WLO_hoog_BAU`. Waar Deltares nog niet geleverd of besloten heeft, rekent de toepassing met openbare gegevens van de waterschappen of met testwaarden van Object Vision. De getallen laten zien wat de rekenketen doet en zijn geen uitspraak over de werkelijke verdeling.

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

## Gemaalcapaciteit

De gemaalcapaciteit komt per polder uit de gemalenkaart van de waterschappen (Kunstwerken IMWA, via PDOK opgehaald op 24 december 2026, CC BY-SA 4.0). Een polder waarvoor de kaart geen bruikbare opgave heeft, rekent met de testwaarde van 14,4 mm per dag. Bij 83 van die polders staat er wel een opgave in de kaart, maar ligt hij buiten de grenzen van 7 en 45 mm per dag.

| Waterschap | Polders met een gemaal | Met een bruikbare opgave | Aandeel van het oppervlak | Gemiddelde van alle polders (mm per dag) |
|---|---|---|---|---|
| Hoogheemraadschap van Rijnland | 220 | 91 | 63 procent | 16,3 |
| Waterschap Amstel, Gooi en Vecht | 50 | 2 | 7 procent | 14,1 |
| Hoogheemraadschap van Delfland | 108 | 39 | 51 procent | 20,0 |
| Hoogheemraadschap De Stichtse Rijnlanden | 46 | 15 | 46 procent | 17,0 |
| Hoogheemraadschap van Schieland en de Krimpenerwaard | 39 | 15 | 68 procent | 17,8 |
| Samen | 463 | 162 | 49 procent | 16,8 |

Het is een benadering. Voor Rijnland en Delfland ligt de capaciteit iets boven de opgave van de waterschappen zelf: het model telt 153 en 75 m³ per seconde voor de polders in dijkring 14, terwijl Rijnland ongeveer 146 m³ per seconde noemt voor al zijn polders (Nota bemalingsbeleid, 2020) en Delfland 72 m³ per seconde voor de poldergemalen die op de boezem lozen (Watersysteemanalyse boezem, 2018). In de Haarlemmermeer ontbreekt gemaal Koning Willem I in de kaart, dus daar is de capaciteit waarschijnlijk te laag. Bij Amstel, Gooi en Vecht ontbreekt de opgave bijna overal. De kolom `GemaalcapaciteitUitBron` in de polderlaag zegt per polder waar de capaciteit vandaan komt.

## Testwaarden

De parameters staan in `ModelParameters/Waterbom.dms`, tenzij de plek een ander bestand noemt. De kolom Vlakken is het aantal vlakken van het rekengebied dat met de waarde rekent, uit `Waterbom_Testwaarden_Basisjaar_Nederland.csv`.

| Testwaarde | Waarde | Vlakken | Plek | Vervangen door |
|---|---|---|---|---|
| `Neerslag` | 200 mm | 467 | `Gebeurtenis/Neerslag` | de keuze van de bui door Deltares |
| `Duur` | 48 uur | 467 | `Gebeurtenis/Duur` | de keuze van de bui; de balans rekent met het tijdvenster |
| `Tijdvenster` | 48 uur | 467 | `Gebeurtenis/Tijdvenster` | de keuze van Deltares |
| `Bodemberging` | 0 mm | 467 | `Gebeurtenis/Bodemberging` | de startcondities van Deltares |
| `Gemaalcapaciteit` | 14,4 mm per dag | 301 | `Systeem/Gemaalcapaciteit` | de levering van de capaciteit voor de polders zonder bruikbare opgave in de gemalenkaart |
| `Gemaalcapaciteit_Min`, `Gemaalcapaciteit_Max` | 7 en 45 mm per dag | 463 | `Systeem/Gemaalcapaciteit_Min` en `Systeem/Gemaalcapaciteit_Max` | een controle van de opgaven door Deltares of de waterschappen |
| `Gemaal_AfstandBuiten`, `Gemaal_AfstandBinnen` | 30 en 250 m | 463 | `Systeem/Gemaal_AfstandBuiten` en `Systeem/Gemaal_AfstandBinnen` | een koppeling van gemaal aan polder door de waterschappen |
| `Inlaatcapaciteit` | 14 mm per dag | 461 | `Systeem/Inlaatcapaciteit` | de levering van de verbindingen |
| `MaxWaterstandBovenMaaiveld` | 1 m | 461 | `Systeem/MaxWaterstandBovenMaaiveld` | een hydrologisch oordeel van Deltares |
| `MaxPeilstijging` | 3 m | 461 | `Systeem/MaxPeilstijging` | een hydrologisch oordeel van Deltares |
| `AandeelAanvoer` | Onbeperkt 1, Helft 0,5 | 467 | `Systeem/BoezemSet/AandeelAanvoer` | de afvoercapaciteit en de berging per boezem, als het boezemland meetelt |
| `Drooglegging_Gemiddeld` | 1,04 m | 2 | `BaseData/Water.dms`, `Waterbom/Uitgangspeil` | een peil voor de polders zonder peilvak |
| `Berging_Ondergrens` | 100 mm | 461 | `Verdeling/Berging_Ondergrens` | een oordeel van Deltares over wanneer een polder een bergingsgebied is |
| `NatteCel_Ondergrens` | 10 mm | 467 | `Verdeling/NatteCel_Ondergrens` | een oordeel van Deltares over de waterdiepte vanaf waar een cel als nat telt |

De bui is de basisgebeurtenis van de bovenregionale stresstesten van 2025, volgens het kaartverhaal Grootschalige extreme regen van de Klimaateffectatlas: 200 mm in 48 uur, gelijk over het gebied, met een natte uitgangssituatie. `Gemaalcapaciteit` is de norm van Rijnland voor onbebouwd agrarisch gebied, 10 m³ per minuut per 100 ha, en ligt binnen de 12 tot 20 mm per dag die Deltares als orde van grootte noemt (#950). Ook de 78 gemengd gerioleerde vlakken zonder bruikbare opgave rekenen ermee, terwijl Rijnland voor bebouwd gebied 15 m³ aanhoudt. `Inlaatcapaciteit` heeft dezelfde orde van grootte. De boezem rekent met twee sets: Onbeperkt volgt de inschatting van Deltares dat de boezem niet beperkt zolang de boezemgemalen draaien, Helft laat zien wat een maalstop doet. Helft is een instelling en geen schatting van de echte boezem. Of de boezem bij deze bui beperkt, hangt af van het boezemland, dat ook op de boezem afwatert en niet in het model zit. De poldergemalen in het model leveren samen 153 m³ per seconde in Rijnland en 75 in Delfland, en de boezemgemalen voeren 199 en 110 m³ per seconde af. Zonder boezemland neemt de boezem daar volgens die openbare cijfers alles aan wat de polders pompen; met boezemland mogelijk niet. Delfland schrijft dat zijn boezemgemalen ongeveer even groot zijn als de afvoer van alle polders (60 procent) en het boezemland (40 procent) samen (boezemvisie, 2016).

## Keuzes

| Parameter | Waarde | Wat het vastlegt |
|---|---|---|
| `Peil` | zomer | het zomerpeil als uitgangspeil, omdat de bui is afgeleid van die van juli 2021 |
| `Gemaal_GeenPoldergemaal` | 13 naamdelen | welke gemalen op naam afvallen, omdat ze niet van een polder op de boezem malen: boezemgemalen, inlaten en gemalen van een peilvak |
| `R1_Aandeel` | 0,1 | de 10 procent diepste polders, de beleidsregel uit de vraag van Deltares (#950) |
| `R1_Telwijze` | aantal | het aandeel van R1 naar aantal polders; naar oppervlak kiest minder en diepere polders |
| toekomst | BAU, WLO hoog | de stand van 2060 met alleen wonen en werken; of dat de toekomstvariant is, is gevraagd aan Deltares |

## Uitkomsten

De bui brengt 381,6 miljoen m³ op het rekengebied (het rasteroppervlak maal 200 mm). Na 48 uur staat daarvan in R0 nog 316,3 miljoen m³ in de polders bij de boezem Onbeperkt en 348,9 miljoen m³ bij de boezem Helft.

Wat elke regel wil verplaatsen en wat binnen 48 uur via de boezem verplaatst wordt, in miljoen m³:

| Boezem | Regel | Gewenst | Verplaatst | Niet verplaatst | Polders als bergingsgebied |
|---|---|---|---|---|---|
| Onbeperkt | R1 | 227,7 | 0,0 | 227,7 | 36 |
| Onbeperkt | V1 | 267,8 | 0,0 | 267,8 | 105 |
| Onbeperkt | V2 | 267,3 | 0,0 | 267,3 | 96 |
| Onbeperkt | V3 | 13,4 | 0,0 | 13,4 | 0 |
| Helft | R1 | 223,9 | 9,4 | 214,5 | 36 |
| Helft | V1 | 289,8 | 13,3 | 276,5 | 116 |
| Helft | V2 | 286,7 | 13,2 | 273,5 | 103 |
| Helft | V3 | 12,4 | 8,1 | 4,4 | 0 |

Met de boezem Onbeperkt is er geen maalstop en verplaatst geen regel iets, zoals de methode verwacht. Met de boezem Helft komt van wat R1, V1 en V2 willen verplaatsen maar 4,2 tot 4,6 procent binnen 48 uur aan. In de meeste boezems beperkt wat de gekozen polders in 48 uur kunnen opnemen, en dat hangt aan `Inlaatcapaciteit`, een testwaarde. Zonder grens aan de inlaat zou er 25,0, 27,2 en 27,1 miljoen m³ aankomen (R1, V1, V2), 9 tot 11 procent van wat de regels willen verplaatsen. Dan beperken de gemalen van de gevende polders: alle polders samen kunnen in 48 uur hooguit 32,7 miljoen m³ extra lozen. De grens van het waterschap doet voor de gewenste verdeling veel: 82, 51 en 60 miljoen m³ zou naar een ander waterschap moeten. Voor wat er in 48 uur aankomt doet hij weinig: zonder die grens zou het 10,0, 14,2 en 14,7 miljoen m³ zijn. Een inlaat werkt onder vrij verval en kan een polder niet tot boven het boezempeil vullen. In de gewenste verdeling van V1 gaat in Rijnland en Delfland ongeveer 55 van de 172 miljoen m³ naar polders waar de waterstand boven het boezempeil uitkomt (zomerpeil van Rijnland NAP −0,61 m, streefpeil van Delfland NAP −0,43 m); na transport is dat 0,5 van de 8,4 miljoen m³, en bij V3 1,6 van de 5,8. V3 wil weinig verplaatsen, waarschijnlijk omdat het water in R0 al ongeveer naar verhouding van de bergingscapaciteit over de polders verdeeld staat. Een polder telt als bergend als hij meer ontvangt dan een laag van `Berging_Ondergrens` (100 mm) over zijn oppervlak. Bij V3 ontvangen met de boezem Helft 173 polders water, met een laag van ten hoogste 28 mm. Meer voert de inlaat in 48 uur niet aan, dus met deze testwaarden kan V3 geen bergingsgebied hebben.

De effecten bij de boezem Helft, met het nat oppervlak in ha (de cellen met minstens `NatteCel_Ondergrens`, 10 mm, water), de waarde en de schade in miljard euro, en de woningen die tot 2060 bijkomen in de polders die in de gewenste verdeling als bergend tellen:

| Dieptekaart | Nat (ha) | Inwoners 2023 | Inwoners 2060 | Waarde 2023 | Schade 2023 | Schade 2060 | Woningen erbij |
|---|---|---|---|---|---|---|---|
| R0 | 86.199 | 463.839 | 808.156 | 114,9 | 6,2 | 8,3 | 0 |
| R1 gewenst | 45.282 | 281.627 | 412.251 | 54,9 | 9,9 | 12,3 | 52.011 |
| V1 gewenst | 29.370 | 6.044 | 51.994 | 7,6 | 2,4 | 3,6 | 23.760 |
| V2 gewenst | 30.059 | 11.008 | 48.104 | 3,7 | 1,0 | 1,9 | 19.986 |
| V3 gewenst | 86.000 | 485.746 | 842.143 | 117,6 | 6,3 | 8,4 | 0 |
| R1 na transport | 86.063 | 444.926 | 782.743 | 111,4 | 6,1 | 8,2 | 52.011 |
| V1 na transport | 85.654 | 433.318 | 765.562 | 109,0 | 5,9 | 7,9 | 23.760 |
| V2 na transport | 85.823 | 433.107 | 763.349 | 108,8 | 5,8 | 7,8 | 19.986 |
| V3 na transport | 85.883 | 472.135 | 821.758 | 115,3 | 6,2 | 8,3 | 0 |

- Als de gewenste verdeling helemaal zou lukken, treffen V1 en V2 een fractie van de inwoners van R0, en geeft V2 de laagste schade. Na transport blijft daar weinig van over, omdat de boezem in 48 uur weinig verplaatst.
- R1 gewenst geeft meer schade dan R0 op minder nat oppervlak. Per saldo zit vrijwel alle extra schade in de polder rond Rotterdam-Alexander (in 2023 van 0,32 miljard euro in R0 naar 3,95 miljard in R1 gewenst). In de 35 andere polders die bergen komt er 5,0 miljard euro bij, maar in de polders die niet bergen gaat er 4,9 miljard euro af. Hetzelfde water staat in de bergende polders op minder oppervlak en dus dieper.
- V3 heeft geen polder boven de ondergrens en dus geen bergingsgebied: de reserveringslaag van V3 is leeg en er tellen geen woningen erbij.
- In 2060 treft R0 74 procent meer inwoners dan in 2023, terwijl het aantal inwoners van het rekengebied met 33 procent groeit. Van de inwoners van 2023 is 13 procent getroffen, van de inwoners die erbij komen 29 procent. De nieuwbouw rekent op het huidige maaiveld; hoeveel ophogen scheelt, is niet gemeten.

De dieptekaarten, de polderlaag en de reserveringslagen staan in `%LocalDataProjDir%/Indicatoren/WLO_hoog_BAU/`, met de bestandsnamen van de methodepagina.

### Een tijdvenster van 96 uur

Een tweede run op dezelfde commit rekent met `Tijdvenster` op 96 uur; alle andere waarden zijn gelijk. De bui blijft 200 mm in 48 uur, maar de gemalen en de inlaten lopen twee keer zo lang. Omdat er geen tijdstappen zijn, is dit een tweede balans over een langer venster en geen vervolg op de stand na 48 uur. Bij de boezem Helft staat er in R0 dan nog 317,1 miljoen m³ in de polders, en komt van wat R1, V1 en V2 willen verplaatsen 8,3 tot 9,5 procent aan. Het verplaatste volume in miljoen m³ en de schade in miljard euro:

| Dieptekaart | Verplaatst 48 uur | Verplaatst 96 uur | Inwoners 2023, 48 uur | Inwoners 2023, 96 uur | Schade 2023, 48 uur | Schade 2023, 96 uur |
|---|---|---|---|---|---|---|
| R0 | geen | geen | 463.839 | 392.452 | 6,2 | 5,2 |
| R1 na transport | 9,4 van 223,9 | 18,8 van 227,6 | 444.926 | 361.076 | 6,1 | 5,2 |
| V1 na transport | 13,3 van 289,8 | 25,4 van 268,4 | 433.318 | 343.042 | 5,9 | 4,7 |
| V2 na transport | 13,2 van 286,7 | 23,5 van 268,0 | 433.107 | 345.256 | 5,8 | 4,7 |
| V3 na transport | 8,1 van 12,4 | 11,3 van 15,3 | 472.135 | 403.812 | 6,2 | 5,3 |

## Leveringen van Deltares

Deltares levert volgens de offerte de verbindingen en capaciteitsregels, de bui en de startcondities (#950). Hoogte, landgebruik, inwoners en waarde hoeven niet geleverd te worden: de hoogte komt uit het AHN en de rest uit RSopen. De afgesproken formaten (#951):

| Levering | Vorm | Kolommen en eenheden |
|---|---|---|
| gemaalcapaciteit per polder, als controle op en aanvulling van de gemalenkaart | tabel (csv of xlsx) | het veld `idd` van het vlak in de polderkaart, of een punt in RD-coördinaten in de polder; capaciteit (m³/min) |
| boezems | tabel | naam, waterschap, afvoercapaciteit naar buiten (m³/min), bergend oppervlak (ha), toelaatbare peilstijging (m) |
| verbindingen | tabel | van en naar (polder of boezem), type (gemaal, inlaat, overlaat, noodpomp), richting (een of twee), capaciteit (m³/min), maalstop mogelijk (ja of nee), beschikbaar deel van het tijdvenster (0 tot 1) |
| waterbeelden als toets op R0 | GeoTIFF in RD New | waterdiepte in m bij de basisgebeurtenis van de bovenregionale stresstest |

Het veld `idd` is niet helemaal uniek (3.462 waarden op 3.464 vlakken in heel Nederland), dus een punt in de polder werkt ook als sleutel. Een lezer voor deze leveringen komt er bij de eerste levering.

## Vergelijking van R0 met de stresstest

R0 komt naast de waterbeelden van de bovenregionale stresstest te liggen: per polder het volume op het maaiveld uit de waterdieptekaart van de stresstest tegenover het volume uit de balans. Dat is een toets op de orde van grootte en geen ijking, want de waterbeelden komen per waterschap uit een ander model. De vergelijking wacht op de levering van de waterbeelden.

## Open vragen aan Deltares

1. Is BAU met alleen wonen en werken tot 2060 de toekomstvariant, of moet het een andere variant zijn of moeten er meer sectoren mee?
2. Is de bui van 200 mm in 48 uur de gebeurtenis die Deltares wil laten zien, en is een tijdvenster van 48 uur daarbij de goede keuze?
3. Is Centraal-Holland hier dijkring 14, of horen de dijkringen 15 en 44 erbij, zoals in het Deltaprogramma?
4. Kan Deltares de gemaalcapaciteit uit de gemalenkaart controleren en aanvullen?
5. Telt bij de boezem het boezemland mee, en kan Deltares de verbindingen leveren? Die bepalen samen wat de regels na transport laten zien. De afvoercapaciteit van de boezemgemalen is openbaar voor Rijnland (199 m³ per seconde, presentatie Slim Malen, 31 oktober 2023) en Delfland (110 m³ per seconde, boezemvisie, 22 februari 2016). Zonder boezemland neemt de boezem daar alles aan wat de polders pompen en is er bij deze bui geen maalstop; met boezemland mogelijk wel. Telt het mee, dan zijn de afvoer en de berging per boezem nodig om de set Helft te vervangen. Voor Schieland geeft de gemalenkaart de gemalen Schilthuis en Abraham Kroes, samen 36,7 m³ per seconde. Abraham Kroes (14,2 m³ per seconde) verenigt volgens Wikipedia polder- en boezembemaling in één complex, dus de vraag is of dat getal de boezem goed weergeeft. Voor Amstel, Gooi en Vecht en De Stichtse Rijnlanden is de afvoer nog niet gevonden, en de berging ontbreekt voor alle vijf.
6. De levering van de waterbeelden van de stresstest voor de regio's die Centraal-Holland dekken.
7. Mag de gewenste verdeling water van de boezem van het ene waterschap naar die van een ander sturen, of moet ook de gewenste verdeling binnen de boezem blijven?
8. Zijn de maximale waterstand van 1 m boven het gemiddelde maaiveld en ten hoogste 3 m boven het uitgangspeil verdedigbaar als grens voor een bergingspolder?
9. Mag R1 ook bebouwde polders reserveren, of moeten die buiten de keuze van de 10 procent diepste polders blijven?
