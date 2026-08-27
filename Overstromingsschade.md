Terug naar [[Effectmodules en indicatoren]]

------

In Nederland bestaat het standaard Schade en Slachtoffermodel (HIS-SSM) voor het bepalen van schade en slachtoffers ten gevolge van overstromingen. Dit model is ook gebruikt bij het afleiden van de waterveiligheidsnormen die per 1 januari 2017 wettelijk zijn verankerd. De afgelopen jaren is het model geactualiseerd en verbeterd op basis van nieuwe data en inzichten ([Slager & Wagenaar, 2017](https://iplo.nl/publish/pages/132789/standaardmethode-2017-schade-en-slachtoffers-als-gevolg-van-overstromingen-definitief.pdf)).

Dit model van Deltares is als effectmodule nagebouwd in de RuimteScanner, om dezelfde analyses uit te kunnen voeren maar dan op toekomstig ruimtegebruik. De implementatie volgt de technische documentatie van het SSM (Slager, 2016, Deltares 1230095-004-HYE-0009) en staat in `Templates/SSM2017_Overstromingsschades.dms` met de parameters in `Templates/SSM2017_Overstromingsschades/Parameters.dms`. De indicator wordt per casus en per zichtjaar uitgerekend, bijvoorbeeld onder `/Indicatoren/<casus>/Zichtjaren/<jaar>/Overstromingsschade`.

## Opzet: drie watersystemen

De schade wordt voor drie watersystemen apart berekend, elk met een eigen waterdieptekaart en een eigen resultaatkaart:

| Watersysteem | Type | Waterdieptekaart |
| --- | --- | --- |
| Hoofdwatersysteem binnendijks | primair beschermd dijkringgebied | `Waterdiepte_B_PrimairBeschermd` |
| Hoofdwatersysteem buitendijks | primair onbeschermd (uiterwaarden) | `Waterdiepte_A_PrimairOnbeschermd` |
| Regionaal watersysteem binnendijks | regionaal beschermd | `Waterdiepte_C_RegionaalBeschermd` |

Elk watersysteem doorloopt dezelfde categorieën en schadefuncties, maar tegen zijn eigen waterdiepte, en levert een eigen schadekaart op (`Result_Hoofdwatersysteem_Binnendijks`, `Result_Hoofdwatersysteem_Buitendijks`, `Result_Regionaalwatersysteem_Binnendijks`).

## Waterdiepte

De waterdiepte komt uit de LIWO/Deltares maximale-waterdieptekaarten, per watersysteem (ontvangen van Deltares, 2026-01-29; gedefinieerd in `SourceData/Water.dms`). De brondata staat op 5 m in meters en wordt met een gemiddelde naar het 25 m-AdminDomain geaggregeerd (nodata -9999 wordt null). De letters A/B/C verwijzen naar het overstromingstype, het kaartnummer (4/5) naar de overstromingskans.

De oude landsdekkende kaart (`dieptekaartOud`, `MaximaleWaterdiepteNederland_Kaart4`, uit de Klimaateffectatlas) is hiermee vervangen en wordt niet meer door de actieve schadeberekening gebruikt.

Naast die drie kaarten bestaat `SourceData/Water/Dieptekaart`, het elementgewijze maximum van de drie. Dat is de kaart waarop de zeef zeeft en waarop de toets hieronder bepaalt of een nieuwbouwwoning schadevrij is; de schade per categorie rekent wel met de kaart van haar eigen watersysteem. De maximumkaart houdt alleen een plausibiliteitsgrens van 100 meter tegen corrupte brondata; de C-kaart bevat 381 cellen met waarden van 998 meter tot ruim 147 miljoen meter. Tot #665 stond daar een grens van tien meter met null erboven, en null betekent in een toets iets anders dan een grote diepte: de zeeftoets diepte groter dan de maximale bouwdiepte geeft op null FALSE, waardoor op de diepste bebouwing van het land geen enkel ontwikkelpakket afviel en de schade-indicator diezelfde cellen als schadevrij boekte. Die tienmetergrens hoorde bij de waterberging en staat nu daar, als `ModelParameters/Waterberging/Maximum_Waterschijf`; zie [[Waterberging in bebouwd gebied|Waterberging-in-bebouwd-gebied]].

## Schadecategorieën

Per watersysteem wordt de schade gesommeerd over een lijst categorieën (in `Parameters.dms`). Ze vallen in vier groepen:

- Woningen: opstalschade (per m2 vloeroppervlak) en inboedelschade (per woning/verblijfsobject), elk gesplitst naar eengezins en meergezins (begane grond, eerste verdieping, hoger).
- Bedrijven: bijeenkomst, gezondheidszorg, industrie, kantoor, onderwijs, sport en winkel (per m2).
- Infrastructuur: rijksweg, autoweg, overige weg, elektrische en niet-elektrische spoorweg (per strekkende meter).
- Overig: landbouw, glastuinbouw, stedelijk gebied, extensieve en intensieve recreatie en vliegveld (per m2).

Het binnendijkse en het regionale watersysteem kennen alle 26 categorieën; buitendijks vallen landbouw en overige weg weg (22 categorieën).

Elke categorie heeft een maximale schade per eenheid (`MaxDamage_Direct`, `s_i`, in EUR per m2, per meter of per woning). Enkele representatieve waarden:

| Categorie | Maximale directe schade |
| --- | --- |
| Woning opstal | 1.000 EUR/m2 |
| Woning inboedel | 70.000 EUR/woning |
| Bedrijf industrie | 1.497 EUR/m2 |
| Rijksweg | 1.770 EUR/m |
| Spoorweg (elektrisch) | 5.400 EUR/m |
| Stedelijk gebied | 59,65 EUR/m2 |
| Glastuinbouw | 49 EUR/m2 |
| Landbouw | 1,83 EUR/m2 |

## Schadeberekening per categorie

Per categorie en per cel wordt de schade berekend uit de waterdiepte, het aantal blootgestelde eenheden en de maximale schade per eenheid (`PerCategorie_T`):

```
Direct_i   = α_i · η_i · s_i
Indirect_i = ((α_i · η_i · SN_i + (1 - α_i) · SB_i) · β_i · id · (1 - SF_i) · M_i) · (η_i > 0)
Totaal_i   = Direct_i + Indirect_i
```

waarin:

- `α_i` de directe schadefactor (0..1) is, die per cel uit de waterdiepte volgt via een depth-damage-curve;
- `β_i` de schadefactor voor bedrijfsuitval (indirecte schade) is, eveneens uit de waterdiepte;
- `η_i` het aantal blootgestelde eenheden per cel is (m2, meter of aantal woningen, zie hieronder);
- `s_i` de maximale directe schade per eenheid is, en `SN_i` / `SB_i` de maximale netto/bruto indirecte schade per eenheid;
- `id` = 1 jaar (maximale bedrijfsuitvalduur), `SF_i` = 0 (substitutiefactor) en `M_i` = 1 (multiplier).

![De schadefuncties van het SSM](overstromingsschade-schadefuncties.png)

De depth-damage-curves staan als losse CSV-bestanden in `SSM_Schadefuncties` (per curve een tabel van waterdiepte in cm naar schadefactor 0..1, in stappen van 1 cm tot circa 5 m). Elke categorie verwijst via een `Function`-id naar de juiste curve; de factor wordt per cel met een `rjoin` op de waterdiepte opgezocht.

Indirecte schade (bedrijfsuitval) is alleen actief waar `HeeftBU` aan staat, en dat is uitsluitend voor de categorie Bedrijven in het hoofdwatersysteem binnendijks. Voor alle overige categorieën (en voor bedrijven buitendijks en regionaal) zijn `β_i`, `SN_i` en `SB_i` nul, zodat de indirecte schade daar 0 is en alleen directe schade overblijft.

De evacuatiecurve die in `SSM_Schadefuncties` aanwezig is, wordt expliciet uitgesloten. Er wordt dus geen evacuatie-reductie toegepast: de schade is bruto.

## Blootgestelde eenheden: basisjaar versus zichtjaar

Het aantal eenheden `η_i` per categorie wordt per cel uit het ruimtegebruik gehaald, via een pad dat met een `@YR@`-token de basisjaar- of de zichtjaarbron kiest (`Grondgebruik/StartSituatie` of `Grondgebruik/Zichtjaar`).

In het basisjaar (`Startsituatie`):

- woningen en bedrijven uit de BAG (verblijfsobjecten en oppervlakten, met een laagopsplitsing voor meergezinswoningen);
- infrastructuur uit het NWB (wegen) en de BRT (spoor, met elektrificatie);
- overig en landbouw uit de CBS-landgebruikskaart (BBG).

In een zichtjaar (`Zichtjaar`, na allocatie):

- woningen uit het gealloceerde ontwikkelpakket: het aantal volgt uit de dichtheid van het pakket maal het celoppervlak, het vloeroppervlak uit de woonoppervlakte maal datzelfde celoppervlak;
- bedrijven uit de gealloceerde werk-subsector (pandvoetafdruk per NVM-sector, vertaald naar de SSM-bedrijfscategorieën);
- stedelijk gebied bijgewerkt waar een ontwikkelpakket is gealloceerd; overige werkfuncties op de gealloceerde cellen op 0 gezet omdat het oppervlak nu onder de nieuwe functie valt;
- infrastructuur wordt niet opnieuw gealloceerd en is in het zichtjaar gelijk aan het basisjaar;
- cellen die als overstromingsbestendig gelden, worden op 0 gezet. Dat modelleert dat daar geen nieuwe kwetsbare functies zonder maatregelen staan. Wat overstromingsbestendig betekent, is sinds #665 een schakelaar; zie de paragraaf hieronder.

### Wanneer telt nieuwbouw niet mee

De acht plaatsen die de overstromingsbestendigheid lazen, delen sinds #665 een item `Grondgebruik/Zichtjaar/IsOverstromingsbestendig`. De schakelaar `ModelParameters/Advanced/SchadeToetstBouwwijzeVanPakket` bepaalt wat dat item toetst:

| Stand | Betekenis |
|---|---|
| FALSE (standaard) | De eis van de plek. Waar de overstromingsgevaarzonering bouwen met maatregelen voorschrijft, telt de nieuwbouw niet mee, ongeacht wat er gealloceerd is. Dit is het gedrag zoals het er tot #665 op acht plaatsen letterlijk stond. |
| TRUE | De bouwwijze van het ontwikkelpakket dat er werkelijk staat, getoetst tegen de waterdiepte ter plaatse via `BouwwijzeK/SchadevrijeDiepte`. |

De twee lopen op drie punten uiteen, en op die drie punten verandert het getal zodra de schakelaar omgaat. Gevaarzone 0 en 1 stellen geen eis, terwijl de NbS-pakketten die daar kunnen landen wel een bouwwijze dragen; die woningen tellen bij de eis-variant niet mee en bij de bouwwijze-variant wel, dus de schade daalt. In zone 2 tot en met 5 laat de zeef een pakket zonder maatregel toe zolang de diepte onder 0,2 meter blijft; die woningen tellen bij de bouwwijze-variant juist niet meer mee, dus de schade stijgt licht. Het derde punt was de tienmeterklem uit de vorige paragraaf, en dat was de scherpste van de drie omdat het de diepste bebouwing van het land betrof.

`SchadevrijeDiepte` is een eigen kolom naast `MaxOverstromingsdiepte`, die de zeef leest. Bij GeenMaatregelen staat daar bewust 0,0 en niet 0,2 meter: die 0,2 is geen maatregel maar de tolerantie van een gewoon huis, en de SSM-schadefunctie prijst ondiep water zelf al af. Als schadevrije diepte gelezen zou hij elke ondiepe overstroming in het hele land op nul zetten, ook in het basispad. Voor de andere vier bouwwijzen zijn de getallen uit `MaxOverstromingsdiepte` overgenomen, en dat is een aanname: die bron gaat over de diepte waarop een maatregel is ontworpen, niet over de restschade daaronder. Wat er eigenlijk hoort te staan is een restschadefactor per bouwwijze in plaats van een drempel. Die vraag ligt bij Deltares (#505), en tot er antwoord is staat de schakelaar op FALSE.

Drie punten uit [issue #609](https://github.com/ObjectVision/RSopen/issues/609) zijn hierin verwerkt:

- Schalen met het celoppervlak. De kenmerken van een ontwikkelpakket gelden per hectare; op het 25 meter-grid moet dus met `AdminDomain/NrHaPerCell` worden geschaald en niet met de vaste hectare uit de pakkettabel. Dat gaf zestien keer te veel vloeroppervlak.
- Meergezinswoningen over de lagen verdelen. Het aantal panden is de dichtheid gedeeld door het aantal bouwlagen, en dat is meteen het aantal begane-grondwoningen; het vloeroppervlak per laag is de woonoppervlakte gedeeld door het aantal bouwlagen. Zonder die deling telde elk appartement drie keer mee, want de laagopsplitsing kent begane grond, eerste verdieping en hoger.
- BAG-nieuwbouwcellen. Die hebben sinds [issue #550](https://github.com/ObjectVision/RSopen/issues/550) wel een gematcht ontwikkelpakket, maar de pakketkenmerken gelden voor een volledig ontwikkelde cel en overschatten deze deels bebouwde cellen fors. Voor die cellen valt het ruimtegebruik terug op de BAG-waarneming uit het basisjaar.

Inwoners (en daarmee slachtoffers) zijn in deze module nog niet geïmplementeerd (uitgecommentarieerd). Overige objecten (kwetsbare objecten, rijksmonumenten, IED-installaties, KRW-beschermde gebieden) worden hooguit als getroffen aantallen of oppervlakten gerapporteerd, zonder monetaire schade.

## Uitvoer

![Overstromingsschade hoofdwatersysteem binnendijks](overstromingsschade-kaart.png)

Per casus en zichtjaar worden de drie schadekaarten (EUR per 25 m-cel) als GeoTIFF weggeschreven:

```
%LocalDataProjDir%/Indicatoren/<casus>/SSM_Overstromingsschade_<watersysteem>_<zichtjaar>_<studiegebied>.tif
```

Naast elke schadekaart staat de netto contante waarde in het basisjaar (`*_NCW`), die ook wordt weggeschreven. De schade is een waardering van een toestand op een moment, dus een doorbraak in dit zichtjaar, en krijgt daarom de contantewaardefactor van het zichtjaar zelf. Zie [[Verdiscontering en netto contante waarde|Verdiscontering]].

Daarnaast wordt in het geheugen het verschil ten opzichte van het basisjaar bepaald (`*_tov_basisjaar`), met aggregaties per provincie en voor heel Nederland. In het basisjaar zelf is dat verschil null.

De resultaten zijn bereikbaar onder `/Indicatoren/<casus>/Zichtjaren/<zichtjaar>/Overstromingsschade/Resultaat/...`.

## Aandachtspunten

- De bruto-indirecte term `(1 - α_i) · SB_i` wordt, anders dan de netto-term, niet met het aantal eenheden `η_i` vermenigvuldigd. In de standaard SSM-methodiek schaalt ook de indirecte schade met het aantal getroffen eenheden. Dit is een afwijking van het SSM die nog gecontroleerd moet worden.
- Er wordt geen evacuatie-reductie toegepast (bruto schade).
- De bestendigheidstoets is scenario-blind: hij leest het maximum van de drie LIWO-kaarten, terwijl de schade per categorie met de kaart van haar eigen watersysteem rekent. Dat is de conservatieve richting en het spoort met de zeef, die op dezelfde maximumkaart zeeft, maar het is een keuze.
- Slachtoffers en getroffenen worden nog niet berekend.
