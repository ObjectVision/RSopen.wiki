Overzicht van de effectmodules en indicatoren in RSopen, gegroepeerd per thema.

De indicatoren worden per casus en per zichtjaar uitgerekend en staan onder `/Indicatoren/<casus>/Zichtjaren/<zichtjaar>/`, plus een basisjaarversie onder `/Indicatoren/<casus>/Basisjaar/`. Een casus is een scenario plus een variant, bijvoorbeeld `WLO_hoog_NbSGenuanceerd`. Welke varianten er zijn, hoort bij de toepassing en niet bij het model: [[Toepassing NL2120|Toepassing-NL2120]] rekent met BAU, BAU2, NbSMax en NbSGenuanceerd, de Ruimtelijke Verkenningen 2023 en de proeftoepassing Friesland met andere. Variantnamen op deze pagina's zijn dus voorbeelden; zie Deel III voor de toepassingen.

## Uitvoer en export

Elke indicator schrijft zijn kaarten als GeoTIFF weg in `%LocalDataProjDir%/Indicatoren/<casus>/`, met het zichtjaar en het studiegebied in de bestandsnaam. Kaarten van het basisjaar gaan naar de basisjaarmap.

Daarnaast bundelt `Templates/Indicatoren_T/Export.dms` de indicatoren die voor een oplevering nodig zijn. Die bundel schrijft standaard het laatste zichtjaar weg; een eerder zichtjaar kies je met de omgevingsvariabele `ExportZichtjaar`, zonder configuratiewijziging. Het basisjaar is geen exportjaar: elk exportitem leest de zichtjaarcontainer, en het basisjaar is een eigen container met een deel van de indicatoren. Wat daar wel een betekenis heeft staat in een eigen basisjaartabel, zie hieronder.

Naast elke geëxporteerde kaart staat ook een tabelregel (#658). `Export/Tabellen/PerIndeling` (sjabloon `RegionaleIndicatoren_T`) heeft een kolom per indicator, geaggregeerd naar één regio-indeling die voor alle indicatoren tegelijk geldt. Welke dat is, staat in `ModelParameters/Advanced/IndicatorRegio_ref`: `NL`, `Provincie`, `COROP`, `Gemeente`, `NVM` of een van de vier landschapsgebieden `Landschap_Kust`, `Landschap_Rivieren`, `Landschap_Veen` en `Landschap_Zand`, de begrenzingen die de landschapsteams aanleveren (#760). Die vier overlappen elkaar, dus elk is een run met een eigen masker; zie [[Landschapsgebieden]]. Daarnaast schrijft elke run een tweede tabel, `NationaleIndicatoren`, die altijd landsdekkend is en niet van de schakelaar afhangt. De somkolommen tellen over de cellen die de indeling op 25 meter toewijst (`Per_AdminDomain_Fijn`, #748); een landelijk getal uit de tabel kan daardoor iets afwijken van dezelfde som over de kaart. De keuze raakt alleen de tabellen; de kaarten blijven op celniveau en de landelijke totalen bij de indicatoren zelf, met achtervoegsel `_Per_NL`, staan er los van.

Twee tabellen zetten het basisjaar ernaast. `Basisjaar_NationaleIndicatoren` en `Basisjaar_Indicatoren_<indeling>` dragen de kolommen die in het basisjaar een betekenis hebben, met dezelfde namen en rekenregels als de zichtjaartabel: de stand van woningen en banen, de dichtheden, de verharding, de piekbuiopgave, de bereikbaarheid van groen en van banen, en de overstromingsschade; niet wat een verandering, een cumulatief of een contante waarde sinds het basisjaar is. En `Claims_Reeks` geeft de ruimtevraag van het scenario als reeks: de stand van het basisjaar en daarna de claim per zichtjaar, landelijk, per woningsegment en voor banen.

Twee dingen vallen buiten de indicatorentabel, en dat is met opzet. [[Claimrealisatie]] hoort per allocatieregio van de betreffende sector, want daar wordt de claim ook opgelegd; die tabellen dragen naast de stand en de claim van het zichtjaar ook de stand van het basisjaar. En een landgebruikskaart is een klasse per cel en aggregeert niet naar één getal per regio maar naar een areaal per klasse. Die arealen staan in `Export/Grondgebruik`: `Landgebruik_Areaal` (hoofdklassen, basisjaar en zichtjaar landelijk), `LandgebruikNL2120_Areaal` en `LandgebruikHoofdklasse_Areaal` (per klasse, landelijk en per landschapsgebied), `LandgebruikNatDroog_Areaal` (de natuur samengevat tot nat, droog en nog om te vormen, op de tweedeling die `LU_NL2120` per klasse draagt) en van de laatste drie een `_Basisjaar`-tegenhanger met dezelfde kolommen.

## Bedragen in de tijd

Elke kosten- en waarde-indicator heeft naast het nominale bedrag een tegenhanger met de netto contante waarde in het basisjaar, herkenbaar aan het achtervoegsel `_NCW`. Hoe die factor per soort bedrag wordt bepaald, staat op [[Verdiscontering en netto contante waarde|Verdiscontering]].

## Grondgebruik en landbouw
- [[Landgebruikskaart]]
- [[Landgebruikskaart NL2120|Landgebruikskaart-NL2120]]
- [[Grondgebruiksverandering]]
- [[Verharding]]
- [[Vruchtbare landbouwgrond]]
- [[Opbrengstenderving]]

## Allocatie
- [[Claimrealisatie]]
- [[Overflow]]
- [[Dichtheid en inbreiding|Dichtheid]]

## Wonen, waarde en kosten
- [[Woningwaarde nieuwbouw]]
- [[Woningwaarde agv groenveranderingen]]
- [[Sloop en nieuwbouw van woningen|Sloop-en-nieuwbouw-van-woningen]]
- [[Woningvoorraad naar bouwjaar|Woningvoorraad-naar-bouwjaar]]
- [[Uitkoop en sloopkosten|Uitkoop-en-sloopkosten-nieuwe-natuur]]
- [[Kosten woningbouw|Kosten-woningbouw]]
- [[Grondexploitatie]]
- Kosten werklocaties: de extra ophoging tegen het water op gealloceerde werklocaties, zie [[Overstromingsschade (mbv HIS-SSM)|Overstromingsschade]]
- [[Funderingsschade]]

## Klimaat, water en bodem
- [[CO2 uitstoot veengebieden (mbv SOMERS)|CO2 uitstoot veengebieden]]
- [[Koolstofopslag en vastlegging|Carbon Storage and Sequestration]]
- [[Overstromingsschade (mbv HIS-SSM)|Overstromingsschade]]
- [[Piekbuiberging in bebouwd gebied|Piekbuiberging]]
- [[Waterberging: de indicator en de sector|Waterberging]]

## Groen, bereikbaarheid en gezondheid
- [[Bereikbaarheid groen]]
- [[Bereikbaarheid banen]]
- [[Mortaliteit agv groenveranderingen]]

## Verantwoording

- #658 de tabelregel naast elke kaart, met de regio-indeling uit ModelParameters/Advanced.
- #705 de landsdekkende tabel naast de regionale.
- #748 de somkolommen op de toewijzing van de indeling op 25 meter.
- #760 de vier landschapsgebieden als afzonderlijke indelingen.
- #824 de export per zichtjaar ontkoppeld en de tabellen uit de geschreven kaarten.
- #828 de basisjaartabel, de claimreeks, de tweedeling nat en droog en de basisjaararealen.
- #836 de woningvoorraad naar bouwjaarklasse als kaarten en kolommen in beide tabellen.
