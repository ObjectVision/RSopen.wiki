Overzicht van de effectmodules en indicatoren in de RuimteScanner, gegroepeerd per thema.

De indicatoren worden per casus en per zichtjaar uitgerekend en staan onder `/Indicatoren/<casus>/Zichtjaren/<zichtjaar>/`, plus een basisjaarversie onder `/Indicatoren/<casus>/Basisjaar/`. Een casus is een scenario plus een variant, bijvoorbeeld `WLO_hoog_NbSGenuanceerd`. Welke varianten er zijn, hoort bij de toepassing en niet bij het model: [[Toepassing NL2120|Toepassing-NL2120]] rekent met BAU, BAU2, NbSGenuanceerder en NbSGenuanceerd, de Ruimtelijke Verkenningen 2023 en de proeftoepassing Friesland met andere. Variantnamen op deze pagina's zijn dus voorbeelden; zie Deel III voor de toepassingen.

## Uitvoer en export

De indicatoren schrijven hun kaarten als GeoTIFF weg in `%LocalDataProjDir%/Indicatoren/<casus>/`, met het zichtjaar en het studiegebied in de bestandsnaam. Kaarten van het basisjaar gaan naar de basisjaarmap. De bereikbaarheid van banen is een uitzondering: die rekent per buurt en staat in een GeoPackage. De tabellen en arealen hieronder zijn csv-bestanden.

Daarnaast bundelt `Templates/Indicatoren_T/Export.dms` de indicatoren die voor een oplevering nodig zijn. Die bundel schrijft standaard het laatste zichtjaar weg; een eerder zichtjaar kies je met de omgevingsvariabele `ExportZichtjaar`, zonder configuratiewijziging. Het basisjaar is geen exportjaar: elk exportitem leest de zichtjaarcontainer, en het basisjaar is een eigen container met een deel van de indicatoren. Wat daar wel een betekenis heeft staat in een eigen basisjaartabel, zie hieronder.

