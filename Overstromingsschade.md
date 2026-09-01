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

Naast die drie kaarten bestaat `SourceData/Water/Dieptekaart`, het elementgewijze maximum van de drie. Dat is de kaart waarop de zeef zeeft en waarop de toets hieronder bepaalt of een nieuwbouwwoning schadevrij is; de schade per categorie rekent wel met de kaart van haar eigen watersysteem. De maximumkaart houdt alleen een plausibiliteitsgrens van 100 meter tegen corrupte brondata; de C-kaart bevat 381 cellen met waarden van 998 meter tot ruim 147 miljoen meter. Tot #665 stond daar een grens van tien meter met null erboven, en null betekent in een toets iets anders dan een grote diepte: de zeeftoets van toen, diepte groter dan de maximale bouwdiepte, gaf op null FALSE, waardoor op de diepste bebouwing van het land geen enkel ontwikkelpakket afviel en de schade-indicator diezelfde cellen als schadevrij boekte. Sinds #723 staat die toets omgekeerd, als voldoettoets, en sinds [#734](https://github.com/ObjectVision/RSopen/issues/734) leest hij een ontbrekende diepte uitdrukkelijk als nul meter; zie [[Beschikbaarheid]]. Die tienmetergrens hoorde bij de waterberging en staat nu daar, als `ModelParameters/Waterberging/Maximum_Waterschijf`; zie [[Piekbuiberging in bebouwd gebied|Piekbuiberging]].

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
- waar de nieuwbouw met een maatregel tegen overstroming is gebouwd, wordt de schadefunctie verschoven in plaats van de cel op nul gezet. Zie de paragraaf hieronder.

### Wat een maatregel met de schade doet

Tot #681 werd de schade van nieuwbouw op nul gezet zodra de overstromingsgevaarzonering ter plaatse bouwen met maatregelen voorschreef. Dat was een drempel op de eis van de plek en niet op wat er gebouwd werd, en die twee vallen niet samen: gevaarzone 0 en 1 stellen geen eis terwijl de NbS-pakketten daar wel met een maatregel landen, en omgekeerd laat de zeef in zone 2 tot en met 5 een pakket zonder maatregel toe zolang de diepte onder 0,2 meter blijft.

Sinds #681 verschuift de schadefunctie langs de diepte-as. De schadefactor wordt afgelezen bij de waterdiepte min wat de gebouwde bouwwijze buiten de woning houdt, met een ondergrens van nul. Blijft het water onder de ontwerpdiepte, dan is de schade nul, precies zoals de drempel deed; komt het erboven, dan telt de restdiepte in plaats van de volle diepte. Daarmee is de klip weg die de drempel had, waar een centimeter extra water het verschil maakte tussen nul en alles.

Die vorm is niet zelf bedacht. SSM2017 doet een hoger gelegen vloerpeil zelf ook zo: functie 395, meergezinswoning eerste verdieping, is functie 9, dezelfde woning op de begane grond, exact 2,50 meter opgeschoven.

Waar de maximumkaart nog wel binnenkomt. De aftrek gebeurt per watersysteem op dezelfde dieptekaart waarmee die categorie haar schade rekent, dus daar komt geen maximumkaart aan te pas. Maar hoeveel er wordt afgetrokken volgt uit de bouwwijzekeuze, en die leest wel het elementgewijze maximum van de drie LIWO-kaarten. Die drie kaarten zijn elkaar uitsluitende scenarios en geen gelijktijdige belastingen, dus wie de ontwerpdiepte op de unie bepaalt en van elk scenario apart aftrekt, geeft per scenario een ruimere korting dan dat scenario zelf rechtvaardigt. Fysisch is dat te verdedigen, want een pand dat op 2,5 meter is ontworpen blijft ook bij een regionale overstroming van 0,3 meter droog. De uitkomst per watersysteem is dan alleen niet meer te lezen als de schade wanneer alleen dat systeem beschouwd wordt.

