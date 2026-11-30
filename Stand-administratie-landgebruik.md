Terug naar [[Landgebruikskaart]]

------

De RuimteScanner houdt per cel een stand-administratie van het landgebruik bij, naast de [[Landgebruikskaart]]. De kaart zegt in welke kaartklasse een cel valt (`LU_NL2120`, samengevat in `LU_Hoofdklasse`); de stand-administratie zegt zo precies als de bronnen toelaten wat er ligt, en in welk jaar het zo is geworden. De kaart wordt uit de stand afgeleid, zie [[Landgebruikskaart]].

## Drie woorden

Grondgebruik of bodemgebruik is de bodemstatistiek van het CBS (`gg_CBS`, `SourceData/Grondgebruik/BBG`): een functietoekenning per terreineenheid, waar is dit terrein voor. Landbedekking is het Landelijk Grondgebruiksbestand (LGN): wat groeit of ligt hier, op 25 meter uit teledetectie. Landgebruik is wat het model per cel bijhoudt, de kaart en de stand-administratie. De drie beantwoorden verschillende vragen en zijn niet in elkaars plaats te gebruiken.

## Het type per cel

`LandgebruikType` (`Classifications/Grondgebruik/Landgebruik.dms`) is de unie van drie classificaties, in volgorde van voorrang:

1. de 84 natuurbeheertypen van de Index Natuur en Landschap (`INL_Beheertype`), voor cellen die natuur of water zijn;
2. vijftien stabiele landbouwtypen (`LandbouwType`: grasland, bouwland, mais, bollen, boomkwekerij, fruit, glastuinbouw, vollegrondstuinbouw, riet en paludicultuur, enzovoort), geaggregeerd uit de gewascode van de BRP en anders uit LGN;
3. de 51 klassen van LGN zelf, voor bebouwing, infrastructuur en alles wat geen beheertype of landbouwtype heeft.

De landbouwtypen zijn geen gewassen, want de BRP registreert het gewas van een jaar en de rotatie zit in de bron; de typen liggen decennia op dezelfde plek. Aan het type hangen de kentallen als kolommen: de koolstofklasse, de veenkentallen en methaan van team Veen, de NDVI-band en de vlaggen natuur, water en bebouwd. Een indicator hoeft dus niet via de kaartklasse of LGN te vertalen.

## De basiskaart