Naast elke geëxporteerde kaart staat ook een tabelregel. `Export/Tabellen/PerIndeling` (sjabloon `RegionaleIndicatoren_T`) heeft een kolom per indicator, geaggregeerd naar één regio-indeling die voor alle indicatoren tegelijk geldt. Welke dat is, staat in `ModelParameters/Advanced/IndicatorRegio_ref`: `NL`, `Provincie`, `COROP`, `Gemeente`, `NVM` of een van de vier landschapsgebieden `Landschap_Kust`, `Landschap_Rivieren`, `Landschap_Veen` en `Landschap_Zand`, de begrenzingen die de landschapsteams aanleveren (#760). Die vier overlappen elkaar, dus elk is een run met een eigen masker; zie [[Landschapsgebieden]]. Daarnaast schrijft elke run een tweede tabel, `NationaleIndicatoren`, die altijd landsdekkend is en niet van de schakelaar afhangt. De somkolommen tellen over de cellen die de indeling op 25 meter toewijst (`Per_AdminDomain_Fijn`); een landelijk getal uit de tabel kan daardoor iets afwijken van dezelfde som over de kaart. De keuze raakt alleen de tabellen; de kaarten blijven op celniveau en de landelijke totalen bij de indicatoren zelf, met achtervoegsel `_Per_NL`, staan er los van.

Met `ModelParameters/TabellenUitExport` aan, een omgevingsvariabele net als `ExportZichtjaar`, lezen de regionale en landelijke aggregaties de per-celkaarten terug die de export van hetzelfde zichtjaar heeft geschreven, in plaats van ze opnieuw te berekenen. Dat verandert de manier van rekenen en niet de uitkomst; een tabel per indeling hoeft zo de zware ketens van het zichtjaar niet nog eens te rekenen.

Twee tabellen zetten het basisjaar ernaast. `Basisjaar_NationaleIndicatoren` en `Basisjaar_Indicatoren_<indeling>` dragen de kolommen die in het basisjaar een betekenis hebben, met dezelfde namen en rekenregels als de zichtjaartabel: de stand van woningen, banen, inwoners en huishoudens, de woningvoorraad naar bouwjaar, de dichtheden, het gebruiksoppervlak en perceel per woning, de verharding, de piekbuiopgave, de bereikbaarheid van groen en van banen, en de overstromingsschade; niet wat een verandering, een cumulatief of een contante waarde sinds het basisjaar is. En `Claims_Reeks` geeft de ruimtevraag van het scenario als reeks: de stand van het basisjaar en daarna de claim per zichtjaar, landelijk, per woningsegment en voor banen.

Twee dingen vallen buiten de indicatorentabel, en dat is met opzet. [[Claimrealisatie]] hoort per allocatieregio van de betreffende sector, want daar wordt de claim ook opgelegd; die tabellen dragen naast de stand en de claim van het zichtjaar ook de stand van het basisjaar. En een landgebruikskaart is een klasse per cel en aggregeert niet naar één getal per regio maar naar een areaal per klasse. Die arealen staan in `Export/Grondgebruik`: `Landgebruik_Areaal` (hoofdklassen, basisjaar en zichtjaar landelijk), `LandgebruikNL2120_Areaal` en `LandgebruikHoofdklasse_Areaal` (per klasse, landelijk en per landschapsgebied), `LandgebruikNatDroog_Areaal` (de natuur samengevat tot nat, droog en nog om te vormen, op de tweedeling die `LU_NL2120` per klasse draagt) en van de laatste drie een `_Basisjaar`-tegenhanger met dezelfde kolommen.

## Bedragen in de tijd

De meeste kosten- en waarde-indicatoren hebben naast het nominale bedrag een tegenhanger met de netto contante waarde in het basisjaar, herkenbaar aan het achtervoegsel `_NCW`. Welke dat zijn, en hoe de factor per soort bedrag wordt bepaald, staat op [[Verdiscontering en netto contante waarde|Verdiscontering]].

## Grondgebruik en landbouw
- [[Landgebruikskaart]]
- [[Klassenindeling landgebruikskaart|Klassenindeling-landgebruikskaart]]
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
- Woondiensten: het gemiddelde gebruiksoppervlak en perceel per woning, per regio, uit de BAG en de BRK voor de bestaande voorraad en uit het ontwikkelpakket voor nieuwbouw
- [[Uitkoop en sloopkosten|Uitkoop-en-sloopkosten-nieuwe-natuur]]
- [[Kosten woningbouw|Kosten-woningbouw]]
- [[Grondexploitatie]]
- Kosten werklocaties: de extra ophoging tegen het water en tegen bodemdaling op gealloceerde werklocaties, zie [[Overstromingsschade (mbv HIS-SSM)|Overstromingsschade]]
- [[Funderingsschade]]

## Klimaat, water en bodem
- [[CO2 uitstoot veengebieden (mbv SOMERS)|CO2 uitstoot veengebieden]]
- Methaan: de uitstoot uit natte veenbodems in ton CO2-equivalent, naast de twee CO2-indicatoren en zonder er iets aan te veranderen
- [[Koolstofopslag en vastlegging|Carbon Storage and Sequestration]]
- [[Overstromingsschade (mbv HIS-SSM)|Overstromingsschade]]
- [[Piekbuiberging in bebouwd gebied|Piekbuiberging]]
- [[Regenwaterhergebruik]]
- [[Waterberging: de indicator en de sector|Waterberging]]
- [[Waterbom]]: de verdeling van wateroverlast bij een extreme bui over polders, met de gevolgen voor inwoners, waarde en schade

## Groen, bereikbaarheid en gezondheid
- [[Bereikbaarheid groen]]
- [[Bereikbaarheid banen]]
- [[Mortaliteit agv groenveranderingen]]
- Bevolking: inwoners en huishoudens per cel, waar de mortaliteit en de groennormtoets uit lezen; de opbouw staat op [[Mortaliteit agv groenveranderingen]]
