Deze pagina zet de belangrijkste veranderingen in de RuimteScanner op een rij, voor wie het model kent zoals het was bij de oplevering voor de Herijking Klimaatrisico's (tag `oplevering_HerijkingKlimaatRisicos_20260309`, 9 maart 2026). De rest van de wiki beschrijft hoe het model nu werkt; deze pagina zegt wat er veranderd is en wat dat doet met de uitkomsten, met bij elk punt het issue waar de afweging en de metingen staan. De methode staat op de pagina's waarnaar elk thema verwijst.

Het overzicht gaat over de tak `main`. Het werk dat eerst op de projecttak NL2120 is gedaan, is daar in oktober en november in opgenomen; wat alleen bij de varianten van NL2120 hoort, staat hier niet. Een getal over een effect komt uit een meting in het genoemde issue en hoort bij de casus en het zichtjaar die erbij staan; het is een voorbeeld en geen eigenschap van het model. Nieuwe veranderingen komen maandelijks bovenaan deze pagina.

## December 2026

Dit deel beslaat de stand van `main` op 2 december 2026 (commit `88ec1756`) tegenover die van 21 november (commit `48ea1924`): 135 commits en 38 issues. Daarbij komen de omzetting naar meergezins en de kavel van het dorpse vrijstaande pakket uit #928, die later die dag op `main` kwamen (commit `8bcb19b4`). Sinds deze periode krijgt een versie op `main` een tag met jaar en maand; de eerste is `v2026.11` (#900).

### 1. De kern

