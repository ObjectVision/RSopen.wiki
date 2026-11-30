Deze indicator meet in hoeverre de ruimtelijke claims (de opgelegde vraag per sector, zoals woningen en banen) in de allocatie daadwerkelijk worden gerealiseerd, per allocatieregio. Het is vooral een diagnose- en controle-indicator: blijft de gerealiseerde stand achter bij de claim (onderrealisatie) of wordt de claim juist overschreden?

## Rekenwijze

Per allocatieregio en per sector en subsector is de realisatiegraad de verhouding tussen de stand en de claim:

```
Claimrealisatie = Stand_in_regio / Claim_in_regio
```

- `Stand_in_regio` = de stand aan het eind van het zichtjaar, gesommeerd over de cellen in de regio (`Stand_PerAllocRegio`).
- `Claim_in_regio` = de claim (vraag) voor die regio en sector, uit dezelfde claimbestanden die de allocatie leest (`Impl/Claims`).

De indicator wordt aangemaakt voor elke allocatieregio-indeling uit `ModelParameters/SectorAllocRegio` en daarnaast voor Nederland als geheel. De ratio wordt bepaald voor wonen (per WP2×VSSH en totaal), werken (per Jobs6-subsector en totaal) en, zolang die sector meedoet, verblijfsrecreatie. Een waarde van 1 betekent volledige realisatie, onder 1 onderrealisatie, boven 1 overrealisatie.

## Reguliere, min- en max-claimrealisatie

De allocatie sloopt niet om een lagere claim te halen: zij voegt alleen toe tot de claim is bereikt. Ligt de claim van een zichtjaar in een regio onder de stand van het basisjaar, omdat de claims een ouder basisjaar hebben (zie hieronder) of omdat de vraag krimpt, dan blijft die stand staan en verschijnt hij als een schijnbare overrealisatie. Daarom zijn er drie varianten, en voor wonen een vierde:

| Variant | Noemer | Wanneer informatief |
|---|---|---|
| `Claim_realisatie` | claim van het betreffende zichtjaar | De rechtstreekse verhouding tot de claim; boven 1 kan ook betekenen dat de claim onder de basisjaarstand lag. |
| `MinClaim_realisatie` | bij landbouw de minimumclaim, daarbuiten de claim van het zichtjaar met de stand van het basisjaar als plafond | Bij minimumclaims (landbouwmodellering). |
| `MaxClaim_realisatie` | bij landbouw de maximumclaim, daarbuiten de claim van het zichtjaar met de stand van het basisjaar als ondergrens | Bij een claim onder de basisjaarstand: die telt dan niet als overrealisatie. |
| `Bouwbaar_realisatie` | het bouwbare deel van de woonclaim, met de stand van het basisjaar als ondergrens | Bij wonen: wat de allocatie moest halen, zonder de woningen die op het zichtjaar op uitbreiding van het elektriciteitsnet wachten. |

