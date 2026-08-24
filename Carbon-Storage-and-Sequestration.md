Terug naar [[Effectmodules en indicatoren]]

------

Deze indicator schat de hoeveelheid koolstof die in het landschap ligt opgeslagen (opslag) en de verandering daarvan tussen zichtjaren (vastlegging). De indicator is toegevoegd voor het NL2120-werk (Team Veen, [issue #483](https://github.com/ObjectVision/RSopen/issues/483)) en wordt gevoed door een koolstoftabel die door Deltares is aangeleverd. Hij staat per casus en per zichtjaar onder `/Indicatoren/<casus>/Zichtjaren/<jaar>/CarbonStorageSequestration`, met de berekening in `Templates/Indicatoren/CarbonStorageSequestration_T.dms`.

Opslag is de staande koolstofvoorraad van een cel in een bepaald jaar, uitgedrukt in ton koolstof per hectare. Vastlegging is het verschil in opslag tussen twee opeenvolgende zichtjaren, waarbij een positieve waarde netto opname is en een negatieve waarde netto uitstoot. De resultaten worden gerapporteerd als CO2 door koolstof te vermenigvuldigen met 44/12.

## Concept en rekenregels

Elke landgebruiksklasse heeft een jaarlijkse opbouwsnelheid van koolstof (Cseq, ton C per hectare per jaar) en een maximale voorraad die de klasse kan vasthouden (Cmax, ton C per hectare). De voorraad van een cel ontwikkelt zich in de tijd op basis van het landgebruik en de verstreken periode, begrensd door dat maximum.

### De startvoorraad in het basisjaar

De voorraad in het basisjaar komt uit de bodemkoolstofkaart van de Atlas Natuurlijk Kapitaal (`SourceData/Bodem/BodemKoolstofvoorraad`, bronhouder Alterra/WUR, aangeleverd vanuit Deltares in #483). Die kaart geeft de koolstofvoorraad in de bovenste 30 centimeter bodem in ton C per hectare, gemaakt door de Basiskaart Natuur 2004 te combineren met de bodemkaart 1:50.000 en per combinatie van hoofdbodemgroep en landgebruikstype een gemiddelde uit de Landelijke Steekproef Kaarteenheden te bepalen. De kaart ligt op 100 meter en wordt per cel opgezocht; waar de bron geen waarde heeft, wordt nul aangehouden. De hoogste voorraden liggen in de veengebieden, de laagste op zand.

Twee schakelaars in `ModelParameters/Advanced` bepalen wat er met die startvoorraad gebeurt:

| Schakelaar | Standaard | Betekenis |
|---|---|---|
| `Koolstof_BasisvoorraadUitKaart` | TRUE | Startvoorraad uit de bodemkoolstofkaart. Op FALSE begint elke cel op nul, zoals in de eerste versie van de indicator; de vastlegging is dan een bovengrens, want in werkelijkheid zit er al koolstof in bodem en begroeiing. |
| `Koolstof_BasisvoorraadBegrenzen` | FALSE | Begrens de startvoorraad op het klassemaximum van het basisjaar. De kaart ligt op ongeveer tweederde van het areaal boven dat maximum, omdat de kaart de bodemvoorraad meet en het maximum uit de kengetallentabel komt. |

De eerdere aanname dat elke cel in het basisjaar op het maximum van zijn landgebruiksklasse zit, wordt dus niet meer gebruikt.

### De ontwikkeling per zichtjaar

![Hoe de koolstofvoorraad van een cel zich ontwikkelt](koolstof-voorraadtraject.png)

Voor elk volgend zichtjaar volgt de nieuwe voorraad uit de vorige, de opbouwsnelheid en de lengte van de periode:

```
Groei      = min(voorraad_vorig + Cseq * periode, Cmax)
RuimteNeemtAf = Cmax < voorraad_vorig   (en, met de schakelaar aan, alleen als Cmax ook lager is dan het vorige Cmax)
Voorraad   = RuimteNeemtAf ? Cmax : max(Groei, voorraad_vorig)
Vastlegging = Voorraad - voorraad_vorig
```

De laatste regel, `max(Groei, voorraad_vorig)`, zorgt ervoor dat de voorraad zonder afboeking niet kan dalen. Waar de startvoorraad boven het maximum van de klasse ligt en het landgebruik gelijk blijft, blijft de voorraad staan en is de vastlegging nul.

Afboeken gebeurt waar de ruimte in de klasse afneemt, dus bij een overgang naar een klasse met een lager maximum, bijvoorbeeld van natuur naar landbouw of naar verhard stedelijk oppervlak. De schakelaar `Koolstof_AfboekenAlleenBijLagerMaximum` (standaard TRUE) beperkt dat tot echte landgebruiksveranderingen. Staat hij uit, dan wordt ook afgeboekt waar de voorraad al boven het maximum van de eigen klasse lag; in combinatie met een startvoorraad uit de kaart geeft dat in het eerste zichtjaar een eenmalige afboeking van ruim 500 Mton CO2.

In het basisjaar is de periode nul: daar staat alleen de startvoorraad en is er nog geen tijd verstreken.
## Koolstofwaarden per landgebruiksklasse

De carbonklassen en hun waarden volgen de Deltares-tabel (Carbon_stock_RuimtescannerFIN.xlsx). Cmax gebruikt kolom E (Naturescot en WUR). De InVEST-waarde (kolom D) is behouden omdat die sterk afwijkt voor veen (hoogveen 200 tegen 930) en bepalend is voor een veenbalans. De laatste kolom geeft de LGN-klasse waarmee elke carbonklasse correspondeert, en vormt de basis voor de vertaling in het basisjaar.

| CC | Carbonklasse (Deltares) | Cseq C/ha/jr | Cmax E ton C/ha | InVEST D ton C/ha | LGN-code | LGN-klasse |
|---|---|---|---|---|---|---|
| 1 | Primaire wegen & spoorwegen | 0 | 0 | 3 | 251 | hoofdinfrastructuur en Spoorbaanlichamen |
| 2 | Secundaire wegen | 0 | 0 | 4 | 252 | halfverharde wegen / langzaam verkeer |
| 3 | Overige wegen/ondoorlatende spoorlijnen | 0 | 0 | 6 | 253 | smalle wegen |
| 4 | Glastuinbouw | 0 | 0 | 15 | 8 | Glastuinbouw |
| 5 | Dichtbebouwde stedelijke gebieden | 0 | 0 | 15 | 18 | bebouwing in primair bebouwd gebied |
| 6 | Voorstadsbebouwing (suburbaan) | 0 | 0 | 33 | 19 | bebouwing in secundair bebouwd gebied |
| 7 | Bebouwing in buitengebied | 0 | 0 | 28 | 26 | bebouwing in buitengebied |
| 8 | Zonneparken | 0 | 0 | 18 | 29 | zonneparken |
| 9 | Bos in primair bebouwd gebied (loofbos) | 1.8 | 200 | 225 | 20 | bos in primair bebouwd gebied |
| 10 | Bos in primair bebouwd gebied (naaldbos) | 0.5 | 200 | 192 | 20 | bos in primair bebouwd gebied |
| 11 | Bos in primair bebouwd gebied (gemengd) | 1.1 | 200 | 207 | 20 | bos in primair bebouwd gebied |
| 12 | Kleine bospercelen in bebouwd gebied | 1.1 | 200 | 166 | 22 | bos in secundair bebouwd gebied |
| 13 | Kale grond in bebouwd gebied | 0 | 0 | 6 | 27 | overig Grondgebruik in buitengebied |
| 14 | Gras in primair bebouwd gebied | 0.18 | 75 | 57 | 23 | gras in primair bebouwd gebied |
| 15 | Gras in secundair bebouwd gebied | 0.18 | 75 | 68 | 28 | gras in secundair bebouwd gebied |
| 16 | Grote zoetwaterlichamen (meren) | 0 | 0 | 2 | 16 | zoet water |
| 17 | Kleine zoetwater (sloten/poelen) | 0 | 0 | 6 | 16 | zoet water |
| 18 | Riet en watervegetatie | 0 | 50 | 55 | 42 | rietvegetatie |
| 19 | Kust-/estuariumwater | 0 | 0 | 3 | 17 | zout water |
| 20 | Zilte schorren / brakgetijdenvlakten | 1.5 | 63 | 123 | 30 | kwelders |
| 21 | Getijdengeulen / begroeide platen | 1.5 | 15 | 72 | 30 | kwelders |
| 22 | Hoogveen (veenmoeras) | 0.22 | 200 | 930 | 39 | hoogveen |
| 23 | Bos in hoogveengebied | 1.1 | 200 | 467 | 40 | bos in hoogveengebied |
| 24 | Tijdelijk agrarisch grasland | 0.18 | 75 | 83 | 1 | agrarisch gras |
| 25 | Permanent agrarisch grasland | 0.18 | 75 | 111 | 1 | agrarisch gras |
| 26 | Overig agrarisch grasland / weiland | 0.18 | 75 | 90 | 47 | overig gras |
| 27 | Mais | 0 | 50 | 55 | 2 | mais |
| 28 | Aardappelen | 0 | 50 | 38 | 3 | aardappelen |
| 29 | Suikerbieten | 0 | 50 | 46 | 4 | bieten |
| 30 | Wintergranen | 0 | 50 | 42 | 5 | granen |
| 31 | Zomergranen | 0 | 50 | 35 | 5 | granen |
| 32 | Peulvruchten | 0 | 50 | 39 | 6 | overige Landbouwgewassen |
| 33 | Koolzaad (raapzaad) | 0 | 50 | 42 | 6 | overige Landbouwgewassen |
| 34 | Uien / lage bladgroenten | 0 | 50 | 28 | 6 | overige Landbouwgewassen |
| 35 | Wortel- en knolgewassen | 0 | 50 | 33 | 6 | overige Landbouwgewassen |
| 36 | Industriele akkerbouwgewassen | 0 | 50 | 39 | 6 | overige Landbouwgewassen |
| 37 | Vollegrondsgroenten | 0 | 50 | 41 | 6 | overige Landbouwgewassen |
| 38 | Overige akkerbouwgewassen | 0 | 50 | 39 | 6 | overige Landbouwgewassen |
| 39 | Bloembollen | 0 | 50 | 28 | 10 | bloembollen |
| 40 | Boomkwekerij / sierbomen | 0.92 | 125 | 128 | 61 | boomkwekerijen |
| 41 | Fruitbomen / boomgaarden | 0.92 | 125 | 117 | 9 | Boomgaarden |
| 42 | Overige tuinbouw | 0 | 50 | 59 | 6 | overige Landbouwgewassen |
| 43 | Kale landbouwgrond / braak | 0 | 0 | 15 | 27 | overig Grondgebruik in buitengebied |
| 44 | Loofbos (natuur/produktiebos) | 1.8 | 200 | 275 | 11 | loofbos |
| 45 | Naaldbos | 0.5 | 200 | 238 | 12 | naaldbos |
| 46 | Gemengd bos | 1.1 | 200 | 256 | 11 | loofbos |
| 47 | Droge heide | 0.19 | 100 | 53 | 36 | heide |
| 48 | Struikgewas / kreupelhout | 0.18 | 87 | 80 | 323 | overige struikvegetatie (laag) |
| 49 | Duinen (begroeid) | 0 | 28 | 36 | 32 | duinen met lage vegetatie |
| 50 | Kale grond in natuurgebied | 0 | 0 | 18 | 35 | open stuifzand en/of rivierzand |
| 51 | Overig open begroeid natuurgebied | 0.18 | 75 | 77 | 47 | overig gras |

## Landgebruik in een zichtjaar

De carbonklasse van een cel in een zichtjaar komt uit drie bronnen met een vaste volgorde.

Gealloceerde cellen gaan voor. Overal waar de allocatie een stedelijke functie heeft geplaatst (`Stand/Subsector_rel` is gedefinieerd) krijgt de cel de carbonklasse Dichtbebouwde stedelijke gebieden, met een opbouwsnelheid en een maximum van nul.

Nieuwe natuur wordt exogeen opgelegd in plaats van gealloceerd. Die cellen krijgen hun carbonklasse uit het beheertypenraster via `INL_Beheertype`. Het opleggen van natuur en water gebruikt een masker op NatuurType-niveau, terwijl de koolstofwaarde op beheertype-niveau wordt gelezen, wat het veendetail behoudt (zie de paragraaf hieronder).

Alle overige cellen houden de carbonklasse van het vorige jaar, die in het basisjaar uit het LGN-raster volgt via de LGN-relatie in de carbonklassentabel.

### Nieuwbouw met een ontwikkelpakket

De regel hierboven zou van elke nieuwbouwcel een volledig verharde cel maken. Dat klopt niet voor de ontwikkelpakketten die het model alloceert: die hebben een bekende inrichting met gras, bomen, struiken en water. Waar een cel een gealloceerd ontwikkelpakket heeft (`Stand/OP_rel`), komen het maximum en de opbouwsnelheid daarom niet uit één klasse maar uit de naar oppervlakte gewogen samenstelling van het pakket. De zeven subklassen van de pakketinrichting hebben elk een eigen carbonklasse:

| OP-subklasse | Carbonklasse in een regulier pakket | Carbonklasse in een NbS-pakket |
|---|---|---|
| Gebouwvoetafdruk | Primaire wegen en spoorwegen (0) | idem |
| Verhard | Primaire wegen en spoorwegen (0) | idem |
| Water | Kleine zoetwater, sloten en poelen (0) | Riet en watervegetatie (50) |
| Bruin | Kale grond in bebouwd gebied (0) | idem |
| Gras | Gras in primair bebouwd gebied (75) | idem |
| Boom | Bos in primair bebouwd gebied, loofbos of naaldbos (200) | idem |
| Struik | Struikgewas en kreupelhout (87) | idem |

Tussen haakjes staat Cmax in ton C per hectare. De boomklasse hangt af van de ligging: op de hoge gronden (`NbSOPToepassingsgebied/Hoog_NL`, de niet-overstromingsgevoelige delen) telt loofbos, in laag Nederland naaldbos. Het verschil zit vooral in de opbouwsnelheid, 1,8 tegen 0,5 ton C per hectare per jaar. Bij een NbS-pakket telt het water als riet- en watervegetatie in plaats van als open water, omdat dat water als wadi met begroeide oevers is ingericht.

De pakketinrichting bepaalt dus zowel het maximum als de opbouwsnelheid van een nieuwbouwcel. Een NbS-wijk met veel bomen en wadi's bouwt daardoor koolstof op waar een gewone wijk op nul blijft staan.
## Nieuwe natuur vertalen naar carbonklassen

Nieuwe natuur wordt aangeleverd als beheertypen (INL Index Natuur en Landschap). De vertaling naar carbonklassen gebeurt op beheertype-niveau. De mapping volgt waar mogelijk het LHM-landgebruikstype: loofbos naar Loofbos (44), naaldbos naar Naaldbos (45), expliciete gemengd-bos subtypes naar Gemengd bos (46), open water en vennen naar de zoetwaterklasse (16), kaal zand en strand naar Kale grond in natuurgebied (50), en natuurlijke graslanden en schraallanden (N10 tot en met N13) naar Overig open begroeid natuurgebied (51). De veentypen zijn bewust op de hoge veenwaarden gehouden. Een paar toewijzingen zijn een keuze die in de classificatie kan worden aangepast: vochtige heide (N06.04) is op Droge heide (47) gezet omdat de tabel geen natte-heideklasse heeft, vennen (N06.05 en N06.06) op de zoetwaterklasse omdat hun staande voorraad vrijwel nul is en de veenbodem door SOMERS wordt afgehandeld, wilgengriend (N17.05) op Struikgewas (48), en de omvormingstypen (N00.01 en N00.02) op Kale grond (50) als placeholder omdat die cellen nog geen staande natuurvoorraad zijn.

De volledige vertaaltabel staat hieronder. De koolstofwaarden per doelklasse staan in de tabel in de vorige paragraaf.

| Beheertype | Naam | CC | Carbonklasse |
|---|---|---|---|
| N00.01 | Nog om te vormen naar natuur | 50 | Kale grond in natuurgebied |
| N00.02 | Omvorming - Kwaliteitsimpuls | 50 | Kale grond in natuurgebied |
| N01.01 | Zee en wad | 19 | Kust-/estuariumwater |
| N01.02 | Duin- en kwelderlandschap | 49 | Duinen (begroeid) |
| N01.03 | Rivier- en moeraslandschap | 18 | Riet en watervegetatie |
| N01.04 | Zand- en kalklandschap | 51 | Overig open begroeid natuurgebied |
| N02.01 | Rivier | 16 | Grote zoetwaterlichamen (meren) |
| N03.01 | Beek en bron | 16 | Grote zoetwaterlichamen (meren) |
| N04.01 | Kranswierwater | 16 | Grote zoetwaterlichamen (meren) |
| N04.02 | Zoete plas | 16 | Grote zoetwaterlichamen (meren) |
| N04.03 | Brak water | 16 | Grote zoetwaterlichamen (meren) |
| N04.04 | Afgesloten zeearm | 16 | Grote zoetwaterlichamen (meren) |
| N05.01 | Moeras (vervallen per 2021) | 18 | Riet en watervegetatie |
| N05.01.02 | Landriet | 18 | Riet en watervegetatie |
| N05.01.03 | Waterriet | 18 | Riet en watervegetatie |
| N05.01.06 | Moerasstruweel | 48 | Struikgewas / kreupelhout |
| N05.01.07 | Moerasloofbos | 23 | Bos in hoogveengebied |
| N05.01.11 | Galigaanmoerassen | 18 | Riet en watervegetatie |
| N05.01.13 | Open zand | 50 | Kale grond in natuurgebied |
| N05.01.14 | Slikkige rivieroever | 50 | Kale grond in natuurgebied |
| N05.02 | Gemaaid rietland | 18 | Riet en watervegetatie |
| N05.03 | Veenmoeras | 22 | Hoogveen (veenmoeras) |
| N05.04 | Dynamisch moeras | 18 | Riet en watervegetatie |
| N06.01 | Veenmosrietland en moerasheide | 22 | Hoogveen (veenmoeras) |
| N06.02 | Trilveen | 22 | Hoogveen (veenmoeras) |
| N06.03 | Hoogveen | 22 | Hoogveen (veenmoeras) |
| N06.04 | Vochtige heide | 47 | Droge heide |
| N06.05 | Zwakgebufferd ven | 16 | Grote zoetwaterlichamen (meren) |
| N06.06 | Zuur ven of hoogveenven | 16 | Grote zoetwaterlichamen (meren) |
| N07.01 | Droge heide | 47 | Droge heide |
| N07.02 | Zandverstuiving | 50 | Kale grond in natuurgebied |
| N08.01 | Strand en embryonaal duin | 50 | Kale grond in natuurgebied |
| N08.02 | Open duin | 49 | Duinen (begroeid) |
| N08.02.01 | Zeereep en strand | 50 | Kale grond in natuurgebied |
| N08.02.02 | Stuivend duinzand | 50 | Kale grond in natuurgebied |
| N08.02.03 | Witte duinen | 49 | Duinen (begroeid) |
| N08.02.07 | Droog duingrasland kalkrijk | 49 | Duinen (begroeid) |
| N08.02.08 | Droog duingrasland kalkarm | 49 | Duinen (begroeid) |
| N08.02.11 | Duinstruweel | 48 | Struikgewas / kreupelhout |
| N08.02.15 | Duingrasland | 49 | Duinen (begroeid) |
| N08.03 | Vochtige duinvallei | 51 | Overig open begroeid natuurgebied |
| N08.04 | Duinheide | 47 | Droge heide |
| N09.01 | Schor of kwelder | 20 | Zilte schorren / brakgetijdenvlakten |
| N10.01 | Nat schraalland | 51 | Overig open begroeid natuurgebied |
| N10.02 | Vochtig hooiland | 51 | Overig open begroeid natuurgebied |
| N11.01 | Droog schraalgrasland | 51 | Overig open begroeid natuurgebied |
| N12.01 | Bloemdijk | 51 | Overig open begroeid natuurgebied |
| N12.02 | Kruiden- en faunarijk grasland | 51 | Overig open begroeid natuurgebied |
| N12.03 | Glanshaverhooiland | 51 | Overig open begroeid natuurgebied |
| N12.04 | Zilt- en overstromingsgrasland | 51 | Overig open begroeid natuurgebied |
| N12.05 | Kruiden- en faunarijke akker | 51 | Overig open begroeid natuurgebied |
| N12.06 | Ruigteveld | 51 | Overig open begroeid natuurgebied |
| N13.01 | Vochtig weidevogelgrasland | 51 | Overig open begroeid natuurgebied |
| N13.02 | Wintergastenweide | 51 | Overig open begroeid natuurgebied |
| N14.01 | Rivier- en beekbegeleidend bos | 44 | Loofbos (natuur/produktiebos) |
| N14.02 | Hoog- en laagveenbos | 23 | Bos in hoogveengebied |
| N14.03 | Haagbeuken- en essenbos | 44 | Loofbos (natuur/produktiebos) |
| N15.01 | Duinbos | 45 | Naaldbos |
| N15.01.01 | Duinbos -- gemengd bos | 46 | Gemengd bos |
| N15.01.02 | Duinbos -- loofbos | 44 | Loofbos (natuur/produktiebos) |
| N15.01.03 | Duinbos -- naaldbos | 45 | Naaldbos |
| N15.02 | Dennen-, eiken- en beukenbos | 44 | Loofbos (natuur/produktiebos) |
| N15.02.01 | -- gemengd bos | 46 | Gemengd bos |
| N15.02.02 | -- loofbos | 44 | Loofbos (natuur/produktiebos) |
| N15.02.03 | -- naaldbos | 45 | Naaldbos |
| N16.01 | Droog bos met productie (vervallen) | 44 | Loofbos (natuur/produktiebos) |
| N16.01.01 | -- gemengd | 46 | Gemengd bos |
| N16.01.02 | -- loofbos | 44 | Loofbos (natuur/produktiebos) |
| N16.01.03 | -- naaldbos | 45 | Naaldbos |
| N16.02 | Vochtig bos met productie (vervallen) | 44 | Loofbos (natuur/produktiebos) |
| N16.03 | Droog bos met productie | 45 | Naaldbos |
| N16.03.01 | -- gemengd bos | 46 | Gemengd bos |
| N16.03.02 | -- loofbos | 44 | Loofbos (natuur/produktiebos) |
| N16.03.03 | -- naaldbos | 45 | Naaldbos |
| N16.04 | Vochtig bos met productie | 44 | Loofbos (natuur/produktiebos) |
| N16.04.01 | -- gemengd bos | 46 | Gemengd bos |
| N16.04.02 | -- loofbos | 44 | Loofbos (natuur/produktiebos) |
| N16.04.03 | -- naaldbos | 45 | Naaldbos |
| N17.01 | Vochtig hakhout en middenbos (vervallen) | 44 | Loofbos (natuur/produktiebos) |
| N17.02 | Droog hakhout | 44 | Loofbos (natuur/produktiebos) |
| N17.03 | Park- en stinzenbos | 44 | Loofbos (natuur/produktiebos) |
| N17.04 | Eendenkooi | 44 | Loofbos (natuur/produktiebos) |
| N17.05 | Wilgengriend | 48 | Struikgewas / kreupelhout |
| N17.06 | Vochtig en hellinghakhout | 44 | Loofbos (natuur/produktiebos) |

## Berekening van opslag en vastlegging

De berekening staat in het sjabloon `CarbonStorageSequestration_T`, dat per zichtjaar wordt geïnstantieerd. De lengte van de periode komt uit de Zichtjaar-classificatie. Per cel worden een maximum (`Carbon/Stock/Max_ha`) en een opbouwsnelheid (`Carbon/Max/Totaal/Flow_ha_jaar`) bepaald, uit de carbonklasse of, bij een ontwikkelpakket, uit de samenstelling van dat pakket. Daarna volgt de recursie uit de paragraaf Concept en rekenregels.

De vorige voorraad komt uit `PrevZichtjaar`. Dat is het basisjaar in het eerste allocatiejaar, en anders het resultaat van het vorige zichtjaar. De keten loopt dus over de zichtjaren heen; wie alleen het eindjaar doorrekent, krijgt een andere uitkomst dan wie alle zichtjaren doorrekent.

De indicator levert twee grootheden naast elkaar. De vastlegging (`Carbon/Flow`) is het verschil tussen de huidige en de vorige voorraad over de periode; de opslag (`Carbon/Stock`) is de staande voorraad zelf in het zichtjaar. Beide worden met 44/12 naar CO2 omgerekend en met het celoppervlak (`AdminDomain/NrHaPerCell`) naar een absolute hoeveelheid per cel. Daarnaast staat het verschil in staande voorraad ten opzichte van het basisjaar apart (`CO2FlowTovBasisjaar`).

## Uitvoer

![Verandering van de koolstofvoorraad](koolstof-kaart.png)

Voor elk zichtjaar schrijft de indicator drie gemaskeerde GeoTIFFs weg, beperkt tot het studiegebied:

| Bestand | Inhoud |
|---|---|
| `CarbonStorageSequestration_stock_<jaar>_tonCO2_<studiegebied>.tif` | De opslag: de staande CO2-voorraad in het zichtjaar zelf |
| `CarbonStorageSequestration_seq_ThisPeriod_<jaar>_tonCO2_<studiegebied>.tif` | De vastlegging over de periode sinds het vorige zichtjaar, positief bij opname en negatief bij uitstoot |
| `CarbonStorageSequestration_stock_FromBaseYear_<jaar>_tonCO2_<studiegebied>.tif` | Het verschil in staande voorraad ten opzichte van het basisjaar |

Het basisjaar schrijft naar de basisjaarmap, latere jaren naar de casusmap.

Let op het verschil tussen vastlegging en opslag. De vastlegging is een verschil over een enkele periode en is dus nul in een zichtjaar waarin de voorraad niet verandert, bijvoorbeeld in 2120 wanneer de allocatie tot stilstand is gekomen. De opslag toont dan nog steeds de volledige staande voorraad. Voor een vergelijking tussen varianten in het eindjaar is de derde kaart, het verschil met het basisjaar, meestal het meest bruikbaar: die telt de hele reeks perioden op zonder afhankelijk te zijn van wat er toevallig in het laatste decennium gebeurde.

## Veen en de relatie met SOMERS

Deze indicator beschrijft de staande koolstofvoorraad, dat wil zeggen biomassa en de ondiepe bodempool. De diepe veenoxidatieflux door ontwatering wordt apart gemodelleerd in SOMERS, zie [[CO2 uitstoot veengebieden]]. De twee mogen niet zonder controle van de afbakening bij elkaar worden opgeteld, omdat beide veen raken. De keuze voor kolom E begrenst hoogveen op 200 ton C per hectare, wat past bij een vegetatie- en topsoilpool en niet bij de volledige veenkolom (kolom D geeft 930). Het behouden van het beheertype-detail zorgt ervoor dat nieuwe veennatuur de hoogveenwaarde meekrijgt in plaats van een verdund natuurgemiddelde.

## Aannames en te bevestigen punten

- De startvoorraad uit de bodemkoolstofkaart meet de bovenste 30 centimeter bodem, terwijl Cmax uit de kengetallentabel ook de begroeiing omvat. Die twee zijn niet dezelfde grootheid; op ongeveer tweederde van het areaal ligt de kaartwaarde boven het klassemaximum. Daarom staat het begrenzen van de startvoorraad standaard uit en boekt het model alleen af bij een echte landgebruiksverandering.
- De koolstoftabel is in ton koolstof; CO2 volgt uit 44/12.
- Omdat meerdere carbonklassen dezelfde LGN-code kunnen delen, geeft de basisjaarvertaling vanuit LGN één representatieve carbonklasse per LGN-klasse terug.
- De carbonklassen van de OP-subklassen zijn een best passende toekenning uit dezelfde Deltares-tabel; ze staan in `Classifications/Grondgebruik/OPSubklasseK` en zijn per regel aanpasbaar.
- Diverse beheertype-toewijzingen zijn keuzes die in de classificatie kunnen worden herzien; de paragraaf Nieuwe natuur vertalen naar carbonklassen noemt ze bij naam.
- De indicator kent geen verlies buiten de afboeking bij landgebruiksverandering. Achteruitgang van bestaande natuur of bodemdaling zonder functieverandering leidt hier niet tot een lagere voorraad.
