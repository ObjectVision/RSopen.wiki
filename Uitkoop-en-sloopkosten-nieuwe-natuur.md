Terug naar [[Effectmodules en indicatoren]]

------

Deze pagina beschrijft de indicatoren voor woningen die moeten wijken voor een andere functie, en de kosten daarvan: het aantal gesloopte woningen, de uitkoopkosten en de sloopkosten, per cel (AdminDomain).

Er zijn twee aanleidingen, met dezelfde rekenwijze maar een ander masker:

| Aanleiding | Indicator | Issues |
|---|---|---|
| Exogeen opgelegde nieuwe natuur, bijvoorbeeld natuur langs de rivieren | `UitkoopEnSloopkostenNieuweNatuur` | [#519](https://github.com/ObjectVision/RSopen/issues/519), [#520](https://github.com/ObjectVision/RSopen/issues/520), [#549](https://github.com/ObjectVision/RSopen/issues/549) |
| Gealloceerde waterberging in het veenweidegebied | `UitkoopEnSloopkostenWaterbergingVeen` | [#575](https://github.com/ObjectVision/RSopen/issues/575), [#636](https://github.com/ObjectVision/RSopen/issues/636) |

Beide staan onder `/Indicatoren/<casus>/Zichtjaren/<jaar>/` en leveren elk drie attributen: `GesloopteWoningen`, `Uitkoopkosten` en `Sloopkosten`, met daarnaast het landelijk totaal `GesloopteWoningen_Per_NL`.

## Het masker: welke cellen worden leeggemaakt

De twee aanleidingen verschillen alleen in de vraag welke cellen leeg moeten.

De cellen die het beleid leegmaakt worden voor de allocatie geleegd en daarna met de zeef vrijgehouden. Het masker komt uit de sloopcontainer van de variant, dezelfde bron die de allocatie gebruikt, zodat indicator en model niet uit elkaar kunnen lopen:

```
IsSloopCel = VariantData/<variant>/Sloop/Totaal
```


Dat masker kent sinds [#614](https://github.com/ObjectVision/RSopen/issues/614) twee regels. Er wordt geleegd waar het model een nieuw landgebruik oplegt, en waar het bouwregime `Slopen` is, ook als daar geen natuur voor in de plaats komt. Beide regels lopen door de toets op bestaand bebouwd gebied en exogeen grondgebruik. Zie [[Beschikbaarheid]] voor de drie assen opleggen, bouwregime en sloop.

Waterberging wordt niet opgelegd maar gealloceerd. Het masker komt daarom uit de allocatie zelf, plus de begrenzing tot de acht veen-deelgebieden waarvoor Deltares een waterbergingsopgave levert:

```
IsSloopCel = (Stand/Sector_rel == Waterberging) AND (cel ligt in een veen-deelgebied)
```

`Stand/Sector_rel` houdt de toewijzing van eerdere perioden vast, dus dit masker is cumulatief ten opzichte van het basisjaar. Buiten de deelgebieden is de waterbergingsclaim nul, dus de tweede voorwaarde hoort niets af te snijden; hij staat er om de indicator te begrenzen tot waar hij over gaat. De deelgebieden komen uit de allocregio `Waterbergingsregio`, waarvan de restregio het gebied buiten het veen is.

## De drie indicatoren

| Indicator | Formule | Bron |
|---|---|---|
| Gesloopte woningen | `masker ? woningen_basisjaar : 0` | `StandBasisjaar/Aantal_Woningen_Totaal` |
| Uitkoopkosten | `masker ? verwervingskosten_woningen : 0` | `BaseData/Suitabilities/Wonen/Verwervingskosten/Woningen/Totaal` |
| Sloopkosten | `masker ? sloopkosten_woningen : 0` | `BaseData/Suitabilities/Wonen/Sloopkosten/Totaal` |

Er is dus geen nieuwe rekenregel en geen nieuwe parameter nodig: beide kostenkaarten bestonden al voor het exploitatiesaldo in de wonen-suitability en worden hier hergebruikt, gemaskeerd met de cellen die leeg moeten.

Naast de nominale uitkoop- en sloopkosten staat de netto contante waarde in het basisjaar (`Uitkoopkosten_NCW` en `Sloopkosten_NCW`), die ook wordt weggeschreven. Dit zijn eenmalige uitgaven bij een gebeurtenis, en de nominale reeks is cumulatief sinds het basisjaar. De netto contante waarde wordt daarom per periode opgebouwd: alleen wat er in deze periode is uitgekocht of gesloopt krijgt de factor van dit zichtjaar, opgeteld bij de netto contante waarde van het vorige zichtjaar. Zie [[Verdiscontering en netto contante waarde|Verdiscontering]].

Conform [#568](https://github.com/ObjectVision/RSopen/issues/568) tellen alleen kosten mee waar het ruimtegebruik verandert ten opzichte van het basisjaar. Dat volgt vanzelf uit de twee maskers: de exogene oplegging en `Stand/Sector_rel` zijn alleen gevuld waar er sinds het basisjaar iets is gebeurd, en de kostenkaarten staan op nul waar in het basisjaar geen woningen stonden.

### Uitkoopkosten zijn de vastgoedwaarde

De uitkoopkosten zijn de vastgoedwaarde van de gesloopte woningen, gelijkgesteld aan de verwervingskosten uit de suitability. Die verwervingskosten zijn per cel bepaald met het [[hedonische woningprijsmodel|Hedonisch woningprijsmodel]] per woningtype (WP4) op de bestaande BAG-voorraad. Het is dus de waarde die nodig is om de bestaande woningen in de cel op te kopen.

### Sloopkosten

De sloopkosten zijn de woonoppervlakte per woningtype (WP4) per cel maal een eenheidskost in euro per vierkante meter. De eenheidskosten staan in `ModelParameters/Wonen/Sloopkosten` (richtwaarden 2017, geïndexeerd naar het modeljaar):

| Woningtype | Sloopkost (Eur/m2, prijspeil 2017) |
|---|---|
| Rijtjeswoning | 22 |
| Twee-onder-één-kap | 40 |
| Vrijstaand | 57 |
| Appartement | 22 |

## Aannames en beperkingen

- Alleen varianten waarin de aanleiding voorkomt. Zonder waterbergingsclaim in het veen is het tweede masker overal onwaar, en dat is in BAU het geval. Het eerste masker is in BAU niet leeg: sinds elke variant alleen nieuwe natuur oplegt legt ook BAU het plandeel van de MNP-kaart op, en waar dat buiten bestaand bebouwd gebied op woningen landt wordt er gesloopt. Hoeveel dat er zijn is niet gemeten; het effect is in de NbS-varianten hoe dan ook veel groter.
- Hele cel wordt leeggemaakt. Zowel de exogene oplegging als de toewijzing aan waterberging ruimt de volledige woningvoorraad in een cel; de kosten betreffen dus de totale bestaande voorraad per leeggemaakte cel.
- De vastgoedwaarde is de hedonische waarde van de bestaande voorraad in het basisjaar, zonder aparte opslag voor planschade of transactiekosten.
- Het betreft de bestaande woningen, niet de nieuwbouw. De sloop volgt uit de functieverandering, niet uit reguliere herontwikkeling.
- Of de allocatie een cel met woningen mag kiezen, is een eigenschap van de zeef en niet van deze indicator. De indicator telt wat er in de gekozen cellen stond.
- De twee indicatoren mogen niet zonder meer bij elkaar worden opgeteld: eerst controleren of dezelfde cel in beide maskers zit.

## Configuratie

- Indicatoren: `/Indicatoren/<casus>/Zichtjaren/<jaar>/{UitkoopEnSloopkostenNieuweNatuur, UitkoopEnSloopkostenWaterbergingVeen}` in `cfg/main/Templates/Indicatoren.dms`.
- Sloopmasker nieuwe natuur: `…/SloopVanBestaandeBebouwing/WordtGesloopt`, een verwijzing naar `VariantData/<variant>/Sloop/Totaal`.
- Vastgoedwaarde: `cfg/main/BaseData/Suitabilities/Verwervingskosten.dms`.
- Sloopkosten en eenheidskosten: `cfg/main/BaseData/Suitabilities.dms` en `cfg/main/ModelParameters/Wonen.dms`.
- Export-tifs per aanleiding: `GesloopteWoningen_<aanleiding>_<jaar>_<studiegebied>.tif`, `Uitkoopkosten_<aanleiding>_<jaar>_Eur_<studiegebied>.tif` en `Sloopkosten_<aanleiding>_<jaar>_Eur_<studiegebied>.tif`, elk met een `_NCW`-tegenhanger, waarbij `<aanleiding>` gelijk is aan `NieuweNatuur` of `WaterbergingVeen`.

> Deze pagina heette eerder Uitkoop en sloopkosten nieuwe natuur en houdt die bestandsnaam, zodat bestaande verwijzingen blijven werken.
