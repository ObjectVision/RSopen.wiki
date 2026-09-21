Deze indicator geeft de marktwaarde van de in het model gebouwde nieuwbouwwoningen per cel (AdminDomain), in euro's. De waarde komt rechtstreeks uit de woningwaarde in de wonen-suitability: bij de allocatie bepaalt het model per ontwikkelpakket (OP) een hedonische nieuwbouwprijs, en die prijs wordt hier per cel zichtbaar gemaakt als een aparte uitkomst (#482).

> Niet te verwarren met [[Woningwaarde agv groenveranderingen]]: díe indicator geeft de *verandering* in waarde door veranderend groen (een Δ). Deze indicator geeft het *waardeniveau* van de gerealiseerde nieuwbouw.

## Rekenwijze

Per cel is de woningwaarde van de nieuwbouw het product van de prijs per woning en het aantal nieuwbouwwoningen:

```
Woningwaarde_nieuwbouw = P_nieuwbouw · n_nieuwbouw
```

| Term | Betekenis | Bron |
|---|---|---|
| `P_nieuwbouw` (Eur/woning) | Hedonische nieuwbouwprijs van het in de cel gealloceerde ontwikkelpakket (via `Stand/OP_rel`). | `…/Suitability/src/Wonen/Impl/Woningwaarde_perOP/<OP>/Prijs_perWoning_zWeging` |
| `n_nieuwbouw` (woningen) | Cumulatieve nieuwbouw t.o.v. het basisjaar: `max(voorraad_zichtjaar − voorraad_basisjaar, 0)`. | `Stand/Aantal_Woningen_Totaal − StandBasisjaar/...` |

Beide termen worden hergebruikt uit de container `WaardeNabijheidGroen/Nieuwbouw`, zodat prijs en aantal consistent zijn met de [[groenwaardering|Woningwaarde agv groenveranderingen]].

### Hedonische prijs

De nieuwbouwprijs per woning is het semi-logaritmische hedonische model uit de woningprijsmodule (NVM-transactiedata, rs_groen-set), toegepast op de kenmerken van het gealloceerde ontwikkelpakket (woningtype WP4, grootte, dichtheid, locatiewegingen voor centraliteit/OV/voorzieningen). De prijs bevat ook de natuur- en waterfracties (`fr_natuur_tot2500m`, `fr_water_500m`; zie [[Woningwaarde agv groenveranderingen]]), ingevuld met de fracties van het basisjaar. Deze indicator gebruikt die prijs ongewijzigd, dus het gerapporteerde waardeniveau hoort bij de natuur- en waternabijheid van het basisjaar. Wat de groenverandering daar bovenop doet staat apart in `WaardeVeranderingDoorGroenVerandering_NieuwbouwWoningen`. Die twee overlappen niet: bij elkaar opgeteld geven ze precies de marktwaarde van dezelfde nieuwbouw bij de fracties van het zichtjaar, dus ze mogen naast elkaar in een batenoverzicht. De correctie voor de groennabijheid aan het begin van een zichtjaar (#637) werkt alleen in de allocatie door, niet in het hier gerapporteerde waardeniveau. Zie [[Hedonisch woningprijsmodel]] en `Templates/Suitabilities/Woningwaarde_OP_T`.

### Cumulatieve nieuwbouw

Het aantal nieuwbouwwoningen is het netto voorraadverschil zichtjaar − basisjaar (≥ 0), net als bij de groenwaardering. Het telt álle nieuwbouw sinds het basisjaar die in het zichtjaar nog staat, inclusief de waargenomen BAG-nieuwbouw van het eerste decennium (#550). Voor die BAG-cellen levert de OP-match (`StartState_metBAGnieuwbouw/OPMatch_BAGnieuwbouw`, zie [[BAG nieuwbouw in details]]) de `OP_rel` en daarmee de prijs.

## Netto contante waarde

Naast het nominale bedrag staat de netto contante waarde in het basisjaar (`Nieuwbouw_NCW`). De marktwaarde valt bij oplevering en niet in elk volgend zichtjaar opnieuw, terwijl de nominale indicator cumulatief is sinds het basisjaar. De netto contante waarde wordt daarom per periode opgebouwd: de woningen die in deze periode zijn bijgekomen tegen de prijs van dit zichtjaar, contant gemaakt met de factor van dit zichtjaar, opgeteld bij de netto contante waarde van het vorige zichtjaar. Het aantal per periode is begrensd op nul, want per saldo gesloopte cellen zijn geen negatieve opbrengst. Zie [[Verdiscontering en netto contante waarde|Verdiscontering]].

## Aannames en beperkingen

- Per gealloceerd OP: de prijs hangt af van het ontwikkelpakket dat in de cel is gealloceerd; de waarde van de bestaande voorraad valt buiten deze indicator (die zit in de verwervingskosten / [[Woningwaarde agv groenveranderingen]]).
- Prijsniveau-afhankelijk: als semi-logaritmisch hedonisch model schaalt de euro-waarde mee met de volledige woningprijs; fouten in het prijsniveau (bv. door VBO-oppervlakten) werken evenredig door.
- Cumulatief: het waardeniveau betreft de volledige nieuwbouw sinds het basisjaar, niet enkel het laatste decennium.

## Configuratie

- Indicator: `/Indicatoren/<casus>/Zichtjaren/<jaar>/Woningwaarde/Nieuwbouw` (`cfg/main/Templates/Indicatoren/Woningwaarde.dms`).
- Prijs per OP: `cfg/main/Templates/Suitabilities/Woningwaarde.dms` (`Woningwaarde_OP_T`).
- Export-tifs: `Woningwaarde_Nieuwbouw_<jaar>_Eur_<studyarea>.tif` en `Woningwaarde_Nieuwbouw_NCW_<jaar>_Eur_<studyarea>.tif`.

## Verantwoording

De keuzes hierboven zijn gemaakt in de volgende issues; daar staat de afweging en de meting die eraan ten grondslag ligt.

- #482: de marktwaarde van de gealloceerde nieuwbouw als indicator, uit de prijs van de geschiktheid.
- #550: BAG-nieuwbouwcellen tellen mee in de cumulatieve nieuwbouw.
- #566: de natuur- en waterfracties in de prijs, ingevuld met het basisjaar.
- #637: de correctie voor de groennabijheid aan het begin van een zichtjaar werkt alleen in de allocatie door.
- #651: de netto contante waarde, per periode opgebouwd.
- #678: de groenindicator meet een verandering, zodat de twee indicatoren samen de marktwaarde bij de fracties van het zichtjaar geven.
