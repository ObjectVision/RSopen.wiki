Dichtheid bepaalt hoeveel actoren of objecten per eenheid oppervlak aan een locatie worden toegewezen. Het is een van de meest invloedrijke onderdelen van het model: hogere dichtheden leiden tot meer binnenstedelijke ontwikkeling en minder uitbreiding, en vice versa. Deze pagina beschrijft per sector hoe dichtheden worden berekend, welke parameters daarbij een rol spelen en welke aannames daaraan ten grondslag liggen.

## Rol in het model

Dichtheid wordt gebruikt in fase 4 van de pre-allocatiestappen (zie [Modelstructuur op hoofdlijnen](Modelstructuur-op-hoofdlijnen)). Zodra de allocatie een locatie toewijst aan een subsector, bepaalt de dichtheid hoeveel woningen, banen of megawatt op die locatie worden gerealiseerd. De dichtheid bepaalt daarmee indirect ook hoeveel locaties nodig zijn om een regionale claim te vervullen: bij hogere dichtheid zijn minder locaties nodig.

Dichtheden zijn variant-specifiek en worden ingesteld via `VariantK.dms` en de ontwikkelpakketten. Bij werken verandert daarnaast per zichtjaar het aantal banen in de bestaande werkcellen; zie Banen in bestaande werkcellen hieronder.

## Woningdichtheid

De woningdichtheid (woningen per hectare) wordt per subsector (woningtype × eigendomsvorm) bepaald via ontwikkelpakketten. Een ontwikkelpakket specificeert per woningtype de dichtheid op netto-buurtniveau, die vervolgens wordt vertaald naar celniveau.

### Ontwikkelpakketten

De ontwikkelpakketten zijn gedefinieerd in `VariantParameters/Ontwikkelpakketten/NettoBuurt/` en worden per variant samengesteld via de kolom `OP_Aanvulling` in `VariantK.dms`. Die kolom wijst een aanvullingsblok aan: de set van een variant is de default-set met de eigen rijen van die variant erachter, of alleen de default wanneer de kolom `geen` zegt. Een variant draagt zo alleen de pakketten die bij haar horen, en de zeef hoeft geen variantvreemde pakketten per cel uit te sluiten. Elk pakket legt een woningtype vast (eengezins of meergezins, en daarbinnen rij, twee-onder-een-kap, vrijstaand of appartement) en daarmee een dichtheid in woningen per hectare op netto-buurtniveau.

De netto buurt is het enige schaalniveau dat de pakketten kennen; een bruto buurt met tarra is er niet. De netto buurt is het woonterrein: de kavels met de woningen en de openbare ruimte ertussen, met straten, buurtgroen en water. Wijkparken en wijkwater horen er niet bij, en die alloceert het model ook niet als wonen. Dat de pakketten op die schaal zijn gedacht, blijkt uit de vrijstaande en twee-onder-een-kappakketten: hun dichtheid en kavel passen bij het woonterrein van gerealiseerde nieuwbouwbuurten en niet bij de wijk eromheen.

De dichtheid is overigens geen ingevoerde kolom maar een afgeleide: FSI maal tienduizend gedeeld door het bruto vloeroppervlak per woning, en dat laatste volgt weer uit de woninggrootte en de vormfactor. Wat een pakket verder vastlegt en hoe het winnende pakket per cel wordt gekozen staat op [[Uitwerking wonen|Uitwerking-wonen]].

### Maximale woningdichtheid

Naast de dichtheid uit het ontwikkelpakket gelden er bovengrenzen die locatiespecifiek zijn. De maximale woningdichtheid wordt opgebouwd uit meerdere componenten:

1. Waargenomen dichtheid in het basisjaar, berekend op meerdere schaalniveaus (cel, buurt, wijk, gemeente, NVM-regio, COROP, provincie). Per cel wordt het maximum van deze niveaus genomen.

