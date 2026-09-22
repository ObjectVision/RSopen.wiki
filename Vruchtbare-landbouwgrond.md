Terug naar [[Effectmodules en indicatoren]]

------

Deze pagina legt uit wat in RSopen onder vruchtbare landbouwgrond wordt verstaan, en hoe de indicator `VerdwenenVruchtbareLandbouw` is opgebouwd (te vinden onder `/Indicatoren/<casus>/Zichtjaren/<zichtjaar>/Grondgebruik/Verandering/VerdwenenVruchtbareLandbouw`).

## De ABCD-kaart

Het begrip vruchtbare landbouwgrond is in het model niet gebaseerd op de modeleigen landbouwgeschiktheid, maar op een aparte kaart die als databron is ontvangen van Wageningen University & Research (WUR). In het model heet deze de ABCD-kaart (`SourceData/Grondgebruik/ABCD`, ingelezen op 100 m).

De ABCD-kaart is een ruimtelijke ordening van het landelijk gebied die is opgebouwd uit een aantal thematische lagen, elk een eigen claim of kwaliteit van de grond:

- Productiviteit (landbouwkundige productiviteit van de bodem)
- Uitspoeling (gevoeligheid voor nutriënten- en stoffenuitspoeling)
- Droogte (droogtegevoeligheid)
- Veen (veengronden)
- Drinkwater (drinkwaterbeschermingsgebieden)
- Natuurherstel (kansen voor natuurherstel)
- Beleving (landschappelijke belevingswaarde)
- Agroparken (geschiktheid voor geconcentreerde, intensieve landbouw)

Deze lagen worden door WUR samengevoegd tot een overlay. Het model leest de gefilterde overlay (`Overlay_gefilterd`) en vertaalt die naar drie subklassen (`ABCD_subK`), waarbij waarde 1 klasse A wordt, waarde 2 klasse B_C1 en al het overige Overig:

- A
- B_C1
- Overig

In de ABCD-systematiek staat klasse A voor de grond die het meest geschikt en waardevol is om als productieve landbouwgrond te behouden; B_C1 is een tussencategorie en Overig valt daarbuiten. De precieze definitie en de onderliggende methodiek van de klassen liggen bij de WUR-bronkaart; het model neemt de classificatie als gegeven over.

### Van ASCII-grid naar modelraster

De acht thematische lagen en de twee overlays zijn aangeleverd als ASCII-grids waarvan de oorsprong niet op het RD-100m-raster ligt: de linkeronderhoek eindigt op 65,4 respectievelijk 46,198 meter. GeoDMS rondt zo een celoffset af naar de dichtstbijzijnde cel, waarschuwt daarover, en leest de vulwaarde -9999 als gewoon getal in plaats van als missing. De bronbestanden staan daarom in een aparte container `Bron`, met daarnaast `Maak`, dat ze eenmalig omzet naar getegelde GeoTIFFs op het modelraster met -9999 als null. Het model leest die tifs. Wie ze opnieuw moet genereren, doet dat met studiegebied Nederland; een IntegrityCheck bewaakt dat, want de bestanden beslaan het hele land.

## Wat is vruchtbare landbouwgrond in het model

In RSopen wordt vruchtbare landbouwgrond gelijkgesteld aan ABCD-klasse A. Dat is dus de hoogst gewaardeerde landbouwgrond uit de WUR-kaart, niet de optelsom van alle landbouw.

## De indicator VerdwenenVruchtbareLandbouw

De indicator telt de cellen waar tussen het basisjaar en het zichtjaar (bijvoorbeeld 2120) vruchtbare landbouwgrond verloren is gegaan. Een cel telt mee als aan beide voorwaarden is voldaan:

1. In het basisjaar was het landgebruik landbouw en in het zichtjaar niet meer (de bredere indicator `VerdwenenLandbouw`: de vlag `IsLandbouw` op `LU_NL2120` van de landgebruikskaart, waar in het basisjaar en niet in het zichtjaar).
2. De cel ligt in ABCD-klasse A.

