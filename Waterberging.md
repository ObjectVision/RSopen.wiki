De waterberging-indicator zet de lokale bergingsopgave bij hevige neerslag af tegen de blauw-groene bergingscapaciteit die in het zichtjaar in bestaand bebouwd gebied is gerealiseerd. De indicator wordt per casus en per zichtjaar berekend. Deze pagina beschrijft de instantie `/Indicatoren/WLO_hoog_BAU/Zichtjaren/Y2120/Waterberging` (scenario WLO_hoog, variant BAU, zichtjaar 2120), maar de rekenwijze geldt voor elke casus/zichtjaar-combinatie.

> Let op: dit is de indicator die de stedelijke bergingsopgave (vraag) en de gerealiseerde retentie (aanbod) boekhoudt. Niet te verwarren met de waterberging-sector, de landgebruiksklasse die per waterschap wordt gealloceerd. Die sector staat beschreven in [[Uitwerking waterberging]].

---

## Plaats in de boom

De indicator hangt onder elke casus en elk zichtjaar:

```
/Indicatoren/<casus>/Zichtjaren/<jaar>/Waterberging
```

De definitie erft van het basisjaar (`container Waterberging := Basisjaar/Waterberging`, `cfg/main/Templates/Indicatoren/Waterberging.dms`) en voegt via `#include<Aanbod.dms>` het zichtjaar-aanbod toe. Alles wordt gerapporteerd op het 500 m-grid (`Grid_ref = '500m'`, `Geography/rdc_500m`) en geaggregeerd per provincie.

## Vraag

De vraag is de bergingsopgave bij een hevige-neerslaggebeurtenis, overgenomen uit het basisjaar (`Basisjaar/Waterberging`):

```
Vraag = WaterdiepteBijHevigeNeerslag · NrMeter2PerCell · BestaandBebouwdGebied
```

- `WaterdiepteBijHevigeNeerslag`: waterdiepte uit `SourceData/Water/WaterdiepteBijHevigeNeerslag_T100`, de 1/100-neerslagsituatie (`Kans_ref = '100'`).
- `BestaandBebouwdGebied`: BBG-masker (`BaseData/Omgeving/BBGSamengesteld`). De opgave telt alleen in bestaand bebouwd gebied.

De vraag wordt per AdminDomain-cel bepaald en daarna naar het 500 m-grid gesommeerd (`PerGrid/Vraag`). Omdat de vraag uit het basisjaar komt, is dit een vaste opgave; alleen het aanbod verandert per zichtjaar.

## Aanbod

Het aanbod is de extra bergingscapaciteit in m3 die door blauw-groene maatregelen in het zichtjaar beschikbaar komt (`Aanbod.dms`). De opmerking in de code, "Is extra tov bestaand aanbod", betekent dat de eventueel al bestaande capaciteit als verbruikt wordt beschouwd: dit aanbod komt daar bovenop. Het wordt opgesplitst naar cellen waar wel of geen stedelijke (her)ontwikkeling heeft plaatsgevonden:

```
Aanbod/Totaal = WaarAllocatieHeeftPlaatsgevonden/Totaal + WaarGeenAllocatieHeeftPlaatsgevonden/Totaal
```

### Waar (her)ontwikkeling heeft plaatsgevonden

Voor cellen waar wonen, werken of verblijfsrecreatie is gealloceerd, geldt per maatregel: oppervlak maal een retentiefractie maal de bergingscapaciteit van de maatregel (`Classifications/WaterretentieK/Bergingscapaciteit`, in m3/m2):

- Groene daken op de nieuwe panden (`FractieGroenDakNieuwbouw`, GroenDak = 0,01 m3/m2).
- Halfverharding op uitgeefbaar en openbaar verhard terrein (`FractieHalfverhardingNieuwbouw…`, Halfverharding = 0,05 m3/m2).
- Wadi's op uitgeefbaar en openbaar gras (`FractieWadiNieuwbouw…`, Wadi = 0,35 m3/m2).

De fracties komen uit `VariantParameters/VariantK` en zijn dus variant-afhankelijk. Voor gealloceerde BAG-nieuwbouw worden de oppervlakken op de werkelijke pandfootprint gebaseerd, anders op de terreinoppervlakte van het ontwikkelpakket (OP).

