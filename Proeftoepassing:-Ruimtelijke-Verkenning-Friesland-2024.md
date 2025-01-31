Voor [Deltares](https://www.deltares.nl/over-ons) is een afsplitsing van de hoofd branch van RSopen gemaakt voor het studiegebied Friesland waar de focus op landbouw allocatie ligt. Nog steeds zullen er stedelijke claims moeten worden vervuld, maar additioneel zal er ook landbouw worden gealloceerd.

De model code voor dit project is [hier](https://github.com/ObjectVision/RSopen/releases/tag/oplevering_RVF24) te downloaden.

### Aanleiding
Rijk en regio’s hebben te maken met verschillende maatschappelijke opgaven op het raakvlak van water, bodem en ruimtegebruik. In het landelijke gebied gaat het hier bijvoorbeeld om de kosten van waterbeheer, broeikasgasemissies van dalende veenbodems, soortenrijkdom (natuur) en landbouwproductie. Op deze onderling-afhankelijke thema’s is breed geïnformeerd en integraal afgewogen beleid nodig, met oog voor zowel onzekerheden op de lange-termijn (klimaatverandering, veranderende voorkeuren qua natuur en landbouwproductie, etc.) als ruimtelijke verschillen in het hier en nu (bijvoorbeeld bodemtype).

### Doel: naar een nieuwe RSOpen versie, inclusief landbouw en natuur
Ruimtelijke modellen kunnen helpen dit soort beleidsvorming te ondersteunen. In onderhavig project bouwt Deltares aan een dergelijk model. De basis wordt gevormd door RSOpen, de open source versie van de RuimteScanner. Dit model werd tot nu toe vooral toegepast door het Planbureau voor de Leefomgeving (PBL), met name in nationale studies, met een focus op vooral stedelijk ruimtegebruik en, meer recent, energie. In dit project wordt het model doorontwikkeld voor regionale toepassingen op het raakvlak van water, bodem en ruimtegebruik. De focus is hierbij op het landelijke gebied. Landbouw en natuur vormen hierbij twee belangrijke nieuwe ruimtegebruiksklassen.

### Focus: bodem, grondwater, opbrengstenderving en de geschiktheid van plekken voor landbouw en natuur
Bij de definitie van de landbouw- en natuurklassen wordt waar nodig/mogelijk aangesloten bij de zogenaamde [Waterwijzer Landbouw](https://waterwijzerlandbouw.wur.nl/) en [Waterwijzer Natuur](https://www.kwrwater.nl/tools-producten/waterwijzer-natuur/). Deze modellen leiden de potentiële derving van opbrengsten respectievelijk natuurdoelbereik af uit invoer ten aanzien van bodemtype en grondwaterstanden (GxG). Deze derving vormt belangrijke input voor de geschiktheidskaarten die voor deze klassen moeten worden uitgewerkt in de RuimteScanner. Wat betreft landbouw worden deze geschiktheidskaarten verder opgebouwd volgens [Diogo, Koomen & Kuhlman (2015)](https://www.sciencedirect.com/science/article/pii/S0308521X15000797) en [Diogo, Reidsma, Schaap, Andree & Koomen, 2017](https://doi.org/10.1016/j.agsy.2017.06.013). De uiteindelijke geschiktheid van deze klassen wordt hiermee uitgedrukt in termen van de Netto Contante Waarde (of Net Present Value (NPV), en in euro's). 

### De integratie van de nieuwe klassen in het allocatiemechanisme
De nieuwe ruimtegebruiksklassen worden als zogenaamde ‘sectoren’ en, daarbinnen, ‘subsectoren’ (landbouwtypen) aan RSOpen toegevoegd. De ruimtelijke allocatie van landbouw wordt hiermee geïntegreerd met die van de bestaande sectoren in het model: wonen, werken, recreatie, zonne-energie en windenergie. Deltares bepaalt, in overleg met de regio, in welke volgorde de sectoren ruimtelijk worden gealloceerd. Dit is zogenaamde 
(beleids)variant-invoer. De allocatie van de subsectoren binnen de nieuwe sector gebeurt op basis van een discrete allocatieprocedure.

## [[Scenario beschrijving]]

## [[Methode]]

## [[Resultaten|Friesland resultaten]]

## Conclusie/discussie

- Work-in-progress
- Vervolgvragen
- Verbeterpunten
  - parameter waarden 
  - transitiekosten
  - 