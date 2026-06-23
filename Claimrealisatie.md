Deze indicator meet in hoeverre de **ruimtelijke claims** (de opgelegde vraag naar woningen, banen en verblijfsrecreatie) in de allocatie daadwerkelijk worden gerealiseerd, per allocatieregio. Het is vooral een **diagnose-/controle-indicator**: blijft de gerealiseerde stand achter bij de claim (onderrealisatie) of wordt de claim juist overschreden?

## Rekenwijze

Per allocatieregio en per sector/subsector is de realisatiegraad de verhouding tussen de gealloceerde stand en de claim:

```
Claimrealisatie = Stand_in_regio / Claim_in_regio
```

- `Stand_in_regio` = som van de gealloceerde stand over de cellen in de regio (`Stand_PerAllocRegio`).
- `Claim_in_regio` = de claim (vraag) voor die regio en sector.

De ratio wordt bepaald voor wonen (per WP2×VSSH en totaal), werken (per Jobs6-sector en totaal) en verblijfsrecreatie. Een waarde van 1 betekent volledige realisatie; < 1 onderrealisatie; > 1 overrealisatie.

## Reguliere, min- en max-claimrealisatie

Het model kent **geen sloop**. Bij rekenen met tussenjaren en concaaf verlopende claims kan dat in het eindzichtjaar een schijnbare *overrealisatie* geven: alles wat in eerdere zichtjaren is neergezet blijft staan, terwijl de claim van het laatste zichtjaar lager kan zijn. Daarom zijn er drie varianten:

| Variant | Noemer | Wanneer informatief |
|---|---|---|
| `Claim_realisatie` | claim van het betreffende zichtjaar | Geen tussenjaren, of niet-concave claims. |
| `MinClaim_realisatie` | de minimumclaim (o.a. landbouw) | Bij minimumclaims (landbouwmodellering). |
| `MaxClaim_realisatie` | de hoogste claim over de zichtjaren | Bij tussenjaren met concave claims; corrigeert de schijnbare overrealisatie door het ontbreken van sloop. |

In deze configuratie is `InDezeStudie = MaxClaim_realisatie`, omdat er niet naar landbouw (minimumclaims) wordt gekeken en het ontbreken van sloop anders als overrealisatie zou verschijnen.

## Deltas (onder-/overrealisatie)

Naast de ratio levert `MaxClaim_realisatie/Deltas` absolute en relatieve verschillen:

```
Onderrealisatie_absoluut = (Claim − beginstand) − (Stand − beginstand)
Onderrealisatie_relatief = Onderrealisatie_absoluut / (Claim − beginstand)
```

voor zowel woningen als banen, per allocatieregio.

`CheckNL` aggregeert de werken-claimrealisatie per Jobs6-sector over alle zichtjaren tot één nationale reeks, handig om in één oogopslag te zien of de werkgelegenheidsclaims landelijk gehaald worden.

## Aannames en beperkingen

- **Geen sloop in het model**: hierdoor is `MaxClaim_realisatie` doorgaans de meest betrouwbare maat; de reguliere claimrealisatie kan in eindzichtjaren misleidend hoog zijn.
- **Regio-niveau**: de realisatie wordt per allocatieregio bepaald; binnen een regio kan de ruimtelijke verdeling alsnog afwijken.
- **Diagnostisch**: de indicator stuurt de allocatie niet, maar maakt zichtbaar of de claims ruimtelijk inpasbaar waren.

## Configuratie

- Indicator: `/Indicatoren/<casus>/Zichtjaren/<jaar>/ClaimRealisatie` (`cfg/main/Templates/Indicatoren/ClaimRealisatie.dms`).
- Per regio: `ClaimRealisatie/Per_AllocRegio/<regio>` en `…/Nederland`.
