In het project NL2120 leveren vier landschapsteams de ingrepen aan: kust, rivieren, veen en zand. Om uitkomsten per team te kunnen rapporteren is er een landsdekkende regio-indeling met vijf regio's: kust, rivieren, veen, zand en overig ([#705](https://github.com/ObjectVision/RSopen/issues/705)). De regio's overlappen niet, en samen dekken ze heel Nederland behalve de grote wateren. De indeling staat in `SourceData/Landschap.dms` als `LandschapsRegio`.

## Gebruik

De indeling is een van de opties van `ModelParameters/Advanced/IndicatorRegio_ref`, de schakelaar die bepaalt op welke regio-indeling alle indicatorentabellen aggregeren; zie [[Effectmodules en indicatoren|Effectmodules-en-indicatoren]]. Met de waarde `Landschap` krijgt elke tabel een regel per landschap. De keuze raakt alleen de tabellen: de kaarten blijven op celniveau en de landelijke totalen met achtervoegsel `_Per_NL` staan er los van.

## Opbouw

De toedeling per cel werkt in twee lagen.

De basis is fysisch: het gebiedstypenraster `Huidig_GO_BNS_reclass_ZWD`, een PBL-kaart die heel Nederland exclusief indeelt in gebouwde omgeving, kust, Zuidwestelijke delta, kleigronden, veenweide, rivierengebied, hoge zandgronden en lossgebied. Kust en Zuidwestelijke delta vormen samen de regio kust, want de Zuidwestelijke delta is het werkgebied van team Kust. Veenweide wordt veen, rivierengebied wordt rivieren, hoge zandgronden wordt zand, en kleigronden en lossgebied vallen onder overig. Onder de gebouwde omgeving zegt dit raster niet in welk landschap de cel ligt; daar valt de indeling terug op de hoofdklasse van de Basiskaart Natuurlijk Systeem Nederland, zodat ook stadscellen een landschap dragen. De twee vertaaltabellen staan als kolom `LandschapsRegio_name` in `Classifications/Landschap.dms`.

Over die basis heen liggen de gebieden van de vier teams: de drie kustleveringen ([#654](https://github.com/ObjectVision/RSopen/issues/654)), de ecotopenlevering en de behouden dijken van rivieren ([#621](https://github.com/ObjectVision/RSopen/issues/621), [#620](https://github.com/ObjectVision/RSopen/issues/620)), de twee veenleveringen ([#613](https://github.com/ObjectVision/RSopen/issues/613), [#660](https://github.com/ObjectVision/RSopen/issues/660)) en voor zand de eigen begrenzing plus het beekdalherstel ([#630](https://github.com/ObjectVision/RSopen/issues/630)). Een cel in zo'n gebied hoort bij het eigen landschap, ook waar de basiskaart iets anders zegt. Bij samenloop geldt de volgorde uit [#705](https://github.com/ObjectVision/RSopen/issues/705): eerst kust, dan rivieren, dan veen, dan zand.

De indeling staat los van de variant. De leveringen tellen als gebiedsafbakening mee ongeacht welke variant draait, zodat alle varianten in dezelfde tabelregels optellen.

## Grote wateren en de bestaande stad

Landsdekkend betekent: elke cel binnen de provinciegrenzen behalve de grote wateren volgens de CBS-kaart, plus de cellen daarbuiten waar een team iets doet, zoals de buitendijkse stroken langs de Westerschelde. Waddenzee, IJsselmeer en Noordzee zonder ingreep dragen geen regio en vallen buiten de tabellen, net als het buitenland.

De bestaande stad is geen zesde regio maar een doorsnijding. De afbakening is `BaseData/Omgeving/BBGSamengesteld`, het bestaand bebouwd gebied van het basisjaar. Elke stadscel ligt dus in een van de vijf landschappen; wie op de stad wil splitsen legt die laag ernaast.

## Arealen

Gemeten op het 25m-raster, met het tijdelijke meetharnas `Diagnose705`:

| regio | ha |
|---|---|
| kust | 434.322 |
| rivieren | 444.795 |
| veen | 628.924 |
| zand | 1.458.118 |
| overig | 558.997 |

Binnen Nederland blijft geen landcel zonder regio. De prioriteitsvolgorde verlegt wel gebied tussen de teams: 67.030 ha van de veenleveringen ligt in de rivierenregio, en 224.861 ha van de zandbegrenzing ligt in veen. De kustleveringen vallen volledig in de eigen regio.

## Eisen aan een regio-indeling

Elke indeling die als optie aan `IndicatorRegio_ref` wordt toegevoegd heeft een `name` en een `Per_AdminDomain` nodig; die twee gebruiken de indicatorensjablonen. Een vectorgeometrie is sinds [#705](https://github.com/ObjectVision/RSopen/issues/705) niet meer nodig: de waterbergingstabellen leiden hun blokindeling op het 500m-grid af als meest voorkomende regio van de onderliggende cellen, in plaats van met `poly2grid` op de regiogeometrie. Daardoor kan ook een rasterindeling als deze meedoen.
