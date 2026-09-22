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

De allocatie sloopt niet om een lagere claim te halen: zij voegt alleen toe tot de claim is bereikt. Bij rekenen met tussenjaren en concaaf verlopende claims blijft daardoor alles staan wat in eerdere zichtjaren is neergezet, terwijl de claim van het laatste zichtjaar lager kan zijn, en dat verschijnt in het eindzichtjaar als een schijnbare overrealisatie. Daarom zijn er drie varianten:

| Variant | Noemer | Wanneer informatief |
|---|---|---|
| `Claim_realisatie` | claim van het betreffende zichtjaar | Geen tussenjaren, of niet-concave claims. |
| `MinClaim_realisatie` | bij landbouw de minimumclaim, daarbuiten de claim van het zichtjaar met de stand van het basisjaar als plafond | Bij minimumclaims (landbouwmodellering). |
| `MaxClaim_realisatie` | bij landbouw de maximumclaim, daarbuiten de claim van het zichtjaar met de stand van het basisjaar als vloer | Bij tussenjaren met concave claims; corrigeert de schijnbare overrealisatie door het ontbreken van sloop. |

De min- en maxvarianten lopen over alle subsectoren die een claim dragen, dus ook over een bergingsopgave in kubieke meters; de reguliere variant heeft eigen containers voor wonen, werken en verblijfsrecreatie. `InDezeStudie` wijst naar `MaxClaim_realisatie`, omdat minimumclaims alleen bij landbouw betekenis hebben en het ontbreken van sloop in de allocatie anders als overrealisatie zou verschijnen; het Diagnose-harnas leest `InDezeStudie`. Landbouw loopt zelf niet via deze container: die sector draagt geen claims in de zin van `HasClaims`, want zij krijgt geen doel maar een band per klasse per regio, en heeft daarom een eigen tabel in de export, `ClaimRealisatie_Landbouw`.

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

In zulke regio's kan de realisatiegraad niet anders dan boven 1 uitkomen, ongeacht wat de allocatie doet, want de allocatie kan de stand alleen laten stijgen. Het allocatiedoel is `max(restclaim, 0)`, dus een negatieve restclaim wordt op nul geknipt en nergens gecompenseerd; zie [[Overflow]] voor dat mechanisme en voor wat het landelijk betekent. Ze zeggen dus niets over de kwaliteit van de allocatie en horen bij de beoordeling apart gezet te worden. Dat gebeurt in `ClaimRealisatie_Toets` en `ClaimRealisatie_Toets_Werken` in `Templates/Indicatoren.dms`, die per NVM-regio kijken of de restclaim voor de allocatie al nul of negatief was. Van de overige regio's telt de toets hoeveel er binnen de normband liggen (`ModelParameters/Advanced/ClaimRealisatie_NormOnder` en `ClaimRealisatie_NormBoven`, symmetrisch rond 1), hoeveel eronder en hoeveel erboven, en zet het tekort in de regio's onder de norm naast het overschot erboven. Het saldo hoort rond nul te liggen: wat een regio niet kwijt kan stroomt door naar een hoger allocatieniveau en verschijnt daar bij een buurregio als overschrijding. Een regio die zonder dat patroon structureel afwijkt is het faalgeval. Het Diagnose-harnas schrijft beide toetsen weg (`Diagnose/Claims`).

![Claimrealisatie wonen 2030 per NVM-regio](claimrealisatie-kaart.png)

![Claimrealisatie wonen per NVM-regio](claimrealisatie-per-regio.png)

Een voorbeeld laat de omvang van het effect zien: een run van de casus WLO_hoog_NbSGenuanceerd met 2030 als eerste zichtjaar. Bij wonen hebben in dat zichtjaar 20 van de 76 NVM-regio's hun claim al gehaald voordat de allocatie begint. Van de overige 56 zitten er 36 tussen 0,98 en 1,02, dertien eronder en zeven erboven. Het tekort van 131.974 woningen in de tekortkomende regio's komt terug als 50.157 bij regio's boven de norm en 77.539 bij regio's die al gehaald waren; het saldo over alle regio's is plus 9.785 op een restclaim van 599.692. De doorstroom naar hogere allocatieniveaus is dus behoudend.

Bij werken is het effect in hetzelfde voorbeeld groter en goed zichtbaar per subsector. De landelijke realisatiegraad loopt exact mee met het aantal regio's dat de claim al gehaald had:

| Subsector | Realisatiegraad | Regio's die de claim al gehaald hadden |
| --- | --- | --- |
| Zakelijke dienstverlening | 1,126 | 64 van 76 |
| Nijverheid | 1,050 | 56 van 76 |
| Overige consumentendiensten | 0,993 | 31 van 76 |
| Logistiek | 0,990 | 12 van 76 |
| Overheid en kwartaire diensten | 0,999 | 6 van 76 |
| Detailhandel | 0,993 | 3 van 76 |

Bij de regio's die wel meetellen is het saldo bij alle zes subsectoren negatief, samen ruim 131.000 banen. De overschrijding komt dus volledig uit de regio's waar de claim al gehaald was, en niet uit een systematische overallocatie.

De peiljaren verschillen ook tussen de bronnen. LISA levert de banen op een recenter peiljaar dan waarop de TIGRIS-claims zijn gebouwd. Bij het vergelijken van sectoren onderling is dat een factor om in het achterhoofd te houden.

Een toepassing kan hier op twee manieren rekening mee houden. Het eerste zichtjaar (`ModelParameters/Model_FirstZichtjaar`) kan later liggen dan het eerste claimjaar, zodat de eerste allocatiestap niet valt in een jaar waarin de claim in veel regio's nog onder de stand van het basisjaar ligt en er dus alleen overrealisatie uit kan komen; in de toepassing NL2120 is dat de reden om met 2040 te beginnen (#658). En de claimreeks kan eerder ophouden dan de zichtjaarreeks: vanaf `ModelParameters/Advanced/FromWhichDoWeKeepTIGRISconstant` leest elk zichtjaar dezelfde claim. De opgave blijft dan staan, waardoor de realisatiegraad in die zichtjaren vanzelf naar 1 of hoger loopt zodra de claim gehaald is. Dat is geen uitspraak over de allocatie. Zie [[Tijdsdynamiek]].

## Op welk schaalniveau je de indicator afleest

Omdat tekorten omhoog schuiven en overschotten blijven staan, zegt de realisatiegraad op het laagste niveau weinig over de vraag of de claim is gehaald. Hij zegt iets over hoe sterk een variant de vraag over regiogrenzen herverdeelt. De maat om te beoordelen of de claim landelijk is ingevuld is het hoogste niveau; de maat om te zien hoeveel er is verschoven is het verschil tussen de niveaus.

De export schrijft daarom per allocatieniveau van wonen een eigen tabel, plus een landelijke (`Tabellen/ClaimRealisatie_PerNiveau` in `Templates/Indicatoren_T/Export.dms`): per regio de realisatiegraad, de claim, de stand van het zichtjaar en de stand van het basisjaar, voor wonen en werken. Een regio zonder claim krijgt een leeg veld in plaats van een nul, zodat niemand een meting leest waar er geen is.

Een voorbeeld, zichtjaar 2120 van de NL2120-casussen WLO_hoog_BAU en WLO_hoog_NbSGenuanceerd, wonen totaal:

| Niveau | n | minimum | maximum | onder 0,95 | boven 1,01 |
| --- | --- | --- | --- | --- | --- |
| BAU, NVM | 76 | 0,8789 | 1,1438 | 4 | 15 |
| BAU, COROP | 40 | 0,9616 | 1,0672 | 0 | 4 |
| BAU, provincie | 12 | 0,9856 | 1,0077 | 0 | 0 |
| BAU, Nederland | 1 | 0,9953 | 0,9953 | 0 | 0 |
| NbSGenuanceerd, NVM | 76 | 0,7327 | 1,7492 | 17 | 29 |
| NbSGenuanceerd, COROP | 40 | 0,8796 | 1,3165 | 6 | 12 |
| NbSGenuanceerd, provincie | 12 | 0,9637 | 1,0046 | 0 | 0 |
| NbSGenuanceerd, Nederland | 1 | 0,9948 | 0,9948 | 0 | 0 |

De spreiding klapt in beide varianten in naarmate je de ladder opgaat, en op provincieniveau ligt alles tussen 0,96 en 1,01. Dat is het overflowmechanisme dat zichtbaar wordt: wat een NVM-regio niet kwijt kan, wordt een niveau hoger bij een buurregio ingevuld.

