Deze indicator geeft de verhardingsgraad per cel: de fractie van het celoppervlak die verhard is (gebouwen + bestrating/overig verhard), tussen 0 en 1. De verharding bepaalt mede hoeveel hemelwater niet kan infiltreren en is daarmee een belangrijke invoer voor o.a. [[waterberging in bebouwd gebied|Waterberging-in-bebouwd-gebied]] en hittestress.

## Rekenwijze per sector

De verharding wordt bepaald op het 25 m-grid en verschilt per sector waar (her)ontwikkeling heeft plaatsgevonden.

### Wonen

Twee gevallen, afhankelijk van of de woningen via een ontwikkelpakket (OP) zijn gealloceerd of als waargenomen BAG-/bestaande voorraad in de cel staan:

- Gealloceerde nieuwbouw (OP bekend): verharding = gebouwvoetafdruk + verhard buitenterrein van het ontwikkelpakket:
  ```
  Verhard_NB = OP_Buurt/Terreinoppervlakte/Totaal/GebouwVoetafdrukPlusVerhard[OP_rel] · NrHaPerCell
  ```
- BAG-nieuwbouw / bestaande voorraad (geen OP-typologie): verharding op basis van de werkelijke pandfootprint plus een default-verhardingsfractie van de rest van de cel:
  ```
  Verhard = pandfootprint + (celoppervlak − pandfootprint) · FractieVerhard
  ```

De default-verhardingsfractie is `min(ModelParameters/Wonen/DefaultVerharding · VariantParameters/VariantK/VerhardingTovDefault, 1)`.

> Het onderscheid tussen beide gevallen loopt via de vlag `IsBAGnieuwbouwWonen` (los van `OP_rel`), zodat BAG-nieuwbouwcellen hun op de werkelijke footprint gebaseerde verharding houden, ook nu die cellen sinds [issue #550](https://github.com/ObjectVision/RSopen/issues/550) wel een (gematchte) `OP_rel` hebben. Zie [[BAG nieuwbouw in details]].

### Werken en verblijfsrecreatie

Voor deze sectoren wordt de pandfootprint aangevuld met een sectorspecifieke verhardingsfractie van het resterende terrein:

```
Verhard = pandfootprint_sector + (celoppervlak − pandfootprint_sector) · FractieVerhard_sector
```

begrensd op het celoppervlak. De fracties komen uit `VariantParameters/FractiesGroenIn{Werken,Verblijfsrecreatie}`. Naast de per-cel verharding worden nationale en regionale (provincie) gemiddelden berekend.

### Niet-(her)ontwikkelde cellen

Waar in het zichtjaar geen wonen, werken of verblijfsrecreatie is gealloceerd, volgt de verharding uit het landgebruik. Per `LU_ModelType` is in het basisjaar een gemiddelde verhardingsgraad per NVM-regio bepaald (`Mean_PerRegion_Basisjaar`), en een cel die van landgebruik verandert krijgt het gemiddelde dat bij haar nieuwe type hoort (`Verharding_PerModelType`). Een cel die niet verandert houdt haar eigen basisjaarverharding.

Twee regels sturen dat bij. Alleen landgebruikstypen met de vlag `IsVerhard` mogen langs deze weg een verhardingsgraad krijgen; voor de overige typen is de toegestane waarde nul. En de uitkomst wordt genomen als het maximum van die toegestane waarde en de basisjaarverharding van de cel zelf. Samen betekent dat: langs deze route kan de verharding van een cel wel omhoog maar niet omlaag. Verandert een bebouwde cel in natuur of water zonder dat er een andere sector wordt gealloceerd, dan blijft de verharding van het basisjaar staan. Wie de verhardingsafname van uitkoop en sloop wil zien, moet daar rekening mee houden.

## Samenstelling van het eindresultaat

Per cel wordt het eerste passende geval gekozen:

```
Result = switch(
    Wonen gealloceerd              -> Wonen/Verharding,
    Werken gealloceerd             -> Werken/Verharding,
    Verblijfsrecreatie gealloceerd -> Verblijfsrecreatie/Verharding,
    anders                         -> verharding op basis van landgebruik(sverandering)
)
```

De uitkomst is een fractie (0-1) per cel en wordt als tif weggeschreven (`Verharding_<jaar>_fractie_<studyarea>.tif`).

## Aannames en beperkingen

- Default- vs OP-verharding: gealloceerde nieuwbouw gebruikt de stedenbouwkundige verharding van het ontwikkelpakket; bestaande/BAG-voorraad gebruikt de werkelijke pandfootprint plus een grove default-fractie.
- Variant-afhankelijk: de default-verhardingsfractie schaalt met `VerhardingTovDefault` per variant (bv. klimaatadaptieve varianten met minder verharding).
- Halfverharding/wadi's (blauwe/groene maatregelen) zitten niet in deze fractie zelf; die worden in de [[indicator waterberging in bebouwd gebied|Waterberging-in-bebouwd-gebied]] verrekend.
- Landgebruiksgemiddelden voor onbebouwde en onveranderde cellen zijn basisjaargemiddelden per NVM-regio per landgebruikstype. De provinciegemiddelden die de indicator daarnaast levert, horen bij werken en verblijfsrecreatie en spelen in deze route geen rol.
- Langs de landgebruiksroute kan de verharding niet dalen; zie de paragraaf Niet-(her)ontwikkelde cellen.

## Configuratie

- Indicator: `/Indicatoren/<casus>/Zichtjaren/<jaar>/Verharding` (`cfg/main/Templates/Indicatoren/Verharding.dms`).
- Parameters: `ModelParameters/Wonen/DefaultVerharding`, `VariantParameters/VariantK/VerhardingTovDefault`, `VariantParameters/FractiesGroenIn{Werken,Verblijfsrecreatie}`.
- Export-tif: `Verharding_<jaar>_fractie_<studyarea>.tif`.
