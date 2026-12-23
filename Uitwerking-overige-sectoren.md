[[Terug|Modelstructuur-op-hoofdlijnen#uitwerking-per-sector]]

Deze pagina beschrijft drie sectoren die het model kent maar die geen subsectoren hebben en dus geen onderlinge concurrentie: zonne-energie, verblijfsrecreatie en windenergie. Voor alle drie geldt dezelfde opzet: de opgave komt binnen als een regionale claim, de stand in het basisjaar wordt uit brongegevens afgeleid, en de allocatie verloopt greedy vanaf de meest geschikte plek totdat de restclaim is ingevuld. Komt een sector aan de beurt na wonen en werken, dan zijn de cellen die die twee hebben gewonnen niet meer beschikbaar.

Of een van deze sectoren meedoet is een instelling per toepassing, in de sectortabel `ModelParameters/SectorAllocRegioTabel`. Op `main` staan de drie regels er als commentaar in en alloceert het model alleen wonen en werken. Een toepassing die een sector nodig heeft haalt zijn regel uit het commentaar; welke sectoren een toepassing aanzet staat op de toepassingspagina. Zie [[Scenario's en beleidsvarianten]] voor die scheiding en [[Toepassing NL2120|Toepassing-NL2120]] voor een voorbeeld.

Waterberging, natuur en landbouw hebben een eigen pagina: [[Uitwerking waterberging|Uitwerking-waterberging]], [[Uitwerking natuur|Uitwerking-natuur]] en [[Uitwerking landbouw|Landbouw-methode]].

## Zonne-energie

### Regionale opgave

De regionale opgave voor zonne-energie (voor grondgebonden zonneparken) wordt uitgedrukt in op te stellen vermogen (in gigawatt). De omvang hiervan is een typisch beleidsdoel. Het model start van een nationale jaarproductie per zichtjaar in terawattuur volgens de Klimaat- en Energieverkenning (KEV): voor 2030 vast in `ModelParameters/Zon/NationaalVermogenZon2030`, voor 2040, 2050 en 2060 per variant in `VariantK.dms` (`NationaleOpwek_Zon_2040` en verder). In de BAU-kolom op `main` is dat 8,3 TWh in 2030, oplopend via 13,9 en 18,6 naar 23,3 TWh in 2060. Deze jaarproductie wordt met een vast aantal vollasturen (`Vollasturen_zonnepaneel`, 854 uur) teruggerekend naar een op te stellen vermogen in gigawatt.

De nationale opgave wordt vervolgens over de regio's verdeeld. Hiervoor zijn drie verdeelsleutels beschikbaar, waarvan er per variant één wordt gekozen: evenredig (gelijk over alle regio-eenheden), naar ruimte (naar rato van het aantal beschikbare cellen na de zeef) of naar vraag (naar rato van het aantal verblijfsobjecten in de regio).

### Stand in het basisjaar

De stand van zonne-energie in het basisjaar komt uit de Basisregistratie Topografie (BRT, Kadaster (2023b)) via de laag ‘terreinvlakken zonnepark’. Deze polygonen worden vergrid naar 25m en het oppervlak berekend. Het vermogen per zonneveld volgt uit dat oppervlak maal de modelparameter voor vermogen per hectare, en wordt over de onderliggende cellen uitgesmeerd. Buiten het studiegebied is het vermogen nul.

### Geschiktheid en de zonneladder

Door het beperkte voorkomen van zonne-energie in Nederland ontbreekt de empirische geschiktheidscomponent voor deze sector. Die zou gebaseerd kunnen worden op een statistische analyse van de factoren die het voorkomen van bestaande zonneparken verklaren. In het model is de geschiktheid voor de helft de opbrengst per MW (de capacity factor van zon-pv uit Space for Energy van de Universiteit Utrecht, genormeerd op het maximum) en voor de helft de inverse van de belevingskaart van het Nederlandse Landschap [(CBS et al., 2009)](https://www.clo.nl/indicatoren/nl1023-belevingskaart-van-het-nederlandse-landschap), ook genormeerd (`BaseData/Suitabilities/Zon`). Ondanks de smalle empirische basis lijken de eerste statistische analyses van de ruimtelijke spreiding van zonneweiden een redelijk alternatief voor het definiëren van geschiktheid (zie de eerste verkenning van [Verdonk, 2023](https://spinlab.vu.nl/wp-content/uploads/2023/08/Analysing-the-location-choice-of-solar-fields-in-the-Netherlands.pdf)).

Bovenop de geschiktheid legt het model een voorkeursvolgorde op via de constructieve zonneladder [(GNMF, 2019)](https://www.gnmf.nl/wp-content/uploads/2019/01/Constructieve-Zonneladder-NMFs-januari-2019.pdf). De zonneladder ordent locatietypen van meest naar minst wenselijk, zodat cellen in een hogere trede altijd vóór cellen in een lagere trede worden ingevuld, ongeacht hun onderlinge geschiktheid. De in het model geoperationaliseerde treden zijn achtereenvolgens: onbenutte bebouwde locaties (overkappingen, parkeerterreinen, oude vuilstortplaatsen, gietwaterbassins) en locaties op infrastructurele werken (geluidsschermen, vliegvelden) onder de noemer no regret; wegbermen en industriële plassen onder zorgvuldig inpassen; andere plassen (recreatieplassen, waterberging zonder belangrijke natuurfunctie) onder combineren met gevoelige locaties; en tot slot productieve landbouwgrond als grootschalig enkelvoudig gebruik. Daken vallen buiten de resolutie en scope van deze studie en worden uit andere bronnen ingelezen. Welk deel van een cel feitelijk panelen krijgt, hangt af van de soort grond; voor parkeerterreinen, wegbermen en plassen volgt die uit de kaarten van de ladder (zie Dichtheid hieronder).

Van die tien treden sturen er vier daadwerkelijk. De klassentabel draagt per trede twee vlaggen, `TeAlloceren` en `DoetHetNiet`, en alleen de treden waarvoor de eerste waar is en de tweede niet komen in de ladder terecht: parkeerterreinen, industriele plassen, andere plassen en productieve landbouwgrond. Overkappingen en geluidsschermen doen niet mee omdat ze niet als te alloceren zijn aangemerkt; vuilstortplaatsen, gietwaterbassins, vliegvelden en wegbermen staan op `DoetHetNiet`, doorgaans omdat de bronkaart te weinig oppervlak oplevert. De ladder telt daarmee vijf klassen, de vier treden plus een restklasse.

De zonneladder is een as in de trede voor zon, naast plancapaciteit met stimuli en een grondgebruiksas voor rijkswegen en primaire waterkeringen; zie [[Tredes]]. De ladderkaarten zelf zijn ontkoppelde bestanden op 25 meter.

### Dichtheid

Het vermogen van een nieuw zonneveld is het piekvermogen per m2 paneel maal het oppervlak van de cel en de bedekkingsgraad: het deel van de grond dat met panelen bedekt is. Het piekvermogen volgt uit het rendement van het paneel in het jaar van plaatsing, dat stijgt van 0,24 in 2025 tot 0,32 in 2050, en na 25 jaar krijgt een veld nieuwe panelen met het rendement van dat jaar. De bedekkingsgraad verschilt per soort grond, van 0,25 op water tot 0,70 op een parkeerterrein, zodat een plas voor een kwart met panelen bedekt wordt. Een bestaand zonnepark uit de BRT begint met de kentallen van [RVO (2016)](https://www.rvo.nl/files/file/2016/09/Grondgebonden%20Zonneparken%20-%20verkenning%20afwegingskadersmetbijlagen.pdf), standaard 1,2 MW per hectare (`ModelParameters/Zon/Vermogen_ref`), en houdt dat vermogen als de allocatie zijn cel opnieuw aan zon geeft. De parameters, de toedeling per cel en de vervanging staan op [[Dichtheid]]. Mag een variant zon combineren met bestaand groen (`ZonCombinerenMetBestaandGroen`), dan geldt op die plekken een deel van het vermogen (`FractieVermogenHaIndienZonCombinerenMetBestaandGroen`).

## Verblijfsrecreatie

### Regionale opgave

De opgave is uitgedrukt in aantallen recreatiewoningen en komt niet uit een regionaal model maar uit een trendanalyse. Per regio wordt een lineaire trend geschat op het aantal logiesobjecten en op het bruto terreinoppervlak, en die trend wordt doorgetrokken naar het zichtjaar. Een variant kan die groei met een eigen factor temperen of versterken, apart voor de objecten en voor de hectares.

### Stand in het basisjaar

De stand wordt bepaald uit het aantal BAG-objecten met een logiesgebruiksdoel per cel van 25 meter, verdeeld over het pand en gecorrigeerd voor panden die groter zijn dan een cel, net als bij de sector werken.

Die stand telt alleen de logiesobjecten binnen de verblijfsrecreatiegebieden van het CBS. Dat is nodig omdat de claim uit een trendanalyse komt die alleen naar diezelfde gebieden kijkt. Telt de stand daarentegen alle logies mee, dus ook hotels midden in de stad, dan staat de stand structureel boven de claim voordat er iets is gealloceerd en meldt de claimrealisatie overrealisatie.

Let op dat dezelfde logiesobjecten ook meetellen in de pandvoetafdruk van de werksubsector detailhandel en consumentendiensten. Elke indicator die beide optelt, telt verblijfsrecreatie dan twee keer; zie [[Uitwerking werken|Uitwerking-werken]].

### Geschiktheid

De geschiktheid komt uit een binair logitmodel dat verklaart in welke cellen van 100 meter tussen 2017 en 2022 verblijfsrecreatie is gebouwd, met de bestaande verblijfsrecreatie in en rond de cel als een van de termen. De coefficienten worden in het model zelf geschat, op precies de termen en transformaties die de formule toepast. Een externe schatting met meer termen dan de toepassing gebruikt, met de constante van het volledige model, zou de rangschikking van cellen verschuiven; de herschatting sluit dat per constructie uit. Per zichtjaar wordt de kaart bijgewerkt met de logies aan het begin van het zichtjaar, zoals bij werken, zodat een nieuw park vervolgallocaties aantrekt. Cellen met ontbrekende data krijgen kans 0, dezelfde nodata-afhandeling als voor werken.

De ladder voor verblijfsrecreatie is de kortste van het model: alleen plancapaciteit met stimuli, dus harde en zachte plannen, drie hardheden van stimuli en de rest. Zie [[Tredes]].

### Dichtheid

Een nieuw gealloceerde cel wordt omgerekend tegen de marginale trenddichtheid van de regio: de objecten die er volgens de trend per jaar bijkomen gedeeld door de hectares die er per jaar bijkomen (`Object_perHa` in `Templates/Claims/ZichtjaarXScenarioxAllocRegios.dms`). De gemiddelde dichtheid van de bestaande voorraad is daarvoor te laag, want die telt ook kampeerterreinen en oude ruime parken mee. Volgens de trends raakt nieuw terrein bijna twee keer zo dicht bebouwd als de voorraad gemiddeld is, en wie nieuwe cellen tegen het gemiddelde vult heeft bijna twee keer zoveel hectare nodig als de eigen oppervlaktetrend voorschrijft. Met de marginale dichtheid spoort het gealloceerde areaal per constructie met de trend van het bruto terreinoppervlak. Waar de hectaretrend vrijwel nul is, minder dan een hectare per jaar, zou de deling ontsporen; daar valt de regio terug op de gemiddelde dichtheid. De pandvoetafdruk die een gealloceerde cel meekrijgt is 4,3 procent van het celoppervlak (`ModelParameters/Verblijfsrecreatie/Pandfootprint_per_AlloceerdeCel`), de landelijke bruto-nettoverhouding voor 2050 uit Koomen, Claassens en Konig (2021), Ruimte voor verblijfsrecreatie.

## Windenergie

### Regionale opgave

Ook de regionale opgave voor windenergie wordt uitgedrukt in gigawatt. Het model gaat uit van een nationaal doel voor wind op land en binnenwater. Voor 2030 komt dat uit de beleidstabel `ModelParameters/Wind/Claims` (Factsheet ten behoeve van de Ruimtescanner, 8,0 GW); voor 2060 kiest de variant het doel in `VariantK/NationaalVermogen_Wind_2060`, en 2040 en 2050 liggen lineair daartussen. In de BAU-kolom op `main` staat 2060 op 10 GW. Net als bij zon wordt deze nationale opgave via een per variant gekozen verdeelsleutel (`RegionaleVerdeling_Wind`: evenredig, naar ruimte of naar vraag) over de regio's verdeeld.

Het doel is inclusief de turbines die er al staan. Per regio plaatst het model alleen het vermogen dat na de bestaande en vervangen turbines nog ontbreekt. Bestaande turbines buiten het rekengebied, zoals in het IJsselmeer, gaan vooraf van de opgave af. Een regio die al boven zijn opgave zit, krijgt geen nieuwe turbines, en de andere regio's plaatsen er dan naar rato minder, zodat het overschot landelijk wordt verrekend.

### Stand in het basisjaar

Om de stand in het basisjaar te bepalen wordt een veldsituatie van windturbines ingelezen. Standaard is dit de situatie van maart 2025 ([windstats.nl](https://windstats.nl/gegevens)); daarnaast zijn eerdere veldsituaties beschikbaar (2024, en 2022 via de [Nationale Energieatlas](https://www.atlasleefomgeving.nl/windturbines-december-2021-0)). Per turbine zijn locatie, vermogen, ashoogte en rotordiameter bekend, die naar het rekengrid worden vertaald. Heeft de veldsituatie startdatums, zoals die van 2025, dan is ook het jaar van ingebruikname bekend.

Een turbine gaat in het model twintig jaar mee (`WindmolenAfschrijving`) en wordt daarna op zijn plek vervangen (`WindmolenVervangingOpPlek`). Hij houdt dan zijn cel, vermogen en afmetingen en gaat opnieuw twintig jaar mee. Het model toetst die plek niet opnieuw aan de buffers. Dat is een aanname, want in werkelijkheid krijgt een park bij vervanging een nieuwe vergunning onder de regels van dat moment. Staat de schakelaar uit, dan wordt een afgeschreven turbine afgebroken en komt zijn plek vrij. Staat wind als laatste in de sectortabel, dan kunnen andere sectoren die grond innemen voordat er een nieuwe turbine komt.

### Geschiktheid

De geschiktheid voor wind is voor de helft de opbrengst per MW (de capacity factor van wind op land uit Space for Energy van de Universiteit Utrecht, genormeerd op het maximum) en voor de helft de inverse van de belevingskaart van het Nederlandse Landschap (CBS et al., 2009), ook genormeerd (`BaseData/Suitabilities/Wind`). Plekken met een aantrekkelijker landschap en een lagere opbrengst krijgen zo een lagere geschiktheid.

De ladder voor wind is de enige die de belevingswaarde van het landschap als eigen as draagt, naast de vraag of er in het basisjaar al een turbine stond, plancapaciteit met stimuli en de grondgebruiksas voor rijkswegen en primaire waterkeringen; zie [[Tredes]].

### Dichtheid en turbinekeuze

De variant kiest voor elk zichtjaar het type van de nieuwe turbines (`VariantK/Turbinetype_2040` en zo verder), zodat de turbines met de techniek mee kunnen groeien. De types staan in `ModelParameters/Wind/MaxWerpAfstand` en lopen van 1 tot 7 MW, elk met een ashoogte, rotordiameter en werpafstand. Het vermogen bepaalt hoeveel nieuwe turbines de opgave vraagt, en de rotordiameter hoe ver ze uit elkaar staan. Anders dan bij de andere sectoren volgt de dichtheid dus niet uit een vast kental per hectare, maar uit de onderlinge afstand die tussen turbines moet worden aangehouden.

De werpafstand van de types tot en met 5 MW komt uit het Handboek Risicozonering Windturbines [(Faasen et al., 2014)](https://www.rvo.nl/sites/default/files/2014/09/Handboek%20Risicozonering%20Windturbines%20versie%20september%202014.pdf). Die reeks loopt tot 5 MW; voor de grotere types is hij doorgetrokken naar vermogen en ashoogte. De rotordiameter van een type is het gemiddelde van de bestaande turbines op land met ongeveer hetzelfde vermogen.

### Ruimtelijke plaatsing: stempelprocedure en restricties

Anders dan bij de andere sectoren is het ruimtelijk plaatsen van windmolens in het model een lastiger proces met allerlei afhankelijkheden. Twee cellen naast elkaar met een resolutie van 25m kunnen vanzelfsprekend niet allebei een windmolen bevatten, want windmolens zijn tegenwoordig al snel 100 meter hoog met een bijbehorend grote wiekspanwijdte. Daarom dienen windturbines op een minimale afstand van elkaar te worden geplaatst (die met allerlei veiligheidsregels vergezeld gaan), en moet rekening worden gehouden met de dominante windrichting en de onderlinge ruimtelijke configuratie tussen windmolens. Daarom is hier een plaatsingsalgoritme voor opgesteld dat beschreven is in [Bemmel en Rijken (2019)](https://agile-gi.eu/images/conferences/2019/documents/posters/44_Upload_your_PDF_file.pdf).

In dit zogeheten stempelalgoritme staan de turbines in rijen van noordwest naar zuidoost, dwars op de overheersende windrichting. Binnen een rij is de onderlinge afstand vier rotordiameters en tussen de rijen zes, gerekend met het turbinetype van het zichtjaar. Er staan maximaal drie rijen achter elkaar. Daarna blijven twee rijen leeg (`rijkolom_tussenruimte`), omdat de luchtstroom over minimaal 1,5 km moet kunnen regenereren.

Het model rekent twintig versies van dit patroon (stempels) uit: vijf posities van de lege rijen, elk met vier verschuivingen van het hele patroon. Elke iteratie van de allocatie gebruikt de volgende versie en zet turbines op de plekken die beschikbaar zijn, tot de opgave van de regio gehaald is. Het aantal iteraties (`NrOfIters_Wind`) bepaalt dus hoeveel versies aan de beurt komen. Met `Windpotentie_StempelAan` kiest elke iteratie in plaats daarvan de versie met de meeste beschikbare plekken.

Bovenop dit patroon geldt een set ruimtelijke restricties waarbinnen geen turbine mag komen. Een deel daarvan is statisch (bestaande kassen, buisleidingen, hoogspanningslijnen, luchthavens, primaire waterkeringen, risico-inrichtingen, spoor, water- en hoofdwegen, en zee), een deel dynamisch (bestaande en zojuist geplaatste turbines, en kwetsbare gebouwen). De buffers rond deze objecten hangen af van het turbinetype van het zichtjaar: rond spoor bijvoorbeeld het maximum van 7,85m plus een halve rotordiameter of 30m. Rond bestaande turbines is de buffer vier maal hun rotordiameter; dat aantal staat in `AantalKeerWerpafstandRestrictieHuidigeTurbines`, dat ondanks zijn naam niet met de werpafstand rekent. De werpafstand die in enkele buffers meetelt, komt voor een nieuwe turbine uit de tabel met types. Voor een bestaande turbine wordt hij ballistisch afgeleid uit de tipsnelheid en de valhoogte, conform het RIVM-rekenvoorschrift en het Handboek Risicozonering Windturbines.

## Voordat een van deze sectoren aangaat

Drie dingen zijn nodig om een van deze sectoren in een toepassing mee te laten draaien.

De regel in `ModelParameters/SectorAllocRegioTabel` moet uit het commentaar, inclusief het regionale schaalniveau en het aantal iteraties. Die tabel bepaalt ook de volgorde ten opzichte van wonen en werken, en daarmee wat er nog beschikbaar is als de sector aan de beurt komt.

Er moet een tredeladder zijn voor de trede-variant die `VariantK/Tredeset` kiest. De drie sectoren kennen de set BAU en de sets van oudere toepassingen. Kent een sector de gekozen naam niet, dan alloceert hij zonder ladder (`GeenTredes`), alleen op geschiktheid; een toepassing die dat niet wil, voegt de naam toe, desnoods als alias van een bestaande set. Zie [[Tredes]].

En de claimkant moet kloppen met de standkant. Bij verblijfsrecreatie is dat een concreet risico: claim en stand komen uit verschillende bronnen, en als ze een andere verzameling objecten tellen staat de stand boven de claim voordat er iets is gealloceerd. Daarom telt de stand van verblijfsrecreatie alleen de logiesobjecten binnen de verblijfsrecreatiegebieden van het CBS, dezelfde verzameling als de claim; een nieuwe toepassing die de claim uit een andere bron haalt, moet die gelijkheid opnieuw nagaan.

Voor wind heeft `VariantK` daarnaast voor elk zichtjaar een rij `Turbinetype_<jaar>` nodig. En een run voor een deel van het land leest voor zon en wind landelijke metingen uit `ModelParameters/Zon` en `ModelParameters/Wind`, zoals het aantal beschikbare cellen van heel Nederland. Die komen uit een landelijke run van dezelfde variant. Zijn ze niet gemeten, dan stopt de run met een foutmelding.
