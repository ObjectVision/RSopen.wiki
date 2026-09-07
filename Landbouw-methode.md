Deze pagina beschrijft de werking van het landbouwmodule in RSopen. Het landbouwmodel wijkt op een aantal punten af van de allocatie van andere sectoren (wonen, werken, etc.): het maakt gebruik van discrete allocatie in plaats van stapsgewijze allocatie, kent een eigen economisch model op basis van Netto Contante Waarde, en bevat een gedetailleerde uitwerking voor melkveehouderij met voedercompositie en melkproductie.

---

## Inhoud

- [Landbouwklassen en gewassen](#landbouwklassen-en-gewassen)
- [Geschiktheid](#geschiktheid)
  - [Netto contante waarde (NPV)](#netto-contante-waarde-npv)
  - [Bruto opbrengsten](#bruto-opbrengsten)
  - [Kapitalisatie](#kapitalisatie)
  - [Opbrengstderving](#opbrengstderving)
  - [Verzilting](#verzilting)
  - [Akkerbouw: gewaskeuze binnen een klasse](#akkerbouw-gewaskeuze-binnen-een-klasse)
  - [Melkvee](#melkvee)
  - [Scenario-afhankelijke prijzen](#scenario-afhankelijke-prijzen)
  - [Landbouwbeleid en subsidies (GLB)](#landbouwbeleid-en-subsidies-glb)
  - [Transitiekosten](#transitiekosten)
  - [Boervarianten](#boervarianten)
- [Beschikbaarheid](#beschikbaarheid)
- [Regionale vraag (claims)](#regionale-vraag-claims)
- [Allocatie](#allocatie)
- [Exogeen opleggen](#exogeen-opleggen)
- [Indicatoren](#indicatoren)

---

## Landbouwklassen en gewassen

Er worden vijftien landbouwklassen onderscheiden die individueel worden gealloceerd via [discrete allocatie](https://github.com/ObjectVision/LandUseModelling/wiki/Discrete-Allocation): Rietteelt, Aardappelen, Bieten, Granen, Cranberry, Boomgaard, Moerasbomen, Rijst, Yacon, grondgebonden vee (extensief), grondgebonden vee, grondgebonden vee (intensief), Akkerbouw, Bollen en Boomkwekerij.

De laatste drie zijn er later bij gekomen. Akkerbouw is sinds #751 de restklasse voor akker- en tuinbouw die het model niet apart noemt, met zaaiuien als vertegenwoordiger. Bollen en Boomkwekerij zijn daar sinds #780 weer uit gehaald, met tulp en laanbomen als vertegenwoordiger, omdat de Water Wijzer Landbouw voor die twee gewassen een eigen opbrengstdervingscurve heeft en de LGN-klassen 10 en 61 daar al naar verwezen. Hun economische kentallen zijn voorlopig overgenomen van de restklasse waar zij uit komen; de winst zit in de hydrologie en niet in de economie.

Grondgebonden vee (intensief) heeft in het basisjaar geen areaal. Die klasse berustte op melkkoeien per hectare uit de landbouwtelling 2014, en sinds #751 komt het landbouwgebruik uit de Basisregistratie Gewaspercelen, die geen veedichtheid kent. De klasse bestaat dus wel maar wordt niet gevuld.

Onderliggend zijn deze klassen uitgesplitst in gewassen. Zo telt de klasse Rietteelt twee gewassen: Riet en Lisdodde. De meeste andere klassen bevatten momenteel een enkel gewas, maar de structuur (`GewasSoortYR/perLandbouwK_domain`) is zodanig dat elke klasse meerdere gewassen kan bevatten. Elk gewas heeft een specifieke opbrengstderving en kan wel of niet worden aangetast door verzilting.

| Gewas | LandbouwKlasse | Opbrengstderving bron (`YR_bron`) | Aantasting door verzilting |
| --- | --- | --- | --- |
| Riet | Rietteelt | Exotisch | Ja |
| Lisdodde | Rietteelt | Exotisch | Ja |
| Aardappelen | Aardappelen | WWL (dynamisch) | Ja |
| Bieten | Bieten | WWL (dynamisch) | Nee |
| Granen | Granen | WWL (dynamisch) | Nee |
| Cranberry | Cranberry | Exotisch | Nee |
| Boomgaard | Boomgaard | WWL (dynamisch) | Ja |
| Moerasbomen | Moerasbomen | Exotisch | Nee |
| Rijst | Rijst | Exotisch | Nee |
| Yacon | Yacon | Exotisch | Nee |
| Gras | GG vee | WWL (dynamisch) | Nee |
| Mais | GG vee | WWL (dynamisch) | Ja |
| Uien | Akkerbouw | WWL (dynamisch) | Ja |
| Tulpen | Bollen | WWL (dynamisch) | Ja |
| Laanbomen | Boomkwekerij | WWL (dynamisch) | Ja |

De grondgebonden vee-klasse kent op gewasniveau twee gewassen, Gras en Mais; het onderscheid tussen de drie intensiteitsklassen (extensief, standaard, intensief) wordt niet op gewasniveau gemaakt maar via klasse-specifieke parameters in `Dairy_T` (zie [Melkvee](#melkvee)). De kolom `YR_bron` verwijst naar de classificatie `GewasSoortYR` in `Classifications/Landbouw.dms`, die per gewas bepaalt uit welke bron de opbrengstderving komt.

De klasse Aardappelen is een samengesteld gewas (consumptie-, poot- en zetmeelaardappelen). De parameterwaarden zijn gewogen gemiddelden op basis van de areaalverhoudingen uit [BIJ12/KWIN-AGV 2024](https://www.bij12.nl/wp-content/uploads/2024/09/Gewasprijzen-akkerbouw-2024.pdf). In de code is de structuur voorbereid voor eventuele uitsplitsing naar afzonderlijke subtypes.

De geschiktheidsberekening voor landbouw verloopt via twee templates: `Dairy_T` voor de drie grondgebonden vee-klassen, en `Akkerbouw_T` voor alle overige landbouwklassen (twaalf stuks). Het verschil is dat `Dairy_T` een voederconversiemodel bevat (gras en mais worden via een feed conversion efficiency omgezet in melkproductie), terwijl `Akkerbouw_T` een directe keten volgt (opbrengst x prijs - kosten = netto-opbrengst). Beide templates produceren dezelfde interface: Suitability, NPV, NetRevenue en Conversion_costs.

---

## Geschiktheid

De geschiktheid (suitability) van een cel voor een landbouwklasse is het centrale sturingssignaal voor de allocatie. Het wordt uitgedrukt in EUR/m2 en representeert de biedprijs die een boer bereid zou zijn te betalen voor die locatie. Een hogere geschiktheid betekent dat de locatie economisch aantrekkelijker is voor die klasse. De geschiktheid wordt opgebouwd uit drie componenten: de jaarlijkse netto opbrengst, een kapitalisatiefactor die de stroom van toekomstige opbrengsten verdisconteert naar een contante waarde, en de transitiekosten die bij omschakeling van het huidige landgebruik worden gemaakt.

### Netto contante waarde (NPV)

Per gewas wordt op elke locatie de geschiktheid bepaald via de Netto Contante Waarde (Net Present Value), zoals beschreven door [Koomen, Diogo, Dekkers en Rietveld (2015)](https://www.sciencedirect.com/science/article/pii/S0198971514001112) en [Diogo, Koomen en Kuhlman (2015)](https://www.sciencedirect.com/science/article/pii/S0308521X15000797). De NPV-benadering is een standaardmethode uit de financiele economie om de verwachte netto economische opbrengsten van langetermijnprojecten te bepalen door verwachte cash flows over een periode te verdisconteren. Het achterliggende idee is dat een boerenbedrijf een langetermijninvestering is: als de prijs van een gewas tijdelijk daalt, zal een boer niet onmiddellijk overschakelen, afhankelijk van de investeringen die hij heeft gedaan ([Verburg et al. 2002](https://link.springer.com/article/10.1007/s101090200019)). De NPV representeert daarmee de maximale prijs die een boer bereid is om te betalen voor een stuk land zonder verlies te lopen, oftewel de biedprijs in het allocatieproces.

$$NPV_{cj} = -I_{cj} + \sum_{y=1}^n \frac{R_{cjy} - C_{cjy}}{(1+r)^y}$$

- $NPV_{cj}$ -- de netto contante waarde voor productiesysteem $j$ in cel $c$
- $I_{cj}$ -- de initiele investeringskosten (transitiekosten) voor productiesysteem $j$ in cel $c$
- $R_{cjy}$ -- de jaarlijkse bruto opbrengsten voor productiesysteem $j$ in cel $c$ in jaar $y$
- $C_{cjy}$ -- de jaarlijkse totale kosten voor productiesysteem $j$ in cel $c$ in jaar $y$
- $r$ -- de disconteringsvoet (momenteel ingesteld op 5,5% voor de rationele boer)
- $n$ -- de levensduur van het project in jaren (momenteel ingesteld op 20 jaar)

De keuze van deze parameterwaarden volgt eerder onderzoek in de Nederlandse context ([Van der Hilst et al. 2010](https://www.sciencedirect.com/science/article/pii/S0308521X10000399); [Kuhlman, Diogo en Koomen, 2013](https://www.sciencedirect.com/science/article/pii/S0961953413001013)), waarin vergelijkbare afschrijvingsperiodes en disconteringsvoeten worden gehanteerd.

### Bruto opbrengsten

De bruto opbrengst per gewas per cel wordt als volgt bepaald:

$$R_{cjy} = \sum_{k=1}^n YM_k \cdot (1 - YR_{ck}) \cdot Rot_{ck} \cdot P_k \cdot PM_j + S \cdot Rot_{ck}$$

- $YM_k$ -- de maximaal haalbare oogst van gewas $k$ onder optimale biofysische condities (in ton/ha)
- $YR_{ck}$ -- de opbrengstderving van gewas $k$ in cel $c$ (ratio, 0-1)
- $Rot_{ck}$ -- het rotatieaandeel van gewas $k$ in het bouwplan in cel $c$ (ratio, afhankelijk van bodemtype)
- $P_k$ -- de basismarktprijs van gewas $k$ (in EUR/ton)
- $PM_j$ -- de variant-afhankelijke prijsmultiplier voor de gewascategorie waartoe $k$ behoort (zie [Scenario-afhankelijke prijzen](#scenario-afhankelijke-prijzen))
- $S$ -- de totale subsidie per hectare, opgebouwd uit GLB-basispremie, eco-regelingen en ANLb (zie [Landbouwbeleid en subsidies](#landbouwbeleid-en-subsidies-glb))

De productiekosten zijn toegerekende kosten (zaaizaad, bemesting, gewasbescherming, energie, loonwerk), gedifferentieerd per bodemtype (klei/zand). Vaste bedrijfskosten (arbeid, machines, grond) zitten niet in de productiekosten maar worden via de transitiekosten en kapitalisatie verwerkt.

In de code:

```
ActualYield     = MaxYield * (1 - YieldReduction) * Rotation
GrossRevenue    = ActualYield * MarketPrice * PriceMultiplier + TotaalSubsidie * Rotation
NetRevenue      = GrossRevenue - ProductionCosts
```

Databronnen: opbrengsten en prijzen uit [BIJ12/KWIN-AGV actualisatie 2024](https://www.bij12.nl/wp-content/uploads/2024/09/Gewasprijzen-akkerbouw-2024.pdf) (5-jarig gemiddelde 2019-2023), productiekosten uit KWIN-AGV (of geschatte waarden als KWIN niet beschikbaar), gewasrotaties op basis van BRP 2007-2012 ([Diogo et al. 2015](https://www.sciencedirect.com/science/article/pii/S0308521X15000797), Table 3 en Appendix A).

### Kapitalisatie

In het model wordt de verdiscontering niet per jaar berekend maar via een kapitalisatiefactor die de oneindige of eindige stroom van toekomstige netto-opbrengsten omzet in een eenmalige contante waarde. Het template `Kapitalisatie_T` past continue discontering toe:

$$F = \frac{1 - e^{-d \cdot n}}{d}$$

- $F$ -- de kapitalisatiefactor (in jaren)
- $d$ -- de continue disconteringsparameter, berekend als $d = \ln(1 + r)$
- $n$ -- de afschrijvingsperiode (momenteel ingesteld op 20 jaar)

De uiteindelijke geschiktheid wordt dan:

$$Suitability_c = NetRevenue_c \cdot F - ConversionCosts_c$$

Er worden twee kapitalisatieperspectieven gehanteerd: het boerperspectief (met de boervariant-specifieke rentevoet) wordt gebruikt voor de suitability die het allocatiealgoritme stuurt; het maatschappelijk perspectief (met de standaard rentevoet) wordt gebruikt voor de NPV-indicator die als output wordt gerapporteerd. Bij de standaard rentevoet van 5,5% en een afschrijvingsperiode van 20 jaar komt de kapitalisatiefactor op circa 12 uit.

### Opbrengstderving

Opbrengstderving is de afname van de maximaal haalbare opbrengst op een locatie als gevolg van bodem-fysische, hydrologische of klimatologische omstandigheden. Het wordt uitgedrukt als een ratio tussen 0 en 1, waarbij 0 betekent dat de volledige potentiele opbrengst haalbaar is en 1 dat er niets groeit. Bijvoorbeeld: aardappelen op goede kleigrond hebben een opbrengstderving van circa 0,05, terwijl dezelfde aardappelen op natte veengronden een derving van 0,80 of meer kunnen hebben.

Welke bron per gewas wordt gebruikt, is vastgelegd in de classificatie `GewasSoortYR` (kolom `YR_bron`). Er zijn twee actieve bronnen:

- WWL (dynamisch), `WWL_dyn`, voor de gangbare gewassen (aardappelen, bieten, granen, boomgaard, gras, mais). Dit is de [Water Wijzer Landbouw](https://waterwijzerlandbouw.wur.nl/downloads/3.0/WWL_tabel_4.0.6.zip) van WUR, die per gewas de opbrengstderving geeft op basis van bodemtype en grondwaterstand. De derving wordt per variant, zichtjaar en cel afgeleid uit de WWL-responssurface (met de GxG-kaart en het beregeningsregime per cel). Sinds enkele weken vervangt deze dynamische berekening de eerdere, statisch ingelezen `WWL2`-dervingskaarten per beregeningsscenario (issue [#539](https://github.com/ObjectVision/RSopen/issues/539)). De volledige uitwerking, met responssurface, sleutelopbouw en kaartproductie, staat op de pagina [[Opbrengstenderving]]. Wat droogteschade en natschade zijn, en welke beperkingen van de WWL daarbij gelden, staat op [[Droogteschade en natschade|Droogteschade-en-natschade]].
- Exotisch, `Exotisch`, voor de exotische of natte gewassen (riet, lisdodde, cranberry, moerasbomen, rijst, yacon). Hier komt de derving uit de WUR-kansenkaarten, als `1 - kansenkaartscore`, opgesteld op basis van biofysische geschiktheidsmodellering door Deltares en WUR.

Bij die tweede bron horen twee waarschuwingen. De kansenkaarten dekken maar een klein deel van het land: voor cranberry gemeten 2,7 procent van de cellen, met waarden tussen 0,53 en 0,87. Waar zij ontbreken wordt de derving 1, dus opbrengst nul, en kan het gewas daar niet landen. Tot #552 stond daar een terugval op `YieldReduction_NoData`, min 99.999, en omdat verderop `ActualYield = MaxYield * (1 - YieldReduction) * Rotation` staat werd dat een opbrengstfactor van honderdduizend; die gewassen hadden daardoor overal de hoogste geschiktheid en werden alleen door hun maximumclaim tegengehouden.

En het blijft een categoriefout die is begrensd en niet opgelost. Een kansenkaart zegt of een gewas ergens kan staan, niet welke fractie van de maximale opbrengst het haalt. Zolang `1 min kans` als opbrengstderving wordt gelezen staat er een geschiktheidsindex op de plaats van een opbrengstfractie. De nette oplossing is de kaart als beschikbaarheidsmasker gebruiken en de opbrengst apart schatten, en daarvoor is een uitspraak van WUR nodig.

#### Beregening en de keuze per variant

De WWL-relatie kent twee beregeningsvarianten, wel en niet. Welke een cel krijgt volgt uit `BeregeningScenario_name`: A geeft nergens beregening, B1 overal, en B2 volgt de beregeningskaart Basisprognoses 2018, dus alleen de percelen die toen een installatie hadden. De default is B2, en dat is de afspraak uit #542, waar Deltares die kaart heeft aangeleverd met waarde 1 en 2 allebei als beregend. Tot #780 was die parameter dode configuratie: de actieve route las onvoorwaardelijk de kaart van 2018, dus het model rekende B2 terwijl de parameter B1 zei.

De grondwaterstanden en de klimaatvariant van de schaderelatie volgen de kolommen `Hydrologie_Levering` en `Kansenkaart_Levering` in VariantK. Dat is nodig omdat de leveringen een andere naamgeving hebben dan de modelvarianten; tot #780 werd het pad uit de variantnaam opgebouwd en konden alleen BAU en BAU2 een opbrengstderving vinden.

Een beperking die daarbij hoort en die met een koppeling niet te verhelpen is: de NbS-varianten hebben geen eigen grondwaterstanden en lezen die van BAU. De vernatting die in die varianten wordt opgelegd komt daarmee niet terug in de opbrengstderving van precies die cellen. Zie #782.

Bovenop de uit de bron afgeleide derving wordt per cel een verziltingsopslag opgeteld (alleen voor verziltingsgevoelige gewassen op aangetaste cellen), en het totaal wordt afgekapt op 1. Zie [Verzilting](#verzilting). In de code gebeurt dit in `Templates/Landbouw.dms`, container `YieldReduction/Result`.

> Naast `WWL_dyn` en `Exotisch` bestaan in de classificatie nog niet-actieve bronnen (`WWL`, `WWL2`, `HELP`), restanten van eerdere implementaties die niet meer in de huidige gewasconfiguratie worden gebruikt.

### Verzilting

> De aanpak hieronder is wat op dit moment in het model draait. Voor zoutschade is inmiddels een andere bron gekozen, de tabel van de Waterwijzer Landbouw versie 1.0.0, waarvan de dataset nog gemaakt wordt. Zie [[Verzilting en zoutschade|Verzilting-en-zoutschade]] en issue [#616](https://github.com/ObjectVision/RSopen/issues/616).

Verzilting is een speciale case van opbrengstderving die ruimtelijk en temporeel verschilt van de standaard hydrologische derving. De bron hiervoor is het Deltaprogramma Zoetwater (Schasfoort et al. 2024, in prep.), dat per deltascenario ruimtelijke kaarten heeft gemaakt met de verandering van verziltingsrisico tussen het huidige klimaat en 2050 (en voor twee scenario's ook 2100). Bij het aanmaken van deze kaart is rekening gehouden met twee verziltingsprocessen: brakke kwel die in de wortelzone komt, en verzilting van beregeningswater.

De kaart onderscheidt vijf klassen: kleiner risico (0), nagenoeg gelijk risico (1), enig groter risico (2), matig groter risico (3), en aanzienlijk groter risico (4). Omdat het niet exact te duiden is welke klasse zoutschade oplevert (een kleine toename op al licht verzilte grond kan ernstig zijn, terwijl dezelfde toename elders onbeduidend is), zijn de klassen 2 tot en met 4 samengevoegd tot een klasse "verziltingsgevoelig".

Binnen deze verziltingsgevoelige gebieden wordt een instelbaar percentage (de parameter `Verzilt_Areaal_Fractie`, momenteel op 0,40) van de cellen daadwerkelijk als aangetast beschouwd. De selectie van aangetaste cellen gebeurt door per cel een random getal te trekken, dit te vermenigvuldigen met de verziltingsgevoeligheidskaart en ruimtelijk te clusteren met een kernel van 1000 meter. Vervolgens wordt een zaaglijn bepaald om het gewenste percentage aangetaste cellen te selecteren.

Welke gewassen verziltingsgevoelig zijn, is bepaald aan de hand van de Maas-Hoffman relaties. Daarbij is gekeken naar twee clusters: gewassen die beperkt verziltingsgevoelig zijn (in het model op "niet gevoelig" gezet) en gewassen die in meerdere mate gevoelig zijn (op "gevoelig" gezet). De Maas-Hoffman parameters zijn overgenomen uit [Mulder et al. (2018)](https://research.wur.nl/en/publications/waterwijzer-landbouw-instrumentarium-voor-kwantificeren-van-effec).

### Akkerbouw: gewaskeuze binnen een klasse

`Akkerbouw_T` itereert per landbouwklasse over de bijbehorende gewassen (via `GewasSoortYR/perLandbouwK_domain`). Per gewas wordt in het sub-template `PerGewas_T` de fysieke opbrengst, bruto opbrengst en netto opbrengst berekend. De landbouwklasse krijgt vervolgens de maximale netto opbrengst van zijn gewassen toegewezen via `max_elem`. Dit representeert dat een boer binnen zijn productiesysteem het best renderende gewas voor die cel kiest. Een `DominantGewas` attribuut registreert per cel welk gewas de hoogste opbrengst heeft, zodat na allocatie zichtbaar is welke onderliggende teelt dominant is.

De Rotation geeft het aandeel van een gewas in het bouwplan, gedifferentieerd per bodemtype (klei/zand). Zo is de rotatie voor granen op kleigrond 0,49 (bijna de helft van het bouwplan) maar op zandgrond 0,29. Voor meerjarige teelten (boomgaard, rietteelt, moerasbomen) is de rotatie 1,0 (het gewas staat het hele jaar op het perceel).

Alle gewasparameters staan in de container `ModelParameters/Landbouw/per_Gewas/<LandbouwKlasse>/<GewasSoort>`.

### Melkvee

De drie grondgebonden vee-klassen (extensief, standaard, intensief) gebruiken `Dairy_T`, dat een fundamenteel ander model bevat dan `Akkerbouw_T`. In een melkveebedrijf is het gewas (gras, snijmais) niet het eindproduct maar een tussenproduct dat via voederconversie wordt omgezet in melk. Het model simuleert deze keten in drie stappen: gewasproductie, voederbalans en melkopbrengst.

In stap 1, gewasproductie, worden per cel de drooggewicht-opbrengsten van gras en snijmais berekend. De grasopbrengst is:

$$DM_{gras,c} = (YM_{gras} + DD_{c}) \cdot (1 - YR_{gras,c}) \cdot Rot_{gras,c}$$

- $YM_{gras}$ -- de maximaal haalbare grasopbrengst onder optimale condities (in ton drooggewicht per ha)
- $DD_{c}$ -- de additionele grasopbrengst door deep drainage in cel $c$ (in ton/ha). Deep drainage is het actief verlagen van de grondwaterstand om grasgroei te bevorderen, wat additionele kosten met zich meebrengt (DD_costs, momenteel op 117 EUR/ha/jr)
- $YR_{gras,c}$ -- de opbrengstderving van gras in cel $c$
- $Rot_{gras,c}$ -- het aandeel gras in de gewasrotatie in cel $c$ (afhankelijk van bodemtype, typisch 0,89 op klei en 0,70 op zand)

De snijmais-opbrengst volgt een vergelijkbare berekening, maar zonder deep drainage en met eigen DM_yield waarden per bodemtype.

In stap 2, voederbalans, wordt de totale hoeveelheid voeder per cel bepaald. Er zijn twee modi: exogeen (TotalFeedExo = TRUE, de standaard) waarbij de totale voederbehoefte per cel een vaste waarde is afgeleid van de maximale grasopbrengst, en endogeen waarbij het voeder afhankelijk is van de werkelijke grasopbrengst. In beide gevallen wordt het voeder verdeeld over drie componenten: gras, snijmais en concentraat.

$$feed_c = \frac{YM_{gras}}{Perc_{FeedDM}}$$

- $feed_c$ -- de totale voederbehoefte in cel $c$ (in ton drooggewicht per ha)
- $Perc_{FeedDM}$ -- het aandeel van het voeder dat uit eigen teelt komt (gras + mais), momenteel ingesteld op 0,75 voor extensief en hoger voor intensief

De voedercompositie is momenteel ingesteld op 75% gras en 25% snijmais (concentraat op 0%). De concentraatcomponent kan worden geactiveerd door de parameter `feed_composition_share_concentrates` aan te passen.

Als de maisopbrengst op een cel hoger is dan de voederbehoefte aan mais, wordt het surplus verkocht op de groothandelsmarkt; als de opbrengst lager is, wordt mais bijgekocht. Dit levert een Feed_surplus_deficit component op die positief of negatief kan zijn.

In stap 3, melkopbrengst, wordt de totale melkproductie berekend:

$$melk_c = feed_c \cdot FCE$$

- $melk_c$ -- de melkproductie in cel $c$ (in ton per ha)
- $FCE$ -- de feed conversion efficiency (momenteel ingesteld op 1,39 ton melk per ton voeder, afgeleid van [Van Duinkerken et al. 2007](https://library.wur.nl/WebQuery/wurpubs/357553))

De bruto opbrengst van melkvee wordt dan:

$$R_c = melk_c \cdot (P_{melk} + P_{mest} - K_{houding})$$

- $P_{melk}$ -- de melkprijs (momenteel circa 400 EUR/ton), vermenigvuldigd met de variant-specifieke prijsmultiplier
- $P_{mest}$ -- de mestopbrengst (momenteel circa -30 EUR/ton, dus een kostenpost vanwege mestafzetkosten)
- $K_{houding}$ -- de vaste houderijkosten per ton melk (momenteel circa 157 EUR/ton)

De totale kosten bestaan uit: voederkosten van gras (productiekosten + voederkosten per ton drooggewicht), voederkosten van mais (productiekosten - CAP subsidie - surplus/deficit + voederbereiding), voederkosten van concentraat (aankoop + voederbereiding), en de kosten van deep drainage.

```
net_revenues    := gross_revenues - total_costs
gross_revenues  := milk_production * (MilkPrice + Manure_revenue - Holding_costs)
total_costs     := gras/feed_costs + mais/feed_costs + concentraat/feed_costs + dd_costs
milk_production := total_feed * FCE
```

De drie vee-intensiteitsklassen (extensief, standaard, intensief) hebben elk een eigen parameterisatie: de maximale grasopbrengst, het aandeel drooggewicht in het voeder, de FCE en een melkprijspremie verschillen per intensiteitsklasse. Extensieve veehouderij produceert minder melk per hectare maar tegen lagere kosten; intensieve veehouderij levert meer op per hectare maar met hogere kosten.

Dairy-parameters staan in `ModelParameters/Landbouw/per_Gewas/Dairy` (gedeelde parameters) en `ModelParameters/Landbouw/per_ModelType/<klasse>` (klasse-specifieke parameters).

### Variant-afhankelijke prijzen

De marktprijzen voor landbouwproducten kunnen per variant verschillen. Per gewascategorie staat in `VariantK` een prijsmultiplier (`PriceMult_<klasse>`) waarmee de basisprijs uit `per_Gewas` wordt vermenigvuldigd. De multipliers voor Cranberry, Moerasbomen, Rijst en Yacon zijn gelijkgesteld aan `PriceMult_Exoten`.

Welke waarden een variant krijgt, hoort bij de toepassing. In [[Toepassing NL2120|Toepassing-NL2120]] staan alle multipliers op 1,00 voor alle varianten: er is daar geen prijsdifferentiatie, het mechanisme ligt klaar maar de invulling niet. In de Ruimtelijke Verkenningen 2023 verschilden ze wel, tussen de scenario's die daar WBS en Transformeren heetten.

### Landbouwbeleid en subsidies (GLB)

Sinds de herziening van het Gemeenschappelijk Landbouwbeleid (GLB) in 2023 kent het EU-landbouwbeleid een gelaagde structuur van directe betalingen en gebiedsspecifieke vergoedingen. In het model is deze structuur vertaald naar drie subsidiecomponenten die per cel de `TotaalSubsidie` vormen. Alle drie zijn per variant instelbaar in `VariantK`.

De GLB-basispremie (BIS, basisinkomenssteun) is de brede inkomenssteun die vrijwel alle boeren ontvangen, onder voorwaarde dat zij voldoen aan de zogenoemde GLMC's (goede landbouw- en milieuconditie). De GLMC's omvatten eisen aan bemesting, gewasbescherming, landschapselementen en vruchtwisseling.

De eco-regelingen zijn in 2023 geintroduceerd als vrijwillige jaarlijkse betalingen bovenop de basispremie. Boeren verzamelen punten door milieuvriendelijke activiteiten uit te voeren: rustgewassen telen, bufferstroken aanleggen, precisielandbouw toepassen, niet-kerende grondbewerking, groenbemesters inzetten, weidegang toestaan, enzovoort. Op basis van het aantal punten bereikt een boer een niveau: brons, zilver of goud. Elk niveau heeft een eigen vergoeding per hectare. In de praktijk (cijfers 2024) deed circa 75% van de Nederlandse boeren mee aan eco-regelingen, waarvan circa 20% het goud-niveau bereikte.

In het model worden de eco-regelingen als volgt verwerkt: per variant is een fractie en een bedrag per niveau gedefinieerd. De verwachte bijdrage per hectare is het gewogen gemiddelde over de drie niveaus. Deze aanpak veronderstelt dat het eco-regelingbedrag gratis geld is voor de boer. In werkelijkheid brengen de vereiste activiteiten ook kosten met zich mee, bijvoorbeeld een lagere opbrengst door rustgewassen of een investering in precisielandbouw, maar die opportunity costs worden in de huidige implementatie niet expliciet gemodelleerd.

Het ANLb (Agrarisch Natuur- en Landschapsbeheer) is een gebiedsspecifieke vergoeding die via agrarische collectieven wordt verstrekt, voornamelijk in veenweidegebieden. Het ANLb vergoedt boeren voor activiteiten als peilopzet, weidevogelbeheer en botanisch graslandbeheer. In het model wordt ANLb alleen op veengrond toegepast.

In de NL2120-toepassing zijn alle subsidieparameters gelijk voor de vier varianten:

| Parameter | Waarde in alle vier de varianten |
| --- | --- |
| GLB basispremie (EUR/ha) | 260 |
| Eco-regeling goud (EUR/ha, fractie) | 200, 20% |
| Eco-regeling zilver (EUR/ha, fractie) | 100, 30% |
| Eco-regeling brons (EUR/ha, fractie) | 60, 25% |
| ANLb veenweide (EUR/ha, fractie) | 300, 10% |

Het ANLb-veenweidebedrag is beleidsmatig het instrument waarmee compensatie voor peilopzet op veengrond kan worden gemodelleerd: peilopzet vermindert de CO2-emissie uit veenoxidatie maar leidt tot hogere opbrengstderving, en het samenspel van subsidie en derving bepaalt of een boer op veengrond overschakelt naar natte teelten. Wie dat wil doorrekenen, moet de bedragen en fracties per variant zelf differentieren; nu doen ze dat niet.

### Transitiekosten

Bij omschakeling van het ene productiesysteem naar het andere maakt een boer conversiekosten. Deze kosten representeren de investeringen in nieuw materieel, nieuwe faciliteiten, eventueel grondverwerving en de aanloopverliezen bij een nieuwe teelt. De kosten zijn afhankelijk van het huidige en het gewenste landgebruik, en zijn vastgelegd in een transitiekostenmatrix (`Transitiekosten_src`). Basiswaarden zijn afgeleid uit [Diogo et al. (2015)](https://www.sciencedirect.com/science/article/pii/S0308521X15000797), Table 5:

| Omschakeling naar | Investeringskosten (EUR/ha) |
| --- | --- |
| Akkerbouw | 7.257 |
| Melkvee | 14.269 |
| Fruitteelt | 35.858 |
| Rietteelt / Moerasbomen | ~3.629 (50% van akkerbouw) |
| Bloementeelt | 26.254 |
| Boomkwekerij | 35.055 |

De bedragen in die tabel zijn het prijspeil van 2015. Sinds #780 wordt elk van de zes vermenigvuldigd met de parameter `Indexatie_Diogo2015`, die op 1,40 staat. Dat is de consumentenprijsindex over 2015 tot 2025 en dus een index en geen meting; een algemene prijsindex is niet hetzelfde als een index op landbouwinvesteringen, en het eigen ijkpunt van dit model wijst iets hoger, want de graslandkosten gingen van 774 naar 1105 over veertien jaar. De reden dat er iets moest gebeuren is dat de opbrengstenkant sinds #552 op KWIN 2025-2026 staat: te lage omschakelkosten maken de drempel te laag en de boer daarmee te beweeglijk.

Omschakeling vanuit een verwant systeem (bijvoorbeeld van extensief naar intensief vee) is goedkoper dan omschakeling vanuit een heel ander systeem. De volledige matrix is opgenomen in `Transitiekosten_src` in `ModelParameters/Landbouw` en is vijftien bij vijftien.

Bovenop de basiskosten wordt een premie opgelegd die afhankelijk is van de boervariant (zie hieronder). Een boer die niet wil veranderen, hoeft geen transitiekosten te betalen: de conversiekosten van een klasse naar zichzelf zijn 0.

### Boervarianten

Er worden drie typen boergedrag onderscheiden, elk met een eigen disconteringsvoet en premie op de transitiekosten:

| Boervariant | Disconteringsvoet | Transitiepremie | Interpretatie |
| --- | --- | --- | --- |
| RationeleBoer | 5,5% (instelbaar) | 0% | Waardeert toekomstige opbrengsten het hoogst, schakelt het makkelijkst over |
| IntermediateBoer | 8,0% (instelbaar) | 20% | Midden-categorie |
| ConservatieveBoer | 16,0% (instelbaar) | 100% | Zwaarst verdisconteerd, draagt dubbele transitiekosten |

Het verschil in disconteringsvoet heeft een groot effect op de kapitalisatiefactor. Bij 5,5% en 20 jaar is de kapitalisatiefactor circa 12; bij 16% en 20 jaar is deze circa 5,6. Dat betekent dat de ConservatieveBoer dezelfde stroom toekomstige opbrengsten bijna twee keer zo laag waardeert als de RationeleBoer. Gecombineerd met de dubbele transitiekosten leidt dit ertoe dat de ConservatieveBoer pas bij zeer grote geschiktheidsverschillen zal overstappen naar een ander gewas.

De boervariant is een instelling voor de hele run, `Boervariant_name` in `ModelParameters/Landbouw`, met `RationeleBoer` als default en instelbaar via een omgevingsvariabele. Er wordt dus niet over de drie typen geitereerd; de landbouwallocatie kent maar een iteratie.

De traagheid van het systeem zit niet in zo'n iteratie maar in de vergelijking zelf. Het huidige gewas draagt op de diagonaal van de transitiekostenmatrix nul omschakelkosten, dus een alternatief moet eerst zijn eigen omschakelkosten goedmaken voordat het wint. Die kosten zijn de drempel, en de boervariant schaalt hem langs twee wegen tegelijk: de disconteringsvoet en de premie.

Tot #780 was dat voor de conservatieve boer niet zo. Het allocatieresultaat werd voor die variant in zijn geheel op null gezet, zodat er niets werd gealloceerd en alle grond zijn gewas hield. Dat maakte van een drempel een uitschakelaar, en het maakte de twee parameters die juist voor die variant bedoeld zijn dode configuratie. Alle drie de varianten lopen nu door dezelfde mechaniek. Wie een variant wil waarin het landgebruik helemaal vastligt gebruikt de kolom `RolNaXZichtjaar` in `ModelParameters/SectorAllocRegio`.

De vier getallen in de tabel hierboven dragen in de configuratie nog een aantekening dat zij met Deltares moeten worden nagelopen; zij zijn niet gevalideerd.

---

## Beschikbaarheid

Per cel wordt de beschikbaarheid voor landbouw bepaald op basis van vijf condities die allemaal moeten gelden:

1. De cel is deel van het landbouw-zoekgebied (bepaald door de startstaat en het BBG-bestand).
2. Er is minimaal een instelbare hoeveelheid land beschikbaar na aftrek van stedelijk en natuur-gebruik. Deze drempel is instelbaar via `MinimalLandAvailability_Landbouw` in VariantK, en staat momenteel op 0,60 ha per 100m-cel.
3. De cel valt niet in een restrictiegebied voor de betreffende klasse (bijv. Natura 2000-gebieden).
4. Het grondgebruik in het basisjaar is niet "water".
5. De cel is niet reeds toegewezen aan een hoger geprioriteerde sector (wonen, werken, en zo verder).
6. De cel droeg in het basisjaar al landbouw. Deze toets is er sinds #780, achter de schakelaar `LandbouwAlleenOpBestaandAreaal`, en legt de regel vast dat er geen nieuw landbouwareaal bijkomt: stedelijke functies en natuur komen juist in plaats van landbouw. Zonder deze toets is het totaal alleen begrensd door de som van de bovengrenzen per klasse, en die ligt boven het basisjaar, zodat landbouw zou kunnen uitbreiden op elke cel die geen andere sector opeist. De toets begrenst het totaal; de bandbreedte hieronder begrenst de verschuiving tussen gewassen, want binnen het bestaande areaal kan een gewas wel degelijk groeien ten koste van een ander.

Een meer gedetailleerde beschrijving van het restrictiesysteem is te vinden op de pagina [Beschikbaarheid](https://github.com/ObjectVision/RSopen/wiki/Beschikbaarheid).

---

## Regionale vraag (claims)

De allocatie-module vereist per landbouwklasse minimale en maximale regionale claims. De claimvariant wordt per variant ingesteld via `Claim_agrarisch_Variant` in VariantK. Er zijn twee claimvarianten ingebouwd; alle vier de NL2120-varianten gebruiken `claims_conservatief`.

In `claims_conservatief` zijn onder- en bovengrens sinds #780 een bandbreedte rond het basisjaarareaal, gestuurd door een parameter `Claimbandbreedte`. Daarvoor stonden er zesentwintig regels met de hand geschreven, met drie stille uitzonderingen: cranberry, yacon en rijst leenden hun bovengrens van rietteelt, rietteelt had een eigen factor twee, en de drie grondgebonden vee-typen hadden een onbegrensde bovengrens. Een klasse zonder basisjaarareaal krijgt nu een expliciete `Introductieruimte` per regio, en die geldt alleen voor de klassen met de vlag `IsExotisch`. Dat onderscheid is bewust: een klasse die leeg is omdat zij nieuw is hoort ruimte te krijgen, een klasse die leeg is omdat haar invoer is weggevallen niet.

In `claims_ggvee_minfractie` nemen de minimale claims van de drie grondgebonden vee-typen af met een instelbaar percentage, en die afname wordt verdeeld over de exotische gewassen: rietteelt en moerasbomen elk 35 procent, cranberry, rijst en yacon elk 10 procent. Deze variant wordt op dit moment door geen enkele NL2120-variant gebruikt.

### Wat de bandbreedte stuurt

De bandbreedte is een plaatshouder tot de regionale arealen per gebied zijn geleverd; zie #780. Hoeveel zij stuurt is gemeten door haar van 5 op 25 procent te zetten, op zichtjaar 2040 van WLO_hoog_BAU, op 5 september 2026. De absolute verschuiving is 14,9 procent van het gealloceerde areaal.

De richting is daarbij belangrijker dan de omvang. Bij een ruimere band schuiven de gewassen niet onderling maar verdwijnen ze: elf van de vijftien klassen krimpen en het totaal zakt van 1.762.678 naar 1.508.020 hectare. Op ongeveer een kwart van de landbouwgrond heeft dus geen enkel gewas een positieve contante waarde, en de ondergrens is het enige dat daar landbouw neerzet. Die getallen horen bij de NL2120-toepassing en zijn geen eigenschap van de methode; zij staan hier omdat zij laten zien wat de bandbreedte doet.

Wie daaraan wil werken moet dus niet aan de band draaien maar aan de netto-opbrengst, en de eerste verdachte is de opbrengstderving. Die ligt op landbouwgrond op 31 tot 45 procent, afhankelijk van gewas en beregeningsscenario.

### De claim volgt de ruimte die overblijft

Landbouw is in NL2120 een restclaim: wat overblijft na verstedelijking en nieuwe natuur, met de LGN-stand van het basisjaar als gewasverdeling binnen dat restant. Dat is de afspraak met Deltares uit #780. De bandbreedte hierboven geeft die verdeling, maar zegt niets over het totaal, en een totaal dat vastzit op 95 procent van het basisjaar past niet meer in een variant die veel landbouwgrond een andere bestemming geeft. WLO_hoog_NbSGenuanceerd viel daar op om: landelijk was er speling, maar in de provincies waar natuur, water en natte teelt samen veel grond nemen ontbrak ruimte, en de allocator rekent per allocatieregio.

Daarom meet `Iter_Landbouw_T/Allocatie_Prep/Claims/Restclaim` per allocatieregio wat de allocator daar werkelijk aan landbouw kwijt kan, met dezelfde geschiktheidskaarten die de allocator zelf leest, dus inclusief de zeef van het zichtjaar, de exogene oplegging en wat eerdere sectoren al hebben genomen. Past de som van de ondergrenzen daarin, dan verandert er niets. Past zij niet, dan krimpen onder- en bovengrens van alle klassen met dezelfde factor tot zij passen, zodat de verhouding tussen de gewassen staat en alleen het totaal zakt. De factor is nooit groter dan een: landbouw komt er niet bij. De plek is bewust gekozen, want alleen daar is de ruimte bekend zonder kringverwijzing; de claimcontainer zelf kan de geschiktheidskaarten niet lezen.

De schakelaar is `ModelParameters/Landbouw/ClaimVolgtBeschikbareRuimte`, ook te zetten met de omgevingsvariabele `RSO_CLAIM_VOLGT_RUIMTE`. De `Krimpmarge` van 0,98 is er omdat de toets noodzakelijk maar niet voldoende is: dat elke klasse haar ondergrens kwijt kan en alle klassen samen ook, bewijst nog niet dat er een toewijzing bestaat die aan beide tegelijk voldoet, en de omrekening van hectares naar hele cellen rondt af.

Gemeten op zichtjaar 2040, 7 september 2026: in NbSGenuanceerd is de krapste provincie geknepen tot 0,946 en draait de allocatie door; in BAU tot 0,966, de overige provincies blijven ongemoeid en het gealloceerde areaal ligt 0,24 procent lager dan zonder de regel.

Wie de claimrealisatie leest moet weten dat die indicator de stand afzet tegen de claim uit de claimcontainer, dus tegen de ongeschaalde claim. In een regio waar de restclaim heeft gewerkt staat de realisatie daardoor onder de ondergrens van de band, en dat is geen fout maar de ruimte die op is. De toegepaste factor per regio staat onder `Restclaim/Krimpfactor`.

---

## Allocatie

De invoer voor de allocatie-module bestaat uit geschiktheidskaarten per landbouwklasse (met beschikbaarheden er al in verwerkt) en minimale en maximale regionale claims. Het [discrete allocatiealgoritme](https://github.com/ObjectVision/LandUseModelling/wiki/Discrete-Allocation) maximaliseert de totale geschiktheid per regio door opportuniteitskosten mee te wegen: het algoritme houdt rekening met wat een stuk land zou opleveren voor een alternatief gewas. Dit contrasteert met de stapsgewijze allocatie die voor andere sectoren (wonen, werken) wordt gebruikt, waar een greedy-benadering geen rekening houdt met alternatief landgebruik.

---

## Exogeen opleggen

Bepaalde landbouwklassen kunnen per variant exogeen worden opgelegd. Een selectie van cellen wordt dan buiten het allocatieproces geplaatst en krijgt een vastgesteld landgebruik, ongeacht de uitkomst van de geschiktheidsberekening. Dit wordt gestuurd door de parameter `ExogeenOpleggen` in VariantK en wordt gebruikt voor nieuwe natuur en water uit de landschapstyperingen.

Sinds #684 legt de veenlevering ook landbouw op, namelijk natte teelt en vernat grasland. Dat vraagt een andere behandeling dan natuur en water. Voor die twee is een oplegging simpelweg onbeschikbaar gebied, want daar komt geen landbouw meer; voor de landbouwstroom worden die cellen juist landbouw, alleen ligt hun klasse al vast en hoeft de allocator er niets te kiezen.

Sinds #780 sluit die boekhouding op drie plekken. De oplegging draagt een eigen verwijzing naar de landbouwklasse die zij maakt, de stand telt die cellen mee, en de claimbasis telt de opgelegde hectares erbij op waarna de allocatie ze er weer aftrekt voordat de claim de allocator in gaat. De claim gaat daarmee over het totaal, dus opgelegd plus gealloceerd, terwijl de allocator alleen over zijn eigen deel gaat. Zonder die laatste twee stappen toonden de landgebruikskaart en de stand-administratie natte teelt terwijl de landbouwstand daar nul zei, en telde alles wat die stand optelt te weinig. Waterberging liep hier vroeger ook overheen, maar is sinds [#575](https://github.com/ObjectVision/RSopen/issues/575) een gealloceerde sector; zie [[Uitwerking waterberging|Uitwerking-waterberging]].

---

## Indicatoren

Na allocatie worden verschillende indicatoren berekend:
- [Landgebruikskaart](https://github.com/ObjectVision/RSopen/wiki/Landgebruikskaart)
- [CO2-uitstoot veengebieden](https://github.com/ObjectVision/RSopen/wiki/CO2-uitstoot-veengebieden)
- [Peiloptimalisatie](https://github.com/ObjectVision/RSopen/wiki/Peiloptimalisatie) -- post-allocatie analyse die per peilgebied de optimale variant bepaalt door NPV grondgebruik af te wegen tegen CO2-emissiekosten

## Bronnen

- Diogo, V., Koomen, E., & Kuhlman, T. (2015). An economic theory-based explanatory model of agricultural land-use patterns: The Netherlands as a case study. *Agricultural Systems*, 139, 1–16.
- Koomen, E., Diogo, V., Dekkers, J., & Rietveld, P. (2015). A utility-based suitability framework for integrated local-scale land-use modelling. *Computers, Environment and Urban Systems*, 50, 1–14.
- Mulder, M., et al. (2018). Waterwijzer Landbouw: instrumentarium voor kwantificeren van effecten van waterbeheer en klimaat op landbouwproductie. STOWA rapport 2018-48.
- Van Duinkerken, G., et al. (2007). Handboek Melkveehouderij. Animal Sciences Group, Wageningen UR.