De noemer van `MaxClaim_realisatie` is per zichtjaar het grootste van de claim en de basisjaarstand, niet de hoogste claim over alle zichtjaren; die correctie bestaat niet (#666). De min- en maxvarianten lopen over alle subsectoren die een claim dragen, dus ook over een bergingsopgave in kubieke meters; de reguliere variant heeft eigen containers voor wonen, werken en verblijfsrecreatie. `InDezeStudie` wijst naar `MaxClaim_realisatie`, omdat minimumclaims alleen bij landbouw betekenis hebben en een claim onder de basisjaarstand anders als overrealisatie zou verschijnen. Voor wonen meet `InDezeStudie` tegen de vraag, dus de woningen die op het net wachten tellen daar als onderrealisatie. Het Diagnose-harnas leest daarom voor banen en waterberging `InDezeStudie` en voor wonen `Bouwbaar_realisatie`, die ook de uitgestelde woningen apart geeft (`Uitgesteld`). Landbouw loopt zelf niet via deze container: die sector draagt geen claims in de zin van `HasClaims`, want zij krijgt geen doel maar een band per klasse per regio, en heeft daarom een eigen tabel in de export, `ClaimRealisatie_Landbouw`.

## Deltas (onder-/overrealisatie)

Naast de ratio levert `MaxClaim_realisatie/Deltas` absolute en relatieve verschillen:

```
Onderrealisatie_absoluut = (Claim − beginstand) − (Stand − beginstand)
Onderrealisatie_relatief = Onderrealisatie_absoluut / (Claim − beginstand)
```

waarin `Claim` de claim uit `MaxClaims` is en `beginstand` de stand van het basisjaar (`StandKeuze`), voor zowel woningen als banen, per allocatieregio.

`CheckNL` aggregeert de werken-claimrealisatie per Jobs6-subsector over alle zichtjaren tot één nationale reeks, uit `Claim_realisatie` van de instantie Nederland, handig om in één oogopslag te zien of de werkgelegenheidsclaims landelijk gehaald worden.

## Het basisjaar van de claims

Een realisatiegraad boven 1 betekent niet zonder meer dat het model te veel bouwt. De claims hebben een eigen basisjaar, en dat ligt voor de peildatum van de waargenomen voorraad. De TIGRIS-claims voor wonen en werken zijn opgesteld op een peildatum die achterloopt op de BAG en op LISA. Voor een deel van de regio's ligt de voorraad in het startjaar daardoor al voorbij het claimdoel, en zeker na optelling van de BAG-nieuwbouw die in dezelfde periode is opgeleverd.

In zulke regio's kan de realisatiegraad niet anders dan boven 1 uitkomen, ongeacht wat de allocatie doet, want de allocatie kan de stand alleen laten stijgen. Het allocatiedoel is `max(restclaim, 0)`, dus een negatieve restclaim wordt op nul begrensd en de regio houdt zijn overschot; bij werken gaat dat overschot wel af van de restclaim van de andere stadregio's in dezelfde pendelregio. Zie [[Overflow]] voor dat mechanisme en voor wat het landelijk betekent. Zulke regio's zeggen dus niets over de kwaliteit van de allocatie en horen bij de beoordeling apart gezet te worden. Dat gebeurt in `ClaimRealisatie_Toets` en `ClaimRealisatie_Toets_Werken` in `Templates/Indicatoren.dms`, die per regio van de eerste ronde van wonen en werken, dus per stadregio, kijken of de restclaim voor de allocatie al nul of negatief was (#639); de toets voor wonen leest `Bouwbaar_realisatie`. Van de overige regio's telt de toets hoeveel er binnen de normband liggen (`ModelParameters/Advanced/ClaimRealisatie_NormOnder` en `ClaimRealisatie_NormBoven`, symmetrisch rond 1), hoeveel eronder en hoeveel erboven, en zet het tekort in de regio's onder de norm naast het overschot erboven. Het saldo hoort rond nul te liggen: wat een stadregio niet kwijt kan, komt terug in de ronde per pendelregio of provincie en verschijnt daar bij een andere stadregio als overschrijding. Een regio die zonder dat patroon structureel afwijkt is het faalgeval. Het Diagnose-harnas schrijft beide toetsen weg (`Diagnose/Claims`).

Een voorbeeld laat de omvang van het effect zien, voor werken in een landelijke run met BAU en WLO hoog. Per subsector staat hieronder hoeveel van de 95 stadregio's in het zichtjaar 2040 meetellen, omdat ze hun claim voor de allocatie nog niet hadden gehaald, en hoe die regio's tegen de norm uitkomen:

| Subsector | Telt mee | Op de norm | Eronder | Erboven |
| --- | --- | --- | --- | --- |
| Nijverheid | 12 | 1 | 11 | 0 |
| Logistiek | 61 | 34 | 25 | 2 |
| Detailhandel | 74 | 37 | 22 | 15 |
| Overige consumentendiensten | 31 | 15 | 7 | 9 |
| Zakelijke dienstverlening | 7 | 2 | 5 | 0 |
| Overheid en kwartaire diensten | 73 | 46 | 19 | 8 |

Bij zakelijke dienstverlening hebben in dat zichtjaar 88 van de 95 stadregio's hun claim al gehaald voordat de allocatie begint. Landelijk ligt de realisatie per subsector in 2040, 2050 en 2060 tussen 0,990 en 1,058. Wat er landelijk boven de claim uitkomt, zat waarschijnlijk grotendeels al in de stand voor de allocatie, en komt dus niet uit een systematische overallocatie.

De peiljaren verschillen ook tussen de bronnen. LISA levert de banen op een recenter peiljaar dan waarop de TIGRIS-claims zijn gebouwd. Bij het vergelijken van sectoren onderling is dat een factor om in het achterhoofd te houden.

Een toepassing kan hier op twee manieren rekening mee houden. Het eerste zichtjaar (`ModelParameters/Model_FirstZichtjaar`) kan later liggen dan het eerste claimjaar, zodat de eerste allocatiestap niet valt in een jaar waarin de claim in veel regio's nog onder de stand van het basisjaar ligt en er dus alleen overrealisatie uit kan komen; in de toepassing NL2120 is dat de reden om met 2040 te beginnen (#658). En de claimreeks kan eerder ophouden dan de zichtjaarreeks: vanaf `ModelParameters/Advanced/FromWhichDoWeKeepTIGRISconstant` leest elk zichtjaar dezelfde claim. De opgave blijft dan staan, waardoor de realisatiegraad in die zichtjaren vanzelf naar 1 of hoger loopt zodra de claim gehaald is. Dat is geen uitspraak over de allocatie. Zie [[Tijdsdynamiek]].

## Op welk schaalniveau je de indicator afleest

Omdat tekorten omhoog schuiven en overschotten blijven staan, zegt de realisatiegraad op het laagste niveau weinig over de vraag of de claim is gehaald. Hij zegt iets over hoe sterk een variant de vraag over regiogrenzen herverdeelt. De maat om te beoordelen of de claim landelijk is ingevuld is het hoogste niveau; de maat om te zien hoeveel er is verschoven is het verschil tussen de niveaus.

De export schrijft daarom per allocatieniveau van wonen en werken een eigen tabel, plus een landelijke (`Tabellen/ClaimRealisatie_PerNiveau` in `Templates/Indicatoren_T/Export.dms`): per regio de realisatiegraad, de claim, de stand van het zichtjaar en de stand van het basisjaar, voor wonen en werken. Een regio zonder claim krijgt een leeg veld in plaats van een nul, zodat niemand een meting leest waar er geen is.

Een voorbeeld uit een landelijke run met BAU en WLO hoog, wonen totaal. In het zichtjaar 2050 komen 15 van de 95 stadregio's meer dan 5 procent boven hun claim uit, de hoogste op 1,61 keer de claim, terwijl de landelijke realisatie op 1,0002 uitkomt. Zuid-Holland laat in dezelfde run zien hoe dat ontstaat. De pendelregio 's-Gravenhage blijft in 2050 48.657 woningen onder zijn claim, en de ronde per provincie zet van 2040 tot 2050 in Zuid-Holland 47.523 woningen neer, waarvan 42.711 in de pendelregio Rotterdam, vooral in het ommeland van Rotterdam.

Dat is het overflowmechanisme dat zichtbaar wordt: wat een stadregio of pendelregio niet kwijt kan, wordt een ronde hoger in een andere regio ingevuld. Wie alleen naar de stadregio's of de pendelregio's kijkt, leest een tekort in de ene regio en een overschot in de andere, terwijl de claim een niveau hoger wel wordt ingevuld.

## Aannames en beperkingen

- De allocatie sloopt niet om een lagere claim te halen (wat een sector binnen een zichtjaar bij een andere sector verdringt, wordt in dezelfde ronde elders herplaatst): hierdoor is `MaxClaim_realisatie` doorgaans de meest betrouwbare maat; de reguliere claimrealisatie kan misleidend hoog zijn waar de claim onder de basisjaarstand ligt. Sloop komt van exogeen opgelegde ontwikkeling, waar een levering de cel als sloopgebied aanwijst of waar `ModelParameters/Natuur/SloopVolgtExogeneOplegging` aanstaat (zie [[Uitkoop en sloopkosten|Uitkoop-en-sloopkosten-nieuwe-natuur]]), van de herontwikkeling van vrijgekomen percelen (zie [[Herontwikkelingskans]]) en van de vervangingsstroom, die een woning een op een vervangt en het aantal dus gelijk laat. Wat de oplegging en de herontwikkeling slopen komt als restclaim terug en wordt op dezelfde plek of elders herbouwd.
- Het basisjaar van de claims, zie de paragraaf hierboven. Zet regio's waar de claim voor de allocatie al gehaald was apart voordat je de indicator leest.
- Regio-niveau: de realisatie wordt per allocatieregio bepaald; binnen een regio kan de ruimtelijke verdeling alsnog afwijken. De stand telt op de celtoewijzing die de allocatie zelf gebruikt (`Per_AdminDomain`, via het allocatiedomein van 100 meter) en niet op de fijnere toewijzing van de indicatorentabellen (`Per_AdminDomain_Fijn`, #748); een landelijke stand uit de claimrealisatie kan daardoor iets afwijken van dezelfde stand in de indicatorentabel.
- Diagnostisch: de indicator stuurt de allocatie niet, maar maakt zichtbaar of de claims ruimtelijk inpasbaar waren.
- Meer getallen onder dezelfde naam. Het Diagnose-harnas vult zijn claimreal-regels voor banen uit `InDezeStudie`, en dat is `MaxClaim_realisatie`, en voor wonen uit `Bouwbaar_realisatie`; de csv-export per schaalniveau vult de kolommen `Wonen_realisatie` en `Werken_realisatie` uit `Claim_realisatie`, dus met de claim van het zichtjaar als noemer. In regio's waar de claim onder de stand van het basisjaar ligt of waar woningen op het net wachten, lopen die uiteen. Kijk dus eerst welke van de twee je voor je hebt voordat je een waarde citeert.

## Configuratie

- Indicator: `/Indicatoren/<casus>/Zichtjaren/<jaar>/ClaimRealisatie` (`cfg/main/Templates/Indicatoren/ClaimRealisatie.dms`).
- Per regio: `ClaimRealisatie/Per_AllocRegio/<regio>` en `…/Nederland`.
- Toets: `ClaimRealisatie_Toets` en `ClaimRealisatie_Toets_Werken` in `cfg/main/Templates/Indicatoren.dms`; normband in `ModelParameters/Advanced/ClaimRealisatie_NormOnder` en `ClaimRealisatie_NormBoven`.
- Export: `Tabellen/ClaimRealisatie_PerNiveau` in `cfg/main/Templates/Indicatoren_T/Export.dms`, een csv per allocatieniveau van wonen en werken plus Nederland; landbouw en waterberging hebben daar eigen tabellen (`ClaimRealisatie_Landbouw` en `ClaimRealisatie_Veen`).