- Werken alloceert nu net als wonen eerst per stadregio, dan per pendelregio en dan per provincie. Een stadregio die meer banen krijgt dan haar claim, verrekent dat overschot met de restclaim van haar pendelregio (#907, #910).
- Werken kent zes nieuwe subsectoren, en de banen in bestaande werkcellen volgen een vaste regel voor verlies en opvang in plaats van groeifactoren per subsector. Verzorgende banen volgen de woningen die het model bouwt (#926, #911, #913).
- Wonen heeft een groeiplafond per kern naar de grootte van de kern, zodat de overloop uit de steden niet meer in grote wijken bij een paar kleine kernen landt (#929).
- De verharding komt per BGT-klasse uit de BGT zelf, en ligt daardoor ongeveer een vijfde lager (#884).
- Werken en verblijfsrecreatie lezen een grondprijs per cel uit de NVM-verkopen van 2023, en de hedonische prijsfunctie van wonen is opnieuw geschat (#671).
- De piekbuien hebben nieuwe dieptekaarten, met de schade, de weguitval en de woningen boven de drempel, zonder en met maatregelen (#875, #873, #867).
- Stedelijk groen is als sector gebouwd, maar staat op `main` uit (#480, #906, #925).

### 2. Wat je anders moet doen

Software en scripts

- De runscripts rekenen standaard met GeoDMS 20.30.0.m. De configuratie eist nog steeds minstens 20.24.
- De preflight stopt als een allocatieregio over de grens van het studiegebied loopt. Voor waterbergingsregio's waarschuwt hij alleen, via `ModelParameters/Advanced/Preflight_GrensAlleenWaarschuwing` (#909).
- `RunAllocatie.ps1` stopt als `-LocalData` niet de map is die GeoDMS gebruikt (#911).

Ontkoppelde bestanden en brondata

- De claimbestanden per allocatieregio dragen een controlesom van de toewijzing aan de regio's, en `RunAllocatie.ps1` toetst die. Na deze periode moeten de TIGRIS-claims voor wonen en werken opnieuw gemaakt worden met `WriteBasedata/Generate_Run3`, omdat de indeling en de werksectoren veranderd zijn (#585, #392).
- Nieuw op de share: de coefficienten van werken (`Werken_coeff_date` is `20261130b_werksectoren`), de LISA-trend per gemeente (`v3`), de logistieke aanvulling op de BAG (`v3`, #889), de grondprijs (`Grondprijs_file_date`, #671), de NVM-ronde van 30 november (`NVM_filedate`), de piekbuikaarten in `Omgeving/Water/WaterdiepteBijHevigeNeerslag_v20260810` (#875), de Copernicus-verharding van 2024 (#884), de bomenkaart van het RIVM voor stedelijk groen (#480), de saneringsset van de windturbines van 2024 (#902) en in de privédata de bevolking per cel (`segs.dbf` per scenario, #924).
- De BGT-kaarten voor groen, water, bruin en verhard, de grondprijskaarten en de afstand tot Natura 2000 krijgen een nieuwe fingerprint en worden opnieuw gemaakt (#884, #671).

Namen en instellingen

- De werksubsectoren heten `Industrie_energie`, `Bouw_installatie`, `Logistiek_vervoer`, `Detailhandel_consumentendiensten`, `Zak_dienstverlening` en `Overheid_kw_diensten`. De rijen en parameters die naar nijverheid en logistiek heetten, zoals de milieuzones en buffers, heten naar de nieuwe subsectoren, en de verdeelsleutel `AllesNaarNijverheid` heet `AllesNaarIndustrieEnBouw`. Een projecttak zet de rijen van zijn eigen varianten in `VariantK.dms` met de hand om.
- In `VariantK.dms` zijn `DienstverleningVolgtRapporttrend`, `Groeifactor_WanneerToepassen` en de rijen `GroeiFootprintPerBaan_*` vervallen; nieuw zijn `VerliesWerkdichtheid_<subsector>` voor elk van de zes subsectoren en `OpvangWerkdichtheid` (#926). Voor stedelijk groen zijn er nieuwe rijen, waaronder `StedelijkGroenClaimWijze`, die in BAU op `Geen` staat (#480, #925).
- Nieuwe parameters met hun stand op `main`: `ModelParameters/Wonen/Groeiplafond` (factor 4, nieuwbouw buiten een plan binnen 1 km van een woonkern, #929), `ModelParameters/Wonen/EengezinsOmzetting/AandeelMeergezinsMax` (0,90, #928), `ModelParameters/Wonen/OverloopFactorStadregio` (leeg, dus uit, #904), `ModelParameters/Werken/DichtheidFactor_Bedrijfsterreinen` (1,00, #907), `Groeifactor/JaarVerliesNul` (2040, #926), `ClaimBasisjaar/VerdelingVerzorgend` (`Woningen`, #913) en de container `ModelParameters/PendelregioIndeling` (#392). `batch/Pendelregio_maken.py` is weg.
- Stedelijk groen alloceer je door de regel `StedelijkGroen` in `ModelParameters/SectorAllocRegioTabel` uit het commentaar te halen (#480).
- In de piekbuiberging heten de items naar de bui (70 mm in een uur en 155 mm in twee uur) in plaats van T100 en T1000, en `Kans_ref` heet `Bui_ref`. De kolommen met opgave en aanbod in m3 zijn uit de tabellen; er zijn kolommen voor de diepteverlaging en de woningen en bedrijfsvloer boven de drempel voor in de plaats gekomen (#875).

### 3. Allocatie en wonen

Methode: [[Uitwerking wonen|Uitwerking-wonen]], [[Herontwikkelingskans]], [[Allocatie procedure in formules|Allocatie-procedure-in-formules]].

- Een kern krijgt per zichtjaar hooguit vier keer de groei die de snelst groeiende vijf procent van de kernen van zijn grootteklasse in de BAG van 2016–2025 haalde, naar rato van de lengte van de zichtjaarstap. Nieuwbouw in een hard of zacht plan wordt niet afgesneden maar telt mee, en buiten een plan landt nieuwbouw niet verder dan een kilometer van een BRT-woonkern. De factor 4 is zo gekozen dat Noord-Holland in een proefrun tot 2060 (variant WBS) evenveel woningen bouwt als zonder plafond; het issue staat nog open (#929).
- De indeling in pendelregio's en stadregio's wordt in GeoDMS afgeleid. Dat geeft 95 stadregio's in plaats van 88; Haarlem heeft een eigen pendelregio en de Haarlemmermeer hoort bij Amsterdam (#392).
- De omzetting van eengezins naar meergezins en de regel voor schaarse grond kijken ook naar het laatste zichtjaar, waar ze dat eerst oversloegen (#918).
- De omzetting van eengezins naar meergezins mag in een regio waar de grond op is doorgaan tot een aandeel meergezins in de groei van 0,90, het aandeel in de nieuwbouw van de stadregio Amsterdam, ook als de eigen nieuwbouw minder meergezins had. Een pendelregio of provincie zet minstens om wat de stadregio's erin samen omzetten, zodat de meergezins die een stad niet kwijt kan niet als eengezins bij de dorpen terugkomt (#928).
- DorpsLandLaagEGVS heeft de mediane kadastrale kavel van de vrijstaande nieuwbouw buiten de stedelijke gemeenten, rond 695 m2 in plaats van 724 m2; de FSI en GSI gaan daarvoor naar 0,208 en 0,104, en de dichtheid van 7,6 naar 7,9 woningen per hectare (#928).
- De vormtoets wijst een cel zonder breedte meteen af (#923).
- Het model schrijft per zichtjaar een herkomstkaart met het zichtjaar en de regel van elke cel met nieuwe woningen of banen (#904).
- De herontwikkelingskans van woningen rekent met de coefficienten van de schatting van 30 november 2026, en de beleidswaarde van een sociale huurwoning gaat van 85.300 naar 98.200 euro (#869).
- Wet proof bouwen is een bouwwijze bij alle ontwikkelpakketten, tot 0,5 meter water en met een restschadefactor van 0,25. Elke bouwwijze heeft vaste meerkosten per woning, die alleen meetellen als `BouwwijzeOpslagInBouwkosten` aan staat; op `main` staat hij uit. Een meting van het effect op BAU ontbreekt (#854).
- De hedonische prijsfunctie van de NVM is opnieuw geschat (ronde van 30 november 2026). Een meting van het effect op de woningwaarde ontbreekt.

### 4. Werken

Methode: [[Uitwerking werken|Uitwerking-werken]], [[Geschiktheid]].

- Werken verdeelt per stadregio, pendelregio en provincie in plaats van per NVM-regio, COROP en provincie, en verrekent een overschot binnen de volgende indeling. Industrie, logistiek en zakelijke dienstverlening krijgen per gemeente het aandeel uit de LISA-trend van 2023 maal het landelijke totaal. In een landelijke run (WLO hoog, BAU) daalde de nieuwe werkgrond over 2040–2060 door de vaste aandelen, de nieuwe indeling en de regel voor kassen samen van 29.158 naar 24.062 hectare (#913). Het verrekenen van een overschot gaf samen met de regel voor kassen in dezelfde casus in 2040 21.148 banen minder boven de landelijke claim (#907, #910).
- De werkdichtheid op bedrijfsterrein rekent met een noemer uit IBIS, en de dichtheidsfactor voor bedrijfsterreinen staat op 1,00. Een kas rekent alleen het oppervlak van zijn verblijfsobjecten toe en niets aan werken (#907).
- De banen in een bestaande werkcel dalen jaarlijks met een verlies per subsector en vangen 0,68 maal de groei van de claim op. Het verlies loopt lineair af naar nul in 2040. De kantoorruimte per baan in het basisjaar gaat van 20 naar 18 m2 (#926).
- Wat de aanpassing van de werkdichtheid toevoegt, is begrensd op het tekort per stadregio, en combi-objecten in de BAG-nieuwbouw worden over hun eigen functies verdeeld. In een run voor Noord-Holland (BAU) daalden de banen boven de claim voor de allocatie van 2040 van 50.545 naar 35.533 (#921, #922).
- Verzorgende banen volgen de woningen die het model bouwt. De geschiktheid van werken en verblijfsrecreatie meet vanaf de begrenzing van het bebouwd gebied van 2022, en de schijf rond nieuwbouw telt niet meer als bebouwd gebied (#911).
- Kantoorbanen per m2 voetafdruk stijgen met de nabijheid van het OV (`ModelParameters/Werken/OVOpslag_BanenPerM2_Zak`). Een meting van het effect ontbreekt.
- De toets op volle bedrijventerreinen uit IBIS sluit alleen nog een vol terrein in het zeehavengebied uit. In een proefrun voor Noord-Holland tot 2060 (variant WBS) kwam er zonder toets 1.017 hectare nieuwe werkgrond in de Amsterdamse haven, en met de toets alleen in de havens 190 hectare.
- Werken bouwt in de stad niet op parken en water, behalve in een hard plan (#916).
- De logistieke aanvulling op de BAG telt panden vanaf bouwjaar 2020 (#889).
- Windturbines die al afgebroken zijn of gesaneerd worden, staan niet meer in het basisjaar (#902).

### 5. Groen, water en klimaat

Methode: [[Piekbuiberging]], [[Overstromingsschade]], [[Bereikbaarheid groen|Bereikbaarheid-groen]], [[Verharding]].

- Stedelijk groen is een sector met een claim uit het groentekort per stadregio: parken mogen op vrijgekomen percelen, woonterrein, voorzieningen en zonneparken, niet langs snelweg, spoor of metro, en bebouwde cellen alleen met een afweging tegen een baat per m2 opgelost tekort. Op `main` staat de sector uit, en in BAU is er geen claim (#480, #906, #925).
- De verharding is 1 of 0 voor een klasse die de BGT zelf verhard of onverhard noemt; alleen gemengde klassen houden de Copernicus-meting van 2024. In Noord-Holland daalt de verharding in de basisdata van 59.100 naar 45.950 hectare, en in de diagnose van BAU 2040 van 58.691 naar 46.148 hectare (#884).
- De schade door piekbuien rekent met de SSM, zonder en met maatregelen, met een vloerpeil van 0,10 meter boven maaiveld. Daarnaast is er de uitval van wegen op het NWB, en de opgave groeit mee met de nieuwe stad (`OpgaveOokInNieuweStad`). In 2040 valt bij een bui van 155 mm zonder maatregelen 20,5 procent van het wegennet uit, en met maatregelen in BAU 19,5 procent (#875, #873, #867).
- De schadebedragen van de SSM gaan van prijspeil 2011 naar het basisjaar, met een factor 1,418 voor opstal, 1,345 voor de CPI en 1,388 voor de GWW; dat geldt ook voor de piekbuischade. Een run met de nieuwe bedragen is er nog niet (#609).
- Op nieuwe natuur is geen landbouwschade meer (#744).
- Vernat grasland krijgt het CO2-kental van zijn bouwsteen (#908).
- De afstand tot Natura 2000 komt uit de kaart van 2024; dat raakt alleen verblijfsrecreatie, die op `main` niet alloceert.

### 6. Indicatoren

- Een groennormtoets, die elke woning toetst aan 75 m2 groen per woning en aan een groenplek van een hectare binnen 300 meter. In de stand van 2040 in BAU zat 64 procent van de woningen onder de 75 m2 (#400).
- Een bevolkingslaag met inwoners en huishoudens per cel, met groen per inwoner en de kolommen `Stand_Inwoners` en `Stand_Huishoudens` (#924).
- Regenwaterhergebruik rekent het onderhoud, de levensduur en de kosten van de tank, en de kostendekkende drinkwaterprijs bij een terugverdientermijn van 5 tot 30 jaar, nu ook 7 jaar (#507).

## Maart tot en met november 2026

Dit deel beslaat de stand van `main` op 21 november 2026 (commit `48ea1924`) tegenover de tag van 9 maart: 1142 commits en 287 issues.

### 1. De kern

- De allocatie kiest op cellen van 25 meter in plaats van 100 meter, en groepeert de gekozen cellen tot aaneengesloten clusters met een minimale omvang. Versnipperde spikkels en linten langs wegen zijn daarmee uit de uitkomst, en een cluster kan over de iteraties heen aangroeien (#508, #643, #759).
- Wonen alloceert eerst per stadregio, dan per pendelregio en dan per provincie, in plaats van per NVM-regio, COROP en provincie (#392). Werken doet dat sinds december ook (#907).
- Het exploitatiesaldo van wonen is een volledige residuele grondwaarde: bouwkosten op bruto vloeroppervlak met een verschil per woningtype, btw, bijkomende kosten, een winst- en risicovergoeding en een prijs voor de grond. Bouwen op slappe grond is geen restrictie meer maar een kostenpost, ook in BAU (#589, #673, #672, #787, #505).
- Welke bestaande woningen vrijkomen voor herontwikkeling beslist een geschatte kans per kadastraal perceel, en verwerving en sloop gaan per perceel. Vervanging zonder netto groei is een eigen stroom naast de allocatie (#860, #861, #869, #859).
- De geschiktheid voor werken is in het model zelf opnieuw geschat en voorspelt de recente bouw van werkpanden beter. Verzorgende functies blijven bij de woningbouw en de thuiswerkcorrectie verlaagt de ruimtevraag van kantoren (#708, #647, #710, #668).
- Het landgebruik rust op een eigen stand-administratie op basis van LGN en de BRP, en niet meer op de bodemstatistiek. Evident benut komt uit een kaart op basis van BGT, BRT en BAG (#751, #781, #872).
- Er zijn nieuwe indicatoren voor koolstofopslag en vastlegging, sterfte door groen, de waarde van groen, sloop en uitkoop per oorzaak, het exploitatiesaldo en de woningvoorraad, en elk toekomstig bedrag heeft een netto contante waarde (#483, #484, #481, #519, #799, #651).
- Een reeks indicatoren is gecorrigeerd met grote gevolgen voor het niveau, waaronder de overstromingsschade, de sloopkosten, de verwervingskosten van niet-woningen en de koolstofvastlegging (#607, #744, #701, #674, #737).
- Vrijwel alle bronnen staan op een nieuwere levering, en de zichtjaren zijn 2040, 2050 en 2060. 2030 is geen zichtjaar meer (#631, #658).
- Een productierun loopt via PowerShell-scripts met een controle vooraf en een oordeel achteraf, en ontkoppelde bestanden dragen een fingerprint van hun invoer en een hash daarvan in hun naam, zodat een verouderd bestand niet stil wordt teruggelezen en wisselen tussen varianten niet alles opnieuw laat rekenen (#833, #824, #878).

### 2. Wat je anders moet doen

Software en scripts

- Installeer GeoDMS 20.28.0.m; de configuratie eist minstens 20.24 en stopt anders op de IntegrityCheck in `main.dms`. In maart was het 19.1.0.
- Een productierun start je met `batch/RunAllocatie.ps1`. Hij draait de basisdata, de variantdata en per zichtjaar een eigen GeoDmsRun-proces, en een afgebroken reeks is te hervatten bij het zichtjaar waar hij bleef steken. `RunIndicatoren.ps1` maakt de export zonder opnieuw te alloceren, `ToetsOplevering.ps1` geeft het oordeel achteraf en `MaakOplevering.ps1 -Doel <map> -Issue <nummer>` stelt de opleveringsmap samen (#658, #731).
- Draai voor een productierun `python batch/Preflight.py`. Het toetst de sleutelparameters tegen het productieprofiel (`ModelParameters/Productieprofiel`, op main `Standaard` met alleen wonen en werken) en of de invoer er staat. De tak RuimteVoorWoningbouw van PBL heeft een eigen profiel (#833).
- `batch/RunAll.cmd` neemt nog twee argumenten, voor het hergebruik van de basisdata en van de variantdata, omdat de schakelaar `AlleenEindjaar` is vervallen.
- `RunIndicatoren.ps1` heeft `-Ontkoppeld` en `-TabellenUitExport` standaard aan en kiest de regio-indeling met `-IndicatorRegio` (`NL`, `Provincie`, `COROP`, `Gemeente`, `NVM` of `Landschappen`). In een GUI-sessie gaan dezelfde keuzes via de omgevingsvariabelen `IndicatorRegio`, `ExportZichtjaar`, `IndicatorenOntkoppeld` en `TabellenUitExport`. Een enkel domein draai je met `generates/Themas/<domein>`, bijvoorbeeld `generates/Themas/Koolstof`. De tabellen zijn csv (#824, #779).
- De scripts zetten elke GeoDmsRun in een gedeelde rij van zware runs, met een waakhond die een vastgelopen stap stopt en een keer opnieuw start. Bijstellen kan met `-RijSoort`, `-RijPiekGB`, `-WaakhondMinuten` en `-HerhalingenNaVastlopen`.

Namen en paden in de configuratie

- Alles staat onder de casus, een combinatie van scenario en variant: `/Allocatie/WLO_hoog_BAU/Zichtjaren/Y2040/...` in plaats van `/Allocatie/Zichtjaren/Y2040/...`, en zo ook onder `/Indicatoren` (#368).
- Afleidingen waarvan de uitkomst een eigen kaart of tabel is, staan onder dezelfde naam in BaseData en niet meer in SourceData (#440).
- Itemnamen gebruiken `Calc`, `Write`, `Read` en `Make` waar eerst `Schrijf`, `Lees` en `Maak` stond, ook als voor- of achtervoegsel (`Write_Allocatie`, `MakeBaseData1`). Een begrenzing heet begrensd en onbegrensd, ook in exportkolommen. Bestandsnamen op schijf zijn gelijk gebleven.
- De rijen van `VariantParameters/VariantK.dms` hebben nieuwe namen, bijvoorbeeld `GevaarRegimeZone0` tot en met `5` naar `BouwregimeOverstroming_Nihil` tot en met `_Zeer_gevaarlijk` en `Trede_Variant` naar `Tredeset`. De volledige lijst staat in `batch/VariantK_namen.csv` (#638).
- In `ConfigSettings.dms` wijzen `RSo_DataDir`, `RS_Lb_DataDir` en `PrivDataDir` naar `%sourceDataDir%/RSOpen`, `%sourceDataDir%/RS_Landbouw` en `%sourceDataDir%/RSOpen_Priv`; meer shares zijn niet nodig (#583).
- De parameter `Zichtjaar` heet `Zichtjaar_name`. De ontwikkelpakketten hebben de kolommen `Inrichtingstype` (Stedelijk of Natuurinclusief) en `Toepassingsgebied_ref`; `Aant_badkamers` en `HeeftPriveParkeren` zijn weg, omdat niets ze las.
- De kolommen van de piekbuiberging heten `Piekbuiberging_Opgave_m3`, `Piekbuiberging_Aanbod_m3`, `Piekbuiberging_Gedekt_m3` en `Piekbuiberging_Ongedekt_m3`, zodat ze niet meer te verwarren zijn met de sector waterberging (#720).
- De SOMERS-kostenkaarten heten naar de CO2-prijsreeks van WLO 2025 (`LaagSnel`, `LaagVertraagd`, `HoogSnel`, `HoogVertraagd`) in plaats van Minimum en Maximum (#840). De sloopindicatoren staan in drie containers per oorzaak (#519).

Ontkoppelde bestanden en LocalData

- Een LocalData uit maart is niet bruikbaar: de bestanden van toen hebben geen fingerprint en de pakketnummers zijn verschoven. Begin met een lege LocalData en laat de basisdata opnieuw maken. Een legenda-zijbestand naast de `OP_rel`-tif weigert voortaan een stand met een andere pakketset (#721, #899).
- Oudere standen toon en verwijder je met `batch/OntkoppeldOpruimen.py`, en `ModelParameters/AlwaysRemakeDecoupledFiles` op TRUE maakt alles opnieuw. Een tak die de fingerprints al had maar de hash nog niet, draait eenmalig `python batch/OntkoppeldNaarHash.py <LocalData> --uitvoeren` (#878).
- De basisdata bestaat uit drie verplichte stappen, Run1 tot en met Run3, en een optionele Run4 voor de indicatoren. De naar allocatieregio's geaggregeerde TIGRIS-claims worden in Run3 in LocalData geschreven, dus die stap moet gedraaid zijn voordat de allocatie start.

Brondata

- De BAG moet klaarstaan als store `BAG_<datum>_History` van BAG-Tools; `MaakVolledigeBAG.dms` is uit de configuratie.
- De LISA-punten worden als parquet gelezen. Wie werken draait met een eigen `PrivDataDir`, maakt die eerst met `batch/csv_naar_parquet.py` naast de csv in `LISA`.
- `RegioIndelingen_CBSjaar` en `TIGRIS_claims_CBSjaar` (beide 2024) moeten gelijk zijn, anders stopt de run. Wie claims op een andere jaargang maakt, zet beide om (#691).
- `UsePrivPlanCapaciteit` staat op FALSE, omdat de plancapaciteit van oktober openbaar is. De grondeigendomslaag (`PrivData/Grondposities`) is niet meer nodig (#874). BOFEK staat in `RSOpen/Omgeving/Bodem`.

Instellingen

- De zichtjaren volgen uit `Model_FirstZichtjaar` (2040), `Model_ZichtjaarInterval` (10) en `Model_FinalYear` (2060). Een zichtjaar tussen twee TIGRIS-jaren krijgt een lineair geinterpoleerde claim.
- `ModelParameters/StudyArea` is `Nederland` of elke provincie, gespeld zoals in `SourceData/RegioIndelingen/Provincie/name`, bijvoorbeeld `Noord_Holland` of `Gelderland` (#562).
- `ModelParameters/SectorAllocRegioTabel` heeft voor wonen de regels `Stadregio`, `Pendelregio` en `Provincie`, en een zesde kolom `RolNaXZichtjaar` die bepaalt wat een regel na 2060 doet. Op main alloceren alleen wonen en werken; landbouw, waterberging, verblijfsrecreatie, zon en wind zet je aan door hun regel toe te voegen, voor waterberging samen met `VariantK/WaterbergingClaimActief` (#392, #765, #897).
- De natuuroplegging gaat aan met de omgevingsvariabele `NatuurOpleggen`. Dan moet `ModelParameters/Natuur/Beheertype_Basisjaar_Bron` op `NBP` of `MNP` staan; `Heuristiek`, de stand op main, mag alleen zonder oplegging (#776).
- `MinimumExploitatieSaldo` in `VariantK` staat op min een miljoen euro; een hogere waarde is strenger (#672, #871).
- Nieuwe kolommen in `VariantK.dms` die een projecttak in zijn eigen varianten moet zetten, anders laadt de configuratie niet: onder meer `IsNbS`, `NDVI_Bandbreedte`, `CO2_DoorberekendAanBoer`, `OP_Aanvulling`, `WaterbergingClaimActief`, `SocialeHuurAandeelInGroei_eengezins` en `_meergezins`, en `HardePlannenGaanVoorOpLandschapsregime` en `ZachtePlannenGaanVoorOpLandschapsregime`. Verdwenen zijn onder meer `MinimumDichtheid_EG`, `MinimumDichtheid_MG`, `Waterbeheeroptie` en `VerziltingsScenario` (#528, #683, #690, #721).
- Schakelaars uit maart die niet meer bestaan: onder meer `AlleenEindjaar`, `MinimumSubsectorShare`, `NietBouwenInNatuurorganisaties` en `NietBouwenInWaterschappen`. De restricties op slappe grond (`NietBouwenWaarSlap` en verwant) staan uit, omdat slappe grond nu een kostenpost is. Schakelaars die na maart voor een proef zijn ingevoerd, zijn na het besluit vast ingebouwd en komen in `VariantK` niet terug (#801, #870, #505).
- De lijsten van evident benut per sector staan in `VariantParameters/EvidentBenut` en gaan over de klassen van `BaseData/EvidentBenutKaart`. Een eigen projectvariant moet zijn lijst op de nieuwe kaart zetten (#872).
- Parameters zijn verhuisd: koolstof en methaan naar `ModelParameters/Koolstof.dms`, natuur en landschap naar `ModelParameters/Natuur.dms`, de kentallen van de piekbuiberging naar `ModelParameters/Piekbuiberging`, en de kleine knoppen zoals `Default_NrOfIters` (nu 15) naar `ModelParameters/Advanced` (#801, #516).
- Nieuwe knoppen voor de indicatoren: `ModelParameters/Advanced/VerdisconteerIndicatoren` voor de netto contante waarde (`Wonen/Discontovoet` is vervallen), `ModelParameters/BegrenzingBebouwdGebied_jaar` (2012 of 2022, op main 2022) en `ModelParameters/Wonen/OPGroenAlsNatuur_ref` voor het pakketgroen in de groenwaardering (#651, #642, #677).

Een projecttak bijwerken

- Een tak die `main` binnenhaalt en de hernoeming van `VariantK` nog niet heeft, haalt eerst `main` binnen tot en met `5ef87785`, draait dan vanuit een werkkopie van `main` `python batch/VariantK_hernoemen.py --root <werkkopie> --uitvoeren`, commit dat apart, haalt daarna de rest binnen en kiest in de conflicten in `VariantK.dms` zijn eigen kant. De werkwijze staat in de sectie Takken van `CLAUDE.md` in de repo (#638).
- `.gitattributes` en `.editorconfig` leggen CRLF in de werkkopie en LF in git vast. Doe na de eerste pull eenmalig een `git checkout` op een schone werkkopie (#801).

### 3. Allocatie: de algemene mechaniek

Methode: [[Allocatie procedure in formules|Allocatie-procedure-in-formules]], [[Beschikbaarheid]], [[Geschiktheid]], [[Tredes]], [[Overflow]], [[Tijdsdynamiek]].

- Geschiktheid, beschikbaarheid, de trede en de zeef beslissen op 25 meter; het grid van 100 meter draagt alleen nog de dichtheidsplafonds en enkele omgevingslagen. Per werksubsector wisselde 0,1 tot 0,3 procent van het rekendomein van oordeel, en de landelijke stand per subsector in BAU 2040 bleef binnen een tiende procent gelijk: de claims worden even goed gehaald, alleen de plek waar iets landt verandert (#508, #759, #770).
- Een cluster moet minstens 0,4 hectare zijn binnen een woonkern volgens de BRT en 2 hectare daarbuiten, met een minimale breedte van 75 meter. De vormtoets telt alles mee wat in hetzelfde zichtjaar al gealloceerd is, over iteraties, regio's, sequenties en sectoren heen, plus de BAG-nieuwbouw. In een landelijke run (BAU, 2040–2060) bouwde het model daardoor nagenoeg evenveel woningen op 2 tot 3,6 procent minder nieuw stedelijk gebied (#508, #523, #643, #899).
- Een regio waarvan de restclaim groter is dan de beschikbare ruimte, alloceerde niets, omdat de zaaglijn dan terugviel op de hoogste geschiktheid. Hij valt nu terug op nul, zodat zo'n regio eerst al haar ruimte volbouwt voordat de rest doorschuift (#593).
- Het standaardaantal iteraties is 15 in plaats van 10; bij wonen vangt dat 99,93 procent van wat 30 iteraties opleveren. De tweede sequentie leest nu de kolom `AantalItersInLaterSeq` en krijgt bij de fijnste regio vijf iteraties (#643, #518).
- De geheugenreservering van een run is fors lager: voor BAU 2040 van 324 naar 202 GB, bij een werkelijk gebruik van 188 GB. Waterberging slaat zijn iteraties over als er geen opgave is (#775, #765).
- De stimuli staan als drie treden Hard, Middel en Zacht in de ladder, onder de harde en zachte plannen, en doen voor alle sectoren mee. De vervaldatum van de plancapaciteit (`PlancapaciteitGeldigTotEnMet`, 2050) werkt nu in de zeef en in de trede; eerder hield plancapaciteit ook na 2050 voorrang (#682, #739, #740).
- Een hard of zacht plan gaat voor op het bouwregime uit de landschapstoekomstbeelden, en de vier hardheden van de restricties blijven als losse lagen bestaan (#683, #686).
- Exogeen opgelegd gebied wordt consistent behandeld: de zeef sluit natuur en water uit, sectoren worden alleen in het eerste zichtjaar leeggemaakt en bij wonen gaat de pandvoetafdruk mee met de woningen (#596).
- Een reeks stille fouten in de zeef is hersteld. Het verbod op tiny houses en superstedelijke pakketten werkte nooit door een naamfout, het hoogbouwverbod in zeer mooi landschap las de verkeerde parameter, en een ontbrekende overstromingsdiepte blokkeerde alle bouwwijzen (#587, #588, #604, #734).
- Evident benut sluit buiten plancapaciteit ook voorzieningen, sportterreinen, volkstuinen en parken uit. Bos is dicht voor wonen: in een landelijke run tot 2040 (BAU) ging woningbouw op bos van 892 naar 341 woningen per jaar, tegen 210 in de werkelijke bouw van 2021–2025 (#784, #872).
- Grond in gebruik, zoals sportvelden en stedelijk groen, staat niet op slot maar komt met een kans uit de waargenomen omzetting vrij, alleen binnen bereik van een woonkern (#882).
- Netcongestie remt de woningbouw: waar de capaciteitskaart van Netbeheer Nederland een wachtrij voor afname aangeeft, schuift een deel van de bouw door naar het jaar waarin de congestie is opgelost. In een landelijke BAU-run staan er in 2040 40.887 woningen minder, 2,9 procent van de groei; in 2050 is dat ingehaald (#448).

### 4. Wonen

Methode: [[Uitwerking wonen|Uitwerking-wonen]], [[Exploitatiesaldo wonen|Exploitatiesaldo-wonen]], [[Kosten woningbouw|Kosten-woningbouw]], [[Grondexploitatie]], [[Hedonisch woningprijsmodel|Hedonisch-woningprijsmodel]], [[Herontwikkelingskans]], [[Sloop en nieuwbouw van woningen|Sloop-en-nieuwbouw-van-woningen]], [[Plancapaciteit]].

Kosten en saldo

- De bouwkosten rekenen op bruto vloeroppervlak, zoals het CBS-kental bedoeld is. Daardoor was hoogbouw 35 procent en eengezins 24 procent te goedkoop en won hoogbouw te vaak. Daarbovenop verschilt de prijs per m2 tussen rij, twee-onder-een-kap, vrijstaand en appartement, genormeerd op het CBS-niveau per landsdeel (#589, #673).
- Het saldo rekent met btw (21 procent), bijkomende kosten (0,389 maal de bouwsom), een winst- en risicovergoeding (0,07) en een grondprijs per bodemgebruiksklasse. Voor een rijpakket in Noord-Holland (2040, BAU) zakte de residuele grondwaarde daarmee van 162.500 naar min 9.100 euro per woning (#672, #787).
- Omdat het saldo daardoor in een groot deel van het land negatief is, staat de zeefdrempel op min een miljoen euro. Met de drempel op nul zou het aanbod buiten de stad in Noord-Holland met 66 tot 85 procent krimpen. Een verdedigbare regel voor de drempel is nog in de maak (#672, #871).
- De grondproductiekosten volgen de Fakton-schatting zoals de bijlage van PBL en Fakton uit 2019 die beschrijft, met een plangebied van 2 hectare en een begrensde kaveldichtheid. In een rekenvoorbeeld binnen de kern daalde het totaal van 1,26 naar 0,73 miljoen euro per hectare (#809, #846).
- Bouwen op slappe en zettingsgevoelige grond kost geld volgens bijlage E van het Deltares-rapport, met het goedkoopste inrichtingsalternatief per cel, in plaats van dat het verboden is. Van de bovenste 2 tot 5 procent van de kandidaatcellen verschuift daardoor ongeveer een op de vijftien. De indicator `KostenWoningbouw` toont regulier bouwen en de meerkosten (#505, #898).
- De bouwwijze is geen vast kenmerk van een pakket meer: per cel kiest het model de lichtste bouwwijze die tegen de overstromingsdiepte bestand is, en zeef, schade, groen en kosten lezen dezelfde keuze. De diepteplafonds zijn op aanwijzing van Deltares 2,5 meter voor palen en 6,0 meter voor drijvend (#723, #726).
- Nieuwbouw betaalt de meerkosten van de maatregelen voor piekbuiberging boven wat de grondproductiekosten al dekken (#798).
- De woningprijs van de bestaande voorraad kent de bouwperiode, waar de hele voorraad eerst de prijs van na 2001 kreeg; de verwervingskosten van woningen dalen daardoor landelijk 8,3 procent. Een cel zonder perceel of NVM-record krijgt geen prijs nul meer, en een cel zonder woningprijs niet meer de hoogste prijs van Nederland (#675, #676, #595, #597).
- Een rekenfout in de prijs van de bestaande voorraad liet de prijs per woning meegroeien met het aantal woningen in de cel. Na de reparatie daalt de gemiddelde waarde in een meting op een eerdere stand met zichtjaar 2030 (NbS-casus) van 2,02 miljoen naar 466.596 euro per woning, in de orde van het CBS (commit c54a1266).
- De verwervingskosten van niet-woningen rekenen met een prijs die afhangt van de woningprijs ter plaatse en het aandeel hallen. Ze stonden op 12.900 euro per m2 en sloten vrijwel elke cel met bedrijfsvastgoed uit; landelijk ging het totaal van ongeveer 5.700 naar 560 miljard euro. Een kas kost een vast bedrag per hectare (#674, #700, #891).

Pakketten, woningtypen en dichtheid

- De pakkettentabel bestaat uit een default met de reguliere pakketten en per variant een aanvulling (`OP_Aanvulling`); BAU gebruikt alleen de default. De fracties verhard, groen en water tellen per pakket op tot 1, en de uitgeefbare fractie en de openbare ruimte zijn empirisch onderbouwd; het water in de pakketten bleek een factor zeven te hoog (#659, #685, #721, #858).
- Een quotum verdeelt de eengezinsnieuwbouw over rij, twee-onder-een-kap en vrijstaand naar wat er in 2016–2025 per regio gebouwd is; zonder quotum koos het model bijna alleen rijwoningen. Er is een stedelijk vrijstaand pakket voor grote kernen (#847).
- De dichtheidsrem laat meergezins in grote kernen veel dichter toe, met een nieuw pakket SuperStedelijkPlus, en waar de grond tekortschiet zet het model een deel van de eengezinsgroei om naar meergezins. De overloop uit de grote steden werd daardoor in 2040 half zo groot (#879, #899).
- De sociale huur kiest haar cellen in de buurt van de vrije-sectornieuwbouw van hetzelfde zichtjaar, in plaats van als overloop op de goedkoopste grond van de provincie te landen. Het aandeel sociale huur in de groei is per variant op te geven (#528, #690).

Locatiekeuze en herontwikkeling

- De woonladder leest het bebouwd gebied van 2022 in plaats van de bevolkingskernen van 2011, dat meegroeit met wat het model bouwt, en heeft een trede voor uitbreiding binnen 250 meter van een woonkern. Het aandeel eengezinsnieuwbouw binnen 250 meter van een kern steeg landelijk van 59 naar 79 procent, tegen 96 procent in de BAG (#749, #862).
- De grondeigendomslaag van 2016 is uit de ladders en de zeef; de uitkomst veranderde nauwelijks (#874).
- De herontwikkelingskans per kadastraal perceel is geschat op de BAG (VU, EconLogic-paper). Een perceel komt vrij in het eerste zichtjaar waarin zijn cumulatieve kans een vaste trekking overschrijdt, en de sloopleeftijd van 55 jaar geldt voor wonen niet meer als harde grens. Het model sloopt landelijk ongeveer 2.300 woningen per jaar voor herontwikkeling, tegen 3.023 in de BAG 2013–2024 (#860, #861, #869).
- Vervanging zonder netto groei loopt met een jaarlijkse kans per bouwperiode uit de BAG, landelijk ongeveer 5.850 woningen per jaar, in eigen kaarten `VervangingY<jaar>` (#855, #859).
- Als werken een cel met woningen krijgt waar werken al zit, blijven de woningen staan. De sloop van woningen door werken in Noord-Holland (2040) ging daardoor van 4.309 naar 748 (#868, #586, #735).

Startstand

- De BAG-nieuwbouw tussen het basisjaar 2023 en het BAG-peiljaar telde panden dubbel; hij voegt nu 540.950 woningen en 318.210 banen toe in plaats van 565.272 en 395.804 (#703, #839).
- De woningstand van het basisjaar telt elke woning precies een keer. Het gat met het CBS-totaal krimpt van 64.447 naar ongeveer 1.509 woningen (commit 3ea1829e).
- Een cel met BAG-nieuwbouw krijgt het ontwikkelpakket dat er het best bij past, zodat indicatoren als groen en piekbuiberging er een inrichting voor hebben (#550, #580).

### 5. Werken en verblijfsrecreatie

Methode: [[Uitwerking werken|Uitwerking-werken]], [[Uitwerking overige sectoren|Uitwerking-overige-sectoren]], [[Geschiktheid]].

- De geschiktheid voor werken is opnieuw geschat met een multinomiale logit in het model zelf, op de bouw van werkpanden van 2017 tot 2022, en getoetst op 2022 tot 2026. Van de bouw van nijverheid en logistiek in de toetsperiode lag 75 procent in de 5 procent best scorende cellen van de provincie, tegen 54 procent met de schatting uit Ruimte voor werken (2022). In een landelijke run tot 2060 landt 15 tot 31 procent van de groei op een andere plek (#599, #647, #708).
- De geschiktheid voor werken werkt per zichtjaar bij met wat het model sinds het basisjaar heeft toegedeeld, zodat nieuw werken verdere clustering aantrekt (#647).
- De banenclaim is per regio en subsector geankerd op de waargenomen LISA-trend in het basisjaar. Het overschot voor allocatie, de banen waarmee de stand al boven de claim ligt, daalde in BAU 2040 van 537.442 naar 284.287 banen; de rest komt doordat het model banen niet kan laten krimpen (#667).
- Verzorgend werken (detailhandel, consumentendiensten, overheid en kwartaire diensten) krijgt voorrang binnen bebouwd gebied en binnen 250 meter van woongebied, en een woonpakket brengt zelf verzorgende banen mee. Het aandeel gekozen greenfield zonder woongebied in de buurt ging bij detailhandel van 59 naar 37 procent (#710).
- De thuiswerkcorrectie verlaagt de ruimtevraag van kantoren in plaats van het aantal kantoorbanen op te hogen, en werkt een keer in plaats van elk zichtjaar te stapelen. Bureaudeling landt in bestaande kantoorpanden: het aandeel nieuwe kantoorbanen op kantoorcellen ging in 2040 van 13 naar 71 procent (#590, #668).
- De verdunning van de werkdichtheid in bestaande cellen werkt halverwege de periode, in elke modus gelijk, en stopt na 2050. De dienstverlening volgt de daling in ruimtebeslag per baan uit Ruimte voor werken (#526, #591, #522, #784).
- De zeef voor werken is herzien. `MinimumSubsectorShare` is weg, de dichtheidsdrempel is een voorwaarde die sloop van bestaande banen voorkomt, en de omgekeerde milieuzonering legt de buffer alleen rond aaneengesloten woongebied en niet op bestaand bedrijventerrein. Het deel van het studiegebied dat voor nieuwe nijverheid dicht ligt, ging van 65,1 naar 29,1 procent (#669, #670, #709, #713, #694, #738).
- Werken kan aangepast bouwen tegen overstroming, met per subsector de toegestane bouwwijzen. Dat werkt alleen waar de variant maatregelen eist, dus niet in BAU (#727).
- Logistieke panden worden dynamisch getypeerd uit BAG en LISA, zodat nieuwe distributiecentra niet als nijverheid meetellen (commit a962c777).
- Verblijfsrecreatie staat op main uit, maar rekent door als de sector wordt aangezet. De stand telt alleen logies binnen de CBS-verblijfsrecreatiegebieden, nieuwe cellen rekenen met de marginale dichtheid van de provinciale trend, en de geschiktheid is opnieuw geschat op precies de termen die het model toepast. Een proefrun voor Zeeland tot 2060 haalde in elk zichtjaar de claim (#364, #648, #649, #650, #897).

### 6. Natuur, water en landbouw

Methode: [[Uitwerking natuur|Uitwerking-natuur]], [[Uitwerking waterberging|Uitwerking-waterberging]], [[Waterberging]], [[Piekbuiberging]], [[Landbouw methode|Landbouw-methode]], [[Opbrengstenderving]], [[Stand administratie landgebruik|Stand-administratie-landgebruik]].

- Het exogeen opleggen van natuur is een schakelaar (`NatuurOpleggen`) die op main uit staat. Aan legt hij de MNP-planpotentieelkaart van WUR op, gelezen met een dekkingsdrempel zodat de spikkels verdwenen zijn (#489, #795).
- Opgelegde natuur sloopt geen verspreide bebouwing meer: de woningen en banen blijven administratief staan. Sloop gebeurt alleen waar het bouwregime `Slopen` is en er ook een ander landgebruik voor in de plaats komt, en allocatie en indicatoren lezen dezelfde definitie van sloop (#614, #641, #768).
- Er is een sjabloon om een natuuropgave per regio te alloceren in plaats van op te leggen, met een geschiktheid die natuur in samenhangende gebieden laat landen, en een indicator `VerdwenenNatuur` (#652, #661).
- Het natuurbeheertype in het basisjaar kan uit het Natuurbeheerplan 2026 (BIJ12) of de MNP-kaart komen; op main staat de keuze op de heuristiek (#776).
- Waterberging is een eigen sector: een opgave in m3 per waterbergingsregio uit een levering van Deltares, toegewezen aan geschikte cellen met een waterschijf van 1 tot 10 meter. Een regio die haar opgave niet haalt, krijgt het restant in het volgende zichtjaar. In een test met alleen waterberging ging de realisatie van 89,0 naar 99,99 procent (#394, #575, #664, #761).
- Landbouw draait werkelijk mee in de allocatie, met een basisjaarstand van vijftien gewasklassen (2.061.638 hectare) uit de BRP, en verdringt geen woningen en banen meer. De claim is een restclaim die de basisjaarverdeling houdt op de ruimte die na stad, natuur en water overblijft (#553, #780, #803, #826).
- De landbouwsaldi rekenen met KWIN-AGV 2026 en KWIN Veehouderij 2025-2026, veen is een eigen bodemtak, en de transitiekosten kennen ook de kosten om een systeem te verlaten en rekenen vanaf het landgebruik aan het begin van het zichtjaar (#552, #785, #258, #202, #262).
- De opbrengstderving per gewas komt uit de WWL-relatiedatabase van Deltares en verandert in de tijd tussen 2017, 2050 en 2085. Een opzoekfout gaf een vijfde van de basisjaarlandbouw een volledige derving; na de reparatie daalde de gemiddelde derving van gras in BAU van 0,358 naar 0,156, en verdubbelen akkerbouwsaldi ruwweg (#500, #539, #263, #542, #837).
- De SOMERS-indicator leest de gemeten drooglegging per peilvak, en het basisjaar draagt die in elke variant; eerder liepen varianten tot 44 procent uiteen in een jaar zonder beleid (#501, #725).
- De oude verziltingsopslag op de opbrengstderving is verwijderd; de nieuwe aanpak staat nog op de projecttak `dgwb-veenweide` (#616).

### 7. Klimaatrisico's en energie

Methode: [[Overstromingsschade]], [[Funderingsschade]], [[Verzilting en zoutschade|Verzilting-en-zoutschade]].

- In de overstromingsschade kreeg op 25 meter elke cel met een ontwikkelpakket zestien keer te veel woonoppervlak. De schade aan meergezinswoningen op de begane grond ging in een meting op een eerdere stand met zichtjaar 2030 (BAU) daardoor van 71,8 naar 37,8 miljard euro, tegen 35,5 miljard in het basisjaar. Onwaarschijnlijke waterdieptes en cellen zonder diepte krijgen geen maximale schade meer (#607, #609).
- De landbouwschade telde maar 13,5 procent van de landbouwgrond mee; nu alle landbouwklassen, en de binnendijkse landbouwschade uit het hoofdwatersysteem gaat in het basisjaar van 1,5 naar 14,1 miljard euro. De indirecte schade van bedrijven schaalt met het aantal eenheden (#744, #555, #747, #834).
- Nieuwbouw in een gevaarzone kreeg nul schade zodra het bouwregime maatregelen eiste. Nu leest de schade de gekozen bouwwijze en schuift de schadefunctie op met haar schadevrije diepte (#665, #681).
- De funderingsschade wordt per woning toegerekend met een bovengrens op het 99e percentiel. In de geschiktheid telt alleen de waardevermindering mee, dus met herstel aan (`FunderingsschadeWordtHersteld`, de stand op main) werkt hij in de indicator door en niet in de allocatie (#408, #680).
- De geschiktheid voor zon en wind is voor de helft een genormeerde capacity factor en voor de helft de inverse beleving van het landschap. Zon en wind staan op main niet in de allocatie (#656).

### 8. Indicatoren

Methode: [[Effectmodules en indicatoren|Effectmodules-en-indicatoren]], [[Carbon Storage and Sequestration|Carbon-Storage-and-Sequestration]], [[CO2 uitstoot veengebieden|CO2-uitstoot-veengebieden]], [[Mortaliteit agv groenveranderingen|Mortaliteit-agv-groenveranderingen]], [[Woningwaarde agv groenveranderingen|Woningwaarde-agv-groenveranderingen]], [[Woningwaarde nieuwbouw|Woningwaarde-nieuwbouw]], [[Uitkoop en sloopkosten nieuwe natuur|Uitkoop-en-sloopkosten-nieuwe-natuur]], [[Verdiscontering]], [[Verharding]], [[Bereikbaarheid groen|Bereikbaarheid-groen]], [[Bereikbaarheid banen|Bereikbaarheid-banen]].

Nieuwe indicatoren

- Koolstofopslag en vastlegging (`CarbonStorageSequestration`), met een startvoorraad uit de bodemkoolstofkaart van de Atlas Natuurlijk Kapitaal en maxima per klasse uit InVEST. Vastlegging telt pas vanaf een landgebruiksverandering; daarvoor legde bestaand bos een eeuw lang op beginsnelheid vast. In BAU 2040 daalt de bruto vastlegging daardoor van 38,43 naar 4,85 Mton CO2 (#483, #737).
- De veenoxidatie uit SOMERS schrijft af van de koolstofvoorraad, tot een minerale ondergrens, zodat de twee indicatoren dezelfde koolstof niet meer dubbel tellen. Er is een methaanindicator naast de koolstofbalans, en het koolstofsaldo is uitgesplitst naar bron (#657, #733, #736, #758, #778).
- Sterfte door groen, volgens de rekenregel van het RIVM: de kans op overlijden daalt 4 procent per 0,1 toename van de NDVI binnen 500 meter van de woning (#484, #608).
- De waarde van groen (`WaardeNabijheidGroen`) met de coefficienten van de hedonische prijsfunctie, op het aandeel natuur binnen 2500 meter en water binnen 500 meter. De nieuwbouwterm meet de verandering ten opzichte van het basisjaar en dubbelt niet meer met de woningwaarde van nieuwbouw; in BAU 2040 was eerst 73,79 van 158,14 miljard euro geen verandering (#481, #566, #678).
- De geschiktheid voor wonen weegt de natuur en het water van eerdere zichtjaren mee, zodat nieuwe natuur ook de afweging beinvloedt waar gebouwd wordt (#637).
- Sloop en uitkoop per oorzaak (nieuwe natuur, waterberging in veen, overige bouwstenen), met gesloopte woningen en banen, uitkoopkosten, sloopkosten en de netto contante waarde, ook voor niet-woningen (#519, #520, #549, #636, #679).
- Woningwaarde van nieuwbouw, woondiensten (oppervlak en perceel per woning) en de woningvoorraad naar bouwjaarklasse (#482, #491, #836).
- Het exploitatiesaldo van de gealloceerde nieuwbouw, met de onrendabele top en het overschot, en de bouwkosten en meerkosten van aangepast bouwen in de tabellen (#799, #763).
- Netto landbouwopbrengst en landbouw-NPV als kaart en per regio (#794).
- Regenwaterhergebruik: hoeveel drinkwater een tank per woning bespaart, met de systeemcurves van Deltares (#507, staat nog open voor de waterprijs).

Gecorrigeerde en herziene indicatoren

- Elk bedrag in de toekomst heeft een netto contante waarde naar het basisjaar, met de MKBA-voeten: 2,8 procent tot 35 jaar en 1,8 procent daarna (#651).
- De CO2-kosten rekenen met de vier prijsreeksen van WLO 2025 in plaats van een vaste prijs van 30 of 80 euro per ton (#840, #510).
- De sloopkosten rekenen met de kentallen van de sloopbranche (EIB, 2024), met een asbesttoeslag. Landelijk gaan ze voor niet-woningen van 17,6 naar 58,1 miljard euro en voor woningen van 39,1 naar 85,6 miljard (#701).
- De inbreidingsindicator deelt bruto door bruto en kantelt niet meer bij sloop, en bestaand bebouwd gebied heeft peiljaar 2022 in plaats van 2012, waardoor het groeit van 415.619 naar 460.880 hectare (#642, commit 7b0980b3).
- De verharding kan ook dalen waar bebouwing wijkt (#697). In hoog Nederland krijgt het bos in pakketten naaldbos en in laag Nederland loofbos; dat stond omgedraaid en scheelde een factor 3,6 in vastlegging (#698, #699).
- De arealen van waterberging komen uit de stand; langs de landgebruikskaart miste de indicator 42 procent van de berging (#766). De landgebruikskaart van de export heeft 165 klassen, met een tabel per landschap (#783).
- Bereikbaarheid van groen heeft een fractievariant op dezelfde groendefinitie als de groenwaardering en de sterfte; de klassebenadering zag nieuwe natuur nauwelijks (#696, #717). Bereikbaarheid van banen gebruikt per vervoerswijze haar eigen afstandsverval, waar auto en fiets met de curve van het OV werden gewogen (#556).
- De piekbuiberging vergelijkt opgave en aanbod op hetzelfde masker, en een blauw dak ligt alleen op platte daken. Ze is losgemaakt van de sector waterberging (#741, #746, #757, #720).
- De regiotabellen lieten cellen zonder regio langs kust en landsgrens vallen, in de indeling NL en provincie 4.312 hectare; dat is nu nul (#748).

### 9. Brondata en indelingen

Methode: [[Landgebruikskaart]], [[Klassenindeling landgebruikskaart|Klassenindeling-landgebruikskaart]], [[Landschapsgebieden]], [[BAG verwerking|BAG-verwerking]], [[Restricties]].

- Vrijwel alle bronnen zijn bijgewerkt (#631). De stand in `ModelParameters.dms`:

| Parameter | maart 2026 | nu |
|---|---|---|
| `BAG_file_date` | 20260108 | 20261008 |
| `BGT_file_date` | 20251117 | 20260819 |
| `BRT_file_date` | 20250318 | 20260601 |
| `LGN_Year` | 2022 | 2025 |
| `BRP_Year` | niet gebruikt | 2025 |
| `IBIS_Year` | 2023 | 2026 |
| `NWB_file_date` | 20211001 | 20251101 |
| `TIGRIS_filedate` | 20241223_Run29_correctie_Grensfix | 20251216_Run32 |
| `Restricties_filedate` | 2025-10-24_19-15-40 | 2026-10-19_15-17-18 |
| `Stimuli_filedate` | 2025-02-17_11-52-29 | 2026-10-19_15-17-18 |
| `PlanCapaciteit_filedate` | 2025-11-20_15-23-29 | 2026-10-15_16-37-32 |
| `BRK_file_date`, `OSM_file_date`, `Capaciteitskaart_filedate` | nieuw | 20261007, 20260601, 20261110 |

- De restricties en stimuli van oktober komen uit de omgevingsverordeningen in het DSO en bijlage III van de Omgevingsregeling, met de NOVEX-woningbouwlocaties als zachte stimulus. ZeerHard voor wonen beslaat 31.638.685 cellen tegen 22.027.434 in de vorige levering; een doorrekening van dat verschil ontbreekt.
- Het model rekent met alleen de RSopen-share en de RS_Landbouw-share. Nieuw in `SourceData/Omgevingsrecht` zijn de rijksmonumenten en beschermde stads- en dorpsgezichten van de RCE (#583).
- Het model onderscheidt grondgebruik (de bodemstatistiek van het CBS), landbedekking (LGN) en landgebruik (wat het model zelf per cel bijhoudt). Op de basisjaarkaart gaat wonen daardoor van 286.513 hectare (BBG) naar 228.590 hectare en werken van 145.882 naar 53.570 hectare, en stedelijk groen komt op 254.328 hectare. De bodemstatistiek wordt alleen nog gelezen waar hij de enige bron is, zoals voor hoofdwegen, spoor en begraafplaatsen (#751, #781, #774).
- De regio-indelingen staan op een vaste CBS-jaargang, zodat een nieuwe levering de grenzen niet stil verschuift (#691).
- De pendelregio's volgen de methode voor functional urban areas van de Europese Commissie en de OECD; binnen een pendelregio zijn de stad en het ommeland elk een stadregio. Wonen gebruikt ze sinds deze periode en werken sinds december (#907). In een landelijke run tot 2060 halen 31 van de 88 stadregio's minder dan 0,99 van hun claim, tegen 43 zonder deze indeling. De grens van een stadregio is soms als rechte rand in de nieuwbouw te zien (#392).
- De indicatortabellen aggregeren op NL, provincie, COROP, gemeente, NVM-regio en de vier landschapsgebieden kust, rivieren, veen en zand, zoals de landschapsteams ze aanleveren. De gebieden overlappen, dus elk krijgt een eigen tabel (#760, #571, #705).
- Het studiegebied kan elke provincie zijn; eerst kende de BAG-lezer er maar vier (#562).
- De winkelcentra worden weer afgeleid uit de BAG en het OSM-voetgangersnet van het netwerkmodel van PBL (#883).

### 10. Scripts, oplevering en toetsen

Methode: [[Batchrun draaien|Batchrun-draaien]], [[Ontkoppelde bestanden|Ontkoppelde-bestanden]], [[Enginetoets]].

- Een ontkoppeld bestand draagt een hash van acht tekens over zijn fingerprint in de naam, zodat terugwisselen naar een eerdere variant het bestand leest in plaats van herrekent (0,075 tegen 22,7 seconden op Flevoland). Naast elk bestand staat een `.params.txt` met de waarden die de uitkomst bepalen (#878, #769).
- De indicatoren worden per zichtjaar ontkoppeld en de tabellen lezen de kaarten van de export terug. Een tabel opnieuw maken is minuten werk in plaats van drie kwartier per variant, en een fout in een bestand kost niet meer de hele export. In de toets waren 545 bestanden bit voor bit gelijk aan de oude route (#824, #779).
- De export heeft de claimrealisatie per schaalniveau, legendatabellen bij klassekaarten en kolommen voor grootheden die eerst los werden gerekend, zoals de netto broeikasgasemissie in CO2-equivalent (#693, #827, #828).
- Het controleharnas `cfg/main/Diagnose.dms` heeft per regel een norm in de kolommen `norm_onder` en `norm_boven` en schrijft per casus en zichtjaar een csv met het oordeel, die `ToetsOplevering.ps1` leest. Sluitcontroles hangen in de rekengraaf, zodat ze in een productierun ook vuren (#833, #772, #692).
- Geen schrijver schrijft meer naar een pad zonder casusnaam, zodat twee casussen tegelijk kunnen exporteren zonder elkaars bestanden te overschrijven (#773).
- Een toets in de ontwikkelpakketten noemde twee NbS-varianten bij naam en brak op elke tak waar `VariantK` alleen BAU heeft, zoals de takken van PBL; dat is opgelost (#838).
- De Descr's zijn allemaal nagelopen en de bron van een kental staat in de property `Source`. De opruiming is uitkomstneutraal getoetst: de 33 standtifs van BAU in 2040 zijn byte-identiek aan die van daarvoor (#801).