### Waar geen (her)ontwikkeling heeft plaatsgevonden

Voor de overige cellen:

- Groene daken op de bestaande bebouwing (`FractieGroenDakBestaandeBouwIn2050` maal de GroenDak-bergingscapaciteit).
- Maatregelen op overig terrein op basis van de BGT (`SourceData/Grondgebruik/BGT`), per `WaterretentieK` met benodigde velddata (Halfverharding, Wadi, HolleWeg), maal `FractieWaterretentieCapaciteit` per variant.

Het dakoppervlak van de bestaande bebouwing is de som van de pandfootprint van wonen en werken in het basisjaar. De footprint van verblijfsrecreatie telt daar niet bovenop, ook al bestaat die uit echte panden. Logiespanden vallen via `vbo_gebruiksdoel_plus_ref` onder de Jobs6-subsector Ov_consumentendiensten en zitten daarmee al in de werken-footprint. Wonen plus werken dekt zo de hele BAG-pandfootprint, op de restcategorie overige gebruiksfunctie na.

Het per-cel aanbod wordt naar het 500 m-grid gesommeerd (`PerGrid/Aanbod`).

### Historie

Tot augustus 2026 telde de dakensom in deze tak ook de footprint van verblijfsrecreatie mee, boven op wonen en werken. Logiespanden zaten daardoor twee keer in het dakoppervlak. Landelijk ging het in basisjaar 2023 om 10,8 miljoen m2 op een dakensom van 971 miljoen m2, oftewel 1,11 procent, verspreid over ruim 96.000 cellen van 25 bij 25 meter. Omdat de restvraag per gridcel op nul wordt afgekapt, woog die overschatting lokaal zwaarder dan het landelijke percentage suggereert. De achtergrond staat bij [issue 364](https://github.com/ObjectVision/RSopen/issues/364).

## Restvraag, afname en relatief

Op het 500 m-grid worden vraag en aanbod tegen elkaar weggestreept:

| Attribuut | Formule | Betekenis |
| --- | --- | --- |
| `Restvraag` | Vraag − Aanbod | resterende opgave (kan negatief zijn bij overcapaciteit) |
| `RestvraagPositief` | max(Restvraag, 0) | nog niet ingevulde opgave |
| `Afname` | Vraag − RestvraagPositief | deel van de opgave dat is ingevuld (geklemd op de vraag) |
| `Relatief` | Afname / Vraag | fractie van de opgave die is ingevuld (0..1) |

`Afname` wordt als tif weggeschreven: `Waterberging_Afname_<jaar>_m3_<studyarea>.tif`.

## Per provincie

`PerRegio` aggregeert het 500 m-grid naar provincie (`SourceData/RegioIndelingen/Provincie`, via `poly2grid`): `Vraag`, `RestVraag` en `RestvraagPositief` per provincie.

## Configuratie

- Indicator: `/Indicatoren/<casus>/Zichtjaren/<jaar>/Waterberging` (`cfg/main/Templates/Indicatoren/Waterberging.dms`, met `Aanbod.dms` en `Aanbod/WaarAllocatieHeeftPlaatsgevonden.dms`).
- Vraag-basis: `Basisjaar/Waterberging` (`cfg/main/Indicatoren/Basisjaar.dms`), met `Grid_ref = '500m'` en `Kans_ref = '100'`.
- Maatregelen en bergingscapaciteit: `Classifications/WaterretentieK` (`cfg/main/Classifications.dms`).
- Fracties per variant: `VariantParameters/VariantK` (`FractieGroenDak…`, `FractieHalfverharding…`, `FractieWadi…`, `FractieWaterretentieCapaciteit`).
- Export-tif: `Waterberging_Afname_<jaar>_m3_<studyarea>.tif`; daarnaast wordt `Waterberging_RestvraagPositief` via de export weggeschreven (`cfg/main/Indicatoren/Export.dms`).

Zie ook [[Uitwerking waterberging]] voor de waterberging-sector en [[Verharding]] voor de verhardingsgraad die mede de neerslagafvoer bepaalt.