`VerdwenenVruchtbareLandbouw` is daarmee de deelverzameling van `VerdwenenLandbouw` die op de meest waardevolle landbouwgrond ligt. De landbouw kan zijn verdwenen door welke functieverandering dan ook (verstedelijking, natuur, water, enzovoort); de indicator kijkt alleen of de grond geen landbouw meer is.

De berekening staat in `Templates/Indicatoren/Grondgebruik.dms`:

```
VerdwenenLandbouw           = IsLandbouw(basisjaar) AND NOT IsLandbouw(zichtjaar)
VerdwenenVruchtbareLandbouw = VerdwenenLandbouw AND (ABCD-klasse == A)
```

Het resultaat is een kaart op 25 m (AdminDomain) die per cel aangeeft of daar vruchtbare landbouwgrond is verdwenen, en wordt als GeoTIFF weggeschreven (`VerdwenenVruchtbareLandbouw_<jaar>_<studiegebied>.tif` in `%LocalDataProjDir%/Indicatoren/<casus>/`). De regionale indicatorenexport telt er een kolom in hectare uit, naast `VerdwenenLandbouw`.

## Waar de verdwenen grond naartoe gaat

Naast de verlieskant zijn er drie indicatoren voor de bestemmingskant: hoeveel van de verdwenen vruchtbare landbouwgrond wordt verstedelijking, hoeveel wordt nieuwe natuur, en hoeveel wordt waterberging in het veen. Alle drie eisen dezelfde twee voorwaarden als `VerdwenenVruchtbareLandbouw`, plus de nieuwe bestemming:

```
VerstedelijkingOpVruchtbareLandbouwgronden = VerdwenenVruchtbareLandbouw AND verstedelijkt
NieuweNatuurOpVruchtbareLandbouwgronden    = VerdwenenVruchtbareLandbouw AND nieuwe natuur
WaterbergingVeenOpVruchtbareLandbouwgronden = VerdwenenVruchtbareLandbouw AND waterberging
```

Die eis op `VerdwenenVruchtbareLandbouw` is wezenlijk (#634). Zonder die eis zouden de drie alleen op ABCD-klasse A maskeren, en dan telt een dorp of een bos op klasse A mee en tellen de drie op tot meer dan er aan vruchtbare landbouw verdwijnt.

Met de eis erbij tellen de drie samen op tot ten hoogste het totale verlies. Het verschil met het verlies is de overlap tussen de bestemmingen: de verstedelijkingsindicator leest de stand van de allocatie via `Sector_rel` en de natuurindicator de landgebruikskaart (#766), en een cel kan in beide bronnen anders staan; zie [[Grondgebruiksverandering]]. Het Diagnose-harnas telt het verlies, de drie bestemmingen en de overlappen per paar in `grondbalans_bestemmingen`. Naast elke bestemming staat ook het aandeel in het totaal van die bestemming (`TovTotaal`), dus welk deel van alle verstedelijking, nieuwe natuur of waterberging op vruchtbare landbouwgrond terechtkomt.

Wie wil weten hoeveel er op klasse A gebeurt ongeacht het vorige gebruik, leest dat af aan de kaarten `VerstedelijkingInABCD`, `NieuweNatuurInABCD` en `WaterbergingVeenInABCD`; als opgetelde indicator zit die variant niet in de configuratie.

## Verwante indicatoren

- [[Grondgebruiksverandering]]: de bestemmingskant zelf, dus verstedelijking, nieuwe natuur en waterberging in het veen, met hun definities en bronnen.
- `VerdwenenLandbouw`: alle verdwenen landbouwgrond, ongeacht ABCD-klasse.
- `VerstedelijkingInABCD`, `NieuweNatuurInABCD`, `WaterbergingVeenInABCD`: per cel in welke ABCD-subklasse de nieuwe bestemming valt.

## Verantwoording

De keuzes hierboven zijn gemaakt in de volgende issues; daar staat de afweging en de meting die eraan ten grondslag ligt.

- #634: de drie bestemmingsindicatoren op vruchtbare landbouwgrond eisen dat de cel vruchtbare landbouwgrond was en die functie verliest, zodat ze samen niet boven het verlies uitkomen.
- #766: de verstedelijkingsindicator leest de stand van de allocatie en de natuurindicator de landgebruikskaart, wat de overlap tussen de bestemmingen verklaart.
