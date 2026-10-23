[[Terug|Modelstructuur-op-hoofdlijnen#uitwerking-per-sector]]

Deze pagina beschrijft drie sectoren die het model kent maar die geen subsectoren hebben en dus geen onderlinge concurrentie: zonne-energie, verblijfsrecreatie en windenergie. Voor alle drie geldt dezelfde opzet: de opgave komt binnen als een regionale claim, de stand in het basisjaar wordt uit brongegevens afgeleid, en de allocatie verloopt greedy vanaf de meest geschikte plek totdat de restclaim is ingevuld. Komt een sector aan de beurt na wonen en werken, dan zijn de cellen die die twee hebben gewonnen niet meer beschikbaar.

Of een van deze sectoren meedoet is een instelling per toepassing, in de allocatietabel `ModelParameters/SectorAllocRegio`. Een toepassing die ze niet nodig heeft laat de regel uit die tabel; welke sectoren een toepassing aanzet staat op de toepassingspagina. Zie [[Scenario's en beleidsvarianten]] voor die scheiding en [[Toepassing NL2120|Toepassing-NL2120]] voor een voorbeeld.

Waterberging, natuur en landbouw hebben een eigen pagina: [[Uitwerking waterberging|Uitwerking-waterberging]], [[Uitwerking natuur|Uitwerking-natuur]] en [[Uitwerking landbouw|Landbouw-methode]].

## Zonne-energie

### Regionale opgave

De regionale opgave voor zonne-energie (voor grondgebonden zonneparken) wordt uitgedrukt in termen van benodigde energieproductie (in gigawatt). De omvang hiervan is een typisch beleidsdoel (zie Hoofdstuk 3). Het model start van een nationaal opgesteld vermogen dat per zichtjaar is vastgelegd, in terawattuur productie volgens de Klimaat- en Energieverkenning (KEV): 8,3 TWh in 2030, oplopend via 13,9 TWh (2040) en 18,6 TWh (2050) naar 23,3 TWh (2060) in de standaardvariant. Deze jaarproductie wordt met een vast aantal vollasturen (854 uur voor een zonnepaneel) teruggerekend naar een op te stellen vermogen in gigawatt.

De nationale opgave wordt vervolgens over de regio's verdeeld. Hiervoor zijn drie verdeelsleutels beschikbaar, waarvan er per variant één wordt gekozen: evenredig (gelijk over alle regio-eenheden), naar ruimte (naar rato van het aantal beschikbare cellen na de zeef) of naar vraag (naar rato van het aantal verblijfsobjecten in de regio).

### Stand in het basisjaar

De stand van zonne-energie in het basisjaar komt uit de Basisregistratie Topografie (BRT, Kadaster (2023b)) via de laag ‘terreinvlakken zonnepark’. Deze polygonen worden vergrid naar 25m en het oppervlak berekend. Het vermogen per zonneveld volgt uit dat oppervlak maal de modelparameter voor vermogen per hectare, en wordt over de onderliggende cellen uitgesmeerd. Buiten het studiegebied is het vermogen nul.

### Geschiktheid en de zonneladder

Door het beperkte voorkomen van zonne-energie in Nederland ontbreekt de empirische geschiktheidscomponent voor deze sector. Die zou gebaseerd kunnen worden op een statistische analyse van de factoren die het voorkomen van bestaande zonneparken verklaren. In het model is de geschiktheid alleen gebaseerd op de inverse van de belevingskaart van het Nederlandse Landschap [(CBS et al., 2009)](https://www.clo.nl/indicatoren/nl1023-belevingskaart-van-het-nederlandse-landschap). Ondanks de smalle empirische basis lijken de eerste statistische analyses van de ruimtelijke spreiding van zonneweiden een redelijk alternatief voor het definiëren van geschiktheid (zie de eerste verkenning van [Verdonk, 2023](https://spinlab.vu.nl/wp-content/uploads/2023/08/Analysing-the-location-choice-of-solar-fields-in-the-Netherlands.pdf)).

Bovenop de geschiktheid legt het model een voorkeursvolgorde op via de constructieve zonneladder [(GNMF, 2019)](https://www.gnmf.nl/wp-content/uploads/2019/01/Constructieve-Zonneladder-NMFs-januari-2019.pdf). De zonneladder ordent locatietypen van meest naar minst wenselijk, zodat cellen in een hogere trede altijd vóór cellen in een lagere trede worden ingevuld, ongeacht hun onderlinge geschiktheid. De in het model geoperationaliseerde treden zijn achtereenvolgens: onbenutte bebouwde locaties (overkappingen, parkeerterreinen, oude vuilstortplaatsen, gietwaterbassins) en locaties op infrastructurele werken (geluidsschermen, vliegvelden) onder de noemer no regret; wegbermen en industriële plassen onder zorgvuldig inpassen; andere plassen (recreatieplassen, waterberging zonder belangrijke natuurfunctie) onder combineren met gevoelige locaties; en tot slot productieve landbouwgrond als grootschalig enkelvoudig gebruik. Daken vallen buiten de resolutie en scope van deze studie en worden uit andere bronnen ingelezen. Per trede geldt een benuttingsfractie die aangeeft welk deel van het oppervlak feitelijk voor panelen beschikbaar is (bijvoorbeeld 0,8 voor parkeerterreinen en 0,9 voor landbouwgrond).

Van die tien treden sturen er vier daadwerkelijk. De klassentabel draagt per trede twee vlaggen, `TeAlloceren` en `DoetHetNiet`, en alleen de treden waarvoor de eerste waar is en de tweede niet komen in de ladder terecht: parkeerterreinen, industriele plassen, andere plassen en productieve landbouwgrond. Overkappingen doen niet mee omdat ze niet als te alloceren zijn aangemerkt; vuilstortplaatsen, gietwaterbassins, geluidsschermen, vliegvelden en wegbermen staan op `DoetHetNiet`, doorgaans omdat de bronkaart te weinig oppervlak oplevert. De ladder telt daarmee vijf klassen, de vier treden plus een restklasse.

De zonneladder is een as in de trede voor zon, naast plancapaciteit met stimuli en een grondgebruiksas voor rijkswegen en primaire waterkeringen; zie [[Tredes]]. De ladderkaarten zelf zijn ontkoppelde bestanden op 25 meter (#759).

### Dichtheid

De dichtheid waarin de gigawatts kunnen worden ingepast in de ruimte is voor elke beschikbare locatie gelijk voorondersteld en gebaseerd op kentallen [(RVO, 2016)](https://www.rvo.nl/files/file/2016/09/Grondgebonden%20Zonneparken%20-%20verkenning%20afwegingskadersmetbijlagen.pdf). Deze kentallen lopen van 0,6 tot 1,2 MW per hectare; standaard rekent het model met de bovengrens van 1,2 MW per hectare, maar dit is instelbaar.

## Verblijfsrecreatie

### Regionale opgave

De opgave is uitgedrukt in aantallen recreatiewoningen en komt niet uit een regionaal model maar uit een trendanalyse. Per regio wordt een lineaire trend geschat op het aantal logiesobjecten en op het bruto terreinoppervlak, en die trend wordt doorgetrokken naar het zichtjaar. Een variant kan die groei met een eigen factor temperen of versterken, apart voor de objecten en voor de hectares.

### Stand in het basisjaar

De stand wordt bepaald uit het aantal BAG-objecten met een logiesgebruiksdoel per cel van 25 meter, verdeeld over het pand en gecorrigeerd voor panden die groter zijn dan een cel, net als bij de sector werken.

Die stand telt alleen de logiesobjecten binnen de verblijfsrecreatiegebieden van het CBS. Dat is nodig omdat de claim uit een trendanalyse komt die alleen naar diezelfde gebieden kijkt. Telt de stand daarentegen alle logies mee, dus ook hotels midden in de stad, dan staat de stand structureel boven de claim voordat er iets is gealloceerd en meldt de claimrealisatie overrealisatie.

Let op dat dezelfde logiesobjecten ook meetellen in de pandvoetafdruk van de werksubsector overige consumentendiensten. Elke indicator die beide optelt, telt verblijfsrecreatie dan twee keer; zie [[Uitwerking werken|Uitwerking-werken]].

### Geschiktheid

De geschiktheid komt uit een binair logitmodel op het huidige voorkomen van verblijfsrecreatieobjecten. De coefficienten worden in het model zelf geschat, op precies de termen en transformaties die de formule toepast (#649); de aangeleverde csv uit 2021 blijft als referentie. Een externe schatting met meer termen dan de toepassing gebruikt, met de constante van het volledige model, zou de rangschikking van cellen verschuiven; de herschatting sluit dat per constructie uit. Cellen met ontbrekende data krijgen kans 0, dezelfde nodata-afhandeling als voor werken (#599).

De ladder voor verblijfsrecreatie is de kortste van het model: alleen plancapaciteit met stimuli, vier klassen. Zie [[Tredes]].

### Dichtheid

Een nieuw gealloceerde cel wordt omgerekend tegen de marginale trenddichtheid van de regio: de objecten die er volgens de trend per jaar bijkomen gedeeld door de hectares die er per jaar bijkomen (`Object_perHa` in `Templates/Claims/ZichtjaarXScenarioxAllocRegios.dms`). De gemiddelde dichtheid van de bestaande voorraad is daarvoor te laag, want die telt ook kampeerterreinen en oude ruime parken mee. Volgens de trends raakt nieuw terrein bijna twee keer zo dicht bebouwd als de voorraad gemiddeld is, en wie nieuwe cellen tegen het gemiddelde vult heeft bijna twee keer zoveel hectare nodig als de eigen oppervlaktetrend voorschrijft (#648). Met de marginale dichtheid spoort het gealloceerde areaal per constructie met de trend van het bruto terreinoppervlak. Waar de hectaretrend vrijwel nul is, minder dan een hectare per jaar, zou de deling ontsporen; daar valt de regio terug op de gemiddelde dichtheid. De pandvoetafdruk die een gealloceerde cel meekrijgt is 4,3 procent van het celoppervlak (`ModelParameters/Verblijfsrecreatie/Pandfootprint_per_AlloceerdeCel`), de landelijke bruto-nettoverhouding voor 2050 uit Koomen, Claassens en Konig (2021), Ruimte voor verblijfsrecreatie.

## Windenergie

### Regionale opgave

Ook de regionale opgave voor windenergie wordt uitgedrukt in gigawatt. Het model gaat uit van een nationaal doel voor wind op land en binnenwater dat per zichtjaar is vastgelegd (Factsheet ten behoeve van de Ruimtescanner): 8,0 GW in 2030, oplopend naar 8,5, 9,0 en 9,5 GW in respectievelijk 2040, 2050 en 2060. Daarnaast is een hoog scenario beschikbaar dat naar 12,5 GW in 2060 loopt. Net als bij zon wordt deze nationale opgave via een per variant gekozen verdeelsleutel (evenredig, naar ruimte of naar vraag) over de regio's verdeeld.

### Stand in het basisjaar

Om de stand in het basisjaar te bepalen wordt een veldsituatie van windturbines ingelezen. Standaard is dit de situatie van maart 2025 ([windstats.nl](https://windstats.nl/gegevens)); daarnaast zijn eerdere veldsituaties beschikbaar (2024, en 2022 via de [Nationale Energieatlas](https://www.atlasleefomgeving.nl/windturbines-december-2021-0)). Per turbine zijn locatie, vermogen, ashoogte en rotordiameter bekend, die naar het rekengrid worden vertaald. Windturbines worden in het model in twintig jaar afgeschreven en daarna automatisch verwijderd, wat betekent dat plekken onder verouderde turbines weer beschikbaar kunnen komen. Omdat wind altijd als laatste sector aan de beurt is, kan dit zichtbaar worden in de allocatie.

### Geschiktheid

De geschiktheid voor wind is opgebouwd uit de inverse van de belevingskaart van het Nederlandse Landschap (CBS et al., 2009), aangevuld met de gemiddelde windsnelheid op 100 meter hoogte uit de [PDOK windkaart](https://www.pdok.nl/introductie/-/article/windsnelheden-100m-hoogte). Plekken met een aantrekkelijker landschap en een lagere windsnelheid krijgen zo een lagere geschiktheid.

De ladder voor wind is de enige die de belevingswaarde van het landschap als eigen as draagt, naast de vraag of er in het basisjaar al een turbine stond, plancapaciteit met stimuli en de grondgebruiksas voor rijkswegen en primaire waterkeringen. Samen 64 klassen; zie [[Tredes]].

### Dichtheid en turbinekeuze

De gebruiker kan kiezen tussen diverse typen windturbines, met elk hun eigen vermogen, ashoogte, rotordiameter, en daarmee hun eigen dichtheid en vermogen per ha (van circa 1 MW tot 5 MW per turbine). De potentiële dichtheid is verder gebaseerd op kentallen uit het Handboek Risicozonering Windturbines [(Faasen et al., 2014)](https://www.rvo.nl/sites/default/files/2014/09/Handboek%20Risicozonering%20Windturbines%20versie%20september%202014.pdf). Anders dan bij de andere sectoren volgt de dichtheid dus niet uit een vast kental per hectare, maar uit de onderlinge afstand die tussen turbines moet worden aangehouden.

### Ruimtelijke plaatsing: stempelprocedure en restricties

Anders dan bij de andere sectoren is het ruimtelijk plaatsen van windmolens in het model een lastiger proces met allerlei afhankelijkheden. Twee cellen naast elkaar met een resolutie van 25m kunnen vanzelfsprekend niet allebei een windmolen bevatten, want windmolens zijn tegenwoordig al snel 100 meter hoog met een bijbehorend grote wiekspanwijdte. Daarom dienen windturbines op een minimale afstand van elkaar te worden geplaatst (die met allerlei veiligheidsregels vergezeld gaan), en moet rekening worden gehouden met de dominante windrichting en de onderlinge ruimtelijke configuratie tussen windmolens. Daarom is hier een plaatsingsalgoritme voor opgesteld dat beschreven is in [Bemmel en Rijken (2019)](https://agile-gi.eu/images/conferences/2019/documents/posters/44_Upload_your_PDF_file.pdf).

In dit zogeheten stempelalgoritme wordt het studiegebied eerst geroteerd naar de dominante windrichting (noordwest-zuidoost). Binnen dat geroteerde grid worden turbines in rijen geplaatst met een onderlinge afstand van vier rotordiameters in de ene richting en zes rotordiameters in de andere. Er mogen maximaal drie rijen achter elkaar staan, waarna minimaal 1,5 km ruimte moet worden vrijgehouden zodat de luchtstroom kan regenereren. Het algoritme probeert meerdere verschoven varianten (stempels) van dit patroon en kiest de stempel die de meeste geschikte locaties oplevert.

Bovenop dit patroon geldt een set ruimtelijke restricties waarbinnen geen turbine mag komen. Een deel daarvan is statisch (bestaande kassen, buisleidingen, hoogspanningslijnen, luchthavens, primaire waterkeringen, risico-inrichtingen, spoor, water- en hoofdwegen, en zee), een deel dynamisch (bestaande en zojuist geplaatste turbines, en kwetsbare gebouwen). De buffers rond deze objecten zijn niet vast maar afhankelijk van de gekozen turbine: rond spoor bijvoorbeeld het maximum van 7,85m plus een halve rotordiameter of 30m, en rond bestaande turbines een veelvoud (standaard vier maal) van de rotordiameter. De maximale werpafstand die in enkele buffers wordt gebruikt, wordt ballistisch afgeleid uit de tipsnelheid en de valhoogte van de turbine, conform het RIVM-rekenvoorschrift en het Handboek Risicozonering Windturbines.

## Voordat een van deze sectoren aangaat

Drie dingen zijn nodig om een van deze sectoren in een toepassing mee te laten draaien.

De regel in `ModelParameters/SectorAllocRegio` moet uit het commentaar, inclusief het regionale schaalniveau en het aantal iteraties. Die tabel bepaalt ook de volgorde ten opzichte van wonen en werken, en daarmee wat er nog beschikbaar is als de sector aan de beurt komt.

Er moet een tredeladder zijn voor de variantnaam die `Trede_Variant` noemt. De ladders van deze drie sectoren dragen de variantnamen van de toepassingen waarin ze zijn gebruikt, en die zijn ouder dan de namen die latere toepassingen hanteren. Een toepassing met andere variantnamen moet er dus eerst een toevoegen, desnoods als alias van een bestaande. Zie [[Tredes]].

En de claimkant moet kloppen met de standkant. Bij verblijfsrecreatie is dat een concreet risico: claim en stand komen uit verschillende bronnen, en als ze een andere verzameling objecten tellen staat de stand boven de claim voordat er iets is gealloceerd. Daarom telt de stand van verblijfsrecreatie alleen de logiesobjecten binnen de verblijfsrecreatiegebieden van het CBS, dezelfde verzameling als de claim (#364); een nieuwe toepassing die de claim uit een andere bron haalt, moet die gelijkheid opnieuw nagaan.
