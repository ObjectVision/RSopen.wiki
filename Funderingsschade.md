Deze indicator geeft de geschatte funderingsschade van de bestaande woningvoorraad per cel (AdminDomain), in euro's. Funderingsschade ontstaat doordat (vooral oudere) panden op houten palen of op staal gevoelig zijn voor droogte, paalrot en bodemdaling. De schade is grotendeels onvermijdbaar, behalve via sloop/nieuwbouw, wat funderingsschade interessant maakt voor een transformatieve ruimtelijke verkenning ([issue #408](https://github.com/ObjectVision/RSopen/issues/408)).

## Achtergrond en bron

De funderingsrisicokaarten zijn aangeleverd door Deltares (MK, d.d. 15-12-2025). Kenmerken (zie [issue #408](https://github.com/ObjectVision/RSopen/issues/408)):

- Risico per buurt in heel NL, voor bestaande panden met ten minste één verblijfsobject met woonfunctie, in euro.
- Funderingsrisico zit op dit moment nog maar (zeer) beperkt in de woningprijzen.
- De schade is niet of nauwelijks vermijdbaar, behalve via sloop/nieuwbouw; de gangbare strategie is uitstellen.
- Herstel of sloop/nieuwbouw moet per rij/bouwblok gebeuren (rijtjeswoningen), niet per los pand.
- Voor nieuwbouw verwijst Deltares naar de kaarten van Otto Levelt ([issue #342](https://github.com/ObjectVision/RSopen/issues/342)).

Er is een openbare versie op buurtniveau (`funderingskosten_buurten2020.csv`, buurtindeling CBS 2020) en een niet-openbare versie op pandniveau (`buildings_pts_with_timber_shallow_costs.gpkg`, scenario strong climate change).

## Methode: van private kalibratie naar publieke toerekening

De verwerking volgt een vijfstaps-aanpak, ontworpen binnen dit project ([issue #408](https://github.com/ObjectVision/RSopen/issues/408)) en in februari 2026 met Deltares gedeeld. De private pandkaart wordt uitsluitend gebruikt om geaggregeerde multipliers te schatten; de feitelijke toerekening gebruikt alleen publieke inputs.

1. Doelvariabele per pand, op de private set. De verwachte schade per pand volgt uit de kansen op funderingstype en de bijbehorende herstelkosten:

```
y_i = p_hout,i * kosten_hout,i + p_staal,i * kosten_staal,i
```

2. Relatieve risicofactoren, geschat op de private set en genormaliseerd op gemiddelde 1:

```
r_jaar(c) = mean(y_i | c_i = c) / mean(y_i)
r_type(t) = mean(y_i | t_i = t) / mean(y_i)
```

met `c` de bouwjaarklasse (<1940, 1940-1969, 1970-1989, >=1990) en `t` het woningtype (WP5: vrijstaand, twee onder 1 kap, hoekwoning, tussenwoning, appartement).

3. Verdeelgewicht per pand, opgebouwd uit uitsluitend publieke BAG-kenmerken:

```
w_i = r_jaar(c_i) * r_type(t_i) * s_i
```

met `s_i` het aantal woningen (woon-VBO's) in pand i. Het gewicht `w_i` is zelf geen eurobedrag.

4. Toerekening van de publieke buurtkosten `C_b` aan de panden binnen buurt b:

```
k_i = C_b * w_i / som(w_j over panden j in buurt b)
```

Hierdoor tellen de pandbedragen per constructie exact op naar de openbare buurttotalen.

5. Censoring van extremen. In buurten met weinig woningen zou anders de volledige buurtschade op één pand landen. Daarom wordt `k_i` afgekapt op het 95e percentiel van de private schadeverdeling: `Funderingsschade_P95 = 97.200 euro per pand`.

De afgekapte bedragen `k_i` worden tot slot via de toedelingsmatrix uitgesmeerd naar het 25 m-grid (`per_pand/k`, euro per cel).

## Reproduceerbaarheid en ontkoppeling

De niet-openbare pandkaart wordt alleen gebruikt in stap 1 en 2, voor het schatten van de multipliers: 4 kentallen voor bouwjaarklasse en 6 voor woningtype. Deze zijn als ontkoppelde bestanden opgeslagen (`funderingskosten_r_jaar.mmd`, `funderingskosten_r_type.mmd`) en worden door het model teruggelezen zonder de private bron aan te raken.

Een reproduceerbare, publieke RS-run heeft daarmee genoeg aan: de openbare buurtkaart, de BAG en deze tien kentallen. De pandbedragen `k_i` zijn niet te herleiden tot de private brongegevens; ze volgen volledig uit publieke buurttotalen en publieke BAG-kenmerken. Dit adresseert de reverse-engineering-zorg die bij de aanlevering van de kaarten is besproken.

## Twee scenario's: herstellen of laten

Per variant bepaalt `VariantParameters/VariantK/FunderingschadeWordtHersteld` welke kostenpost optreedt. Beide worden via de netto contante waarde teruggerekend naar het modelstartjaar, met de discontovoet (`ModelParameters/Wonen/Discontovoet` = 3 %) en het jaar waarin de schade zichtbaar wordt (`JaarWaarinFunderingschadeZichtbaar`):

| Scenario (`FunderingschadeWordtHersteld`) | Herstelkosten | Waardevermindering |
|---|---|---|
| Ja, herstellen | `NCW(Src)`, de schade wordt hersteld en de kosten worden geïncasseerd, ongeacht eventuele sloop in een zichtjaar | 0 |
| Nee, laten | 0 | `NCW(min(Src, woningwaarde))`, de waarde daalt, maar nooit meer dan de bestaande woningwaarde |

```
NCW(x) = x / (1 + discontovoet) ^ (JaarWaarinFunderingschadeZichtbaar − Model_StartYear)
```

## Doorwerking in de suitability

Funderingsschade verlaagt de verwervingskosten van de bestaande woningen in de wonen-suitability:

```
Verwervingskosten_woningen = max(woningwaarde − waardevermindering, 0)
```

Daardoor wordt het opkopen/herontwikkelen van een door funderingsschade getroffen locatie goedkoper, wat sloop/nieuwbouw in het exploitatiesaldo aantrekkelijker maakt, precies de transformatieve afweging uit [issue #408](https://github.com/ObjectVision/RSopen/issues/408).

Merk op dat het funderingsrisico dus niet in de hedonische woningprijs zelf wordt gestopt; het werkt als aftrekpost op de verwervingskosten. Dat sluit aan bij de constatering dat het risico nog nauwelijks in de marktprijzen zit.

## Indicator-output

Per cel (AdminDomain) worden waardevermindering en herstelkosten apart weggeschreven, elk opgesplitst naar waar in dat zichtjaar (her)ontwikkeling heeft plaatsgevonden:

| Output | Betekenis |
|---|---|
| `Waardevermindering` | Waardedaling door funderingsschade (scenario *laten*). |
| `Herstelkosten` | Kosten van funderingsherstel (scenario *herstellen*). |
| `Totaal` | Som van beide. |

Elke post heeft `WaarAllocatieHeeftPlaatsgevonden` (cellen waar dit zichtjaar is gealloceerd), `Resterend` (overige cellen) en `Totaal`.

## Aannames en beperkingen

- Censoring breekt de exacte optelling: het boven `P95` afgekapte surplus wordt niet binnen de buurt herverdeeld, waardoor het landelijk totaal iets onder de som van de openbare buurtkosten ligt. De omvang hiervan is als controlegrootheid beschikbaar (`Verschil`).
- De cap `P95` (97.200 euro) geldt per pand, conform het 95e percentiel van de private per-pand-verdeling.
- De waardevermindering kan nooit groter zijn dan de bestaande woningwaarde in de cel.
- Discontering: alle bedragen zijn netto contant gemaakt naar het modelstartjaar tegen 3 %.
- Herstelkosten worden hoe dan ook geïncasseerd, ook als de woning later gesloopt zou worden.
- De multipliers zijn marginale ratio's; een eventuele interactie tussen bouwjaar en woningtype (bijvoorbeeld vooroorlogse rijwoningen op houten palen) wordt niet meegenomen. Ook is `y_i` niet genormaliseerd voor pandgrootte terwijl `s_i` daarnaast als schaalterm meeloopt; beide punten liggen ter afstemming bij Deltares.
- Vintage: de buurtkosten betreffen 2020, de verdeling gebruikt de BAG van het recente modeljaar. Panden gebouwd na 2020 wegen dus mee in de verdeling, maar zaten niet in de buurttotalen.
- De private set betreft één klimaatscenario (strong climate change).
- De eis dat herstel of sloop/nieuwbouw per rij/bouwblok gebeurt is benaderd op het niveau van de 25 m-cel, niet op het niveau van het feitelijke bouwblok.
- Risico nog niet in marktprijzen: de funderingsschade staat los van de hedonische woningprijs; dubbeltelling met de woningwaarde is daarom beperkt.
- Buurt-/pandniveau: de openbare kaart is op buurtniveau; de fijnmazige (pand)kaart is privaat.

## Configuratie

- Indicator: `/Indicatoren/<casus>/Zichtjaren/<jaar>/Funderingsschade` (`cfg/main/Templates/Indicatoren.dms`).
- Schade in de suitability: `cfg/main/Templates/Suitabilities/Suitability_Wonen_perOP_T.dms` (container `Funderingsschade`).
- Bronkaart en toerekening: `cfg/main/SourceData/Vastgoed.dms` (container `Funderingsschade`, met `per_Buurt`, `per_Object`, `per_Pand` en de kental-containers `r_jaar`/`r_type`).
- Parameters: `ModelParameters/Wonen/{Discontovoet, Funderingsschade_P95}`, `VariantParameters/VariantK/{FunderingschadeWordtHersteld, JaarWaarinFunderingschadeZichtbaar}`.