Het verschil tussen de varianten zit in de mate van herverdeling en niet in de realisatie. NbSGenuanceerd laat 17 NVM-regio's onder 0,95 achter tegen 4 bij BAU, en aan de ontvangende kant een regio op 1,75 tegen 1,14. Die variant legt meer natuur op en bouwt minder dicht, dus de woningvraag wijkt vaker uit naar een andere regio binnen dezelfde COROP of provincie. Wie alleen naar de NVM-kolom kijkt leest dat als een tekort, terwijl de claim wel degelijk wordt ingevuld.

## Aannames en beperkingen

- De allocatie sloopt niet om een lagere claim te halen (wat een sector binnen een zichtjaar bij een andere sector verdringt, wordt in dezelfde ronde elders herplaatst): hierdoor is `MaxClaim_realisatie` doorgaans de meest betrouwbare maat; de reguliere claimrealisatie kan in eindzichtjaren misleidend hoog zijn. Sloop komt alleen van exogeen opgelegde ontwikkeling, waar een levering de cel als sloopgebied aanwijst of waar `ModelParameters/Natuur/SloopVolgtExogeneOplegging` aanstaat, zie [[Uitkoop en sloopkosten|Uitkoop-en-sloopkosten-nieuwe-natuur]]; die woningen en banen komen als restclaim terug en worden elders herbouwd.
- Het basisjaar van de claims, zie de paragraaf hierboven. Zet regio's waar de claim voor de allocatie al gehaald was apart voordat je de indicator leest.
- Regio-niveau: de realisatie wordt per allocatieregio bepaald; binnen een regio kan de ruimtelijke verdeling alsnog afwijken. De stand telt op de celtoewijzing die de allocatie zelf gebruikt (`Per_AdminDomain`, via het allocatiedomein van 100 meter) en niet op de fijnere toewijzing van de indicatorentabellen (`Per_AdminDomain_Fijn`, #748); een landelijke stand uit de claimrealisatie kan daardoor iets afwijken van dezelfde stand in de indicatorentabel.
- Diagnostisch: de indicator stuurt de allocatie niet, maar maakt zichtbaar of de claims ruimtelijk inpasbaar waren.
- Twee getallen onder dezelfde naam. Het Diagnose-harnas vult zijn claimreal-regels uit `InDezeStudie`, en dat is `MaxClaim_realisatie`; de csv-export per schaalniveau vult de kolommen `Wonen_realisatie` en `Werken_realisatie` uit `Claim_realisatie`, dus met de claim van het zichtjaar als noemer. In regio's waar de claim onder de stand van het basisjaar ligt lopen die twee uiteen. Kijk dus eerst welke van de twee je voor je hebt voordat je een waarde citeert.

## Configuratie

- Indicator: `/Indicatoren/<casus>/Zichtjaren/<jaar>/ClaimRealisatie` (`cfg/main/Templates/Indicatoren/ClaimRealisatie.dms`).
- Per regio: `ClaimRealisatie/Per_AllocRegio/<regio>` en `…/Nederland`.
- Toets: `ClaimRealisatie_Toets` en `ClaimRealisatie_Toets_Werken` in `cfg/main/Templates/Indicatoren.dms`; normband in `ModelParameters/Advanced/ClaimRealisatie_NormOnder` en `ClaimRealisatie_NormBoven`.
- Export: `Tabellen/ClaimRealisatie_PerNiveau` in `cfg/main/Templates/Indicatoren_T/Export.dms`, een csv per allocatieniveau van wonen plus Nederland; landbouw en waterberging hebben daar eigen tabellen (`ClaimRealisatie_Landbouw` en `ClaimRealisatie_Veen`).

## Verantwoording

De keuzes hierboven zijn gemaakt in de volgende issues; daar staat de afweging en de meting die eraan ten grondslag ligt.

- #639: de toets die regio's apart zet waar de claim voor de allocatie al gehaald was, met de normband in `ModelParameters/Advanced`.
- #658: het eerste zichtjaar als instelling, zodat een toepassing niet hoeft te beginnen in een jaar waarin de claim in veel regio's onder de stand van het basisjaar ligt.
- #748: de indicatorentabellen tellen op de toewijzing van de indeling op 25 meter, waardoor een landelijk getal uit die tabellen iets kan afwijken van de claimrealisatie, die op de toewijzing van de allocatie telt.
- #753: de spreiding van de realisatiegraad over de allocatieniveaus als toets op het overflowgedrag.
- #828: de stand van het basisjaar als kolom in de claimtabellen per niveau, naast de claim en de stand van het zichtjaar.
