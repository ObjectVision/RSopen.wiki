De geschiktheid van een locatie bepaalt hoe aantrekkelijk die locatie is voor een bepaalde sector of subsector. Geschiktheid is, samen met beschikbaarheid en dichtheid, een van de drie filters die bepalen waar en hoeveel er wordt gealloceerd. In de allocatieprocedure worden beschikbare locaties gesorteerd op geschiktheid: de locatie met de hoogste geschiktheid wordt als eerste ontwikkeld, totdat de regionale claim is vervuld.

De geschiktheidsbepaling bestaat uit twee componenten die per sector een verschillende rol spelen.

## De twee componenten

### Empirische component

De empirische component beschrijft de "intrinsieke" aantrekkelijkheid van een locatie, gebaseerd op statistische analyses van waargenomen patronen. Deze component is scenario- en variant-onafhankelijk: ze is voor alle varianten gelijk en wordt eenmalig berekend en opgeslagen.

De empirische component wordt per sector op een andere manier bepaald:

| Sector | Methode | Eenheid | Bronbestand |
|--------|---------|---------|-------------|
| Wonen | Exploitatiesaldo | Euro | Hedonische prijsanalyse (NVM), grondproductiekosten (regressie), bouwkosten (kentallen) |
| Werken | Kans op voorkomen | Waarschijnlijkheid (0-1) | Multinomiaal logitmodel per Jobs6-subsector |
| Verblijfsrecreatie | Kans op voorkomen | Waarschijnlijkheid (0-1) | Logitmodel |
| Zon | Belevingskaart landschap (geinverteerd) | Score | CBS/WUR belevingskaart |
| Wind | Belevingskaart landschap (geinverteerd) + plaatsingsregels | Score | CBS/WUR belevingskaart |

### Ontwerpcomponent (tredes)

De ontwerpcomponent beschrijft de relatieve voorrang van locatietypen op basis van beleidskeuzen en ontwerpprincipes. Ze is variant-specifiek en kan per toepassing worden aangepast. De ontwerpcomponent wordt geoperationaliseerd via het tredeconcept, naar analogie met de Ladder voor Duurzame Verstedelijking.

Het tredeconcept werkt als volgt: locaties worden ingedeeld in een hierarchie van treden, waarbij lagere treden (hogere voorrang) eerder aan bod komen dan hogere treden. Binnen elke trede bepaalt de empirische geschiktheid de volgorde. De allocatie vult eerst alle beschikbare locaties in de laagste trede, en gaat pas door naar de volgende trede als de claims nog niet zijn vervuld of de locaties in de vorige trede op zijn.

De ontwerpcomponent heeft daarmee voorrang op de empirische component: een locatie in een lage trede met lage empirische geschiktheid wordt eerder ontwikkeld dan een locatie in een hoge trede met hoge empirische geschiktheid.

## Geschiktheid wonen: het exploitatiesaldo

De geschiktheid voor wonen is gebaseerd op een exploitatiesaldo: het verschil tussen de verwachte opbrengsten en de verwachte kosten van woningontwikkeling op een locatie, per ontwikkelpakket. Wat een ontwikkelpakket is, welke pakketten er per variant en per subsector zijn en welke zeef bepaalt of een pakket op een cel mag landen, staat op [[Uitwerking wonen|Uitwerking-wonen]].

### Opbrengsten

