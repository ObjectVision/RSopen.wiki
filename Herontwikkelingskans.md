Terug naar [[Geschiktheid]]

------

De herontwikkelingskans bepaalt welke bestaande woningen in een zichtjaar aan de beurt zijn om gesloopt en vervangen te worden door een ontwikkelpakket van het model. Het is een apart mechanisme naast het exploitatiesaldo: het saldo zegt wat herontwikkeling op een plek oplevert, de kans zegt of het perceel er in dit zichtjaar aan toe is. Deze pagina beschrijft hoe de kans wordt berekend, wat er met een vrijgekomen perceel gebeurt en waar de parameters staan. Hoe het saldo is opgebouwd staat op [[Exploitatiesaldo wonen|Exploitatiesaldo-wonen]], de zeef op [[Beschikbaarheid]] en de ladder op [[Tredes]].

## Waarom een aparte kans

Het exploitatiesaldo alleen is geen rem op sloop. Een uitbreidingslocatie zonder verwervingskosten wint bijna altijd op saldo van een bebouwd perceel, en waar herontwikkeling wel loont laat het saldo in een zichtjaar elke rendabele plek tegelijk wijken. In werkelijkheid komt per jaar een klein deel van de voorraad aan de beurt, en welke percelen dat zijn hangt mede af van kenmerken die geen geld zijn: de bouwperiode, het energielabel, wie er woont. Het model houdt die twee vragen daarom uit elkaar. De kans beslist over het perceel, het saldo over het pakket.

## De eenheid: het kadastrale perceel

De kans wordt per kadastraal perceel met woningen berekend, dezelfde eenheid waarover het saldo de verwervings- en sloopkosten uitsmeert (zie [[Exploitatiesaldo wonen|Exploitatiesaldo-wonen]]). Wie sloopt koopt het perceel als geheel, dus het perceel komt als geheel vrij, met de cellen zonder woningen erbij. Een cel met woningen die in geen perceel ligt valt buiten de kans en blijft beschikbaar zoals elke andere cel. Elk perceel ligt in een zone, stad of platteland, naar de omgevingsadressendichtheid van de buurt waarin de meerderheid van zijn cellen ligt; de grens staat in `ModelParameters/Wonen/Eigendom/OAD_Stedelijk`.

## De schatting

De kans komt uit de schatting van herontwikkeling in het EconLogic-paper (VU, in voorbereiding), op alle sloop-nieuwbouw in de BAG over een venster van twaalf jaar. Die schatting heeft twee stappen. De eerste stap beschrijft welk ontwikkeltype een ontwikkelaar kiest als hij herontwikkelt, als keuze tussen zes typen (de herbouw van een vrijstaande woning, een vrijstaande woning op een groot kavel, twee-onder-een-kap, rij, en appartementen in middelhoge en in hoge dichtheid), op de residuele waarde per hectare van elk type en een constante per type. De tweede stap beschrijft de kans dat een perceel binnen het venster wordt herontwikkeld, als een logit op de waarde van herontwikkeling uit de eerste stap (de inclusive value van de pakketkeuze) en op de kenmerken van het perceel en zijn omgeving. Beide stappen zijn apart geschat voor de stad en voor het platteland.

De termen van de tweede stap, per zone:

| term | wat hij meet |
|---|---|
| constante | de log-odds van een perceel waarvan alle andere termen nul zijn |
| inclusive value | de waarde van herontwikkeling: de logsom over de zes ontwikkeltypen van het nut van het beste pakket van dat type |
| verwervingskosten per hectare perceel | de hedonische waarde van de woningen op het perceel, in miljoen euro per hectare perceel |
| perceeloppervlak | de log van het oppervlak van het perceel in hectare |
| eigenaar-bewoners | het aandeel koopwoningen rond het perceel in procentpunten, uit de CBS-vierkanten van 100 meter: wie herontwikkelt waar veel eigenaren wonen, moet van veel eigenaren kopen |
| sociale huur | het aandeel sociale huur in de woningvoorraad van de buurt in procentpunten |
| rijksbeschermd stads- of dorpsgezicht | ligt een cel van het perceel in zo'n gezicht |
| bouwperiode | het effect van de bouwperiode van de woningen, ten opzichte van 2002 en later; wat voor 1966 staat gaat veel vaker dan wat erna staat |
| energielabel | het label van de woningen ten opzichte van wat bij hun woningtype en bouwperiode gewoon is |

