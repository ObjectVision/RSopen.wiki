Terug naar [[Effectmodules en indicatoren]]

------

De indicator bereikbaarheid groen beschrijft hoeveel openbaar groen er in de omgeving van woningen beschikbaar is. Het is een post-allocatie indicator: hij wordt per casus en per zichtjaar berekend op het toekomstig ruimtegebruik dat uit de allocatie volgt. De berekening staat in `Templates/Indicatoren.dms` (container `BereikbaarheidGroen`) en de bijbehorende templates `BereikbaarheidGroenBBG_T` en `BereikbaarheidGroenBGT_T`. Een geïnstantieerd resultaat staat bijvoorbeeld onder `/Indicatoren/WLO_hoog_BAU/Zichtjaren/Y2120/BereikbaarheidGroen`.

De indicator wordt op 25 m (AdminDomain) berekend en daarna geaggregeerd naar provincie.

## Twee groenbronnen

Het groen kan uit twee bronnen komen. Welke bron leidend is, wordt in de container ingesteld (`InDezeStudie`), standaard de BBG-variant.

- BBG-variant (`obv_BBG`): groen volgens de CBS-aggregatie uit de [[landgebruikskaart]] (`GroenInZichtjaar`). Het groen is hier een klasse: een cel is wel of niet groen, en valt onder een bepaalde groenklasse (`GroenK`, de groen-aggregatie van `CBSKlasse`).
- BGT-variant (`obv_BGT`): groen als oppervlak (m2 per cel) uit de BGT. Na allocatie wordt het groenoppervlak per cel afgeleid uit het terreingebruik van het gealloceerde ontwikkelpakket (wonen), of uit een groenfractie (werken, verblijfsrecreatie).

De rest van de berekening is voor beide varianten gelijk.

## Welke cellen tellen als groen

Niet al het groen telt mee. Een groencel kwalificeert alleen als (`Extent`):

- de cel tot een groenklasse behoort;
- de woningdichtheid niet hoger is dan `MaxWoningenInGroen` (5 woningen per ha), zodat dichtbebouwde cellen niet als openbaar groen meetellen;
- de cel binnen de beschouwde regio ligt;
- de cel deel uitmaakt van een aaneengesloten groengebied (bepaald met `district_8`, 8-connectiviteit) van minimaal `MinimumAaneengeslotenOppervlakte` (1 ha). Losse snippers groen vallen daarmee af.

## Welke woningen

De woningen waarvoor de bereikbaarheid wordt bepaald, zijn de woningen na allocatie (`Stand/Aantal_Woningen_Totaal`), maar alleen op cellen waar daadwerkelijk wonen is gealloceerd (`AllocatieHeeftPlaatsgevonden`). Zo telt het groenaanbod rond bestaande en nieuwe woonlocaties.

## Afstandsklassen

Bereikbaarheid wordt voor drie afstandsklassen bepaald (`Bereikbaarheid/AfstandGroen`), met bovengrenzen 300, 500 en 1000 m. Per afstandsklasse wordt met een ruimtelijke kernel (`potential` met een vlak kernel `Flat2` binnen de straal) per cel gesommeerd:

- de hoeveelheid kwalificerend groen in de omgeving (`Som_GroenInOmgeving`);
- het aantal woningen in de omgeving (`Som_WoningenInOmgeving`).

Anders dan bij de bereikbaarheid-banen-indicator wordt hier geen afstandsverval (distance decay) toegepast: binnen de straal telt alles even zwaar mee, daarbuiten niet.

## De drie indicatoren

Per afstandsklasse en per groenklasse worden drie indicatoren berekend (`Indicator`):

1. Groenaanbod: de totale oppervlakte groen (m2) binnen de straal rond cellen waar woningen aanwezig zijn.
2. Groenaanbod per woning: de oppervlakte groen binnen de straal afgezet tegen het aantal woningen in de cel (m2 per woning).
3. Drukte-gecorrigeerd groenaanbod per woning: de som van per-woning groenbijdragen binnen de straal, waarbij per groencel het aanwezige groen wordt gewogen naar het aantal omliggende woningen (m2 per woning). Hiermee wordt verdiscontering toegepast: groen dat door veel woningen wordt gedeeld telt per woning minder zwaar.

## Aggregatie en uitvoer

De celresultaten worden geaggregeerd per regio. De regio-indeling is de provincie (`SourceData/RegioIndelingen/Provincie`); daarnaast is er een totaal over de hele studie (`Totaal`). Binnen de groenklassen zijn er aggregaties voor alle groen samen (`Totaal`) en voor groen exclusief overig agrarisch gebruik (`TotaalExAgrarisch`).

De resultaten staan per casus en zichtjaar onder `/Indicatoren/<casus>/Zichtjaren/<zichtjaar>/BereikbaarheidGroen`.

## Verwante indicatoren

Groen rond woningen komt op meer plekken terug in het model:

- [[Mortaliteit agv groenveranderingen]]: gezondheidseffect van groen via de NDVI binnen 500 m.
- [[Woningwaarde agv groenveranderingen]]: effect van groen op de woningwaarde.
- Bereikbaarheid banen: dezelfde modeluitvraag, maar dan voor de bereikbaarheid van banen per vervoerstype (met afstandsverval). Nog geen eigen wikipagina.
