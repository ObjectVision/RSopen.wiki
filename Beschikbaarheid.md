Voordat locaties in aanmerking komen voor allocatie, worden ze getoetst op beschikbaarheid. Een locatie is beschikbaar als ze niet restrictief is voor de betreffende sector en subsector. De beschikbaarheidsbepaling (in het model aangeduid als de zeefanalyse) integreert informatie uit restricties, stimuli, plancapaciteit, evident benut en een aantal sectorspecifieke voorwaarden. Deze pagina beschrijft de opbouw en werking van deze zeef.

## De zeefanalyse

De zeef beoordeelt per gridcel of deze beschikbaar is voor een gegeven combinatie van sector, subsector en zichtjaar. Het resultaat is een binaire kaart (beschikbaar/restrictief) per subsector die als filter dient voor de allocatieprocedure: alleen beschikbare cellen komen in aanmerking.

De zeef opereert in twee stappen: eerst in het basisjaar op AdminDomain-niveau (25 m), daarna per zichtjaar. De zichtjaarzeef toetst een deel van de restricties op AllocDomain-niveau (100 m) en legt de uitkomst daarvan terug op de 25 meter-cellen van het compacted domain, waar de allocatie sinds [issue #508](https://github.com/ObjectVision/RSopen/issues/508) draait. Dit onderscheid is van belang omdat sommige restricties tijdsafhankelijk zijn.

### Basisjaarzeef

De basisjaarzeef (`Zeef_Basisjaar_T`) bepaalt welke cellen in principe beschikbaar zijn op basis van hun huidige staat. Cellen die in het basisjaar al volledig zijn benut door de betreffende sector worden als "evident benut" gemarkeerd en niet opnieuw gealloceerd (tenzij ze worden verdrongen).

### Zichtjaarzeef

De zichtjaarzeef (`Zeef_T`) bouwt voort op de basisjaarzeef en voegt dynamische restricties toe. Een cel is restrictief als aan ten minste één van de volgende voorwaarden is voldaan:

1. Restrictief buiten plancapaciteit: de cel ligt buiten de plancapaciteit én voldoet aan een of meer restrictiecriteria.
2. Restrictief ook binnen plancapaciteit: de cel voldoet aan restricties die ook gelden binnen de plancapaciteit.
3. Restrictief in het basisjaar: de cel was al restrictief in de basisjaarzeef.
4. Te hoog bouwjaar: het bestaande pand op de locatie is te jong om te slopen (zie Sloopbescherming hieronder).

Het onderscheid tussen punt 1 en 2 is cruciaal: sommige restricties gelden overal, andere alleen buiten de plancapaciteit. Locaties mét plancapaciteit worden daardoor minder snel restrictief verklaard, wat de beleidsintentie weerspiegelt dat geplande ontwikkellocaties beschermd zijn tegen bepaalde restricties. Sinds augustus 2026 respecteert ook de zichtjaarzeef de schakelaars `HardePlannenGeldigInZeef` en `ZachtePlannenGeldigInZeef` (voorheen alleen de basisjaarzeef), en vervalt de plan-vrijstelling in zichtjaren na `ModelParameters/PlancapaciteitGeldigTotEnMet` (standaard 2050), omdat plannen een beperkte looptijd hebben.

## Restricties

Restricties zijn ruimtelijke beperkingen die locaties uitsluiten voor bepaalde sectoren. Ze worden als boolean rasterkaarten (25×25 m) aangeleverd door een apart GeoDMS-project dat beleidsbronnen van EU-, rijks- en provinciaal niveau vertaalt naar het modelgrid. Zie [Restrictie-generatie](Restrictie-generatie) voor een volledig overzicht van de brondata, de classificatiemethode en de geëxporteerde kaartlagen.

Per sector bestaan vier hardheidscategorieën (ZeerHard, Hard, Middel, Zacht) die de juridische of beleidsmatige bindendheid weerspiegelen. De parameter `RestrictiesVariant_<sector>` in `VariantK.dms` selecteert welke combinatie van hardheidsniveaus in een bepaalde beleidsvariant actief is. Bijvoorbeeld `ZeerHardHardMiddel` activeert de eerste drie niveaus. De beschikbare opties moeten overeenkomen met de containernamen in het restrictiesbestand (aangestuurd via `Restricties_filedate` in `ModelParameters.dms`).

### Sector-specifieke restricties

Naast de generieke restricties per hardheidsniveau zijn er sector-specifieke booleans in `VariantK.dms` die aanvullende restricties activeren:

| Parameter | Sector | Omschrijving |
| --- | --- | --- |
| `NietBouwenInNatura2000Buffer` | Wonen/Werken | Bufferzone rond Natura 2000 |
| `NietBouwenVerVanOV` | Wonen/Werken | Locaties ver van OV |
| `NietBouwenOpZeehaven` | Wonen/Werken | Zeehavengebieden |
| `NietBouwenWaarSlap` | Wonen/Werken | Slappe gronden |
| `NietBouwenWaarNat` | Wonen/Werken | Natte gronden |
| `NietBouwenWaarZettingsgevoelig` | Wonen/Werken | Zettingsgevoelige gronden |
| `NietBouwenInMooiLandschap` | Wonen/Werken | Mooi landschap |
| `NietBouwenInZeerMooiLandschap*` | Wonen/Werken/Recreatie | Zeer mooi landschap |
| `NietBouwenInNatuurorganisaties` | Wonen/Werken | Terreinen natuurorganisaties |
| `RestrictiesOokGeldigBinnenHardePlancapaciteit` | Wonen/Werken | Restricties ook binnen harde plannen |
| `MaatregelKanAangepastBouwenZijn` | Wonen/Werken | Aangepast bouwen als maatregel |

Deze parameters zijn per variant in te stellen; welke aanstaan hoort bij de toepassing. In [[Toepassing NL2120|Toepassing-NL2120]] staan de meeste op FALSE en zit het verschil tussen de varianten vooral in het bouwregime hieronder en in de selectie van evident benut.

### Bouwregime en bouwwijze

Sinds [issue #614](https://github.com/ObjectVision/RSopen/issues/614) zijn twee dingen uit elkaar getrokken die eerder allebei maatregelen heetten.

Het bouwregime is een eigenschap van de plek. Het zegt wat daar mag: `Bouwen`, `BouwenMetMaatregelen` of `NietBouwen` (`Classifications/Modellering/BouwregimeK`).

De bouwwijze is een eigenschap van het ontwikkelpakket. Die zegt hoe er gebouwd wordt: `GeenMaatregelen`, `GebouwMaatregelen`, `Opgehoogd`, `OpPalen` of `Drijvend` (`Classifications/Modellering/BouwwijzeK`). Elke bouwwijze heeft een maximale overstromingsdiepte waarbij hij nog werkt (0,2 tot 5,5 meter), een vlag of hij op bodemdaling anticipeert en een vlag of hij drijft.

![Bouwregime tegen bouwwijze](bouwregime-bouwwijze.png)

De zeef koppelt de twee. In een gebied met regime `NietBouwen` valt elk ontwikkelpakket af. In een gebied met regime `BouwenMetMaatregelen` valt een pakket af als zijn bouwwijze niet aan de eis van dat gebied voldoet, en die eis verschilt per aanleiding: de overstromingszones toetsen op de maximale overstromingsdiepte, het toekomstbeeld veen op bodemdalingbestendigheid, en wonen op water op drijvend bouwen.

Er zijn twee aanleidingen voor een regime, die los van elkaar staan:

1. De overstromingsgevaarzonering. Per zone (0 tot en met 5, oplopend gevaar) kiest de variant een regime met `GevaarRegimeZone0` tot en met `GevaarRegimeZone5` in `VariantK.dms`.
2. De landschapstoekomstbeelden, die hele gebieden op slot zetten.

Beide zijn variantinstellingen en dus projectspecifiek. In [[Toepassing NL2120|Toepassing-NL2120]] staat in de BAU-varianten overal `Bouwen` en in de NbS-varianten vanaf zone 2 `BouwenMetMaatregelen`, en zijn de toekomstbeelden voor veen, kust en zand alleen in NbSGenuanceerd gevuld.

Of er ook wordt gesloopt, hangt aan de aanleiding en niet aan het regime. Bij veen en kust verdwijnt de bestaande bebouwing, bij zand (beekdalen en droogdalen) blijft die staan en komt er alleen geen nieuwbouw meer bij. Het leegmaken zelf gebeurt niet in de zeef maar via de exogene oplegging: die cellen worden in het eerste zichtjaar geleegd en daarna door de zeef leeggehouden. Doordat de claim een voorraaddoel per allocregio is, komt de gesloopte voorraad vanzelf als restclaim terug en wordt hij elders in de regio herbouwd.

## Stimuli

Stimuli werken als het omgekeerde van restricties: ze markeren locaties die extra geschikt zijn voor bepaalde functies. Net als restricties worden ze in het [restrictie-generatieproces](Restrictie-generatie#stimuli) opgebouwd uit beleidsbronnen en ingedeeld naar hardheid (Hard, Middel, Zacht), en per variant geselecteerd via `StimuliVariant_<sector>`.

Stimuli beïnvloeden niet de beschikbaarheid (de zeef) maar de geschiktheid. Ze worden meegenomen in de [geschiktheidsbepaling](Geschiktheid) als onderdeel van de ontwerpcomponent (tredes).

## Plancapaciteit

Plancapaciteit geeft aan waar concrete bouwplannen bestaan. Het model onderscheidt harde plannen (onherroepelijk bestemmingsplan, verleende vergunning) en zachte plannen (nog in procedure, intentie). De plancapaciteit wordt extern aangeleverd en per zichtjaar toegepast.

Plancapaciteit speelt een bijzondere rol in de zeef: locaties mét plancapaciteit worden beschermd tegen een deel van de restricties. De parameters `HardePlannenGeldigInZeef` en `ZachtePlannenGeldigInZeef` bepalen of harde en/of zachte plannen deze bescherming bieden.

De parameter `RestrictiesOokGeldigBinnenHardePlancapaciteit` (standaard: FALSE) kan deze bescherming opheffen, waardoor restricties ook binnen de harde plancapaciteit gelden.

Zie [Plancapaciteit](Plancapaciteit) voor meer details.

## Werken-specifieke toetsen

Voor de sector werken kent de zeef drie extra toetsen:

1. Volle bedrijventerreinen: een IBIS-werklocatie telt als vol wanneer de provinciale registratie dat zegt of wanneer de uitgegeven fractie boven `BedrijfsterreinUitgegevenFractieAlsVolBeschouwen` (0,8) ligt. Volle terreinen zijn voor alle zes werksubsectoren uitgesloten, ook binnen harde plancapaciteit. Dit is een bewuste hack: zonder deze toets zou elk stukje terrein zonder pandvoetafdruk worden volgebouwd. De vol-status is een momentopname van het IBIS-jaar (`IBIS_Year`, alleen 2023 en 2024 werken) en verandert niet gedurende de run.
2. Minimale dichtheidstoename (`MinimumDichtheidToenameWerken`): de cel moet genoeg extra banen kunnen herbergen.
3. Minimale subsector-share (`MinimumSubsectorShare`): de subsector moet in de omgeving al een minimaal aandeel hebben.

## Milieuzonering

De milieuzonering weert gevoelige functies rond (nieuwe) bedrijvigheid en is in augustus 2026 herzien. De bufferafstanden per milieucategorie volgen de grootste VNG-richtafstand per hoofdcategorie (`ModelParameters/Wonen/MilieuCat`: categorie 2 = 30 m, 3 = 100 m, 4 = 300 m, 5 = 1000 m, 6 = 1500 m; bron VNG, Bedrijven en milieuzonering, editie 2009). Er zijn twee mechanismen:

1. Rond bestaande IBIS-terreinen (basisjaarzeef): wonen is restrictief binnen de buffer van terreinen met categorie 2 en hoger; milieugevoelige werkfuncties (diensten, detailhandel) en verblijfsrecreatie alleen binnen de buffer van zware terreinen met categorie 4 en hoger. Voorheen blokkeerde elke werklocatie, ook categorie 1 en zorg- of retaillocaties, wonen op het terrein zelf; dat was alleen als rem op hoge categorieën bedoeld.
2. Rond nieuw gealloceerd vervuilend werk (nijverheid en logistiek, dynamisch tijdens de allocatie): binnen de bufferafstand (`MilieuCatDist_restrictief_anderesectoren_*`: nijverheid categorie 4, dus 300 m; logistiek categorie 3, dus 100 m) mogen geen gevoelige functies landen. Waterberging is hiervan uitgezonderd, want dat is geen milieugevoelige functie. De toets werkt sinds augustus 2026 ook andersom: nieuwe nijverheid en logistiek houden zelf dezelfde afstand tot bestaand en eerder gealloceerd wonen, zodat de zonering niet meer afhangt van de volgorde waarin wonen en werken alloceren.

## Evident benut

"Evident benut" markeert locaties die in het basisjaar al in gebruik zijn door een bepaalde sector en daarom niet opnieuw hoeven te worden gealloceerd. Dit is een classificatie van bestaand landgebruik die per sector en per variant kan worden ingesteld via `EvidentBenutVariant_<sector>` in `VariantK.dms`.

Welke set een variant gebruikt, is een variantinstelling; zie [[Toepassing NL2120|Toepassing-NL2120]] voor de invulling daar. De sets zelf zijn sinds pbl-nl/model-RSopen#20 per BGT-klassenset gedeeld in plaats van per variant gedefinieerd.

Evident benut is gedefinieerd in `VariantParameters/EvidentBenut.dms` en wordt opgebouwd uit selecties van BBG- en BGT-klassen.

## MinimalLandAvailability

De parameter `MinimalLandAvailability` (standaard 0.40 ha voor stedelijke functies) stelt een drempel aan de minimale beschikbare ruimte in een cel. Cellen met minder beschikbare ruimte dan deze drempel worden restrictief verklaard. Dit mechanisme wordt geëvalueerd als onderdeel van de zeef in `Zeef_T`:

```
GeeftOnvoldoendeRuimte := PotentieleRuimte < MinimalLandAvailability
```

De potentiële ruimte wordt berekend als het totaal van beschikbare AdminDomain-cellen (25m) binnen de AllocDomain-cel (100m), vermenigvuldigd met het celoppervlak.

Voor landbouw geldt een afzonderlijke drempel (`MinimalLandAvailability_Landbouw`, standaard 0.60 ha).

Zie [Dichtheid](Dichtheid) voor de relatie met dichtheidsparameters.

## Sloopbescherming

De zeef bevat een sloopbescherming op basis van de leeftijd van bestaande panden. Twee parameters regelen dit:

* `GeenSlooptotLeeftijd_BinnenHardePlancapaciteit` (vast, in `ModelParameters/Wonen`, 25 jaar): minimale pandleeftijd waarbinnen sloop nergens is toegestaan, ook niet binnen harde plancapaciteit.
* `GeenSlooptotLeeftijd_BuitenHardePlancapaciteit` (in `VariantK.dms`, standaard 30–55 jaar): strengere drempel die alleen buiten harde plancapaciteit geldt.

De strenge drempel is sinds augustus 2026 gemaskeerd op harde plancapaciteit; daarvoor gold hij feitelijk overal en bestond de soepelere regel binnen harde plannen niet. Cellen zonder panden hebben geen pandleeftijd en vallen bij beide toetsen buiten de bescherming.

Daarnaast geldt een energielabelondergrens (`GeenSloopvanafELabel`): woningen met een hoger energielabel dan de drempel mogen niet worden gesloopt.

## Overzicht: van basisjaarzeef naar allocatie

De volledige keten van beschikbaarheidsbepaling is als volgt:

```
Inputdata (restricties, stimuli, plancapaciteit, BAG, BBG/BGT)
    │           │
    │           └─→ Restricties en stimuli opgebouwd via apart project (zie Restrictie-generatie)
    │
    ├─→ Basisjaarzeef (per sector × subsector, op AdminDomain 25m)
    │     Bepaalt: evident benut, IsRestrictief in basisjaar
    │
    └─→ Zichtjaarzeef (per sector × subsector × zichtjaar, op AllocDomain 100m)
          Combineert:
          ├── Basisjaarzeef resultaat
          ├── Restricties buiten plancapaciteit
          ├── Restricties ook binnen plancapaciteit
          ├── MinimalLandAvailability
          ├── MinimumDichtheidToename
          ├── MinimumSubsectorShare en volle IBIS-terreinen (alleen werken)
          ├── Milieuzonering (bestaande terreinen en nieuw vervuilend werk)
          └── Sloopbescherming (pandleeftijd, energielabel)
          │
          Resultaat: IsBeschikbaar (ja/nee per cel)
                │
                └─→ Allocatie (alleen beschikbare cellen)
```