De verschuiving staat in `Grondgebruik/Zichtjaar/SchadevrijeDiepte_Nieuwbouw` en wordt toegepast in `Parameters/<watersysteem>/Diepte_Nieuwbouw`. De acht woningrijen lezen die verschuiving. De zeven bedrijvenrijen lezen sinds #727 hun eigen tegenhanger, `SchadevrijeDiepte_Werken` en `Diepte_Bedrijven`; zie de paragraaf hieronder. De infrastructuur en de categorie stedelijk gebied lezen de ongeschoven diepte, want die horen bij geen enkele sector die een bouwwijze kiest.

Welke bouwwijze er staat volgt sinds #723 niet meer uit een vaste kolom bij het ontwikkelpakket, maar uit een keuze per cel: van de bouwwijzen die het pakket toelaat, de lichtste die aan de eisen van de plek voldoet. De schade en de kosten lezen dezelfde keuze, dus ze kunnen niet uit elkaar lopen.

### Hetzelfde voor werken

Tot #727 gold dit alles alleen voor wonen. Een nieuw bedrijfspand in dezelfde gevaarzone kreeg geen enkele korting en betaalde ook niets, terwijl de bedrijvencategorieen samen het grootste deel van de landelijke schade dragen.

Werken heeft geen ontwikkelpakketten, dus de vraag welke bouwwijzen zijn toegestaan hangt daar aan de subsector. In `Classifications/Actor/Jobs6` staat een kolom `BouwwijzeToegestaan` met precies dezelfde vorm als de kolom bij de ontwikkelpakketten: een lijst met namen uit `BouwwijzeK` tussen puntkommas. Daarna is de keten identiek. Dezelfde keuzeregel uit `Bouwwijzekeuze_T` kiest per cel de lichtste toegestane bouwwijze die aan de eisen van de plek voldoet, de basisjaarzeef weert een subsector waar geen van zijn bouwwijzen de diepte haalt, de schadefunctie schuift op met wat de gekozen bouwwijze buiten het pand houdt, en de ophoging die daarvoor nodig is wordt beprijsd.

Wat er per subsector is toegestaan komt uit een expertoordeel van Deltares en is geen berekening of waarneming. Waterbestendig bouwen en ophogen kunnen alle zes de subsectoren dragen. Bouwen op palen niet voor nijverheid en logistiek: dat zijn hallen op maaiveld met zware vloerbelasting en laaddocks. Drijvend bouwen voor geen enkele werksubsector. Elke subsector laat daarnaast bouwen zonder maatregel toe, om dezelfde reden als bij de ontwikkelpakketten: zonder maatregel bouwen is de normale gang van zaken en geen maatregel, en laat je die weg dan bouwt en betaalt het model een maatregel op plekken waar niets erom vraagt.

Twee gevolgen om vast te houden. Werken komt in de gevaarzone tot 2,5 meter en wonen tot 6,0 meter, want een eengezinspakket mag wel drijvend en geen enkele werksubsector mag dat. In de diepe delen van de eiszone kan er dus wel gewoond maar niet gewerkt worden. En de zeeftoets weegt zwaarder dan de schadecorrectie: in de NL2120-toepassing, variant NbSGenuanceerd, gemeten op het basisjaar op 1 september 2026, sluit de toets 253.552 hectare voor nijverheid en logistiek en 181.191 hectare voor de vier andere subsectoren die op geen enkele andere grond al dicht zaten, ruim 17 procent van de beschikbare ruimte. Die getallen horen bij dat project en niet bij de indicator.

### De maatregel kost ook iets

Tot #681 verlaagde een maatregel de schade zonder iets te kosten. Landelijk ging het om 19,95 miljard aan vermeden schade, 2,89 procent van de totale overstromingsschade, waar in het exploitatiesaldo niets tegenover stond.

