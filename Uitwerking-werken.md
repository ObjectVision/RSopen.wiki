[[Terug|Modelstructuur-op-hoofdlijnen#uitwerking-per-sector]]

Werken wordt gealloceerd na wonen. Op hoofdlijnen volgt de sector dezelfde procedure: een iteratieve toewijzing van subsectoren, in onderlinge concurrentie, op basis van de beschikbaarheid en de relatieve geschiktheid van locaties. Wat werken anders maakt is de eenheid waarin de opgave wordt uitgedrukt (banen in plaats van woningen), het ontbreken van ontwikkelpakketten, en het feit dat een cel bijna nooit door één subsector wordt gebruikt.

Deze pagina beschrijft de sector als geheel. De onderdelen die werken deelt met de andere sectoren staan elders: de zeef en de restricties op [[Beschikbaarheid]], het kansmodel op [[Geschiktheid]], de dichtheid op [[Dichtheid]], de stand in het basisjaar op [[Startstaat]] en de iteratie op [[Allocatie procedure in formules|Allocatie-procedure-in-formules]].

---

## Sector en subsectoren

De sector kent zes subsectoren, de klassenindeling Jobs6 (`Classifications/Actor/Jobs6`). Ze zijn opgebouwd uit de elf sectoren van TIGRIS XL, de bron van de claim, zodat elke subsector een eigen claim heeft. De standvariabele is de baan; daarnaast draagt elke cel de pandvoetafdruk per subsector, want die is de fysieke ruimtemaat waarmee de rest van het model rekent.

| subsector | TIGRIS-sectoren | BAG-gebruiksdoelen | CBS-grondgebruik | verzorgend |
|---|---|---|---|---|
| `Industrie_energie` | industrie (SBI 06 tot en met 39: delfstoffen, industrie, energie, water en afval) | industrie en utiliteit-combi, het deel naar het aandeel van deze subsector in de banen | bedrijfsterrein | nee |
| `Bouw_installatie` | nijverheid (SBI 41 tot en met 43, de bouw) | industrie en utiliteit-combi, de rest | bedrijfsterrein | nee |
| `Logistiek_vervoer` | transport en logistiek | logistiek (eigen pandenlijst) | bedrijfsterrein | nee |
| `Detailhandel_consumentendiensten` | detailhandel en de twee sectoren consumentendiensten | winkel, bijeenkomst, sport, logies | detailhandel en horeca | ja |
| `Zak_dienstverlening` | zakelijke dienstverlening | kantoor | bedrijfsterrein | nee |
| `Overheid_kw_diensten` | zorg, overheid en onderwijs | celfunctie, gezondheidszorg, onderwijs | voorzieningen | ja |

In de tekst heten ze kortweg industrie, bouw, logistiek, detailhandel en consumentendiensten, zakelijke dienstverlening, en overheid en kwartaire diensten. De indeling volgt TIGRIS: een deel van een TIGRIS-sector naar een andere subsector verplaatsen zou ook een verschuiving van de claim vragen, en daar is geen bron voor. Daarom blijven bijvoorbeeld de lichte maakindustrie en de afvalverwerking bij industrie, en de handel in en reparatie van auto's bij logistiek.

Logies valt onder detailhandel en consumentendiensten. Dat is van belang bij elke indicator die de pandvoetafdruk van werken optelt: verblijfsrecreatie zit er al in en mag er niet nog eens naast worden geteld.

De twee verzorgende subsectoren, detailhandel en consumentendiensten en overheid en kwartaire diensten, zijn de werkgelegenheid die de bevolking bedient en daarom in en bij woongebied hoort. Die eigenschap staat als kolom `IsVerzorgend` in de classificatie, zodat de allocatie en de tredes dezelfde subsectoren bedoelen.

Twee kolommen bepalen verder waar een subsector terecht kan. Welke soort plancapaciteit voor haar telt staat in `KanOpIndustrieterrein`, `KanOpAlgemeneBedrijfslocatie` en `KanOpKantoor`: industrie kan alleen op industrieterrein, bouw en logistiek op industrieterrein en op een algemene bedrijfslocatie, en de drie dienstensubsectoren op een algemene bedrijfslocatie en een kantoorlocatie, maar niet op industrieterrein. En welke bouwwijzen tegen overstroming een subsector mag gebruiken staat in `BouwwijzeToegestaan`, in dezelfde vorm als bij de woonontwikkelpakketten.

De allocatie loopt per allocatieregio, van de fijnste regio-indeling naar grovere indelingen die de overloop opvangen; welke indelingen dat zijn staat in de tabel `SectorAllocRegioTabel` in ModelParameters. Een regio die al boven haar claim zit, verrekent dat overschot met de andere regio's die in dezelfde regio van de volgende ronde liggen: hun restclaim wordt naar rato kleiner, zodat de grotere regio als geheel op haar claim uitkomt waar dat kan. Er gaan daarbij geen banen weg. Zie [[Overflow]].

## De stand in het basisjaar

De stand komt uit het Landelijk Informatiesysteem Arbeidsplaatsen (LISA) voor het peiljaar `LISA_StartYear`, gekoppeld aan panden uit de BAG. LISA is niet publiek beschikbaar; voor de open versie bestaat een benadering die de banen per gemeente en per werksubsector naar gridcellen desaggregeert (`Use_AltLISA`). Zie [[Startstaat]] en [[BAG verwerking|BAG-verwerking]].

Omdat het model met pandvoetafdruk rekent en niet met terreinoppervlak, moet die voetafdruk over de subsectoren worden verdeeld. Dat is het onderwerp van de kadertekst hieronder.

***

### Multifunctioneel ruimtegebruik

Ruimtegebruik is zelden homogeen. Zeker bij de functie werken kan een cel meestal niet aan één subsector worden toegewezen. Het model benadert dit via de mate waarin panden door verschillende subsectoren worden gebruikt, en bepaalt op basis daarvan het aantal vierkante meters pandvoetafdruk (netto ruimtegebruik) per subsector. Zelfs een enkel pand in de BAG heeft niet per se één gebruiksfunctie, maar kan meerdere objecten met meerdere gebruiksdoelen bevatten.

Neem bijvoorbeeld een pand met een voetafdruk van 100 m2, dat twee objecten bevat: één object met een kantoorgebruiksdoel en een vloeroppervlak van 80 m2 en één met een winkelgebruiksdoel met 120 m2 vloeroppervlak. In dat geval wordt die voetafdruk van 100 m2 naar rato van de oppervlaktes van de objecten daarin verdeeld, gegroepeerd naar het gebruiksdoel. Oftewel 40 procent is kantoor en 60 procent is winkel, wat in deze cel 40 m2 pandvoetafdruk kantoor en 60 m2 winkel oplevert.

Drie kanttekeningen daarbij. Een verblijfsobject met een woonfunctie telt volledig als woning, ook als het daarnaast een andere functie heeft. Een verblijfsobject zonder woonfunctie maar met meer dan één utiliteitsfunctie wordt over zijn eigen functies verdeeld naar rato van de typische omvang van die functies; de verdeelsleutel staat in `ModelParameters/Werken/UtiliteitCombi`, en wat niet te verdelen valt blijft in de restklasse utiliteit-combi, die net als het gebruiksdoel industrie naar industrie en bouw gaat. En een pand wordt opgesplitst wanneer het groter is dan de omlijning van een gridcel; daarmee wordt ook de bijbehorende fractie van de pandvoetafdruk en de resulterende m2 per gebruiksdoel verdeeld.

De BAG kent geen gebruiksdoel voor de bouw. De voetafdruk van industrie en utiliteit-combi wordt daarom per cel van 25 meter verdeeld over industrie en bouw, naar het aandeel van industrie in de LISA-banen van die twee op de cel (`BaseData/StartState/PandFootprint/SplitsingIndustrieBouw`). Op een cel zonder banen in industrie of bouw geldt hun verhouding in de omgeving, met hetzelfde afstandsverval en dezelfde straal van 5 kilometer als bij de voetafdruk per baan (`ModelParameters/Werken/SplitsingIndustrieBouw`), zodat de verdeling en de dichtheid dezelfde omgeving zien; heeft ook de omgeving te weinig banen van de twee, dan geldt de landelijke verhouding. Zo heeft elk van beide een eigen voetafdruk en een eigen dichtheid; zonder die verdeling kreeg een van de twee de hele voetafdruk en de ander een dichtheid van nul.

Een bijzonderheid is de subsector logistiek. Distributiecentra zijn in de BAG niet als zodanig herkenbaar: ze hebben meestal het gebruiksdoel industrie, of helemaal geen object. Daarom bepaalt een aparte pandenlijst welke panden logistiek zijn; die panden tellen met hun volledige voetafdruk mee als logistiek. De lijst bestaat uit een statische set (stand 2021), met `BAG_LogistiekDynamisch` aangevuld met een uit LISA afgeleide typering van panden met een bouwjaar vanaf `LogistiekAanvulling/NefsPeiljaar` die niet in de set staan (`ModelParameters/Werken/LogistiekAanvulling`). Zie [[BAG verwerking|BAG-verwerking]] voor de details.

***

## De opgave

Het landelijke totaal per subsector en per zichtjaar komt, net als bij wonen, uit Tigris XL. Vanaf `FromWhichDoWeKeepTIGRISconstant` blijft het staan op de laatste geleverde jaargang. De claim is een voorraaddoel: de restclaim is de claim min de stand op dat moment.

De verdeling over de regio's maakt het model zelf, per gemeente, zodat elke regio-indeling dezelfde verdeling heeft. Elke gemeente krijgt het aandeel dat zij heeft in de waargenomen trend van de banen in het basisjaar (`PrivData/TrendBasisjaar`), en de claim van een allocatieregio is de som over haar gemeenten. De vier niet-verzorgende subsectoren houden zo hun verdeling van het basisjaar. Bij de twee verzorgende subsectoren gaat het gewicht van een gemeente maal de groei van haar woningen sinds het basisjaar, met de woningen die de allocatie in hetzelfde zichtjaar voor wonen heeft gebouwd, zodat deze banen de woningen volgen die het model bouwt (`ModelParameters/ClaimBasisjaar/VerdelingVerzorgend` op `Woningen`). Een gemeente buiten het studiegebied krijgt de groei van de woonclaim van haar regio. Op de stand `TIGRIS` volgen de verzorgende subsectoren in plaats daarvan de regionale verdeling van de levering.

Een verschil tussen de stand in het basisjaar en het niveau dat de claim voor datzelfde jaar geeft, wordt in het eerste zichtjaar een overschot dat blijft staan, want banen vertrekken alleen waar de claim daalt (zie De stand voor de allocatie hieronder), of een tekort dat de allocatie bijbouwt, terwijl er niets veranderd is. Zo'n verschil bestaat, want de stand komt uit LISA en de claim uit een TIGRIS-pad dat het basisjaar niet exact op de waarneming legt.

Daarom kent het landelijke totaal een anker, `ModelParameters/ClaimBasisjaar/Anker`:

| stand | wat hij doet |
|---|---|
| `TIGRIS` | de claim is het niveau dat de levering geeft, zonder correctie |
| `TrendLISA` | de claim wordt per subsector geschaald met de verhouding tussen de waargenomen trendwaarde in het basisjaar en de geleverde waarde in datzelfde jaar, landelijk |
| `TrendLISARegio` | hetzelfde, maar met een factor per allocatieregio |

Het landelijke verschil tussen de twee bronnen is vooral conjunctureel: de waarneming in het basisjaar ligt boven haar eigen trend over de voorafgaande jaren, terwijl de geleverde waarde vrijwel op die trendwaarde ligt. Ankeren op de waarneming zelf zou een hoogconjunctuur als structurele claim voor de rest van de eeuw vastleggen. Ankeren op de trend haalt wel het niet-conjuncturele deel per subsector eruit, dat landelijk tot nul optelt maar per subsector wel bestaat. De trendwaarde per subsector (`ClaimBasisjaar/TrendLISA`) is een lineaire trend over de LISA-jaren voor het basisjaar, doorgetrokken naar het basisjaar, zodat het basisjaar zelf de schatting niet meebepaalt. Omdat de claim per regio uit de gemeenten wordt opgeteld, bepaalt het anker alleen het landelijke totaal. De factor per regio van `TrendLISARegio` werkt daardoor alleen nog bij de verzorgende subsectoren als `VerdelingVerzorgend` op `TIGRIS` staat; een regio met minder dan `Ondergrens` banen in het basisjaar valt dan terug op de landelijke factor, want een verhouding tussen twee kleine getallen is ruis. Welke stand een toepassing kiest staat op de toepassingspagina.

## De stand voor de allocatie

Voordat werken in een zichtjaar alloceert, verandert het model de banen in de bestaande cellen op drie manieren: de banen in bestaande werkcellen volgen een regel voor verlies en opvang, een deel van de groei komt aan huis, en waar de claim daalt vertrekken banen. Alle drie rekenen per subsector en per regio van werken, de fijnste regio-indeling waarop werken alloceert, met de jaren sinds het vorige zichtjaar en in het eerste zichtjaar met de jaren sinds het basisjaar. De pandvoetafdruk blijft daarbij staan; wat verandert, zijn de banen in de bestaande panden.

De claim waarmee ze rekenen, is die met de woningen van voor de allocatie van dit zichtjaar (`Werken_VoorAllocatie` in de claims), want de woningen van het zichtjaar zijn dan nog niet gealloceerd. Een verzorgende subsector die de woningen volgt, rekent met de claim van het vorige zichtjaar maal de landelijke groei van zijn claim, omdat zijn claim per regio anders te weinig groeit zolang die woningen er niet staan.

### Banen in bestaande werkcellen

In een cel met een werkvoetafdruk veranderen de banen van een subsector over de jaren sinds het vorige zichtjaar met de factor

```
Factor = (1 - Verlies + Opvang × Groei) ^ jaren
```

waarin `Groei` de groei per jaar is van de claim van de subsector in de regio van werken, zonder de banen aan huis (`Zichtjaar_T/StateVoorAllocatie/Werkdichtheid`). `Verlies` is het deel van de banen dat bestaande werkcellen per jaar verliezen aan nieuwe of vernieuwde panden als de claim in hun regio niet groeit. `Opvang` is het deel van de groei van de claim dat bestaande werkcellen zelf opvangen; de rest gaat naar nieuwe werkcellen. Beide staan in `ModelParameters/Werken/Groeifactor`, voor de zes subsectoren gelijk: `Verlies` op 0,40 procent per jaar in het basisjaar en `Opvang` op 0,68. `VariantK.dms` neemt ze over (`VerliesWerkdichtheid_<subsector>` en `OpvangWerkdichtheid`), zodat een variant ze kan verzetten. Met deze waarden blijft een bestaande werkcel in het basisjaar gelijk bij een groei van de claim van 0,59 procent per jaar; daarboven wint hij banen en daaronder verliest hij ze.

`Verlies` daalt van zijn waarde in het basisjaar lineair naar nul in `JaarVerliesNul` (`ModelParameters/Werken/Groeifactor`, standaard 2040) en blijft daarna nul. Het punt waarop een bestaande werkcel gelijk blijft, schuift daarmee naar nul groei: na `JaarVerliesNul` verliest hij alleen nog banen als de claim in zijn regio daalt. Dat het verlies zo afvlakt, en in welk jaar het nul is, is een keuze en geen schatting. Het jaar staat in ModelParameters en niet in `VariantK.dms`, en geldt dus voor alle varianten. Omdat een zichtjaar meerdere jaren omvat, rekent de regel met het gemiddelde van `Verlies` over de jaren sinds het vorige zichtjaar (`Templates/Densities/DichtheidZichtjaar_T`, `Werkdichtheid/DeelVerlies`); dat benadert het product van de factoren per jaar.

Beide zijn geschat op LISA 2017 en 2023, met de vestigingen in het BAG-pand van hetzelfde jaar: op de plekken van de werkpanden van 2017, dus met sloop, herbouw en uitbreiding erin, afgezet tegen de groei van de banen in de werkpanden van de gemeente, lineair en gewogen met de banen. Ze gelden voor de zes subsectoren samen, want in de verschillen per subsector zit deels de wisseling tussen sectoren in hetzelfde pand, en die vraagt geen nieuwe ruimte. De groei telt zonder de banen aan huis, omdat `Opvang` is geschat op de groei in werkpanden.

De regel geldt alleen in een cel met een werkvoetafdruk. In een cel zonder werkvoetafdruk, zoals een woning met banen aan huis, blijven de banen gelijk, en een cel buiten de regio's van werken rekent met nul groei. Wat de regel toevoegt, wordt per regio begrensd op het tekort vlak voor de aanpassing, de claim min de banen na de BAG-nieuwbouw en min de banen aan huis van dit zichtjaar, zodat de regel een regio niet boven haar claim brengt. Wat de regel weghaalt, blijft onbegrensd en komt via de restclaim terug in de allocatie. Nieuwe werkcellen krijgen de voetafdruk per baan van het basisjaar; zie Dichtheid hieronder.

### Banen aan huis

Een deel van de groei van de banen komt niet in een werkpand terecht maar in een woning. Per subsector komt daarom een vast deel van de groei van de claim aan huis (`ModelParameters/Werken/AanHuis`): het deel van de groei van 2017 tot 2022 dat in LISA in een woning zonder werkvoetafdruk zat, landelijk gemeten.

| subsector | deel van de groei aan huis |
|---|---:|
| industrie | 0,2165 |
| bouw | 0,5664 |
| logistiek | 0,3077 |
| detailhandel en consumentendiensten | 0,6139 |
| zakelijke dienstverlening | 0,4279 |
| overheid en kwartaire diensten | 0,2249 |

Per regio van werken is dat het deel maal de groei van de claim sinds het vorige zichtjaar, nul bij een dalende claim en hooguit het tekort van de regio. Die banen komen bij de woningen na de woonallocatie van de eerste sequentie en voordat werken alloceert, verdeeld over alle woningen in de regio naar het aantal woningen per cel (`Zichtjaar_T/Impl/BanenAanHuis`). Ze krijgen geen bedrijfsgrond en geen pandvoetafdruk. Omdat ze in de stand staan, tellen de restclaim en de claimrealisatie ze vanzelf mee, en werken alloceert alleen de rest. Bij de verzorgende subsectoren gaat eraf wat de woonallocatie in de regio al aan banen meebracht, de verzorgende banen van de woonpakketten (zie Verzorgend werken en woongebied hieronder).

### Vertrek bij een dalende claim

Komen de banen van een subsector in een regio na de regel voor bestaande werkcellen boven de claim uit, dan vertrekt het verschil voordat werken alloceert (`Zichtjaar_T/StateVoorAllocatie/Vertrek`), maar hooguit zoveel als de claim sinds het vorige zichtjaar daalt. In het eerste zichtjaar telt de daling sinds de claim van het basisjaar, met hetzelfde anker (`Werken_Basisjaar` in de claims). Zo vertrekken banen alleen waar de claim daalt: een regio met een groeiende claim houdt haar overschot, en een verschil tussen de stand en de claim in het basisjaar gaat er niet uit.

Het vertrek wordt over de cellen van de regio verdeeld naar hun banen maal een factor per subsector (`ModelParameters/Werken/Vertrek/Factor`). De factor hangt af van de banen van de subsector in de cel van 100 meter, in vier klassen (minder dan 5, 5 tot 20, 20 tot 100, en 100 of meer), en van de ligging van die cel op of buiten een IBIS-werklocatie. Hij is gemeten op LISA 2017 en 2022 (`Diagnose/Werken/VertrekKans`), als het deel van de banen in een vestiging die werd opgeheven of naar een andere cel verhuisde, gedeeld door dat deel over de hele subsector: uit een cel met weinig banen vertrok een veel groter deel dan uit een cel met veel banen. Alleen de verhouding tussen de cellen van een regio telt, niet het niveau. Een cel verliest hooguit haar eigen banen.

De [[Claimrealisatie]] van werken telt het vertrek mee: ze deelt de stand door het grootste van de claim en de stand van het basisjaar min de daling van de claim sinds het basisjaar, zodat een dalende subsector die precies zijn claim haalt niet als onderrealisatie telt.

## Geschiktheid

Het empirische deel van de geschiktheid kan, anders dan bij wonen, niet op transactieprijzen worden gebaseerd; die data zijn er niet. In plaats daarvan is de kans op voorkomen geschat: een multinomiaal logitmodel dat verklaart in welke cellen van 2017 tot 2022 en van 2022 tot 2026 werkpanden per subsector zijn gebouwd, uit locatiefactoren, met geen bouw als referentiecategorie. Elke locatie krijgt zo per subsector een kans op ontwikkeling. De volledige beschrijving, de variabelen, welke geschatte termen wel en niet worden toegepast en de vintage van de invoerdata staan op [[Geschiktheid]].

In de allocatie wijkt de werkengeschiktheid op drie punten af van die statische kaart, alle drie vast ingebouwd en uitgewerkt op [[Geschiktheid]]:

- de kaart wordt per zichtjaar bijgewerkt (`Zichtjaar_T/Impl/WerkenGeschiktheid`) met het landgebruik dat het model in eerdere zichtjaren heeft gealloceerd of opgelegd, uit de beginstand van het zichtjaar, en met de afstand tot het bebouwd gebied dat daardoor is aangegroeid, zodat nieuw werken vervolgallocaties aantrekt; alleen toevoegingen tellen, bouwterrein, de UAI en de IBIS-werklocaties blijven statisch, en in het eerste zichtjaar is de kaart gelijk aan de statische kaart;
- binnen een subsector rangschikt de allocatie op het raw-nut in plaats van op de genormaliseerde kans, omdat binnen een subsector alleen de rangorde telt en de kansdeling cellen die voor meerdere sectoren aantrekkelijk zijn ten onrechte omlaag drukt;
- bij een botsing tussen subsectoren die dezelfde cel boven hun zaaglijn hebben geldt eerst een prioriteit en pas daarbinnen de kans: de eigen dominante kantoor- of instellingscel, dan harde plannen, zachte plannen en stimuli, gefilterd op de `KanOp`-kolommen. Na de vervaldatum van de plancapaciteit (`PlancapaciteitGeldigTotEnMet`) blijven daarvan de stimuli en de bestaande cel over.

Daarnaast dragen twee voorrangstredes de plek waar nieuwe werkgelegenheid landt, allebei als hoogste as in een eigen tredetabel: bestaand kantoorgebied voor zakelijke dienstverlening en de kom of de wijkrand voor de twee verzorgende subsectoren, waarbij bij overheid en kwartaire diensten de bestaande instelling daar nog voor gaat. Industrie, bouw en logistiek hebben die extra as niet; hun ladder bestaat in de BAU-set uit harde en zachte plannen en drie hardheden van stimuli, elk binnen en buiten bouwterrein. De as bebouwd gebied in de ladders van de dienstensubsectoren kijkt naar de begrenzing van het bestaand bebouwd gebied en groeit niet mee met wat het model in eerdere zichtjaren bouwde: de nabijheid van nieuwbouw telt voor werken via de geschiktheid en niet als voorrang. Zie [[Tredes]] voor de opbouw en de paragraaf over verzorgend werken hieronder.

## Dichtheid

Anders dan bij wonen wordt de dichtheid niet door een ontwikkelpakket voorgeschreven maar vooraf per cel en subsector bepaald, uit twee waarnemingen in het basisjaar. De eerste is de pandvoetafdruk per hectare op de grondgebruiksklasse van de subsector (bedrijfsterrein, detailhandel en horeca, of voorzieningen): per cel de hoogste van de gemiddelden over buurt, wijk, gemeente, NVM-regio, COROP-gebied en provincie, maal een dichtheidsfactor, en daarna uitgesmeerd over een straal van 2 kilometer. Buiten bedrijfsterreinen telt die factor opslagen op bij een station, bij groot water en naar de grootte van de bevolkingskern (`DichtheidFactorOV_NietWonen` en verwante kolommen in `VariantK.dms`).

Op bedrijfsterreinen, dus voor industrie, bouw, logistiek en zakelijke dienstverlening, wordt de voetafdruk per hectare gemeten over de cellen op een bedrijfsmatig IBIS-terrein: zeehaventerrein, bedrijventerrein, platformgebonden bedrijvigheid en agribusinesscomplexen (`IsBedrijfsmatig` in `Classifications/Grondgebruik/IBIS`), uit de IBIS-jaargang van `LISA_StartYear`, zodat de grond en de voetafdruk uit hetzelfde jaar komen. De factor is daar een vaste waarde zonder opslagen (`ModelParameters/Werken/DichtheidFactor_Bedrijfsterreinen`), die op 1,00 staat: een nieuwe cel bouwt op de hoogste gemiddelde dichtheid van de bedrijfsmatige terreinen in de regio's rond de cel. Een ijking op de terreinen die tussen IBIS 2016 en IBIS 2023 bijkwamen, geeft een lagere factor, maar op die terreinen heeft meer dan de helft van de grond nog geen voetafdruk: hij is nog niet bebouwd of in gebruik zonder pand. Waar er wel gebouwd wordt, bouwt de praktijk dichter dan het model. De ijking staat in `Diagnose/Werken/IjkingDichtheid` en `batch/IjkDichtheidWerken.py`.

De tweede waarneming is de pandvoetafdruk per baan, gladgestreken met een potentiaalfunctie zodat er geen sprongen op regiogrenzen ontstaan (`Type_m2perBaan`). Daarin tellen alleen de banen in cellen van 25 meter met een werkvoetafdruk: banen aan huis zitten in een woning zonder werkvoetafdruk, en in de noemer zouden ze nieuwe werkcellen te dicht maken. Voor zakelijke dienstverlening hangt de voetafdruk per baan bovendien af van de nabijheid van een railhalte; zie [[Dichtheid]]. Het aantal banen per hectare is de eerste gedeeld door de tweede. De denkbeeldige ontwikkelaar kiest dus alleen welke subsector waar landt en heeft geen keuze uit varianten van hetzelfde product.

De pandvoetafdruk per baan van een nieuwe werkcel blijft die van het basisjaar, in elk zichtjaar. Wat er in de tijd verandert, zijn de banen in de bestaande werkcellen, via de regel voor verlies en opvang die hierboven onder De stand voor de allocatie staat. Wat de claim meer vraagt dan de bestaande werkcellen opvangen, komt in nieuwe werkcellen terecht, met de dichtheid van het basisjaar.

Voor kantoren geldt daarnaast een eenmalige niveauverschuiving. De kantoorcoefficient is het aantal vierkante meters bruto vloeroppervlak per kantoorbaan, en die daalt door bureaudeling en thuiswerken. De verdikkingsfactor volgt uit de verhouding tussen het doel (`VariantK/Kantoorcoefficient`) en de coefficient in het basisjaar (`ModelParameters/Werken/m2BVO_job_Kantoor_Basisjaar`, 18,0 m2 per baan: de waarde van 20 van voor corona maal 0,90, de verhouding tussen het gebruiksoppervlak per baan in kantoorpanden in 2023 en in 2019), als niveauverschuiving die elk zichtjaar opnieuw op de basisjaarwaarneming wordt gelegd en dus niet cumuleert. In die waarneming zit de bureaudeling tot het basisjaar al; alleen het verschil met het doel voert het model nog door.

Die bureaudeling landt als capaciteit in de bestaande voorraad, op de cellen waar zakelijke dienstverlening in het basisjaar de werkstand domineert (`ModelParameters/Werken/KantoorDominantieDrempel`, met een ondergrens op de celstand in `VerdikkingsMinimumStand_Kantoor`), en niet als extra banen: op zo'n cel is het potentieel minstens de eigen werkstand gedeeld door 1 plus de groeifactor van de kantoorcoefficient. Voor overheid en kwartaire diensten geldt dezelfde constructie op de cellen van een bestaande instelling, met een waargenomen verdikkingsfactor (`VerdikkingsFactor_Overheid`) in plaats van een factor uit een coefficient. Toewijzing aan zo'n cel is verdikking en geen sloop-nieuwbouw: het pand blijft staan en vult verder. Daarom blijven ook de woningen op die cel staan, met hun woonvoetafdruk, net zoals de verzorgende werksubsectoren blijven staan wanneer wonen een cel wint (`Allocatie_T/Impl/VerdringTenzijVerdikking_Expr`). De cel krijgt het werklabel en de woningen blijven in de stand.

De volledige uitwerking, inclusief de maximale werkdichtheid en de manier waarop de bureaudeling als capaciteit in de bestaande voorraad landt, staat op [[Dichtheid]].

## Beschikbaarheid

De algemene zeef geldt ook voor werken: restrictiekaarten, evident benut terrein, plancapaciteit, sloopbescherming en cellen waar het model een ander landgebruik oplegt. Vijf toetsen zijn specifiek voor deze sector; de zeef zelf staat uitgewerkt op [[Beschikbaarheid]]:

1. Volle terreinen in het zeehavengebied. Een IBIS-werklocatie in het vaste zeehavengebied (`SourceData/Grondgebruik/IBIS/Y2022/Zeehavens`) die als vol telt, is voor alle zes de subsectoren uitgesloten, ook binnen harde plancapaciteit. Vol is een terrein als IBIS dat zegt of als de uitgegeven fractie boven `BedrijfsterreinUitgegevenFractieAlsVolBeschouwen` ligt. In de havens is veel grond zonder pand in gebruik voor overslag en opslag in de open lucht, en zonder de toets zou het model die grond met nieuwe werklocaties vullen. Op een vol terrein buiten de havens geldt de toets niet: uitgegeven is daar niet hetzelfde als bebouwd, en lege grond op zo'n terrein mag een werkpand krijgen. De dominante kantoor- en instellingscellen van de verdikking zijn van de toets vrijgesteld, want toewijzing is daar verdikking en geen nieuw ruimtebeslag.
2. Minimale dichtheidstoename (`VariantK/MinimumDichtheidToename_Werken`). Op een cel waar al werkgelegenheid staat moet het potentieel van de subsector die stand met meer dan de drempel overtreffen. Omdat de allocatie celexclusief is, is dit in feite een saldotoets: de subsector die de cel wint sloopt alle andere die er staan.
3. Milieuzonering, in twee richtingen. Gevoelige functies houden afstand tot bestaande bedrijventerreinen, via de IBIS-werklocaties in de zeef, en tot industrie, bouw en logistiek die de allocatie zelf plaatste, via een buffer tijdens de allocatie ([[Beschikbaarheid]]), en nieuwe industrie, bouw en logistiek houden zelf afstand tot bestaand en eerder gealloceerd woongebied (`ModelParameters/Werken/OmgekeerdeMilieuzonering`), met dezelfde VNG-bufferafstand als andersom, zodat de zonering niet afhangt van de volgorde waarin wonen en werken alloceren.
4. Bouwwijze. Een subsector valt af waar geen van de bouwwijzen die zij mag gebruiken tegen de waterdiepte op die plek bestand is. Staat `BouwwijzeVeenGeldtVoorOPs` aan, dan geldt in het veen ook de eis van de bebouwingstypekaart (bodemdalingbestendig of drijvend), met dezelfde schakelaar als bij wonen. Deze toets staat in de basisjaarzeef en niet in de zichtjaarzeef, anders dan bij wonen: werken heeft geen pakketten, en alleen in de basisjaarzeef lopen teller en noemer van de dichtheidstoets over hetzelfde deeloppervlak.
5. Sloopbescherming van woningen. Voor werken gelden de twee sloopleeftijden van de zeef, en binnen harde plancapaciteit van een werksubsector geldt op een cel met woningen in het basisjaar de strengere leeftijd van buiten plannen, `GeenSlooptotLeeftijd_BuitenHardePlancapaciteit`, en niet de soepelere drempel `GeenSlooptotLeeftijd_BinnenHardePlancapaciteit` (`Zeef_T/Impl/VolgtWoonregelInHardePlannen`). Werken dat zo'n cel wint sloopt de woningen, want de allocatie is celexclusief, en werken heeft geen exploitatiesaldo waarin de waarde van die woningen meeweegt. Zonder deze regel zou een werkplan woningen tot een veel lagere leeftijd vrijgeven dan daarbuiten. Wonen zelf kent die leeftijdstoets niet; daar bepaalt de [[Herontwikkelingskans]] welke percelen met woningen vrijkomen. Op de verdikkingscellen vervalt de leeftijdstoets, want daar blijven de woningen staan.

Wat een subsector mag bouwen komt uit een expertoordeel van Deltares (#727): waterbestendig bouwen en ophogen kunnen alle zes de subsectoren dragen, bouwen op palen niet voor industrie, bouw en logistiek, en drijvend bouwen voor geen enkele werksubsector. Deltares gaf het oordeel over palen voor industrie en bouw samen, en het geldt voor beide. Industrie, bouw en logistiek reiken daarmee tot 2,0 meter en de drie andere subsectoren tot 2,5, tegenover 6,0 meter voor een woonpakket dat drijvend mag bouwen: in de diepe delen van de eiszone kan er dus wel gewoond maar niet gewerkt worden. Dat industrie, bouw en logistiek precies dezelfde bouwwijzen toelaten is bovendien geen toeval maar een bewaakte eis, want de overstromingsschade telt hun voetafdruk in een categorie op en leest die met de drempel en de verschuiving van een bouwwijze, en per cel kan dat er maar een zijn. Hoe een bouwwijze de schade verlaagt staat op [[Overstromingsschade]].

Na de zaaglijn toetst de allocatie de vorm van wat er in een iteratie landt, net als bij de andere sectoren. Een cluster moet minstens 75 meter breed zijn (`MorfologischeCleaning_BuurCellen_Werken`) en minstens `Minimum_alloc_group_size_Binnenstedelijk_Werken` groot binnen een BRT-woonkern en `Minimum_alloc_group_size_Buitenstedelijk_Werken` daarbuiten. Wat in hetzelfde zichtjaar al door een andere sector is gealloceerd en de BAG-nieuwbouw tellen mee als aanhechting, want een bedrijventerrein naast een nieuwe wijk is geen versnippering. Voor werken buiten de woonkern bestaat daarnaast een strengere breedtetoets met een volle schijf (`MorfologischeCleaning_Straal_Buitenstedelijk_Werken`); op nul staat die uit. Zie [[Allocatie procedure in formules|Allocatie-procedure-in-formules]].

## Verzorgend werken en woongebied

Detailhandel en consumentendiensten en overheid en kwartaire diensten bedienen de bevolking, maar in een celexclusieve allocatie moeten ze als zelfstandige sector om grond concurreren. Zonder correctie landen ze daardoor op kaal buitengebied, ver van de woningen die ze bedienen. Daar zitten drie verschillende oorzaken achter, en tegenover elk staat een vast ingebouwd mechanisme.

De voorrangstrede. Cellen binnen bestaand bebouwd gebied of binnen `VerzorgendWoongebiedStraal` rond bestaand woongebied gaan voor op alles daarbuiten (`Trede/BinnenWoongebiedOfKom`). Bewust een trede en geen zeef, zodat de claim altijd realiseerbaar blijft en kaal buitengebied alleen nog als overloop dient. De schijf is verankerd op het basisjaar, dus wijken die het model in latere zichtjaren bouwt krijgen binnen hun regio geen voorrang voor voorzieningen. Wel groeit de claim van deze subsectoren mee in de gemeenten waar het model woningen bouwt, zie De opgave hierboven.

Behoud bij woningbouw. Wint wonen een cel, dan blijven deze banen staan in plaats van gesloopt te worden (`BehoudVerzorgendBijWonen` in `Iter_T`, de tak `VerdringingsTak` in `StatePrep_T`): de hoofdfunctie van de cel wordt wonen, de buurtvoorzieningen blijven eronder staan, met hun pandvoetafdruk. Zonder die uitzondering sloopt elke woningbouwlocatie de buurtvoorzieningen die er stonden, groeit dat rechtstreeks door in de restclaim van juist deze twee subsectoren, en kan die claim vervolgens alleen nog naar greenfield. Niet-verzorgend werken wordt wel gesloopt: een fabriek verdwijnt wel als er een wijk komt. En wint een andere sector dan wonen de cel, zoals waterberging, dan gaan ook deze banen op nul.

Voorzieningen in het woonpakket. Een woonontwikkelpakket brengt zelf een beetje verzorgende werkgelegenheid mee, ter hoogte van de woningdichtheid van het pakket maal de waargenomen verhouding banen per woning in bestaand woongebied uit het basisjaar (`BaseData/StartState/VerzorgendBijWonen`), als ondergrens naast wat er al stond. In elke woonwijk zit een supermarkt en een school. Die banen krijgen geen eigen pandvoetafdruk, want ze zitten in de plint van het pakket en dus al in de gebouwvoetafdruk; anders zou de verharding dubbel tellen.

Bij dat laatste mechanisme hoort een waarschuwing. Banen zijn exogeen en zijn de claimvariabele, dus een regel die landelijk meer banen oplevert dan de claim groeit, maakt overrealisatie voordat de allocatie begint. De verhouding is daarom waargenomen en niet verzonnen, en `VerzorgendInWoonOP_Factor` stelt haar bij: lager als de landelijke stand boven de claim uitkomt, hoger als de waarneming een ondergrens blijkt, want de teller telt alleen banen op woongebiedcellen. De landelijke stand hoort tegen de claim te worden gelegd voordat een toepassing die factor kiest; welke waarde een toepassing gebruikt staat op de toepassingspagina.

## Verdringing en volgorde

De allocatie is celexclusief. Wint een werksubsector een cel, dan gaat de stand van alle andere subsectoren daar op nul, ook die van wonen, en die verdrongen eenheden komen als restclaim terug. De uitzondering is een verdikkingscel van zakelijke dienstverlening of overheid en kwartaire diensten: daar blijven de woningen staan, zie Dichtheid hierboven. Werken staat in de allocatievolgorde na wonen en voor de sectoren die daarna komen; alleen de fijnste regel per sector doet mee in vervolgsequenties, zodat verdringing zo lokaal mogelijk wordt opgelost. Zie [[Allocatie procedure in formules|Allocatie-procedure-in-formules]].

## Wat de sector oplevert

Per zichtjaar en per casus schrijft het model de banenstand per subsector en de pandvoetafdruk per subsector weg, plus de gekozen subsector per cel. Die kaarten voeden de [[Landgebruikskaart]], de bereikbaarheidsindicator [[Bereikbaarheid banen|Bereikbaarheid-banen]], de verharding, de piekbuiberging en de overstromingsschade.

## Aannames en beperkingen

De geschiktheid is geschat op de bouw van werkpanden in twee perioden, van 2017 tot 2022 en van 2022 tot 2026, met de top van de logistieke bouwgolf in de eerste; de schatting en haar beperkingen staan op [[Geschiktheid]].

Er zijn geen ontwikkelpakketten. Waar wonen een keuze uit woonmilieus kent, kiest werken alleen de subsector; de dichtheid ligt per cel vooraf vast. Beleid dat op de inrichting van werklocaties aangrijpt, kan alleen via de dichtheidsfactoren of via restricties worden nagebootst.

Het aantal banen is exogeen. Het model verdeelt de banen die het scenario geeft en laat er alleen vertrekken waar de claim daalt, en dan niet meer dan de daling. Elke regel die banen toevoegt of aftrekt grijpt daarmee in op de claim; daarom worden de banen die de regel voor bestaande werkcellen toevoegt en de banen aan huis begrensd op het tekort, landt de bureaudeling als capaciteit in de bestaande voorraad en niet als extra banen, en wordt de verzorgende bezetting van een woonpakket tegen de claim gelegd.

Verlies en opvang in bestaande werkcellen zijn voor alle subsectoren en regio's gelijk, en het deel van de groei dat aan huis komt is per subsector een landelijk getal. Verschillen tussen regio's daarin zitten niet in het model. Het verlies is geschat op de jaren 2017 tot 2023; dat het na het basisjaar afvlakt naar nul, is een aanname.

De vol-status van de terreinen in het zeehavengebied is een momentopname. Ze komt uit het IBIS-jaar en verandert niet gedurende de run, terwijl het model wel doorbouwt tot ver in de eeuw.

Leegstand wordt niet bijgehouden. Waar banen vertrekken of de regel voor bestaande werkcellen banen weghaalt, blijft de pandvoetafdruk staan en draagt het pand minder banen; er is geen voorraad leegstaande panden die de allocatie eerst vult.

Woningen die op een verdikkingscel onder een werklabel blijven staan, liggen daarna vast: de allocatie en de herontwikkelingskans kunnen ze in latere zichtjaren niet meer slopen. De vervangingsstroom, die woningen op dezelfde plek in hetzelfde type en aantal vervangt, telt ze wel mee.