De coefficienten staan in `ModelParameters/Wonen/Herontwikkelingskans`, per zone onder `Stedelijk` en `Landelijk` en per bouwperiode onder `Bouwperiode`, met de specificatie en de jaargang van de BAG in de `Source`. De prijsvolatiliteit uit de schatting is weggelaten omdat zij niet significant is.

## Van schatting naar model

Twee dingen moesten anders dan in de schatting. De verwervingskosten per hectare delen door het oppervlak van het perceel en niet door de voetafdruk van de panden, want de sites van de schatting zijn clusters van panden met het erf erbij, en per hectare voetafdruk komt een perceel een factor drie te hoog uit. En de waarde van herontwikkeling neemt per ontwikkeltype het beste pakket van de variant, zoals de schatting dat doet, en niet de logsom over alle pakketten. Het nut van een pakket komt uit dezelfde posten als het saldo, met de sloop maar zonder de verwerving, want die is de eigen term van de kans.

De waarde van herontwikkeling hangt aan de ontwikkelpakketten van de variant en staat daarom aan de variantkant (`Templates/VariantData_T/Herontwikkelingskans`); de vaste termen staan in `BaseData/Suitabilities/Herontwikkelingskans`.

## Van kans naar zichtjaar

De schatting geeft de kans dat een perceel binnen het venster van twaalf jaar wordt herontwikkeld. Het model rekent die om naar een jaarlijkse kans, als een constante hazard, en vermenigvuldigt die met het deel van de sloop-nieuwbouw dat netto woningen toevoegt (`Verdichtingsaandeel`, per zone). Dat laatste is nodig omdat de schatting elke sloop-nieuwbouw telt, ook de een-op-een vervanging van een woning door een woning, en die stroom modelleert het model apart; zie [[de vervangingsstroom|Sloop-en-nieuwbouw-van-woningen#de-vervangingsstroom]].

Per zichtjaar volgt daaruit de cumulatieve kans dat het perceel voor het eind van dat zichtjaar is herontwikkeld. De blootstelling waarover de jaarlijkse kans geldt is de som van de periodes tot en met het zichtjaar, elk maal de labelfactor aan haar begin: het effect van het energielabel krimpt lineair naar nul in `ModelParameters/Wonen/Energielabel/KrimpJaar`, omdat het model het label van het basisjaar vasthoudt terwijl de voorraad door renovatie naar de goede labels toegroeit.

Elk perceel krijgt een vaste trekking tussen nul en een, met de seed in `Trekking_Seed`, dus in elke run en elke variant dezelfde. Het perceel komt vrij in het eerste zichtjaar waarin zijn cumulatieve kans die trekking haalt, en blijft daarna vrij. Over alle percelen samen is de verwachting precies de som van de kansen. Een perceel met een rijksmonument komt nooit vrij (`SourceData/Omgevingsrecht/Rijksmonumenten`).

Het niveau van de kans is niet op de BAG geijkt: het volgt uit de constante van de schatting. De controlewaarde `herontwikkeling_verwacht_per_jaar` in `Diagnose/ChecksBasisjaar` legt de verwachte herontwikkeling per jaar, in woningen van de basisjaarvoorraad, naast de sloop op winstlocaties in de BAG.

## Wat er met een vrijgekomen perceel gebeurt

Een perceel dat vrijkomt is beschikbaar voor wonen; of het model er bouwt beslist het saldo, en welk pakket ook. Vier dingen zijn op zo'n perceel anders dan op een gewone cel.

1. De ladder. De cellen van vrijgekomen percelen vormen de bovenste as van de woonladders (`HerontwikkelingK` in `VariantParameters/Tredes`), zodat de allocatie een vrijgekomen perceel bebouwt voordat zij elders uitbreidt. Zonder die as wint een uitbreidingslocatie zonder verwervingskosten bijna altijd op saldo en blijft het perceel liggen. Zie [[Tredes]].
2. De vormtoets. De eis dat nieuwbouw een cluster van een minimale omvang vormt, met genoeg gealloceerde buren, geldt niet op een vrijgekomen perceel (`Iter_Allocatie/IsVrijgekomenPerceel`). Die toets is bedoeld tegen linten en snippers in het landschap; een perceel met bestaande woningen ligt al in bebouwd gebied en is vaak maar een of twee cellen groot.
3. De zeef. In de basisjaarzeef gelden op een vrijgekomen perceel alleen de regels die ook binnen harde plancapaciteit gelden, plus de zeerharde restrictielaag (`Zeef_Basisjaar_T/IsRestrictief_OpVrijgekomenPerceel`). De restricties die een hard plan opheft, zoals de milieuzonering, de bodemtoetsen en het landschap, zitten al in de kans: die is geschat op alle sloop-nieuwbouw in de BAG, ook in die zones, en de zeef zou ze anders dubbel tellen. Evident benut geldt er ook niet, want op een perceel met woningen zegt die laag alleen dat de openbare ruimte of de bodemstatistiek de cel domineert. Zie [[Beschikbaarheid]].
4. Het dichtheidsmaximum. De zeef per ontwikkelpakket toetst de dichtheid van het pakket aan de maximale dichtheid van de omgeving, een blokdichtheid die over twee kilometer is geglad en in de stad meestal onder de dichtheid van het perceel zelf ligt, terwijl een pakket op een bebouwd perceel juist dichter moet zijn dan wat er stond. Op een vrijgekomen perceel geldt daarom het ruimste van dat maximum en `MaxDichtheidFactorVrijPerceel` maal de eigen dichtheid van het perceel. De waarde van die factor volgt de dichtheidssprong bij sloop-nieuwbouw in de BAG (#869). Zie [[Dichtheid]].

Een cel met woningen op een perceel dat nog niet aan de beurt is, is voor wonen niet beschikbaar (`Zeef_T/Impl/PerceelNietAanDeBeurt`). De kans vervangt daarmee voor wonen de sloopleeftijdstoetsen en de energielabelgrens van de zeef; voor de andere sectoren blijven die bestaan.

## Waar het staat

| Onderdeel | Plaats |
|---|---|
| de vaste termen per perceel, de zone en de trekking | `BaseData/Suitabilities/Herontwikkelingskans.dms` |
| de waarde van herontwikkeling, de kans en de beschikbaarheid per zichtjaar | `Templates/VariantData_T/Herontwikkelingskans.dms` |
| de coefficienten, het venster, het verdichtingsaandeel, de ontwikkeltypen en de dichtheidsfactor | `ModelParameters/Wonen.dms`, container `Herontwikkelingskans` |
| de as in de woonladder | `VariantParameters/Tredes.dms` (`HerontwikkelingK`) en `Templates/Allocatie/Zichtjaar_T.dms` |
| de vrijstelling van de vormtoets | `Templates/Allocatie/Iter_T/Iter_Allocatie.dms` |
| de zeef | `Templates/Beschikbaarheden/Zeef_T.dms`, `Zeef_Basisjaar_T.dms` en `Zeef_Wonen_perOP_T.dms` |
| het energielabel en het koopaandeel als termen | `BaseData/Suitabilities/Energielabel.dms` en `Koopaandeel.dms` |
| de controlewaarde | `Diagnose.dms`, rij `herontwikkeling_verwacht_per_jaar` |