2. Dichtheidsfactoren: vermenigvuldigingsfactoren die de waargenomen dichtheid verhogen op basis van locatiekenmerken. Per combinatie van woningtype (EG/MG) en locatiekenmerk wordt een factor ingesteld:

   - `DichtheidFactorGeneriek`: basisfactor, geldt overal. Bestaat net als de locatiespecifieke factoren in drie smaken: `_EG`, `_MG` en `_NietWonen`. In de toepassing NL2120 staat hij op 1,0, met een uitzondering: eengezins in de twee NbS-varianten staat op 0,80. Die getallen horen bij het project en niet bij de methode.
   - `DichtheidFactorOV`: bij nabijheid van een railhalte
   - `DichtheidFactorWater`: bij nabijheid van groot water binnen bestaand bebouwd gebied
   - `DichtheidFactorBevKern100kPlus/20kPlus/20kMin`: bij ligging in of rond een bevolkingskern van die grootte, zie [De factoren voor de kerngrootte](#de-factoren-voor-de-kerngrootte)

   Elk van de locatiespecifieke factoren bestaat in drie smaken: eengezins, meergezins en niet-wonen. Ze worden additief gecombineerd, niet multiplicatief: de uiteindelijke factor is `1 + (OV - 1) + (Water - 1) + (Kern - 1) + (Generiek - 1)`. Van de drie kernfactoren telt er hooguit een mee; een cel valt in de grootste categorie die van toepassing is. De omgevingskenmerken staan op 25 meter; omdat de maximale woningdichtheid een blokgrootheid is, wordt de factor over de zestien cellen van het blok van 100 meter gemiddeld.

   De uitkomst wordt niet rechtstreeks als plafond gebruikt. De waargenomen dichtheid maal de factor wordt eerst ruimtelijk uitgesmeerd met een afstandsgewogen potentiaal over 2000 meter, zodat een enkele hoge cel geen scherpe piek in het plafond geeft, en daarna afgezet tegen de minimumdichtheid. Het maximum staat op `AllocDomain`, dus op 100 meter.

3. Landschapsbeperkingen: in mooi en zeer mooi landschap gelden afzonderlijke maxima (`MaxDichtheidInMooiLandschap`, `MaxDichtheidInZeerMooiLandschap`).

4. Minimale dichtheden: het plafond zakt nooit onder de laagste dichtheid die de ontwikkelpakketten van dat woningtype kennen. Binnen de buffer rond een bevolkingskern (`Bevolkingskern_Bufferstraal`, een kilometer) is de ondergrens ten minste de dichtheid van het minst dichte rijpakket van de subsector, als die er een heeft: aan de kernrand komt de uitbreidingswijk met rijwoningen, en zonder die grens zou een dun bebouwde omgeving rij daar uitsluiten, zodat twee-onder-een-kap dezelfde grond kreeg. De ondergrenzen komen uit de pakketten zelf en niet uit een aparte variantparameter per woningtype.

5. Vrijgekomen percelen: op een kadastraal perceel dat de [[Herontwikkelingskans]] voor wonen heeft vrijgelaten geldt het ruimste van het omgevingsmaximum en `ModelParameters/Wonen/Herontwikkelingskans/MaxDichtheidFactorVrijPerceel` maal de dichtheid van het perceel zelf. Het omgevingsmaximum is over twee kilometer geglad en ligt in de stad meestal onder de dichtheid van een bebouwd perceel, terwijl een pakket daar juist dichter moet zijn dan wat er stond; zonder die ruimte past er op zo'n perceel geen pakket.

Het maximum werkt als een rem en niet als een doel. Een pakket waarvan de dichtheid boven het maximum van zijn blok uitkomt, valt voor die cel in de zeef af (`Zeef_Wonen_perOP_T/Impl/Dichtheid`), en de allocatie kiest op het saldo tussen de pakketten die overblijven. Bij meergezins is het dichtste pakket dat overblijft bijna altijd ook het pakket met het hoogste saldo. Daar bepaalt de rem dus de dichtheid van de nieuwbouw vrijwel rechtstreeks, tot aan het dichtste pakket van de set; boven dat pakket kan het model niet bouwen, hoe ruim de rem ook is.

### De factoren voor de kerngrootte

Nieuwbouw is vaak veel dichter dan wat er al omheen staat, vooral meergezins in en rond de grotere kernen. Een rem die alleen de dichtheid van de omgeving toelaat, houdt daar de nieuwbouw onder de bouwpraktijk, en wat de stad dan niet kwijt kan loopt over naar de rest van de regio (zie [[Overflow]]). Daarom heeft de factor voor de kerngrootte een waarde per woningtype (`_EG` en `_MG`). De ijking op de BAG geeft voor meergezins in de grotere kernen een veel hogere factor dan voor eengezins.

De factoren zijn geijkt op de werkelijke nieuwbouw. De ijking legt de nieuwe woningen uit de BAG van een periode van tien jaar per blok van 100 meter naast de rem die het model rekent uit de woningvoorraad aan het begin van die periode. Dat gebeurt per woningtype en per kernklasse, met de factoren voor OV en water zoals ze in het model staan en met de ondergrens van de vrije sector. Per kernklasse zoekt de ijking de factor waarbij 90 procent van de nieuwe woningen van dat type onder de rem blijft. De Descr van elk van de zes kernfactoren voor wonen in `VariantK.dms` noemt die waarde, landelijk en voor Noord- en Zuid-Holland, zodat wie een variant inregelt kan zien of een factor onder of boven de bouwpraktijk ligt. Een variant mag daar bewust van afwijken. Zo kan een factor onder de ijkwaarde blijven waar de meting buiten het bestaand bebouwd gebied onzeker is en een hogere factor het meergezins aan de rand van de dorpen dichter maakt.

Een voorbeeld, bij de ijking op de nieuwbouw van 2012 tot en met 2021 uit de BAG-levering van 8 oktober 2026: voor meergezins bleef 90 procent onder de rem bij een factor van 4,38 in kernen vanaf 100.000 inwoners en 2,43 in kernen van 20.000 tot 100.000; voor eengezins lag die factor in elke kernklasse onder 1,25. In de kleinste kernklasse kwam meergezins landelijk op 2,75 uit en in Noord- en Zuid-Holland op 1,37. Die getallen horen bij die levering en niet bij de methode.

De rem rekent in woningen per hectare, de eenheid van de claim en van de pakketten. Een rem op vloeroppervlak zou andere en veel kleinere factoren vragen, omdat nieuwe woningen kleiner zijn dan de woningen in de voorraad eromheen.

### MinimumDichtheidToename_Wonen

De parameter `MinimumDichtheidToename_Wonen` stelt een ondergrens aan de relatieve dichtheidstoename. Het referentiepunt is niet de stand aan het begin van het zichtjaar maar de basisjaarstate: de toets deelt per cel van 25 meter het verschil tussen de potentiële stand en de basisjaarstand door die basisjaarstand, en dat in elk zichtjaar opnieuw. Op een kadastraal perceel met een pand is die basisjaarstand het gemiddelde over de cellen van het perceel, zodat een flat met haar groen als geheel wordt getoetst en niet per cel. Een cel komt alleen in aanmerking voor woningbouw als die relatieve toename boven de drempel uitkomt. Op greenfield, waar de basisjaarstand nul is, geldt de toets niet: daar valt niets te verliezen. Op een perceel dat de [[Herontwikkelingskans]] heeft vrijgelaten volstaat elke toename: de kans is geschat op sloop-nieuwbouw met netto meer woningen, en de drempel zou op een dicht perceel elk pakket uitsluiten. Dit voorkomt dat het model marginale verdichtingen doorvoert die in de praktijk onrealistisch zijn. De drempel staat per variant in `VariantK.dms`; in BAU en bijvoorbeeld in alle varianten van de toepassing NL2120 is dat 0,10, oftewel tien procent.

## Werkdichtheid

De werkdichtheid wordt uitgedrukt in m² pandfootprint per hectare en is conceptueel anders dan de woningdichtheid: ze wordt niet voorgeschreven via pakketten, maar afgeleid uit waargenomen verhoudingen tussen pandfootprint en banen.

### Pandfootprint per baan

De kernberekening is de pandfootprint per baan (`PandFootprint_baan.dms`). Per Jobs6-subsector (industrie, bouw, logistiek, detailhandel en consumentendiensten, zakelijke dienstverlening, overheid en kwartaire diensten) wordt de verhouding m² pandfootprint / aantal banen berekend. In de noemer tellen alleen de banen in cellen van 25 meter met een werkvoetafdruk (`IsWerkcel`): banen aan huis zitten in een woning zonder werkvoetafdruk en zouden nieuwe werkcellen te dicht maken. Dit kan op twee manieren:

- Smoothed (standaard): teller en noemer worden per cel uitgesmeerd met een potentiaalfunctie met afstandsverval over 5000 m, waardoor overgangen tussen regio's geleidelijk verlopen. Beide krijgen daarbij een ondergrens (`PandFootprint_Ondergrens`, `Job_Ondergrens`) om uitschieters uit de deling te houden.
- PerRegio: de verhouding wordt op NVM-regioniveau berekend en teruggeprojecteerd naar gridcellen. Dit geeft scherpe overgangen op de regiogrenzen.

De keuze wordt ingesteld via `ModelParameters/Werken/Type_m2perBaan`, die op `Smoothed` staat.

Voor zakelijke dienstverlening wordt de voetafdruk per baan daarna gedeeld door een factor voor de nabijheid van een railhalte (`BaseData/PandFootprint_baan.dms`, `Smoothed/OVFactor`):

```
Factor = 1 + OVOpslag_BanenPerM2_Zak × OV-nabijheid
```

De OV-nabijheid is de gladgestreken reistijdmaat tot een railhalte (`BaseData/Omgeving/OV_Reistijd/TotRailHalte/Smoothed`), gemiddeld per cel van 100 meter: 1 waar de nabijheid in het studiegebied het hoogst is en 0 ver van elke railhalte. Een kantoor bij een station krijgt zo meer banen per m² voetafdruk; ver van een railhalte blijft de voetafdruk per baan wat de omgeving geeft. `ModelParameters/Werken/OVOpslag_BanenPerM2_Zak` staat op 0,55. Hij is geschat op LISA 2022 in de BAG-panden van 2022, per blok van 100 meter met meer dan 100 m² kantoorvoetafdruk: de helling van de kantoorbanen per m² kantoorvoetafdruk op de OV-nabijheid, gedeeld door wat de voetafdruk per baan zonder deze factor geeft, gewogen met de voetafdruk. Op 0 doet de factor niets.

De factor heeft geen normering op de banen van het basisjaar nodig, want de banen in bestaande werkcellen lezen de voetafdruk per baan niet. Hij werkt op de nieuwe werkcellen en op de omzetting van de BAG-nieuwbouw in banen, zodat de allocatie en de nieuwbouw dezelfde banen per m² krijgen.

Het berekeningsjaar voor de pandfootprint-per-baan ratio is expliciet gekoppeld aan het LISA-peiljaar (`PandFootprint_per_job_calc_yr`). Dit waarborgt dat teller (pandfootprint uit BAG) en noemer (banen uit LISA) uit hetzelfde jaar komen. Zie [Tijdsdynamiek](Tijdsdynamiek) voor de achtergrond.

### Maximale werkdichtheid

Analoog aan wonen wordt de maximale werkdichtheid afgeleid uit waargenomen dichtheden in het basisjaar, vermenigvuldigd met een dichtheidsfactor: de pandfootprint per hectare per subsector op dezelfde schaalniveaus als bij wonen, het maximum daarvan maal de factor, uitgesmeerd over 2000 meter. Bij werken is er geen pakketdichtheid die daaronder blijft: die pandfootprint per hectare maal de banen per m² pandfootprint is de dichtheid waarmee de allocatie een cel vult. De hectares waarover die voetafdruk per hectare gemeten wordt (`NoemerBasisjaar` in `Templates/Densities.dms`), hangen af van de grondgebruiksklasse van de subsector. Voor industrie, bouw, logistiek en zakelijke dienstverlening, die tot de bedrijfsterreinen horen, zijn het de cellen op een bedrijfsmatig IBIS-terrein (zeehaventerrein, bedrijventerrein, platformgebonden bedrijvigheid en agribusinesscomplexen, `IsBedrijfsmatig` in `Classifications/Grondgebruik/IBIS`) uit de IBIS-jaargang van `LISA_StartYear`, zodat de grond uit hetzelfde jaar komt als de voetafdruk en de banen. Voor detailhandel en consumentendiensten en voor overheid en kwartaire diensten is het de CBS-klasse van het basisjaar, op 100 meter de dominante klasse uit de bodemstatistiek.

Ook de dichtheidsfactor hangt van die klasse af. Op bedrijfsterreinen geldt een vaste factor (`ModelParameters/Werken/DichtheidFactor_Bedrijfsterreinen`) in plaats van de generieke factor en de opslagen voor OV, water en kerngrootte. Hij staat op 1,00, zodat een nieuwe cel bouwt op de hoogste gemiddelde dichtheid van de bedrijfsmatige terreinen in de regio's rond de cel. Een ijking op de terreinen die tussen IBIS 2016 en IBIS 2023 bijkwamen (`Diagnose/Werken/IjkingDichtheid` en `batch/IjkDichtheidWerken.py`), geeft een lagere factor, maar daar heeft meer dan de helft van de grond nog geen voetafdruk: hij is nog niet bebouwd of in gebruik zonder pand. Waar er wel gebouwd wordt, bouwt de praktijk dichter dan het model. Voor detailhandel en consumentendiensten en voor overheid en kwartaire diensten volgen de factoren (`DichtheidFactorOV_NietWonen`, `DichtheidFactorWater_NietWonen`, etc.) dezelfde structuur als bij wonen; van de drie kernfactoren telt bij werken de hoogste.

De parameter `MinimumDichtheidToename_Werken` werkt op dezelfde manier, en ook hier is het referentiepunt de basisjaarstand en niet de stand aan het begin van het zichtjaar. Er is wel een verschil met wonen: bij werken is de noemer de hele werkgelegenheid in de cel die binnen bereik van de subsector ligt, en niet die van de subsector zelf. Dat is bewust, want de subsector die een cel wint sloopt alle andere die er staan; de toets werkt daarmee als een saldotoets die verlies voorkomt. Ook hier geldt: staat er niets, dan geldt de toets niet. De drempel staat in BAU en bijvoorbeeld in de toepassing NL2120 op 0,10.

### Banen in bestaande werkcellen

De pandfootprint per baan van een nieuwe werkcel blijft in elk zichtjaar die van het basisjaar; `Templates/Densities/DichtheidZichtjaar_T` geeft hem door van zichtjaar naar zichtjaar. Wat in de tijd verandert, is het aantal banen in de bestaande werkcellen. Voordat werken in een zichtjaar alloceert, gaan de banen van een subsector in een cel met een werkvoetafdruk maal

```
Factor = (1 - Verlies + Opvang × Groei) ^ jaren
```

met `Groei` de groei per jaar van de claim van de subsector in de regio van werken, zonder de banen aan huis, en `jaren` de jaren sinds het vorige zichtjaar, in het eerste zichtjaar sinds het basisjaar (`Templates/Allocatie/Zichtjaar_T`, `StateVoorAllocatie/Werkdichtheid`). Bij nul groei verliezen bestaande werkcellen het deel `Verlies` per jaar aan nieuwe of vernieuwde panden; van de groei vangen ze het deel `Opvang` op, en de rest gaat naar nieuwe werkcellen. Beide staan in `ModelParameters/Werken/Groeifactor` en zijn voor de zes subsectoren gelijk: `Verlies` op 0,0040 per jaar in het basisjaar en `Opvang` op 0,68. `VariantK.dms` neemt ze per variant over (`VerliesWerkdichtheid_<subsector>` en `OpvangWerkdichtheid`). Bij deze waarden blijft een bestaande werkcel in het basisjaar gelijk als de claim met 0,59 procent per jaar groeit.

`Verlies` daalt lineair van zijn waarde in het basisjaar naar nul in `ModelParameters/Werken/Groeifactor/JaarVerliesNul` (standaard 2040) en blijft daarna nul; dat jaar geldt voor alle varianten. Per zichtjaar rekent de regel met het gemiddelde over de jaren sinds het vorige zichtjaar, `Verlies` maal `DeelVerlies` in `DichtheidZichtjaar_T/Werkdichtheid`:

```
DeelVerlies = ((T - min(t_vorig, T))² - (T - min(t, T))²) / (2 × T × jaren)
```

met `T` de jaren van het basisjaar tot `JaarVerliesNul` en `t_vorig` en `t` de jaren sinds het basisjaar in het vorige en in dit zichtjaar. Dat gemiddelde benadert het product van de factoren per jaar. Dat het verlies zo afvlakt, is een keuze en geen schatting.

Wat de regel toevoegt, wordt per regio van werken begrensd op het tekort vlak voor de aanpassing, zodat de stand niet boven de claim komt; wat hij weghaalt, blijft onbegrensd en komt via de restclaim terug in de allocatie. Een cel zonder werkvoetafdruk, zoals een woning met banen aan huis, blijft gelijk. De schatting van beide waarden, de banen aan huis en het vertrek van banen bij een dalende claim staan op [[Uitwerking werken|Uitwerking-werken]].

### Thuiswerkverdikking bij kantoren

Voor zakelijke dienstverlening verschuift daarnaast de dichtheid van nieuwe cellen met de kantoorcoefficient. De verdikkingsfactor volgt uit de verhouding tussen het doel (`VariantK/Kantoorcoefficient`, in m² BVO per baan) en de coefficient in het basisjaar (`ModelParameters/Werken/m2BVO_job_Kantoor_Basisjaar`, 18,0 m² per baan: de waarde van 20 van voor corona maal 0,90, de verhouding tussen het gebruiksoppervlak per baan in kantoorpanden in 2023 en in 2019). De noemer is de basisjaarwaarde en niet een oudere waarde van voor de bureaudeling, omdat de pandvoetafdruk per baan waarop de factor aangrijpt uit het waarnemingsjaar komt: de bureaudeling van voor het basisjaar zit daar al in en zou anders dubbel tellen. De factor is een niveauverschuiving die elk zichtjaar opnieuw op de basisjaarwaarneming wordt gelegd en dus niet compoundt; de zichtjaarketen loopt via `Subsectoren0`, zonder de override.

Banen zijn exogeen en vormen de claim. Een ophoging van het aantal kantoorbanen in de bestaande cellen zou daarom rechtstreeks van de restclaim afgaan en de kantoorallocatie stilzetten. De bureaudeling landt in plaats daarvan als capaciteit in de bestaande voorraad, op de cellen waar kantoor in het basisjaar de werkstand domineert (`BaseData/StartState/KantoorDominantie`: een kantooraandeel van minstens `KantoorDominantieDrempel` en een werkstand van minstens `VerdikkingsMinimumStand_Kantoor`, zodat een eenmanszaak aan huis geen dominante cel oplevert). Het reguliere potentieel is een omgevingsgemiddelde (het maximum over de eigen cel en de regiogemiddelden, over 2000 m uitgesmeerd) en geen pandcapaciteit; een dichte kantoorcel heeft daardoor een potentieel onder haar eigen stand en zou nooit kunnen verdichten. Vier ingrepen op de dominante cellen:

* een ondergrens op het potentieel van de eigen werkstand maal de verdikkingsfactor, per cel van 25 meter in de potentiële stand (`Templates/PotentieleStates/PerSectorxSubsector_T/Ondergrens`); een celgrootheid, want op de hectare uitgesmeerd zou de werkstand van de dominante cellen over de lege buurcellen verdeeld raken en haalt de pandcel zelf de saldotoets per cel niet
* trede-voorrang boven greenfield (`Tredes/Werken/Zak_dienstverlening`) plus prioriteit 4 in de subsectorkeuze, zodat de subsector zijn eigen cellen vasthoudt
* het vervallen van de sloopleeftijd- en IBIS-vol-toetsen voor deze subsector in de zichtjaarzeef en van de evident-benut-toets en de energielabelgrens in de basisjaarzeef, want toewijzing is daar verdikking en geen sloop-nieuwbouw
* het laten staan van de woningen en de woonvoetafdruk wanneer de subsector zo'n dominante cel wint (`Allocatie_T/Impl/VerdringTenzijVerdikking_Expr`), om dezelfde reden: het pand blijft staan en wordt alleen voller gebruikt. Wint een werksubsector een cel waar zij in het basisjaar niet domineert, dan verdwijnen de woningen zoals bij elke sector die een cel overneemt

De ondergrens rekent met de totale werkstand van de cel en niet alleen met de kantoorstand, omdat een ondergrens op alleen de kantoorstand de dichtheidstoets van `MinimumDichtheidToename_Werken` pas haalt bij een kantooraandeel dat ruim boven de dominantiedrempel ligt (met de standaardwaarden ongeveer 0,96 tegenover 0,90); de ondergrens zou dan op de meeste dominante cellen niets doen.

Dezelfde constructie geldt voor overheid en kwartaire diensten (`BaseData/StartState/OverheidDominantie`), met een eigen ondergrens op de celstand (`VerdikkingsMinimumStand_Overheid`) en een vaste verdikkingsfactor (`ModelParameters/Werken/VerdikkingsFactor_Overheid`), omdat er voor die subsector geen coefficient is om de factor uit af te leiden.

### Minimaal beschikbaar land voor landbouw

De parameter `MinimaalBeschikbaarLand_Landbouw` in `VariantK.dms` stelt een drempel aan de beschikbare ruimte rond een cel: is het beschikbare aandeel van een schijf van 50 meter rond de cel van 25 meter kleiner dan de drempel, dan wordt de cel voor landbouw restrictief verklaard (`Zeef_T/GeeftOnvoldoendeRuimte_Landbouw`). De parameter is gedefinieerd als hectare per cel van 100 meter, dus als aandeel van een hectare, en wordt als aandeel van de schijf toegepast. De toets bestaat alleen voor landbouw, en de parameter wordt alleen uitgelezen wanneer landbouw als sector meedraait; anders is hij nul.

Voor de stedelijke functies is er geen ruimtetoets; voor werken vervult de vol-toets op IBIS (`HeeftGeenRuimteOpBedrijventerrein`) die rol in het zeehavengebied. In BAU en bijvoorbeeld in de toepassing NL2120 staat `MinimaalBeschikbaarLand_Landbouw` op 0,60 ha, gebaseerd op expert judgement.

### Dichtheid waterberging

De bergingscapaciteit van een cel is de bergbare waterschijf (`BaseData/Suitabilities/Waterberging/Diepte`, afgekapt op `Maximum_Waterschijf`) maal het celoppervlak van 625 m2. De potentiële stand leest die schijf per cel van 25 meter en niet als hectaregemiddelde: een gemiddelde zou een toegelaten cel niet haar eigen volume geven maar dat van haar buren, inclusief de cellen onder `Minimum_Waterschijf` die de zeef er per cel uithaalt, en dan sluit de bergingsboekhouding per cluster niet op de kaart. `DichtheidZichtjaar_T` levert daarnaast de dichtheid per hectare als informatief item; de allocatie leest die niet.

## Dichtheid zon en wind

Voor zon en wind worden dichtheden uitgedrukt in megawatt per hectare en zijn ze gebaseerd op technische kentallen, niet op waargenomen waarden.

### Zonne-energie

Het vermogen van een nieuw zonneveld is het piekvermogen per m2 paneel maal het oppervlak van de cel en de bedekkingsgraad: het deel van de grond dat met panelen bedekt is. De potentiële stand rekent dat per cel van 25 meter en niet op de hectare (`Templates/PotentieleStates/PerSectorxSubsector_T`), zodat een parkeerterrein of een plas van een paar cellen zijn eigen bedekking krijgt.

Het piekvermogen per m2 paneel is het rendement van het paneel maal de instraling van 1000 W/m2 waarop het piekvermogen gemeten wordt (`ModelParameters/Zon/Instraling_STC`). Het rendement hangt af van het jaar waarin het paneel geplaatst wordt en komt uit het datasheet voor zon-pv van de Danish Energy Agency (`ModelParameters/Zon/Rendementcurve`):

| Jaar van plaatsing | Rendement | Piekvermogen per m2 paneel |
|---|---|---|
| 2025 | 0,24 | 240 W |
| 2030 | 0,25 | 250 W |
| 2035 | 0,27 | 270 W |
| 2040 | 0,29 | 290 W |
| 2050 | 0,32 | 320 W |

`ModelParameters/Zon/PerJaar` interpoleert lineair tussen deze jaren; een paneel van voor 2025 heeft het rendement van 2025 en een paneel van na 2050 dat van 2050. Een nieuw zonneveld krijgt de panelen van het zichtjaar waarin de allocatie het aan zon geeft.

De bedekkingsgraad hangt af van de soort grond en staat in `ModelParameters/Zon/Bedekkingsgraad`. `BaseData/Zonneladder/Bedekkingsgraad` geeft elke cel er een; valt een cel onder meer soorten, dan geldt de eerste in de tabel. Parkeerterreinen, wegbermen en plassen komen uit de kaarten van de zonneladder, omdat het BBG ze niet of alleen grof kent; hoofdwegen, water en landbouwgrond komen uit het BBG.

| Soort grond | Herkomst | Bedekkingsgraad |
|---|---|---|
| Parkeerterrein | zonneladder | 0,70 |
| Weg | wegbermen uit de zonneladder, hoofdwegen uit het BBG | 0,60 |
| Water | plassen uit de zonneladder, water uit het BBG | 0,25 |
| Landbouwgrond | landbouwklassen van het BBG | 0,40 |
| Overige grond | de rest | 0,40 |

De bedekkingsgraden komen van de Universiteit Utrecht. Voor de overige grond geldt de waarde van landbouwgrond, omdat er voor die grond geen eigen kental is. Als voorbeeld: een veld op landbouwgrond dat in 2040 gealloceerd wordt, heeft 1,16 MW per hectare grond.

Een bestaand zonnepark uit de BRT rekent in het basisjaar met een vermogen per hectare, `ModelParameters/Zon/Vermogen_ha`. Dat volgt uit de kentallen van RVO (2016), 0,6, 0,8 of 1,2 MW per hectare, en `Vermogen_ref` kiest er een; standaard is dat de bovengrens.

Panelen gaan mee tot `ModelParameters/Zon/Levensduur`, 25 jaar volgens de Universiteit Utrecht; het datasheet van de Danish Energy Agency noemt een technische levensduur van 40 jaar. Dan krijgt een veld de panelen van het jaar van vervanging, en na elke volgende levensduur opnieuw. Het paneeloppervlak blijft gelijk, dus het vermogen groeit met de verhouding tussen het rendement van het nieuwe en dat van het oude paneel (`ModelParameters/Zon/Vervanging`). Een vervanging telt mee in het eerste zichtjaar op of na het jaar van vervanging.

Een veld dat de allocatie aan zon geeft, is gebouwd in dat zichtjaar. Een park uit de BRT krijgt zijn bouwjaar uit vijf jaargangen van de BRT (`SourceData/Energie/Zon`): het vroegste jaar van de luchtfoto waarop het park is ingetekend, over de parken uit die jaargangen die minstens de helft van het kleinste van de twee bedekken (`ModelParameters/Zon/MinAandeelOverlapBouwjaar`). Dat bouwjaar is een bovengrens: 2019 betekent 2019 of eerder. Een park dat in geen enkele jaargang een tegenhanger heeft, krijgt het jaar van de jaargang die het model leest.

Geeft de allocatie de cel van een bestaand park opnieuw aan zon, dan is het vermogen dat er staat de ondergrens van het potentieel, met de vervangingen tot dat zichtjaar erin, zodat het park niet terugvalt naar het vermogen van een nieuw zonneveld. Zo'n park houdt zijn bouwjaar uit de BRT.

De parameter `ZonCombinerenMetBestaandGroen` in `VariantK.dms` bepaalt of zonnevelden mogen worden gecombineerd met bestaand groen landgebruik. Bij combinatie wordt het vermogen per hectare paneel op die cellen vermenigvuldigd met `FractieVermogenHaIndienZonCombinerenMetBestaandGroen`.

### Windenergie

De dichtheid van windturbines volgt uit het turbinetype, dat de variant per zichtjaar kiest (`Turbinetype_<jaar>` in `VariantK.dms`). Het type bepaalt het vermogen per turbine en, met zijn rotordiameter, de onderlinge afstand. De ruimtelijke plaatsing volgt een stempelpatroon met instelbare parameters voor het aantal rijen en de tussenruimte; zie [[Uitwerking overige sectoren|Uitwerking-overige-sectoren]].

## Verblijfsrecreatie

De dichtheid voor verblijfsrecreatie (recreatiewoningen per hectare) is per regio de marginale dichtheid uit de waargenomen trends: objecten erbij per jaar gedeeld door hectares erbij per jaar. Dat is de dichtheid waarmee nieuw terrein volgens de waarnemingen wordt bebouwd; de gemiddelde dichtheid van de hele voorraad, inclusief kampeerterreinen en ruim opgezette parken, ligt daar onder. Waar de hectaretrend vrijwel nul is valt de regio terug op die gemiddelde dichtheid. Er worden geen ontwikkelpakketten of groeifactoren toegepast.

## Overzicht parameters

De kolom Standaard toont de waarden in de NL2120-toepassing als voorbeeld; ze horen bij het project en niet bij de methode. Alleen de waarden voor de banen in bestaande werkcellen, de dichtheidsfactor op bedrijfsterreinen en de OV-opslag voor kantoorbanen komen uit `ModelParameters/Werken` op main, en die voor zon uit `ModelParameters/Zon` op main.

| Parameter | Sector | Eenheid | Standaard | Effect |
|-----------|--------|---------|-----------|--------|
| MaxDichtheidInMooiLandschap | Wonen | woning/ha | 100 | Bovengrens in mooi landschap |
| MaxDichtheidInZeerMooiLandschap | Wonen | woning/ha | 50 | Bovengrens in zeer mooi landschap |
| DichtheidFactorGeneriek_EG/_MG/_NietWonen | Wonen/Werken | factor | 0.80 tot 1.00 | Generieke vermenigvuldigingsfactor |
| DichtheidFactorOV_* | Wonen/Werken | factor | 1.10 tot 2.00 | Extra dichtheid nabij OV |
| DichtheidFactorBevKern*_EG | Wonen | factor | 1.10 tot 1.70 | Extra dichtheid voor eengezins in en rond een kern, naar kerngrootte |
| DichtheidFactorBevKern*_MG | Wonen | factor | 1.10 tot 3.00 | Extra dichtheid voor meergezins in en rond een kern, naar kerngrootte |
| MinimumDichtheidToename_Wonen | Wonen | fractie | 0.10 | Min. relatieve verdichting, per cel van 25 meter |
| MinimumDichtheidToename_Werken | Werken | fractie | 0.10 | Min. relatieve verdichting, per cel van 25 meter |
| MinimaalBeschikbaarLand_Landbouw | Landbouw | ha | 0.60 | Min. beschikbaar aandeel van een schijf van 50 meter rond de cel |
| VerliesWerkdichtheid_* (per subsector) | Werken | per jaar | 0.0040 | Verlies aan banen in bestaande werkcellen bij nul groei van de claim |
| OpvangWerkdichtheid | Werken | fractie | 0.68 | Deel van de groei van de claim dat bestaande werkcellen opvangen |
| Groeifactor/JaarVerliesNul | Werken | jaar | 2040 | Jaar waarin het verlies in bestaande werkcellen lineair op nul uitkomt |
| DichtheidFactor_Bedrijfsterreinen | Werken | factor | 1.00 | Dichtheidsfactor van de vier subsectoren op bedrijfsterrein, zonder opslagen |
| OVOpslag_BanenPerM2_Zak | Werken | factor | 0.55 | Extra kantoorbanen per m² pandvoetafdruk bij een railhalte |
| Rendementcurve | Zon | fractie | 0.24 tot 0.32 | Rendement van een paneel naar het jaar van plaatsing, van 2025 tot 2050 |
| Instraling_STC | Zon | W/m² | 1000 | Instraling waarop het piekvermogen van een paneel gemeten wordt |
| Bedekkingsgraad/* | Zon | fractie | 0.25 tot 0.70 | Deel van de grond dat een nieuw zonneveld met panelen bedekt, per soort grond |
| Levensduur | Zon | jaar | 25 | Na zoveel jaar krijgt een zonneveld nieuwe panelen |
| Vermogen_ha | Zon | MW/ha | 1.20 | Vermogen per hectare van een bestaand zonnepark uit de BRT in het basisjaar |


## De uitvoerindicator Dichtheid_Wonen

Naast de dichtheden die de allocatie sturen rapporteert het model per zichtjaar een dichtheidsindicator, `Dichtheid/Wonen` onder `/Indicatoren/<casus>/Zichtjaren/<jaar>`, weggeschreven als raster `Dichtheid_Wonen` en als regionale tabel. Die maat vraagt om een leesregel, want hij meet iets anders dan zijn naam suggereert.

De teller is de hele woningvoorraad van de cel, dus inclusief de woningen die er in het basisjaar al stonden, gedeeld door het aantal hectare van de cel. Het masker eromheen is beperkend: `AllocatieHeeftPlaatsgevonden` toetst of het veld `SubSector_rel` in de stand naar de sector wonen wijst, en dat veld is alleen gevuld waar na het basisjaar is gebouwd, door de allocatie of als BAG-nieuwbouw in de startstand. De andere cellen vallen weg. Het landelijke getal is vervolgens een ongewogen gemiddelde over de overgebleven cellen, dus een cel met twee woningen weegt even zwaar als een cel met tweehonderd.

Het getal is daarmee noch de dichtheid van de nieuwbouw, want de bestaande voorraad zit in de teller, noch de landelijke woningdichtheid, want de cellen zonder allocatie tellen niet mee. Lees het als: hoe dicht zijn, gemiddeld genomen, de cellen waar het model in dit zichtjaar of eerder iets heeft neergezet. Voor de dichtheid van de nieuwbouw zelf zijn de ontwikkelpakketten de bron; voor een landelijk beeld is er per zichtjaar en in het basisjaar `Dichtheid/Voorraad`, met dezelfde rekenregel op alle cellen met woningen of banen in plaats van op de gealloceerde cellen. Voor werken gelden `Dichtheid/Werken/Banen_ha` en `PandFootprint_ha` op precies dezelfde constructie, met hetzelfde voorbehoud.


## De inbreidingsindicator

Naast de dichtheid zelf rapporteert het model welk deel van de nieuwe woningen binnen bestaand bebouwd gebied terechtkomt. Die indicator staat onder `/Indicatoren/<casus>/Zichtjaren/<jaar>/Inbreiding` en levert twee landelijke fracties:

| Indicator | Betekenis |
|---|---|
| `FractieWoningenErbijInBestaandBebouwdGebied` | Aandeel van de woningen die erbij zijn gekomen, dat in bestaand bebouwd gebied ligt |
| `FractieWoningenErbijInBestaandGroenInBestaandBebouwdGebied` | Idem, maar op cellen die in het basisjaar groen waren binnen dat bebouwde gebied |

Beide delen bruto door bruto: de teller en de noemer tellen alleen de toename per cel (`WoningenErbij`), niet het netto verschil. Met het netto verschil kantelt de maat zodra er ergens gesloopt wordt en kan hij zelfs negatief worden. De netto verandering binnen bestaand bebouwd gebied staat er los naast als `NettoVeranderingInBestaandBebouwdGebied`; dat is een zinnig getal op zichzelf, maar geen inbreidingsaandeel.

Bestaand bebouwd gebied is hier `BegrenzingBebouwdGebied`, de eigen afleiding per peiljaar (`ModelParameters/BegrenzingBebouwdGebied_jaar`; in NL2120 het peiljaar 2022). Het is een begrenzing en niet de unie van alle cellen met een woning of werklocatie, want dan zou verspreide bebouwing als bebouwd gebied gelden. De verstedelijkingsindicator in [[Grondgebruiksverandering]] leest dezelfde begrenzing.

Het peiljaar raakt meer dan deze indicator alleen: via de grondproductiekosten werkt het door in de residuele waarde en daarmee in de allocatie zelf. Van peiljaar wisselen vraagt dus een volledige herberekening van alle zichtjaren.
