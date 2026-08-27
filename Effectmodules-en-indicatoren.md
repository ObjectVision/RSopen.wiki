Overzicht van de effectmodules en indicatoren in RSopen, gegroepeerd per thema.

De indicatoren worden per casus en per zichtjaar uitgerekend en staan onder `/Indicatoren/<casus>/Zichtjaren/<zichtjaar>/`, plus een basisjaarversie onder `/Indicatoren/<casus>/Basisjaar/`. Een casus is een scenario plus een variant, bijvoorbeeld `WLO_hoog_NbSGenuanceerd`. Welke varianten er zijn, hoort bij de toepassing en niet bij het model: [[Toepassing NL2120|Toepassing-NL2120]] rekent met BAU, BAU2, NbSMax en NbSGenuanceerd, de Ruimtelijke Verkenningen 2023 en de proeftoepassing Friesland met andere. Variantnamen op deze pagina's zijn dus voorbeelden; zie Deel III voor de toepassingen.

## Uitvoer en export

Elke indicator schrijft zijn kaarten als GeoTIFF weg in `%LocalDataProjDir%/Indicatoren/<casus>/`, met het zichtjaar en het studiegebied in de bestandsnaam. Kaarten van het basisjaar gaan naar de basisjaarmap.

Daarnaast bundelt `Templates/Indicatoren_T/Export.dms` de indicatoren die voor een oplevering nodig zijn, inclusief de regionale aggregaties per provincie en voor heel Nederland. Die bundel schrijft standaard het laatste zichtjaar weg. Wie een eerder zichtjaar of het basisjaar wil exporteren, zet de omgevingsvariabele `ExportZichtjaar`; een configuratiewijziging is daar niet meer voor nodig.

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
- [[Uitkoop en sloopkosten|Uitkoop-en-sloopkosten-nieuwe-natuur]]
- [[Funderingsschade]]

## Klimaat, water en bodem
- [[CO2 uitstoot veengebieden (mbv SOMERS)|CO2 uitstoot veengebieden]]
- [[Koolstofopslag en vastlegging|Carbon Storage and Sequestration]]
- [[Overstromingsschade (mbv HIS-SSM)|Overstromingsschade]]
- [[Waterberging in bebouwd gebied|Waterberging-in-bebouwd-gebied]]

## Groen, bereikbaarheid en gezondheid
- [[Bereikbaarheid groen]]
- [[Bereikbaarheid banen]]
- [[Mortaliteit agv groenveranderingen]]
