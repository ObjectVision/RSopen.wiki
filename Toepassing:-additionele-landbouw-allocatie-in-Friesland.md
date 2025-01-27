Voor [Deltares](https://www.deltares.nl/over-ons) is een afsplitsing van de hoofd branch van RSopen gemaakt voor het studiegebied Friesland waar de focus op landbouw allocatie ligt. Nog steeds zullen er stedelijke claims moeten worden vervuld, maar additioneel zal er ook landbouw worden gealloceerd.

## Achtergrond
Rijk en regio’s hebben te maken met verschillende maatschappelijke opgaven op het raakvlak van water, bodem en ruimtegebruik. In het landelijke gebied gaat het hier bijvoorbeeld om de kosten van waterbeheer, broeikasgasemissies van dalende veenbodems, soortenrijkdom (natuur) en landbouwproductie. Op deze onderling-afhankelijke thema’s is breed geïnformeerd en integraal afgewogen beleid nodig, met oog voor zowel onzekerheden op de lange-termijn (klimaatverandering, veranderende voorkeuren qua natuur en landbouwproductie, etc.) als ruimtelijke verschillen in het hier en nu (bijvoorbeeld bodemtype ).

### Naar een nieuwe RSOpen versie, inclusief landbouw en natuur
Ruimtelijke modellen kunnen helpen dit soort beleidsvorming te ondersteunen. In onderhavig project bouwt Deltares aan een dergelijk model. De basis wordt gevormd door RSOpen, de open source versie van de RuimteScanner. Dit model werd tot nu toe vooral toegepast door het Planbureau voor de Leefomgeving (PBL), met name in nationale studies, met een focus op vooral stedelijk ruimtegebruik en, meer recent, energie. In dit project wordt het model doorontwikkeld voor regionale toepassingen op het raakvlak van water, bodem en ruimtegebruik. De focus is hierbij op het landelijke gebied. Landbouw en natuur vormen hierbij twee belangrijke nieuwe ruimtegebruiksklassen.

### Bodem, grondwater, opbrengstenderving en de geschiktheid van plekken voor landbouw en natuur
Bij de definitie van de landbouw- en natuurklassen wordt waar nodig/mogelijk aangesloten bij de zogenaamde [Waterwijzer Landbouw](https://waterwijzerlandbouw.wur.nl/) en [Waterwijzer Natuur](https://www.kwrwater.nl/tools-producten/waterwijzer-natuur/). Deze modellen leiden de potentiële derving van opbrengsten respectievelijk natuurdoelbereik af uit invoer ten aanzien van bodemtype en grondwaterstanden (GxG). Deze derving vormt belangrijke input voor de geschiktheidskaarten die voor deze klassen moeten worden uitgewerkt in de RuimteScanner. Wat betreft landbouw worden deze geschiktheidskaarten verder opgebouwd volgens [Diogo, Koomen & Kuhlman (2015)](https://www.sciencedirect.com/science/article/pii/S0308521X15000797) en [Diogo, Reidsma, Schaap, Andree & Koomen, 2017](https://doi.org/10.1016/j.agsy.2017.06.013). De uiteindelijke geschiktheid van deze klassen wordt hiermee uitgedrukt in termen van de Netto Contante Waarde (of Net Present Value (NPV), en in euro's). 

### De integratie van de nieuwe klassen in het allocatiemechanisme
De nieuwe ruimtegebruiksklassen worden als zogenaamde ‘sectoren’ en, daarbinnen, ‘subsectoren’ (landbouwtypen) aan RSOpen toegevoegd. De ruimtelijke allocatie van landbouw wordt hiermee geïntegreerd met die van de bestaande sectoren in het model: wonen, werken, recreatie, zonne-energie en windenergie. Deltares bepaalt, in overleg met de regio, in welke volgorde de sectoren ruimtelijk worden gealloceerd. Dit is zogenaamde 
(beleids)variant-invoer. De allocatie van de subsectoren binnen de nieuwe sector gebeurt op basis van een discrete allocatieprocedure.


## [[RVF-Klassen]]
Er worden op dit moment (d.d. 6 januari 2025) tien landbouw klassen onderscheiden:

- Rietteelt
- Akkerbouw
- Cranberry
- Boomgaard
- Moerasbomen
- Rijst
- Yacon
- grondgebonden vee (extensief)
- grondgebonden vee
- grondgebonden vee (intensief)

Deze klassen wordt individueel gealloceerd via discrete allocatie. Echter, onderliggend zijn deze klassen uitgesplitst in gewassen. Zo telt de klasse rietteelt twee gewassen: riet en lisdodde. Elk van deze gewassen heeft een specifieke geschiktheid, en wordt wel of niet aangetast door verzilting. In de volgende tabel worden alle gewassen getoond, met de bijbehorende landbouw klasse, de bron van de 'opbrengstenderving' (yield reduction) en of het gewas door verzilting aangetast wordt.

|Naam|LandbouwK|Opbrengstderving bron|Aantasting door verzilting|
| - | - | - | - |
|Riet|Rietteelt|Exotisch|True|
|Lisdodde|Rietteelt|Exotisch|True|
|Consumptieaardappelen|Akkerbouw|WWL|True|
|Zetmeelaardappelen|Akkerbouw|WWL|True|
|Suikerbieten|Akkerbouw|WWL|False|
|Wintertarwe|Akkerbouw|WWL|False|
|Zaaiuien|Akkerbouw|WWL|True|
|Rijst|Rijst|Exotisch|False|
|Yacon|Yacon|Exotisch|False|
|Cranberry|Cranberry|Exotisch|False|
|Appelbomen|Boomgaard|WWL|True|
|Moerasbomen|Moerasbomen|Exotisch|False|
|Gras maai|Grondgebonden vee|WWL|False|
|Gras beweiden|Grondgebonden vee|WWL|False|
|Snijmais|Grondgebonden vee|WWL|True|

## Geschiktheid
Zoals eerder genoemd wordt per gewas de geschiktheid op elke locatie bepaald. Dit wordt gedaan door gebruik te maken van de Netto Contante Waarde (of Net Present Value (NVP)) zoals uitgelegd door [Koomen, Diogo, Dekkers & Rietveld (2015)](https://www.sciencedirect.com/science/article/pii/S0198971514001112) en in [Diogo, Koomen & Kuhlman (2015)](https://www.sciencedirect.com/science/article/pii/S0308521X15000797), en kan als volgt kort worden samengevat: 

De NPV-benadering is een veel gebruikte methode om de verwachte netto economische opbrengsten te bepalen in lange termijn projecten door de verwachte cash flows over een periode te verdisconteren. Deze cash flows zijn afhankelijk van de productiekosten op een stuk land, marktprijzen, en de oogsten. Hierin is de oogst afhankelijk is van biofysische eigenschappen van dit stuk land (i.e. bodemtype, klimaat en hydrologische condities). Deze NPV van een stuk land kan daarna worden gebruikt als de maximale prijs die een boer bereid is om te betalen voor dat stuk land zonder verlies te lopen, i.e. de biedprijs in het allocatieproces.

$NPV_{cj} = -I_{cj} + \sum_{y=1}^n \frac{R_{cjy} - C_{cjy}}{(1+r)^y}$

Waar:

- $NPV_{cj}$ is de netto contante waarde voor productiesysteem $j$ in cel $c$ in jaar $0$.
- $I_{cj}$ zijn initiele investeringkosten voor productiesysteem $j$ in cel $c$ in jaar $0$.
- $R_{cjy}$ zijn de jaarlijkse bruto opbrengsten voor productiesysteem $j$ in cel $c$ in jaar $0$.
- $C_{cjy}$ zijn jaarlijkse totale kosten voor productiesysteem $j$ in cel $c$ in jaar $0$.
- $r$ is de disconteringsvoet
- $n$ is levensduur van een project in jaren

Om tot een locatie-specifieke bepaling van de potentiële bruto opbrengsten van een productie systeem ($R_{cjy}$) te komen, is een cel-specifieke beschrijving van de biofysische geschiktheid nodig in combinatie met de maximaal haalbare oogst per stuk land, de bijbehorende marktprijzen, en eventuele subsidies.

$R_{cjy} = \sum_{k=1}^n YM_k * YR_{ck} * P_k$

Waar:

- $k$ is een product is dat is geproduceerd in productiesysteem  $j$.
- $n$ is het totale aantal producten dat wordt geproduceerd in productiesysteem $j$.
- $YM_k$ is de maximaal haalbare oogst van product $k$ onder optimale biofysische condities.
- $YR_{ck}$ is de opbrengstenderving van product $k$ in cel $c$.
- $P_k$ is de marktprijs van product $k$.

### Melkvee
Melkvee heeft een andere benadering dan de andere gewassen. Er wordt namelijk een gewasrotatie verondersteld. Waarbij het gewas niet het uiteindelijk product is. Er wordt immers melk geproduceerd uit koeien, en die koeien hebben grasland nodig (indirect via hooi en direct door zelf te grazen), en daarnaast ook maïs als veevoer. Oftewel gras en maïs worden omgezet in melk via een voederconversie efficiëntie, i.e. de hoeveelheid melk geproduceerd per eenheid voeder wordt als proxy gebruikt voor melk productiviteit:

$melk_c = FCE * feed_c$

Waar $melk_c$ de melkproductie uit de totale hoeveelheid voeder uit cel $c$ (in ton/ha). $FCE$ is de feed conversion efficiency (FCE) (ton melk/ton voeder). $feed_c$ is de totale hoeveelheid voeder beschikbaar in cel $c$ (ton/ha). De FCE en de voeder compositie zijn afgeleid van [Van Duinkerken, et al. (2007)](https://library.wur.nl/WebQuery/wurpubs/357553). In Nederland wordt grasvoer aangevuld met snijmaïs en concentraat. In deze studie wordt uitgegaan van een FCE van 1.39 ton melk/ton voeder, en de voedercompositie uitgedrukt in drooggewicht van 60% gras, 20% snijmaïs en 20% concentraat. 

De totale hoeveelheid voeder beschikbaar per cel wordt bepaald als functie van de lokaal haalbare grasopbrengst en het aandeel van gras in de voedercompositie:

$feed_c = \frac{YM_{grass} * YR_{grass,c} * P_{grass,c}}{P_{feedgrass}}$

Hierin is $YM_{grass}$ de maximaal haalbare grasopbrengst (in ton/ha), $YR_{grass,c}$ is de opbrengstderving van gras in cel $c$, $P_{grass,c}$ is het aandeel gras in de gewasrotatieschema in cel $c$, en $P_{feedgrass}$ is het aandeel gras in de voedercompositie. 

```
~ betekent parameter waarde

net revenues := gross_revenues - total costs

gross_revenues          := milk_production * (~milkprice + ~manure rev - ~holding costs)
total_costs             := gras1/feed_costs + gras2/feed_costs + snijmais/feed_costs + concentraat/feed_costs + dd_costs

total_feed              := TotalFeedExo ? exo : endo
total_feed_exo          := const(~MaxYieldGrass / ~Perc_Feed_DM, per_grid)

feed_costs(gras)        := (~Production_costs * ~rotation) + (DM_yield * ~feeding_costs)
DM_yield(gras)          := (~MaxYieldGrass + ~DD_GrasYield) * (1f - YieldReduction) * ~Rotation
feed_costs(mais)        := (~Production_costs * ~rotation) - (~CAP_subsidy * ~rotation) - feed_surplus_deficit + (feed_requirement * ~feeding_costs)
feed_surplus_deficit    := ((~DM_yield(mais) * ~rotation) - feed_requirement) * ~price_DM_ton
feed_requirement        := total_feed - ~feed_concentrate/requirement - gras1/DM_yield - gras2/DM_yield
feed_costs(concentraat) := total_feed * (1 - ~perc_Feed_DM) * (~feed_concentrate/price_DM_ton + ~feed_concentrate/feeding_costs)

milk_production         := ~total_feed * ~FCE

```
