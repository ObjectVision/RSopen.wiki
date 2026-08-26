Terug naar [[Effectmodules en indicatoren]]

------

De LandgebruikskaartNL2120 is een tweede landgebruikskaart naast de gewone [[Landgebruikskaart]], gemaakt op verzoek vanuit Deltares in [issue #633](https://github.com/ObjectVision/RSopen/issues/633). Hij staat per casus en per zichtjaar onder `/Indicatoren/<casus>/Zichtjaren/<jaar>/LandgebruikskaartNL2120`, en ook voor het basisjaar.

De kaart verschilt op twee punten van de gewone landgebruikskaart:

- De twaalf landbouwklassen worden één klasse Landbouw. Voor de NL2120-vraagstelling is het gewas niet interessant, en het per zichtjaar wisselende gewasbeeld leidt af van de veranderingen die er wel toe doen.
- De ene natuurklasse wordt uitgesplitst naar de 84 beheertypen van de Index Natuur en Landschap (`INL_Beheertype`), met een restklasse voor natuur waarvan het beheertype niet bekend is.

![Hoe de klassenindeling LU_NL2120 is opgebouwd](landgebruikskaart-nl2120-opbouw.png)

In de NL2120-toepassing levert dat 92 klassen op: de klassen van `LU_ModelType` die niet landbouw en niet natuur zijn, plus de ene landbouwklasse, plus de 84 beheertypen, plus de restklasse.

## Afgeleid, niet opnieuw opgebouwd

De kaart wordt afgeleid uit `Landgebruikskaart/Result_SA` van hetzelfde jaar en niet ernaast opnieuw opgebouwd. Alle dominantielogica, de exogene oplegging en de groepsfilters staan daarmee op één plek, en de twee kaarten kunnen niet uit elkaar lopen. De vertaling per cel is:

```
geen landgebruik  -> null
landbouwklasse    -> Landbouw
natuurklasse      -> het beheertype van die cel, anders Natuur_Onbekend
overige klassen   -> een op een over uit LU_ModelType
```

## Waar het beheertype vandaan komt

Het beheertype per cel komt uit twee bronnen, in deze volgorde:

1. De exogeen opgelegde natuur van de variant (`ExogeenOpleggen/Natuur_BT`). Dat is de natuur die in de variant nieuw wordt aangelegd, inclusief het beheertype waarmee die is aangeleverd. In het basisjaar is die leeg, want daar wordt nog niets opgelegd.
2. Natuur die er al is en die niet exogeen wordt opgelegd, met het beheertype uit de basisjaarkaart (`SourceData/Grondgebruik/Natuur/Basisjaar`). Hier stond eerder de MNP-planpotentieelkaart met een schakelaar ernaast. De basisjaarkaart is dezelfde MNP-kaart, maar alleen daar waar het landgebruik in het basisjaar ook echt natuur is. Cellen die volgens het plan natuur worden maar het nog niet zijn krijgen hier dus geen beheertype meer; die horen bij de oplegging van de variant. Zie [[Uitwerking natuur|Uitwerking-natuur]].

Waar beide leeg zijn, valt de cel in `Natuur_Onbekend`: de kaart zegt dan wel dat er natuur ligt, maar niet welke.

Doorgifte per zichtjaar is niet nodig. De exogene oplegging is voor alle zichtjaren dezelfde kaart, dus wat in een zichtjaar natuur wordt, houdt in latere zichtjaren hetzelfde beheertype.

## Klassenummers liggen vast

De klassenindeling `LU_NL2120` is opgebouwd uit vier bouwstenen in een vaste volgorde: de overige modelklassen, de landbouwklasse, de beheertypen en de restklasse. Wie er een bouwsteen tussenvoegt, verschuift alle klassenummers en daarmee de betekenis van eerder weggeschreven tif-bestanden. De eerste bouwsteen hangt bovendien aan de actieve sectorenset in `ModelParameters/SectorAllocRegio`: ook het aan- of uitzetten van een sector verschuift de nummering. Wie kaarten van verschillende runs naast elkaar legt, moet dus controleren of de sectorenset gelijk was.

## Controlegetallen

Naast de kaart staan vijf parameters om de uitkomst te controleren:

| Parameter | Betekenis |
|---|---|
| `Areaal_Natuur` | Alle natuur in dit jaar volgens de gewone landgebruikskaart |
| `Areaal_Natuur_MetType` | De natuur waarvoor een beheertype bekend is |
| `Areaal_Natuur_Onbekend` | Het verschil tussen die twee, dus de restklasse |
| `Areaal_Landbouw` | De twaalf landbouwklassen samen |
| `AantalBeheertypenInBeeld` | Hoeveel van de 84 beheertypen daadwerkelijk voorkomen |

Loopt `Areaal_Natuur_Onbekend` op, dan is er natuur bijgekomen waarvan het beheertype niet bekend is. `AantalBeheertypenInBeeld` is handig om te zien of de legenda ingekort kan worden.

## Uitvoer

De kaart wordt per casus en zichtjaar weggeschreven als GeoTIFF:

```
%LocalDataProjDir%/Indicatoren/<casus>/LandgebruikNL2120/<jaar>_<studiegebied>.tif
```

Alleen wegschrijven, zonder lees-terug-schakelaar. Deze kaart is een afgeleide van de gewone landgebruikskaart en wordt dus altijd opnieuw uitgerekend; er komt geen ontkoppeld bestand bij dat een fingerprint zou moeten bijhouden.
