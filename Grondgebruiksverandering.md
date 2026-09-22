Terug naar [[Effectmodules en indicatoren]]

------

Deze pagina beschrijft de indicatoren die meten hoe het grondgebruik tussen het basisjaar en een zichtjaar verandert. Ze staan samen onder `/Indicatoren/<casus>/Zichtjaren/<jaar>/Grondgebruik/Verandering` (`cfg/main/Templates/Indicatoren/Grondgebruik.dms`).

Er zijn drie soorten uitkomsten:

- Vier bestemmingsindicatoren: verstedelijking, nieuwe natuur, verdwenen natuur en waterberging in het veen (#634, #635, #652).
- De verlieskant: verdwenen landbouw en verdwenen vruchtbare landbouwgrond, met per bestemming het deel dat op vruchtbare landbouwgrond terechtkomt. Die staan op [[Vruchtbare landbouwgrond]].
- De volledige overgangsmatrix van basisjaarklasse naar zichtjaarsector.

## De bestemmingsindicatoren

Elk van de vier is een kaart met per cel waar of onwaar, met daarnaast een oppervlak in hectare per regio (`Per_Regio`) en voor heel Nederland (`Per_NL`). Op welke indeling `Per_Regio` optelt is een instelling die voor alle indicatoren tegelijk geldt, `ModelParameters/Advanced/IndicatorRegio_ref`, met als keuzen heel Nederland, provincie, COROP, gemeente, NVM-regio en elk van de vier landschapsgebieden (kust, rivieren, veen en zand), die elkaar overlappen en daarom elk een indeling van één regel met een masker zijn. De keuze wordt per run gezet met de omgevingsvariabele `IndicatorRegio`; zonder die variabele is het heel Nederland, zodat de tabel uit één regel bestaat. Welke indelingen een toepassing draait staat op de toepassingspagina, zoals [[Toepassing NL2120]].

| Indicator | Definitie | Bron |
|---|---|---|
| `Verstedelijking` | De cel heeft in het zichtjaar een stedelijke sector en ligt buiten bestaand bebouwd gebied | De stand van de allocatie, via `Sector_rel` en de sectorvlag `IsStedelijk` |
| `NieuweNatuur` | De cel is natuur in het zichtjaar en was dat in het basisjaar niet | De landgebruikskaart `LandgebruikskaartNL2120` (`Write_Result_SA`), via de vlag `IsNatuur` op `LU_NL2120` |
| `WaterbergingVeen` | De cel is in het zichtjaar waterberging | De stand van de allocatie, via `Sector_rel` |
| `VerdwenenNatuur` | De cel was natuur in het basisjaar en is dat in het zichtjaar niet meer | De landgebruikskaart, via dezelfde vlag |

Alle vier zijn cumulatief ten opzichte van het basisjaar: zowel `Sector_rel` als de landgebruikskaart houden vast wat in eerdere zichtjaren is gebeurd. Verstedelijking, nieuwe natuur en waterberging hebben daarnaast een variant die het deel op vruchtbare landbouwgrond telt; verdwenen natuur heeft die niet.

Verstedelijking telt alleen buiten bestaand bebouwd gebied, want binnenstedelijke verdichting is geen ruimtebeslag. Bestaand bebouwd gebied is de eigen begrenzing van het model, `BaseData/Omgeving/UrbanContour`, afgeleid uit `SourceData/RegioIndelingen/BegrenzingBebouwdGebied` met het peiljaar `ModelParameters/BegrenzingBebouwdGebied_jaar`. Dat is dezelfde begrenzing als de zeef, de trede en de inbreidingsindicator lezen, zodat de verstedelijkingscijfers naast de inbreidingscijfers gelegd kunnen worden. Het peiljaar hoort dicht bij het basisjaar te liggen: een begrenzing met een peiljaar ver voor het basisjaar zou alles wat in de tussentijd is gebouwd als buitenstedelijk tellen.

Natuur is geen sector van de allocatie. Nieuwe natuur komt uit de oplegging in de variantdata (`VariantData/ExogeenOpleggen`), rechtstreeks uit een levering of door de natuurallocatie van de variant over de cellen verdeeld, en verschijnt daarom nooit in `Sector_rel`. Daarom leest de indicator de landgebruikskaart. Wat de kaart niet toont is het deel van een levering binnen bestaand bebouwd gebied, want de oplegging laat dat vervallen (`Opleggingsmasker/MagOpleggen`, #641); hoeveel dat is telt `ExogeenOpleggen/Opp_GespaardInBebouwdGebied`.

`VerdwenenNatuur` is de tegenhanger van `NieuweNatuur` en de evenknie van `VerdwenenLandbouw`. Het model legt bestaande natuur niet exogeen op: die grond is beschermd voor zover er een restrictie op ligt, en met de evident-benut-lijst `NbS` (`VariantParameters/EvidentBenut`, gekozen via `VariantK/EvidentBenutVariant_Wonen` en `EvidentBenutVariant_Werken`) gelden bos en open natuurlijk terrein bovendien als evident benut voor wonen en werken, maar waar dat niet zo is mag de allocatie er terecht. Deze indicator maakt zichtbaar wat dat kost. Zie [[Uitwerking natuur|Uitwerking-natuur]].

Waterberging leest de stand en niet de landgebruikskaart (#766). Op de stand tellen deze indicator en de bergingscapaciteit dezelfde cellen; op de kaart gaan de oplegging en bestaand water voor op de gealloceerde sector, zodat een deel van de gealloceerde berging daar niet zichtbaar is en een verschil tussen stand en basisdata als een sprong in de indicator zou verschijnen. Het water van de veenbouwstenen 9a en 9b wordt niet opgelegd maar aan de sector waterberging gelaten (#664), dus dat telt hier alleen mee waar die sector het alloceert. De sector wordt opgezocht op naam in plaats van rechtstreeks naar de klasse te verwijzen. De klassenset hangt aan de actieve sectoren in `ModelParameters/SectorAllocRegio`; staat waterberging uit, dan bestaat die klasse niet en zou een rechtstreekse verwijzing een parsefout geven. De opzoeking is dan leeg en de waterbergingsindicatoren zijn overal onwaar.

### Twee bronnen naast elkaar

Verstedelijking en waterberging lezen de stand van de allocatie, nieuwe en verdwenen natuur lezen de landgebruikskaart. Dat is een keuze per indicator (#766), maar het betekent dat een cel in beide bronnen anders kan staan: op de kaart gaat de oplegging voor op de gealloceerde sector, dus een cel die in de stand een stedelijke sector draagt en waar natuur is opgelegd telt als verstedelijking én als nieuwe natuur. Bij het optellen van de bestemmingsindicatoren hoort dus altijd de controle of ze elkaar overlappen. Voor de varianten op vruchtbare landbouwgrond doet het Diagnose-harnas dat in `grondbalans_bestemmingen`.

## De overgangsmatrix

Naast de bestemmingsindicatoren staat de volledige overgangsmatrix `VeranderingK`: elke combinatie van een basisjaarklasse (de CBS-hoofdklassen uit het Bestand Bodemgebruik) en een zichtjaarsector, met een naam in de vorm `Van_<basisjaarklasse>_Naar_<sector>`. Per combinatie is er een oppervlak in hectare voor heel Nederland (`Per_NL`) en per regio (`Per_Regio`), plus het aantal cellen (`count`). `Per_Regio` volgt hier dezelfde instelling `IndicatorRegio_ref` als de bestemmingsindicatoren.

De matrix is opgebouwd met een transitiecode: de basisjaarklasse plus tien maal de zichtjaarsector, beide vanaf 1 geteld. Daarmee is elke overgang een eigen klasse en is de kaart `LU_Mutatie` in één keer te tellen.

De matrix leest andere bronnen dan de bestemmingsindicatoren hierboven, en dat is de waarschuwing die er hoort te staan. De basisjaarkant is de CBS-hoofdklassenkaart uit het Bestand Bodemgebruik en niet de basisjaarlandgebruikskaart. De zichtjaarkant is de allocatiestand, `Stand/SubSector_rel`, en dus evenmin de landgebruikskaart. Alles wat exogeen wordt opgelegd komt daarom niet in de kolom Naar terecht: alle nieuwe natuur, en ook de landbouwstroom die de veenbouwstenen opleggen (#684). De matrix en de bestemmingsindicatoren tellen dus niet naar hetzelfde toe, en dat verschil is groter dan de overlap die hierboven onder Twee bronnen naast elkaar staat.

Daarnaast staat de groenindeling van basisjaar en zichtjaar naast elkaar (`Groen_Basisjaar` en `Groen_Zichtjaar`), waarbij een onveranderde cel zijn basisjaarwaarde houdt, landbouw naar overig agrarisch gebruik gaat en natuur naar natuur.

## Uitvoer

De negen kaarten van deze container worden per zichtjaar als GeoTIFF weggeschreven in `%LocalDataProjDir%/Indicatoren/<casus>/`, als 0 en 1 in een byte, onder de naam `<indicator>_<jaar>_<studiegebied>.tif`:

| Bestand | Inhoud |
|---|---|
| `Verstedelijking_<jaar>_<studiegebied>.tif` | Verstedelijking buiten bestaand bebouwd gebied |
| `NieuweNatuur_<jaar>_<studiegebied>.tif` | Cellen die natuur zijn geworden |
| `VerdwenenNatuur_<jaar>_<studiegebied>.tif` | Cellen die geen natuur meer zijn |
| `WaterbergingVeen_<jaar>_<studiegebied>.tif` | Cellen met gealloceerde waterberging |
| `VerstedelijkingOpVruchtbareLandbouwgronden_…`, `NieuweNatuurOpVruchtbareLandbouwgronden_…`, `WaterbergingVeenOpVruchtbareLandbouwgronden_…` | De drie bestemmingen, beperkt tot verdwenen vruchtbare landbouwgrond |
| `VerdwenenLandbouw_<jaar>_<studiegebied>.tif` | Cellen waar landbouw is verdwenen tussen het basisjaar en het zichtjaar |
| `VerdwenenVruchtbareLandbouw_<jaar>_<studiegebied>.tif` | Hetzelfde, beperkt tot ABCD-klasse A |

De tabelkolommen (`Per_Regio`, `Per_NL` en de twee verlieskolommen in de regionale indicatorenexport) lezen die kaarten via `Bron`: levend berekend, of met `ModelParameters/TabellenUitExport` teruggelezen uit de weggeschreven tifs, zodat een tabelrun de kaarten niet opnieuw hoeft te rekenen (#824). De exportbundel schrijft de kaarten daarnaast in haar eigen map en neemt de bestemmingsindicatoren, hun vruchtbare-landbouwgrondvarianten en de twee verlieskolommen op in de regionale indicatorenexport, zowel per regio als landelijk; ook die export leest `IndicatorRegio_ref`. Zie [[Effectmodules en indicatoren]] voor het overzicht.

## Verantwoording

De keuzes hierboven zijn gemaakt in de volgende issues; daar staat de afweging en de meting die eraan ten grondslag ligt.

- #634: de indicator nieuwe natuur, en de eis dat de varianten op vruchtbare landbouwgrond alleen cellen tellen die vruchtbare landbouwgrond waren en die functie verliezen.
- #635: de indicator waterberging in het veen, met haar variant op vruchtbare landbouwgrond.
- #641: de oplegging vervalt binnen bestaand bebouwd gebied, zodat nieuwe natuur daar niet op de kaart komt.
- #652: bestaande natuur wordt niet exogeen opgelegd, en de indicator verdwenen natuur maakt zichtbaar wat de allocatie daarvan neemt.
- #658: de regio-indeling van de tabellen als één instelling voor alle indicatoren.
- #664: het water van de veenbouwstenen 9a en 9b gaat naar de sector waterberging en telt alleen mee waar die sector het alloceert.
- #684: de landbouwstroom van de veenbouwstenen is een oplegging en verschijnt niet in de overgangsmatrix.
- #748: de sommen per regio tellen op de toewijzing van de indeling op 25 meter.
- #749: bestaand bebouwd gebied is voor de verstedelijkingsindicator dezelfde begrenzing per peiljaar als voor de zeef, de trede en de inbreidingsindicator.
- #766: verstedelijking en waterberging lezen de stand, nieuwe en verdwenen natuur de landgebruikskaart.
- #803: de natuurvlag komt van de landgebruikskaart op `LU_NL2120`, met alle natuurbeheertypen.
- #824: de kaarten worden per zichtjaar weggeschreven en de tabellen kunnen ze teruglezen.
