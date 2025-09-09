Het model van land allocatie en ontwikkeling schematiseert hoe eigenaren van land units een sub-sector ontwikkelaar kiezen en of ontwikkelaren van subsectoren te verkrijgen land units willen ontwikkelen, wat verondersteld wordt gestuurd te worden door de ontwikkel-winsten en regionale claims per subsector-regio. Ontwikkel-winsten worden verondersteld exogeen te zijn: verkoopopbrengst van de te ontwikkelen objecten $-$ ( verwervingskosten van huidige objecten $+$ sloopkosten $+$ bouwkosten van de te ontwikkelen objecten $+$ woon/bouwrijp maken $+$ plan- en bovengrondse kosten gegeven een potentiele dichtheid ). Er wordt geen marktevenwicht of prijsaanpassing geschat.

---

## Sets en relatie

* $I$: set van land units (e.g. rastercellen), index $i$.
* $J$: set van subsectoren (e.g. eengezins vrije sector woningen), index $j$.
* $R$: set van regio’s (e.g. NVM, COROP, Provincie), index $r$.
* $R_r^i\in \\{0,1\\}$: regio assignment matrix, de mate waarin land unit $i$  in regio $r$ ligt, i.e. $SUM_{r \in  R} R_r^i = 1 \forall i \in I$

## Parameters

* $S_{ij}$: Ontwikkel-winst van land unit $i$ wanneer deze ontwikkeld wordt t.b.v. subsector $j$.
* $D_{ij}$: aantal objecten van $j$ in land unit $i$ na ontwikkeling (nieuw gerealiseerd in die cel).
* $E_{ij}$: huidige aantal objecten van $j$ in land unit $i$ (status quo).
* $C_{jr}$: claim (regionale vraag) van subsector $j$ in regio $r$.


## Beslissingsvariabelen

* $x_{ij}\in\\{0,1\\}$: 1 als land unit $i$ herontwikkeld wordt naar subsector $j$; anders 0.
* $x_{i0}\in \\{0,1\\}$: 1 als land unit $i$ ongewijzigd blijft (status quo); anders 0.
  Buitenoptie $j=0$ heeft by definition $S_{i0}=0,\ D_{i0}=0$.
* $z_{jr}$: minimale ontwikkel-winst die ontwikkelaar $j$ in regio $r$ kan verlangen.

---

## Model 

We wijzen ontwikkelopties $ij$ toe in aflopende volgende van $S_{ij}$ voor zover subsector $j$ nog niet gesatureerd is tot aan $C_{jr}$ door eerdere toewijzingen. De consequentie hiervan is dat er voor iedere $j$ indien gesatureerd is, een laatste toewijzing is met waarde $S_{ij}$, dit noemen we $Z_{jr}$. Met andere woorden, iedere ontwikkelaar $j$ ontwikkelt verkregen land units binnen regio $r$ tot aan $Z_{jr}$:

$$\max Z_{jr} \qquad \forall j\in J, \forall r\in R  \qquad \text{(1)}$$ 

Gegeven voorwaarde (2):

$$ Z_{jr} \cdot R_r^i \cdot x_{ij}  \le S_{ij} \cdot x_{ij} \qquad \forall i\in I, \forall j\in J, \forall r\in R \qquad \text{(2)}$$

Er geldt dat voor iedere $i$ met $S_{ij} > Z_{jr}$ dat die gealloceerd is aan $j$ of een betere optie en voor iedere $S_{ij} <= Z_{jr}$ dat die $i$ tenminste niet aan die $j$ is toegewezen. 

Iedere eigenaar van land unit $i$ wordt veronderstelt de land units beschikbaar te stellen aan de ontwikkelaar van subsector $j$ voor zover subsector $j$ deze unit nog wil ontwikkelen. 

$$\max_{x}\sum_{i\in I} S_{ij} \cdot x_{ij} \qquad \forall i\in I \qquad \text{(3)}$$

Exclusiviteit per land unit $i$ (exact één keuze: herontwikkel of niets doen):

$$\sum_{j\in J} x_{ij} + x_{i0} = 1 \qquad \forall i\in I \qquad \text{(4)}$$

Regionale claims op eindvoorraden:

$$\sum_{i \in I} R_r^i \cdot \left( E_{ij} x_{i0} + D_{ij} x_{ij} \right) \ge C_{jr} \qquad \forall j\in J,\ \forall r\in R \qquad  \text{(5)}$$

Oftewel, bij herontwikkeling $(x_{ij}=1)$ vervangt $D_{ij}$ de bestaande $E_{ij}$ in die land unit; bij niets doen $(x_{i0}=1)$ blijft $E_{ij}$ staan.


---

## Aannames:
- elke land unit heeft een aparte ontwikkelaar (eigenaar) die een onafhankelijke keuze maakt.
- uitkopen huidig opstal obv huidige prijzen

---

# Binnen algeheel allocatie proces

Zichtjaren > Sequenties > Sector Alloc regios > iteraties

Bovenstaand proces geschiedt binnen een zichtjaar, een sequentie en binnen een sector-alloc-regio (e.g. Wonen NVM). De volgordelijkheid van de sector-alloc-regios is ingesteld in de variant parameters. Uiteindelijk wordt dus bovenstaand model iteratief toegepast binnen elke sector-alloc-regio. 

- figuur samenhang stappen
- overflow

## Verdringing
Sequenties zijn nodig om verdrongen wooneenheden, banen, etc in een sequentie in een volgende sequentie te heralloceren, voor zover de verdringing restclaims opleverede.

## Overflow
Eerst wordt geprobeerd claims op het laagste ruimtelijke niveau gealloceerd te krijgen (regio A). Vervolgens kan het zo zijn dat er in die regio (regio A) onvoldoede geschikte plekken zijn om een claim een realiseren. In dat geval wordt in de volgende sector-alloc-regio (oftewel, dezelfde sector als eerst, maar op een hoger ruimtelijk niveau) de claim kwijt te kunnen. Hiertoe wordt op het hogere niveau de rest claim bepaald (claim minus wat er op dat moment staat, i.e. na allocatie uit in de vorige sector-alloc-regio). De kans is groot dat er in dat grotere gebied (regio B, deze bevat ook A) wel nog beschikbaar plekken zijn. Het allocatieproces verloopt exact gelijk als voor enkel regio A, alleen wordt er nu dus een deel van de claim die eigenlijk voor regio A bedoeld was, naar buurgebieden verplaatst. 

<img width="536" height="618" alt="image" src="https://github.com/user-attachments/assets/278c3649-3cf4-40c5-be3b-d094beccda10" />

Een kant tekening hierbij is dat wat er op elke locatie (gridcel) geplaatst kan worden kan verschillen over regio's. Zo is de toegestone woningdichtheid en woningtypen locatie (regio) specifiek. Neem bijvoorbeeld Amsterdam, hier kunnen kleine hoge-dichtheid hoogbouw appartementen gebouwd worden. Echter, om wat voor reden dan ook blijkt er te weinig geschikte locaties te zijn om de woningclaim te realiseren. Dan wordt in de volgende sector-alloc-regio van wonen die claim bij die van bijvoobeeld de provincie Noord-Holland opgeteld. Dit zou ervoor kunnen zorgen dat die woningen nu in Zaandam of Purmerend geplaatst gaan worden. Echter daar is de toegestane dichtheid en type woningen anders en zal dit resulteren in wellicht grotere laagbouw appartementen. 