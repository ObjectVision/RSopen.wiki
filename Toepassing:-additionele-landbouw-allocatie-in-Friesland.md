Voor [[Deltares]] is een afsplitsing van de hoofd branch van RSopen gemaakt voor het studiegebied Friesland waar de focus op landbouw allocatie ligt. Nog steeds zullen er stedelijke claims moeten worden vervuld, maar additioneel zal er ook landbouw worden gealloceerd.

## Achtergrond
Rijk en regio’s hebben te maken met verschillende maatschappelijke opgaven op het raakvlak van water, bodem en ruimtegebruik. In het landelijke gebied gaat het hier bijvoorbeeld om de kosten van waterbeheer, broeikasgasemissies van dalende veenbodems, soortenrijkdom (natuur) en landbouwproductie. Op deze onderling-afhankelijke thema’s is breed geïnformeerd en integraal afgewogen beleid nodig, met oog voor zowel onzekerheden op de lange-termijn (klimaatverandering, veranderende voorkeuren qua natuur en landbouwproductie etc.) als ruimtelijke verschillen in het hier en nu (bijvoorbeeld bodemtype ).

### Naar een nieuwe RSOpen versie, inclusief landbouw en natuur
Ruimtelijke modellen kunnen helpen dit soort beleidsvorming te ondersteunen. In onderhavig project bouwt Deltares aan een dergelijk model. De basis wordt gevormd door RSOpen, de open source versie van RuimteScanner. Dit model werd tot nu toe vooral toegepast door het PBL, met name in nationale studies, met een focus op vooral stedelijk ruimtegebruik en, meer recent, energie. In dit project wordt het model doorontwikkeld voor regionale toepassingen op het raakvlak van water, bodem en ruimtegebruik. De focus is hierbij op het landelijke gebied. Landbouw en natuur vormen hierbij twee belangrijke nieuwe ruimtegebruiksklassen.

### Bodem, grondwater, opbrengstenderving en de geschiktheid van plekken voor landbouw en natuur
Bij de definitie van de landbouw- en natuurklassen wordt waar nodig/mogelijk aangesloten bij de zgn. [[Waterwijzer Landbouw]] en [[Waterwijzer Natuur]]. Deze modellen leiden de potentiële derving van opbrengsten respectievelijk natuurdoelbereik af uit invoer ten aanzien van bodemtype en grondwaterstanden (GxG). Deze derving vormt belangrijke input voor de geschiktheidskaarten die voor deze klassen moeten worden uitgewerkt in de RuimteScanner. Wat betreft landbouw worden deze geschiktheidskaarten verder opgebouwd volgens Diogo e.a. 2015 en 2017. De uiteindelijke geschiktheid van deze klassen wordt hiermee uitgedrukt in termen van NPV (EUR). 

### De integratie van de nieuwe klassen in het allocatiemechanisme
De twee nieuwe ruimtegebruiksklassen worden als zogenaamde ‘sectoren’ en, daarbinnen, ‘subsectoren’ (gewastypen, natuurdoeltypen) aan RSOpen toegevoegd. De ruimtelijke allocatie van landbouw- en natuur wordt hiermee geïntegreerd met die van de bestaande sectoren in het model: wonen, werken, recreatie, zonne-energie en windenergie. Deltares bepaalt, in overleg met de regio, in welke volgorde de sectoren ruimtelijk worden gealloceerd. Dit is zogenaamde 
(beleids)variant-invoer. De allocatie van de subsectoren binnen de twee nieuwe sectoren gebeurt op basis van de bestaande iteratieve allocatieprocedure.

## Klassen

Landbouw klassen:

- Rietteelt
- Akkerbouw
- Cranberry
- Boomgaard
- Moerasbomen
- Rijst
- Yacon
- grondgebonden vee (extensief)
- grondgebonden vee
- grondgebonden vee (intensief)

Landbouw gewassen:

|Naam|LandbouwK|Yield reduction bron|Aantasting door verzilting|
| - | - | - | - |
|Riet|rietteelt|Exotisch|True|
|Lisdodde|rietteelt|Exotisch|True|
|Consumptieaardappelen|akkerbouw|WWL|True|
|Zetmeelaardappelen|akkerbouw|WWL|True|
|Suikerbieten|akkerbouw|WWL|False|
|Wintertarwe|akkerbouw|WWL|False|
|Zaaiuien|akkerbouw|WWL|True|
|Rijst|Rijst|Exotisch|False|
|Yacon|Yacon|Exotisch|False|
|Cranberry|Cranberry|Exotisch|False|
|Appelbomen|boomgaard|WWL|True|
|Moerasbomen|moerasbomen|Exotisch|False|
|Gras_maai|gg_vee|WWL|False|
|Gras_beweiden|gg_vee|WWL|False|
|Snijmais|gg_vee|WWL|True|

- Gewaskeuzen
- Modeltypen
- Link gewasssen naar modeltypen
- Suitability per gewas
- NPV