De verwachte opbrengst is afgeleid uit een hedonische prijsanalyse van NVM-transactiedata (2000 tot en met 2023). Deze analyse schat de woningwaarde per woningtype (WP4) als functie van woningkenmerken (oppervlak, kamers, onderhoud, hoogbouw) en locatiekenmerken: bereikbaarheid (reistijd naar 500k inwoners en naar OV-knooppunten), stedelijke aantrekkelijkheid (UAI, netwerkgebaseerd) en, sinds [issue #566](https://github.com/ObjectVision/RSopen/issues/566), de natuur- en waterfracties in de omgeving (`fr_natuur_tot2500m`: aandeel natuur binnen 2,5 km; `fr_water_500m`: aandeel water binnen 500 m, beide uit LGN2024). De opbrengsten per ontwikkelpakket worden gerekend met de natuur- en waterfracties van het basisjaar. Sinds [issue #637](https://github.com/ObjectVision/RSopen/issues/637) corrigeert de allocatie die opbrengsten per zichtjaar voor de natuur en het water die er aan het begin van dat zichtjaar liggen; zie de paragraaf Dynamische groennabijheid hieronder. De verandering ten opzichte van het basisjaar wordt achteraf gewaardeerd in [[Woningwaarde agv groenveranderingen]]. De coefficienten worden extern geschat ([PriceIndices](https://github.com/jipclaassens/PriceIndices/wiki), spec `rs_groen`) en ingelezen via `NVM_filedate` en `NVM_coeff_Year`. De volledige prijsfunctie, de variabelenkeuze en de aannames per toepassing staan op [[Hedonisch woningprijsmodel]].

Per ontwikkelpakket wordt de verwachte opbrengst berekend als de gesommeerde waarde van de woningen in dat pakket, vermenigvuldigd met het aantal woningen per hectare.

### Dynamische groennabijheid

De geschiktheid voor wonen is sinds [issue #637](https://github.com/ObjectVision/RSopen/issues/637) niet meer statisch. Per zichtjaar wordt de natuur- en waterfractie opnieuw bepaald voor de stand aan het begin van dat zichtjaar, met hetzelfde sjabloon dat de indicator gebruikt (`Templates/Suitabilities/Groenfracties_T`). Het verschil met het basisjaar levert per woningtype een relatieve prijsopslag, waarmee de opbrengsten in de allocatie worden vermenigvuldigd. Alleen de opbrengsten worden gecorrigeerd, niet het exploitatiesaldo als geheel.

De vertraging van een zichtjaar is opzet: wat in een zichtjaar wordt gebouwd, is gebouwd in de periode ervoor en kan dus niet beprijsd zijn met natuur die in diezelfde periode is aangelegd. Daardoor is er ook geen endogeniteit binnen een zichtjaar, want de kaart ligt vast voordat de eerste iteratie begint. In het eerste zichtjaar is de opslag nul, want dan is er nog niets gerealiseerd dat mee kan tellen. Wie alleen het eindjaar doorrekent, heeft maar een zichtjaar en merkt dus niets van dit mechanisme.

### Kosten

De kosten bestaan uit vijf componenten:

1. Bouwkosten: het kental in euro per vierkante meter bruto vloeroppervlak, maal het bvo van het ontwikkelpakket. Het niveau komt uit CBS-tabel 83673NED en varieert per landsdeel en per huursector; het prijspeil volgt uit de jaarkolom die `Model_StartYear` kiest en niet uit een aparte prijsindex. Daaroverheen ligt een verhouding per woningtype. Zie de paragraaf hieronder.

2. Grondproductiekosten: de kosten van het bouwrijp maken van de grond. Deze worden geschat via een regressiemodel dat rekening houdt met bodemgesteldheid, waterhuishouding en bereikbaarheid. Coefficienten waarvan de p-waarde boven de drempel `Grondproductie_significatie_threshold` (standaard 0.11) ligt, worden op nul gezet.

3. Verwervingskosten: de kosten van het opkopen van bestaand vastgoed op de locatie. Voor woningen komt de waarde uit de hedonische waardeschatting per woningtype. Voor niet-woningen is er geen prijsmodel; die kant loopt over de WOZ-waarde per vierkante meter uit de brondata, met een landelijk kental als terugval waar die ontbreekt. Zie de paragraaf hieronder.

4. Sloopkosten: de kosten van het slopen van bestaande bebouwing. Opgebouwd uit een basiskental per bouwtype plus een asbesttoeslag voor panden van voor 1994. Zie de paragraaf hieronder.

5. Bodemdalingkosten: de meerkosten van bouwen op een bodemdalingsgevoelige ondergrond ten opzichte van de zandgrondreferentie, per cel en per ontwikkelpakket. Alleen de aanlegkosten, want alleen die komen bij de ontwikkelaar terecht. Staat op nul in varianten waarin `BodemdalingkostenInSaldo` uit staat.

Het exploitatiesaldo per locatie per ontwikkelpakket is:

```
Residuele waarde  = Opbrengsten - Bouwkosten - Grondproductiekosten - Bodemdalingkosten
Exploitatiesaldo  = Residuele waarde - Verwervingskosten - Sloopkosten
```

Locaties met een hoger exploitatiesaldo zijn aantrekkelijker. Locaties met een negatief saldo kunnen via `MinimumExploitatieSaldo` (standaard: 0 euro, in `VariantK.dms`) restrictief worden verklaard.

### Bouwkosten

Het bouwkostenkental heeft twee lagen: een niveau uit de officiele statistiek en een verhouding uit de bouwkostenkentallen.

Het niveau komt uit CBS-tabel 83673NED, Bouwvergunningen kerncijfers nieuwbouwwoningen, kolom gemiddelde bouwkosten per vierkante meter. Die tabel splitst naar landsdeel en naar huurwoningen tegen koopwoningen, en verder niet. De perioden zijn voortschrijdende jaargemiddelden, dus de sleutel 2023VJ12 dekt januari tot en met december 2023. Het model leest de kolom van `Model_StartYear`; er gaat geen prijsindex overheen, en staat `Model_StartYear` op een jaar zonder kolom, dan faalt de configuratie hard.

De verhouding tussen woningtypen kan niet uit die tabel komen. De vergunningenstatistiek legt van een bouwwerk gemeente, soort bouwwerk, bestemming, aard van de werkzaamheden, opdrachtgever, bouwkosten, inhoud, oppervlakte en bouwtijd vast, en geen woningtype. De verhouding komt daarom uit gemeentelijke kengetallenlijsten voor de bouwlegestoets, die openbaar bekendgemaakt worden, jaarlijks verschijnen, in euro per vierkante meter bruto vloeroppervlak zijn en teruggaan op het Kengetallenkompas Bouwkosten van IGG Bouweconomie. Genormeerd op de rijtjeswoning is de mediaan over vijf lijsten:

| woningtype | index |
|---|---|
| rijtjeswoning | 1,00 |
| twee onder een kap | 1,15 |
| vrijstaand | 1,12 |
| appartement | 1,30 |

Die lijsten leveren alleen de verhouding en niet het niveau. Het zijn normbedragen voor de heffingsmaatstaf van leges volgens NEN 2699, bedoeld om een opgegeven aanneemsom te toetsen, en geen marktwaarnemingen. Dezelfde werkverdeling als bij de sloopkosten.

#### Waarom de verhouding wordt genormaliseerd

De CBS-as huur tegen koop draagt het woningtype al indirect mee, want huurnieuwbouw is grotendeels gestapeld: de gemiddelde oppervlakte per nieuwbouwwoning is 105 vierkante meter bij huur en 184 bij koop. Het grootste deel van het verschil tussen de twee CBS-kolommen is dus type-mix en geen huursectoreffect. Een type-opslag daar ongeschaald bovenop zou dat twee keer tellen.

De index wordt daarom gedeeld door het mixgewogen gemiddelde van diezelfde index binnen de huursector. Daarmee blijft het gewogen gemiddelde per landsdeel en huursector per constructie gelijk aan het CBS-cijfer, en gaat precies het mix-deel uit de huur/koop-spreiding. De mix is gemeten: het aandeel appartementen per huursector volgt uit de oppervlaktes in 83673NED samen met het gemiddelde gebruiksoppervlak per woningtype uit 82550NED, en de verdeling binnen eengezins uit de nieuwbouwtelling naar woningtype in 86084NED.

De resulterende opslagfactoren:

| woningtype | vrije sector | sociale huur |
|---|---|---|
| rijtjeswoning | 0,914 | 0,789 |
| twee onder een kap | 1,051 | 0,907 |
| vrijstaand | 1,023 | 0,883 |
| appartement | 1,188 | 1,025 |

Het huursectoreffect dat na de correctie overblijft is 0,965 bij hetzelfde woningtype. Dat is geen invoer maar een uitkomst van de som, en de Groningse kengetallenlijst meet er los van 0,964 voor geschakelde sociale huur tegen een seriematige rijtjeswoning.

#### Bouwhoogte

Binnen het gestapelde segment loopt de prijs per vierkante meter bruto vloeroppervlak niet op met de bouwhoogte, in elk geval niet in het bereik van de ontwikkelpakketten, die maximaal zeven bouwlagen halen. De kengetallenlijsten geven voor het appartementenblok een vlakke tot licht dalende reeks met een minimum rond vier tot zes lagen: een klein gestapeld gebouw is per vierkante meter juist duur door een ongunstige verhouding van gevel en dak tot vloeroppervlak. De steile stijging hoort bij de gebouwfamilie woontoren, die pas bij zes lagen begint en tot zestig lagen doorloopt.

De hoogte-as bestaat wel, als `Classifications/Modellering/BouwlaagK` achter de schakelaar `ModelParameters/Wonen/BouwlaagOpslagInBouwkosten`, maar die schakelaar staat uit. Aanzetten maakt de meergezinspakketten van twee en drie lagen 2,5 procent duurder en laat de zevenlaagse ongemoeid, wat tegen de bedoeling in werkt. Het hele hoogte-effect dat wel is onderbouwd, de sprong van grondgebonden naar gestapeld, zit in de woningtype-as.

Let bij die as op dubbeltelling met de vormfactor: het sterk oplopende deel van de literatuur is per vierkante meter gebruiksoppervlak en zit al in `VormfactorHoogbouw`.

#### Wat het kental niet kan

De keuze van het ontwikkelpakket blijft een rangschikking op FSI. De bouwkosten per hectare zijn kental maal FSI maal tienduizend en de opbrengsten per hectare zijn FSI maal tienduizend maal de prijs per vierkante meter bruto vloeroppervlak, dus de marge per hectare is tienduizend maal FSI maal het verschil tussen die twee prijzen. Beide zijden zijn recht evenredig met de FSI, terwijl de marge per vierkante meter maar een factor 1,15 varieert. Bovendien loopt de keuze binnen een subsector, en dat is de combinatie van woningtype-groep en huursector, zodat binnen meergezins elk pakket een appartement is en een woningtype-as daar per constructie niets verzet. Wat de gekozen dichtheid feitelijk bepaalt is de dichtheidszeef.

Parameters: `ModelParameters/Wonen/Bouwkosten` en `ModelParameters/Wonen/Bouwkosten_Woningtype`. Toegepast in `Templates/VariantData_T/Geschiktheden/Bouwkosten.dms`. Meetharnas: `Diagnose/Bouwkosten673`.

### Verwervingskosten van niet-woningen

Anders dan bij woningen is er voor niet-woonvastgoed geen hedonisch prijsmodel. De prijs per vierkante meter komt uit de WOZ-brondata van het CBS, per buurt en per bodemgebruiksklasse, teruggevallen op wijk en gemeente waar de buurt ontbreekt. De bodemgebruiksklasse van de cel kiest welke reeks geldt.

Twee bewerkingen zijn nodig voordat die reeks bruikbaar is.

De brondata gaat alleen over woningen. De drie csv-bestanden tellen landelijk 7,84 miljoen objecten, gelijk aan de woningvoorraad, terwijl alle WOZ-objecten samen er circa 8,8 miljoen zijn. De bodemgebruiksgroep zegt dus waar een woning staat, niet wat voor object het is: een woning op een bedrijfsterrein in Amsterdam staat er op 3.937 euro per vierkante meter, wat de Amsterdamse woningprijs is.

Een enkele omrekenfactor volstaat niet. Die zou een distributiehal beprijzen als een winkel, en juist grote panden bepalen of een locatie voor transformatie afvalt. De prijs staat daarom op de samenstelling van het vloeroppervlak in de cel: het hal-aandeel maal de ene verhouding, de rest maal de andere. Dat geeft circa 605 euro per vierkante meter in een cel met alleen hallen en circa 1.404 in een cel zonder. De ruimtelijke component kan dat onderscheid niet leveren, want de WOZ-woningprijs bij hallen en bij overige utiliteit verschilt landelijk maar twee procent.

Wat een hal is, volgt niet uit het gebruiksdoel. Industrie, logistiek en utiliteit-combi als hal-set nemen levert 54 procent precisie en laat een kwart van alle hallen buiten beschouwing: industriefunctie is voor bijna de helft kleine bedrijfsruimte, terwijl bouwmarkten en sporthallen buiten die set vallen. Het model gebruikt daarom een fysieke maat: een verblijfsobject groter dan 1.000 vierkante meter waarvan het vloeroppervlak onder anderhalf maal de voetafdruk van zijn pand blijft, dus groot en in feite eenlaags. Landelijk voldoet 224 van de 550 miljoen vierkante meter niet-woonoppervlak daaraan. Per gebruiksdoel is dat aandeel gemeten en als gewicht opgenomen.

Het vloeroppervlak zelf komt uit dezelfde bron als de sloopkosten, zodat hetzelfde gebouw voor verwerven en voor slopen op dezelfde maat en dezelfde samenstelling staat.

Op `Niet_Woningen/Calc` staat een `IntegrityCheck` die het landelijke totaal tussen 250 en 900 miljard euro houdt. Prijs en oppervlak zitten aan elkaar vast: een wijziging bovenstrooms die het vloeroppervlak verzet, verzet dit totaal evenredig zonder dat er in de kostencode iets verandert. De check maakt zo'n verschuiving hard in plaats van stil.

Parameters: `ModelParameters/Wonen/Verwervingskosten`. Zie ook [[Ontkoppelde-bestanden]]: de weggeschreven kaarten hebben geen fingerprint en moeten met de hand ververst worden.

### Sloopkosten

Het sloopkental is opgebouwd uit een basisbedrag per bouwtype plus een asbesttoeslag voor panden met een bouwjaar voor 1994, het jaar van het Nederlandse asbestverbod. Alle bedragen staan op prijspeil 2017 en gaan met de bouwkostenindex naar het zichtjaar.

| component | prijspeil 2017 | prijspeil 2023 |
|---|---|---|
| basis, hal | 43 | 55 |
| basis, overige utiliteit | 101 | 130 |
| asbesttoeslag | 20 | 26 |
| rijtjeswoning en appartement | 48 | 62 |
| twee onder een kap | 88 | 114 |
| vrijstaand | 125 | 161 |

Het niveau is geijkt op de marktstudies die het Economisch Instituut voor de Bouw voor brancheorganisatie VERAS maakt. Die geven zowel de omzet naar activiteit en marktsector als het gesloopte vloeroppervlak uit de BAG, en dus samen een kental per vierkante meter. Over 2023: sloopwerk 800 miljoen euro, waarvan 73 procent totaalsloop, waarvan 64 procent gebouwen, tegen circa 3,6 miljoen vierkante meter gesloopt. Dat geeft 104 euro per vierkante meter. Dezelfde som over 2018 geeft 113 euro op prijspeil 2023.

In dat bedrag zit slopen, materiaalscheiding, afvoer, terreinwerk en de overhead en marge van de sloper. Asbestverwijdering en bodemsanering zitten er niet in, want dat zijn in dezelfde bron aparte activiteiten met eigen omzet. Vandaar de asbesttoeslag als losse component.

Offerteprijzen uit de markt liggen ongeveer een factor twee lager, rond de 30 tot 55 euro per vierkante meter. Dat verschil is verklaarbaar: offertes gelden een eenvoudige, bereikbare, vrijstaande situatie zonder vergunningen, bemaling, tijdelijke voorzieningen en stedelijke beperkingen.

Parameters: `ModelParameters/Wonen/Sloopkosten`.

Optioneel wordt funderingsschade meegenomen: herstelkosten worden verdisconteerd naar het jaar waarin de schade zichtbaar wordt (`JaarWaarinFunderingschadeZichtbaar`), afhankelijk van of de schade wordt hersteld (`FunderingschadeWordtHersteld`).

## Geschiktheid werken: multinomiaal logitmodel

De geschiktheid voor werken wordt bepaald via een multinomiaal logitmodel dat de kans op ontwikkeling van elk van de zes werksubsectoren (Jobs6) per locatie schat. Wat die zes subsectoren zijn en hoe de sector verder is uitgewerkt staat op [[Uitwerking werken|Uitwerking-werken]]. Het model is geschat in het rapport Ruimte voor werken (Spinlab Research Memorandum SL-20, VU/PBL, 2022, hoofdstuk 4): het verklaart per 100m-cel de groei van de pandvoetafdruk per BAG-functie van minimaal 100 m2 per hectare tussen 2012 en 2022, ten opzichte van geen groei als referentiecategorie (pseudo-R2 0,186). De coefficienten worden ingelezen uit een gedateerde CSV (`Werken_coeff_date`, nu `logitcoeff_mlogit_devtype_20220401.csv`) die een op een overeenkomt met tabel 5 uit het rapport.

De verklarende variabelen zijn:

- Afstand tot vrachtluchthaven, snelwegoprit (2018), zeehaven (2019), treinstation (2019), stedelijke contour (2000), alle log-getransformeerd en gecensureerd op minimaal 1 km
- Reistijd naar 100.000 inwoners (log-getransformeerd, gecensureerd op 1 tot 120 minuten)
- Hedonische grondprijs 2007 (log-getransformeerd, plus 1 euro per m2)
- Urban Attractivity Index (UAI)
- Landgebruiksaandelen in de cel (niet-beschikbaar, bouwterrein, natuur, wonen) en het aandeel overig bebouwd in een straal van 1000 m

Per locatie worden de zes kansen genormaliseerd via de multinomiale logitformule:

```
P(sector_j) = exp(V_j) / (1 + sum(exp(V_k)))
```

### Wat uit de schatting niet wordt toegepast

De formule gebruikt 14 van de 31 geschatte termen. De provinciale fixed effects zijn bewust weggelaten omdat ze harde grenseffecten tussen provincies zouden geven ([issue #599](https://github.com/ObjectVision/RSopen/issues/599)). Ook de vijf beleidsdummy's uit de schatting (VINEX, Natura2000, bundelingsgebieden, bufferzones 2005, EHS 1990) staan niet in de formule: ruimtelijke restricties legt RSopen op via de [[Beschikbaarheid]] (zeef en restrictiekaarten), en het beleid uit de schattingsperiode is geen toekomstbeleid. Keerzijde is dat de kaart de geschatte negatieve druk mist waar de zeef die gebieden niet uitsluit.

### Vintage van de invoerdata

De coefficienten zijn geschat op de stand aan het begin van de groeiperiode (2012); de toepassing voedt ze met de actuele stand, in de logica dat de stand van nu de groei hierna voorspelt. Concreet: de landgebruiksaandelen komen uit het BBG-jaar `BBG_Year` (nu het methodologisch herziene NBBG2022, waarin onder meer de nieuwe klasse zonnepark als overig bebouwd meetelt), de reistijd naar 100.000 inwoners uit een kaart met peiljaar 2024, en de UAI wordt dynamisch berekend uit BAG-tellingen van `BAG_RecentYear` met hernormalisatie op het actuele maximum, tegen de op 2018 geschatte coefficient. Cellen met ontbrekende data krijgen een nut van -1e9 en daarmee kans 0 ([issue #599](https://github.com/ObjectVision/RSopen/issues/599)); de grondprijskaart is daarbij de enige invoer zonder eigen vangnet, maar is gebiedsdekkend gevuld (controle augustus 2026: 0 nodata-cellen).

### Rol in de allocatie

Sinds de doorlichting van augustus 2026 is de werken-geschiktheid op drie punten schakelbaar aangepast (alle drie standaard aan, parameters in `ModelParameters/Werken`):

1. Dynamisch per zichtjaar (`GeschiktheidDynamisch`, analoog aan de dynamische groennabijheid van wonen): de aandelen wonen, natuur en water in de cel en het buurtaandeel overig bebouwd (1000 m) worden per zichtjaar bijgewerkt met wat het model in eerdere zichtjaren heeft gealloceerd of exogeen opgelegd, uit de beginstand van het zichtjaar. Nieuw werken trekt zo vervolgallocaties aan. Bouwterrein en de UAI blijven statisch; in het eerste zichtjaar is de kaart gelijk aan de statische kaart.
2. Raw-nut als allocatie-input (`GeschiktheidAlsRaw`): binnen een subsector telt alleen de rangorde, en de MNL-noemer (die per cel verschilt) drukt cellen die voor meerdere sectoren aantrekkelijk zijn ten onrechte omlaag; daarom rangschikt de allocatie op het raw-nut. Cellen met ontbrekende data zijn null en komen nooit in de kandidaatset.
3. Trede-prioriteit in de subsectorkeuze (`TredePrioriteitInSubsectorKeuze`): wanneer meerdere werksubsectoren dezelfde cel boven hun zaaglijn hebben, wint eerst de subsector met harde plannen op die cel, dan zachte plannen, dan stimuli (KanOp-gefilterd), en pas daarbinnen de hoogste kans. De tredescores zelf zijn tussen subsectoren niet vergelijkbaar, omdat het aantal treden per subsector verschilt.

Binnen een subsector telt de kaart verder puur ordinaal binnen een trede; zie [[Allocatie procedure in formules]].

Daarnaast dragen twee voorrangstredes de plek waar nieuwe werkgelegenheid landt, beide als hoogste as in een eigen tredetabel en beide schakelbaar:

4. Kantoorverdikking in de bestaande voorraad (`KantoorVerdikkingInBestaand`, RSopen#668): op cellen waar zakelijke dienstverlening in het basisjaar de werkstand domineert (`KantoorDominantieDrempel`, 0,90) geldt een potentieelvloer van de eigen werkstand maal de verdikkingsfactor, gaat de trede boven greenfield, en vervallen de sloopleeftijd- en IBIS-vol-toetsen in de zichtjaarzeef. Zo landt de bureaudeling in de panden waar de bureaus staan; zie [Dichtheid](Dichtheid) voor de dichtheidskant.
5. Verzorgende functies bij de wijken (`VerzorgendVolgtWoongebied`, RSopen#710): voor detailhandel, overige consumentendiensten en overheid en kwartaire diensten gaan cellen binnen bestaand bebouwd gebied of binnen `VerzorgendWoongebiedStraal` (250 meter) rond bestaand woongebied boven alles daarbuiten. Kaal buitengebied is alleen nog overloop. De schijf is verankerd op het basisjaar, want de tredes zijn variantstatisch; wijken uit latere zichtjaren trekken dus nog geen voorzieningen aan, zie de open punten in RSopen#710.


De doorlichting bracht ook de beperkingen van de onderliggende schatting in kaart (schattingsperiode voor corona en voor het verdozingsbeleid, menging van verdichting en uitleg in de schatting, vintage-kwesties). De herschatting wordt voorgesteld in [issue #647](https://github.com/ObjectVision/RSopen/issues/647).

## Geschiktheid verblijfsrecreatie: logitmodel

De geschiktheid voor verblijfsrecreatie volgt een vergelijkbare benadering als werken, maar met een binair logitmodel (wel/niet verblijfsrecreatie). De verklarende variabelen zijn:

- Afstand tot luchthaven, snelwegoprit, treinstation, stedelijke contour, Natura 2000
- Reistijd naar 100.000 inwoners (log-getransformeerd)
- Hedonische grondprijs
- Landschapskwaliteit (belevingskaart)
- Landgebruiksaandelen in de omgeving (1000m radius): landbouw, infrastructuur, bos, overige natuur, wonen, water, diversiteit

De coefficienten worden extern geschat en ingelezen via `Verblijfsrec_coeff_date`. Cellen met ontbrekende data krijgen sinds augustus 2026 kans 0 in plaats van 0,5; dit is dezelfde nodata-afhandeling die voor werken in [issue #599](https://github.com/ObjectVision/RSopen/issues/599) is ingevoerd.

## Geschiktheid zon en wind

### Zon

De geschiktheid voor zonne-energie is gebaseerd op de zonneladder, een hierarchie van locatietypen geordend naar maatschappelijke voorkeur. De zonneladder is volledig ontwerpmatig (geen empirische component) en wordt gedefinieerd in `VariantParameters/Tredes/Zon.dms`. Binnen elke trede van de zonneladder wordt gesorteerd op de (geinverteerde) belevingskaart landschap: locaties met lagere landschapsbeleving worden eerder benut.

De specifieke treden van de zonneladder worden gedefinieerd in `BaseData/Zonneladder` en omvatten categorieen als bermen, parkeerplaatsen, geluidswallen, en landbouwgrond.

### Wind

De geschiktheid voor windenergie combineert de (geinverteerde) belevingskaart landschap met een set plaatsingsregels voor windturbines. Deze regels bepalen of een locatie fysiek geschikt is voor het plaatsen van een turbine, rekening houdend met onderlinge afstanden, orientatie en minimale groepsgrootte. De plaatsingsregels worden geevalueerd via een stempelpatroon dat in de allocatiefase wordt toegepast.

## Het tredeconcept in detail

![Tredes en empirische geschiktheid](geschiktheid-tredes.png)

De tredes worden per sector, per subsector en per variant gedefinieerd in `VariantParameters/Tredes/`. De structuur is een combinatie (cartesisch product) van meerdere classificatiedimensies. Voor wonen in de BAU-variant zijn de dimensies bijvoorbeeld:

1. Plancapaciteit en stimuli: binnen hard plan / binnen zacht plan / binnen stimuli / daarbuiten
2. Bestaand bebouwd gebied (BBG): binnen BBG / buiten BBG
3. OV-bereikbaarheid: zeer nabij OV / nabij OV / niet nabij OV
4. Eigendom: ontwikkelende partij / niet-ontwikkelende partij
5. Grondgebruik: bouwterrein / overig

Let op dat de eerste dimensie geen kruisproduct van plan en stimuli is, maar een aaneenschakeling van vier klassen op volgorde: een cel valt in de eerste klasse die op haar van toepassing is. Deze pagina beschreef hem tot september 2026 als kruisproduct, en dat leidt tot een verkeerd beeld van de ladder.

Het cartesisch product van deze dimensies levert een groot aantal combinaties op, die elk een unieke trede vormen. Voor wonen zijn dat er 144 in de BAU-ladder. De volgorde van de dimensies bepaalt de hierarchie: de eerste dimensie weegt het zwaarst, want in een `combine` varieert het eerste argument het langzaamst en de toewijzing kiest met `ArgMin` de laagst genummerde klasse die van toepassing is. Harde plannen bezetten daarmee de bovenste 36 van de 144 treden. Een locatie binnen harde plancapaciteit, buiten BBG, zonder OV krijgt daarmee nog steeds een lagere trede (hogere voorrang) dan een locatie buiten plancapaciteit, binnen BBG, nabij OV.

### Welke assen met de tijd meebewegen

De ladder is van oorsprong volledig op het basisjaar geankerd: geen van de assen werd bijgewerkt met wat het model zelf bouwt, zodat een wijk uit een vroeg zichtjaar in een laat zichtjaar nog steeds als uitbreiding telde. Sinds #739 en #749 bewegen er drie van de vijf mee, elk achter een eigen schakelaar in `ModelParameters/Advanced`.

De plancapaciteit-as vervalt na `PlancapaciteitGeldigTotEnMet`, net als de vrijstelling in de zeef: een cel binnen een plan zakt daarna naar de stimuli-trede of de restcategorie. De eigendom-as kan met een eigen jaartal vervallen, `EigendomGeldigTotEnMet`, omdat grondeigendom in het basisjaar weinig zegt over een zichtjaar decennia later; elke cel valt dan in de restklasse van die as. De BBG-as kan per zichtjaar opnieuw worden opgebouwd, als het bestaand bebouwd gebied van het basisjaar verenigd met een schijf van 100 meter rond de cellen die het model in eerdere zichtjaren voor wonen of werken heeft gealloceerd, zodat nieuwbouw aankoekt tegen wat er net is gebouwd.

Die laatste ingreep moest om de omgeving van gebouwde cellen gaan en niet om die cellen zelf. Een cel die het model eenmaal alloceert komt de rest van de reeks niet meer in de allocatie, dus haar aan het bebouwd gebied toevoegen verandert niets; alleen de schijf eromheen doet iets.

De OV-bereikbaarheid en het bouwterrein bewegen niet mee. Voor de eerste is er geen bron die zegt hoe die zich ontwikkelt, en dat is een aanname die bij de resultaten hoort te worden benoemd. Voor de tweede hoeft het niet, om dezelfde reden als hierboven.

De trede-variant bepaalt welke dimensies worden meegenomen en hoe ze zijn geordend:
- BAU: plancapaciteit plus stimuli, BBG, OV-bereikbaarheid, eigendom, grondgebruik
- Intensiveren: harde plancapaciteit, BBG, OV-bereikbaarheid, zachte plancapaciteit, bouwregime, eigendom, grondgebruik
- Transformeren: harde plancapaciteit, bouwregime, BBG, OV-bereikbaarheid, zachte plancapaciteit, eigendom, grondgebruik
- NbSGenuanceerd: als BAU, met een tussenstap in de tweede dimensie. Die is daar niet BBG maar BBG plus de zoekgebieden woningbouw uit het landschapstype rivieren, zodat binnen elke plancapaciteitsklasse eerst het bestaand bebouwd gebied gaat, daarna wat daarbuiten in een kansrijk zoekgebied ligt, en daarna de rest. Het zoekgebied stuurt dus binnen de uitbreiding en zet de ladder niet op zijn kop. De ladder telt daardoor 216 klassen in plaats van 144. Zie [issue #620](https://github.com/ObjectVision/RSopen/issues/620).

De ladders worden per subsector gedefinieerd, ook waar ze gelijk zijn. De vier woonsubsectoren delen er een. Bij werken heeft zakelijke dienstverlening een eigen tabel met bestaand kantoorgebied als hoogste as, delen de drie verzorgende subsectoren er een met de kom en de wijkrand als hoogste as, en delen nijverheid en logistiek de tabel zonder extra as. Zie Rol in de allocatie hierboven.

De selectie van de trede-variant per sector wordt aangestuurd via `Trede_Variant` in `VariantK.dms`. De namen van de trede-sets zijn niet dezelfde als de namen van de varianten van een toepassing: Intensiveren en Transformeren komen uit de Ruimtelijke Verkenningen 2023, en een latere toepassing kan er met een andere variantnaam naar verwijzen. Zie Deel III voor de toepassingen. De dimensie bouwregime heette eerder maatregelen; zie [issue #614](https://github.com/ObjectVision/RSopen/issues/614) voor het onderscheid tussen bouwregime, een eigenschap van de plek, en bouwwijze, een eigenschap van het ontwikkelpakket.

## Samenspel empirisch en ontwerp

De uiteindelijke geschiktheidswaarde die in de allocatie wordt gebruikt is een combinatie van de trede (ontwerpcomponent) en de empirische score. De trede bepaalt de grofmazige volgorde; de empirische score bepaalt de fijnmazige volgorde binnen elke trede.

In de implementatie wordt de empirische kaart per subsector eerst omgezet in een rangnummer, dat wordt opgeteld bij een offset die per trede verschilt. Locaties in lagere treden krijgen een hogere offset, waardoor ze altijd boven locaties in hogere treden uitkomen, ongeacht de empirische score.

```
Geschiktheid_totaal = Trede_offset x bereik + rangnummer(Empirische_geschiktheid)
```

Dit mechanisme waarborgt dat de ontwerpvoorkeur leidend is, terwijl binnen de ontwerpvoorkeur de empirische onderbouwing de doorslag geeft. Binnen een trede telt daardoor alleen de rangorde van de empirische score, niet de hoogte. De concurrentie tussen subsectoren van dezelfde sector om dezelfde cel wordt beslist op de hoogte van de empirische score; voor werken gaat daar sinds augustus 2026 de plancapaciteit- en stimuliprioriteit aan vooraf (zie Rol in de allocatie onder de werken-paragraaf).