`BaseData/StartState/Landgebruik` maakt het type van het basisjaar. LGN beslist de categorie (water, natuur, landbouw, bebouwd), omdat de stand bedekking bijhoudt: met een functietoekenning zoals de bodemstatistiek als basis komt een type onder een klasse te liggen die er niet bij past, en de twee bronnen zijn het over grote arealen oneens (#781). De andere bronnen verbijzonderen binnen die categorie:

- Op natuur en water geeft een natuurbeheertype het type. Waar het vandaan komt kiest `ModelParameters/Natuur/Beheertype_Basisjaar_Bron`: het Natuurbeheerplan van de provincies (`NBP`, `SourceData/Grondgebruik/NBP`), de MNP-planpotentieelkaart (`MNP`) of alleen een heuristiek (`Heuristiek`). Op main staat hij op `Heuristiek`; dat mag alleen zonder natuuroplegging, want dan leest het model geen beheertypenkaart. Met een kaart als bron vult de andere kaart aan waar de bron zwijgt, en daarna de heuristiek, zolang `ModelParameters/Natuur/Beheertype_GatenVullen` aan staat. De heuristiek leest water uit de functieklassen van de bodemstatistiek en begroeiing uit LGN, met een natte lezing op veen en moerige grond volgens BOFEK. Een type van een kaart dat de categorie van LGN omdraait wordt niet overgenomen: geen terrestrisch beheertype op een cel die LGN als open water ziet, geen watertype op begroeiing. Dat is `Beheertype_Bron_Passend`; zonder die toets zou open water het beheertype van het omliggende reservaat krijgen, want de kaarten tekenen een reservaat als een vlak over de plas heen. Riet, moerasbos en natuurlijk beheerd grasland, die LGN op de grens zet, krijgen alleen een beheertype als een van de twee kaarten het geeft; de heuristiek geeft ze er geen, dus zonder kaart blijven ze landbouw. Op agrarisch en overig grasland telt alleen het Natuurbeheerplan, en dus niets als de bron `Heuristiek` is: een beheertype daar is een provinciale vaststelling en dus reden om de cel natuur te noemen, terwijl de planpotentieelkaart op grasland juist haar plan neerlegt, en een plan hoort niet in het basisjaar (#776).
- Op landbouw geeft de BRP het type, per perceel, en LGN waar geen perceel is opgegeven. Een perceel dat over een erf of een bos heen is ingetekend maakt daar geen landbouw van. Langs dezelfde weg legt de basiskaart ook het gewas van het basisjaar vast (`LandbouwK_rel`), dat de landbouwallocatie leest als herkomst voor haar transitiekosten; dat gaat op gewasniveau en niet via het type, want een landbouwtype vat aardappelen, bieten en granen samen tot bouwland.
- Bebouwing en infrastructuur komen uit LGN.

## Doorgifte per zichtjaar

`Landgebruik/Type` en `Landgebruik/JaarVerandering` zijn standvariabelen (`Classifications/Actor/LandgebruikK`), naar het patroon van de windvariabelen: geen sector, geen claim, geen allocatie, alleen doorgifte. Ze worden per zichtjaar als tif weggeschreven en in het volgende zichtjaar teruggelezen. Staat de natuuroplegging aan (`ModelParameters/Natuur/NatuurOpleggen`, op main standaard uit), dan landt in het eerste zichtjaar de exogene oplegging in de stand: elke cel die een beheertype of een landbouwtype opgelegd krijgt, krijgt dat type met het zichtjaar als jaar van verandering. De oplegging toetst daarvoor tegen de stand of zij iets verandert. Water op een cel die al water is boekt nooit een verandering; natuur op een cel die al natuur is alleen in het veen, waar de levering een eindtoestand beschrijft. Zie [[Uitwerking natuur|Uitwerking-natuur]] voor de oplegging zelf. Daarna wordt het type alleen doorgegeven. Het wordt niet gewist als een cel wordt bebouwd; `Subsector_rel` zegt wie de cel bezet, en het jaar van verandering wordt het zichtjaar waarin de allocatie de cel neemt. De basisjaartifs dragen een fingerprint, zie [[Ontkoppelde bestanden|Ontkoppelde-bestanden]].

## De landgebruikskaart en de stand

De landgebruikskaart wordt uit de stand afgeleid en niet ernaast opgebouwd (#803). `Templates/Indicatoren/Landgebruikskaart` leest per cel het type en de sector die de cel bezet, en zet daar de voorrangsregel tussen de bebouwde functies en de verhardingsklassen van de sectoren overheen. Wat het model zelf bouwt komt uit `Subsector_rel` in de stand. Wat er in het basisjaar al stond komt uit twee bronnen: de bebouwing die LGN aanwijst, waar klasse 18 wonen is en klasse 19 werken, en de dominante bebouwde functie uit de BAG- en LISA-stand van het basisjaar. Kaart en stand zijn zo een en dezelfde bron, en de natuuroplegging toetst maar een keer of een levering iets nieuws is, tegen de stand.

## Wie de stand leest

- De koolstofboekhouding ([[Carbon Storage and Sequestration|Carbon-Storage-and-Sequestration]]): de koolstofklasse van het type, in het basisjaar en in elk zichtjaar; het componentkental van team Veen alleen waar de veenlevering natte teelt of vernat grasland heeft opgelegd.
- De methaanindicator en de SOMERS-veenoxidatie ([[CO2 uitstoot veengebieden|CO2-uitstoot-veengebieden]]): stedelijk en water uit het type en de sector in de stand.
- De groenindex voor de [[mortaliteit|Mortaliteit-agv-groenveranderingen]]: de NDVI-band van het type, alleen waar het type afwijkt van dat in het basisjaar.
- De hedonische groenwaardering ([[Woningwaarde agv groenveranderingen|Woningwaarde-agv-groenveranderingen]]): de vlaggen natuur en water van de LGN-klasse die het best bij het type past, waar het type afwijkt van dat in het basisjaar.
- De [[landgebruikskaart|Landgebruikskaart]]: het volledige type van elke cel die geen sector bezet, dus het beheertype van bestaande en opgelegde natuur, het landbouwtype en de LGN-klasse.

## Wat naast de stand blijft staan

De bodemstatistiek van het CBS blijft naast de stand bestaan, in `BaseData/StartState/Bodemstatistiek`, en niet erin. Zij levert wat LGN niet kan leveren, functie in plaats van bedekking: de vlaggen woonlocatie, werklocatie, groot water, groen, bouwterrein en exogeen grondgebruik (infrastructuur en begraafplaatsen, die buiten de allocatie en de oplegging blijven). Aan het pad is zo te zien welke bron een lezer gebruikt. De BGT dekt als vervanging maar een klein deel van het exogene schild, omdat zij de rijbaan als object kent en niet de wegzone met bermen en knooppunten; welke lezers daarom op de bodemstatistiek blijven staan is in #781 geïnventariseerd.