Sinds #681 betaalt de ophoging mee, via de kengetallen uit #505. De benodigde ophoging is het maximum van wat de bodemdaling vraagt en wat nodig is om boven het water uit te komen, begrensd op wat de gekozen bouwwijze aankan, tegen 20,00 euro per m2 per meter. Het maximum en niet de som: wie tot de diepste van de twee eisen ophoogt voldoet aan allebei, dus optellen zou hetzelfde zand twee keer rekenen.

Een basispadvariant is hier niet door geraakt: die ontwikkelpakketten dragen geen maatregel, dus de ophoging blijft er gelijk aan wat de bodemdaling alleen al vroeg.

Voor werken staat die rekening sinds #727 in de aparte indicator `KostenWerklocaties`, en die is smaller. Wonen heeft een exploitatiesaldo waarin de hele doorrekening meedraait en de allocatie stuurt; werken heeft dat niet, alleen een geschiktheidskaart uit een logit. De post is daarom een verantwoordingsgetal en geen sturing, en hij bevat alleen de extra ophoging tegen het water. Dat is het enige kengetal uit bijlage E dat niet van de inrichting van een woonbuurt afhangt: zand per m2 terrein per meter ophoging is voor een bedrijventerrein hetzelfde als voor een woonwijk. De overige inrichtingselementen, dus verharding, riolering, groen en heipalen, zitten er niet in, want daarvoor is een verdeling van inrichtingselementen voor bedrijventerreinen nodig die het rapport niet geeft.

### Waar de getallen op rusten

De vijf diepteklassen in `DieptevermogenK` lopen van 0,2 meter voor een gewoon huis tot 6,0 meter voor drijvend bouwen. Behandel ze als aanname en niet als kental.

Het Kennisportaal Klimaatadaptatie, de bron die er bij de invoering onder lag, dekt er een van de vijf: dat je bij een overstroming tot 2 meter op palen of op opgehoogde grond kunt bouwen. Drijvend bouwen komt er niet in voor, en de 0,2 en 0,5 meter kwamen uit zinnen over het bereik van een drempel en over de aanleghoogte van elektra. Er is geen gepubliceerde standaard gevonden die een dieptegrens per bouwwijze geeft.

Vanuit Deltares kwam in [#726](https://github.com/ObjectVision/RSopen/issues/726) een overzicht per bouwmethode, met een maximale diepte voor restschade nul: 0,5 meter waterbestendig, 1,5 meter ophogen, 2,5 meter op palen en 6,0 meter drijvend. Dat overzicht is met een AI-assistent opgesteld en de verwijzingen erbij zijn niet na te lopen, dus het is een expertinschatting en geen kental. Per klasse is daarom de meest specifieke uitspraak aangehouden, en waar er twee tegenover elkaar staan de na te lopen publieke bron. Zo bleef ophogen op 2,0 meter staan, ging op palen van 3,0 naar 2,5 meter en drijvend van 5,5 naar 6,0. Let daarbij op dat de grenzen in dat overzicht economische knikken zijn en geen technische onmogelijkheden: de methode werkt dieper door, alleen tegen een sprong in de kosten. Het model kent maar een plafond per bouwwijze en gebruikt dat als haalbaarheidsgrens.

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

- De bruto-indirecte term wordt inmiddels wel met het aantal eenheden vermenigvuldigd: in `PerCategorie_T` staat `(1f - α_i) * SB_i * η_i`. Deze pagina noemde dat tot 1 september 2026 als afwijking van het SSM; dat klopt niet meer.
- Er wordt geen evacuatie-reductie toegepast (bruto schade).
- De bouwwijzekeuze is scenario-blind: zij leest het maximum van de drie LIWO-kaarten, terwijl de schade per categorie met de kaart van haar eigen watersysteem rekent. Dat spoort met de zeef, die op dezelfde maximumkaart zeeft, maar het maakt de korting per watersysteem ruimer dan dat scenario zelf rechtvaardigt. Zie de paragraaf over wat een maatregel met de schade doet.
- Slachtoffers en getroffenen worden nog niet berekend.
