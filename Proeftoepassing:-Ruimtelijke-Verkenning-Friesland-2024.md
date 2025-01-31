Voor [Deltares](https://www.deltares.nl/over-ons) is een afsplitsing van de hoofd branch van RSopen gemaakt voor het studiegebied Friesland, met de focus op landbouwallocatie. De modelcode voor dit project is [hier](https://github.com/ObjectVision/RSopen/releases/tag/oplevering_RVF24) te downloaden.

### Aanleiding
Rijk en regio’s hebben te maken met verschillende maatschappelijke opgaven op het raakvlak van water, bodem en ruimtegebruik. In het landelijke gebied gaat het hier bijvoorbeeld om de kosten van waterbeheer, broeikasgasemissies van dalende veenbodems, soortenrijkdom (natuur) en landbouwproductie (verdienmodellen). Op deze onderling-afhankelijke thema’s is breed geïnformeerd en integraal afgewogen beleid nodig, met oog voor zowel onzekerheden op de lange-termijn (klimaatverandering, veranderende voorkeuren qua natuur en landbouwproductie, etc.) als ruimtelijke verschillen in het hier en nu (bijvoorbeeld bodemtype). Deze opgaven spelen in het bijzonder in veenrijke provincies zoals Friesland. In het project [Laag Nederland 2050](https://www.deltares.nl/expertise/projecten/klimaat-en-waterrobuust-laag-nederland-2050) sloeg de provincie Friesland de handen in een met o.a. het Waterschap, WUR en Deltares, met als doel om deze opgave nader te verkennen. 

### Doel: naar een nieuwe RSOpen versie, inclusief landbouw en natuur
Ruimtelijke modellen kunnen helpen om breed, diep, integraal en ruimtelijk gedifferentieerde visie- en beleidsvorming te ondersteunen. In onderhavig project bouwt Deltares aan een dergelijk model. Dit in samenwerking met o.a. [Object Vision](https://www.objectvision.nl/), het [Ministerie van I&W](https://www.rijksoverheid.nl/ministeries/ministerie-van-infrastructuur-en-waterstaat) en het [Planbureau voor de Leefomgeving](https://www.pbl.nl/). De basis wordt gevormd door het RSOpen model, de open source versie van de RuimteScanner. Dit model werd tot nu toe vooral toegepast door het Planbureau voor de Leefomgeving (PBL), met name in nationale studies, met een focus op vooral stedelijk ruimtegebruik en, meer recent, energie. In dit project wordt het model doorontwikkeld voor regionale toepassingen op het raakvlak van water, bodem en ruimtegebruik. De focus is hierbij op het landelijke gebied. Landbouw en natuur vormen hierbij twee belangrijke nieuwe ruimtegebruiksklassen. De doorontwikkeling wordt getoetst in Friesland, in bovengenoemd Laag Nederland 2050 project.

### Focus: bodem, grondwater, opbrengstenderving en de geschiktheid van plekken voor landbouw
De focus in 2024 qua doorontwikkeling is beperkt tot de landbouw. Bij de definitie van de landbouwklassen wordt aangesloten bij de zogenaamde [Waterwijzer Landbouw](https://waterwijzerlandbouw.wur.nl/). Dit model leidt de potentiële derving van opbrengsten af uit invoer ten aanzien van bodemtype en grondwaterstanden (GxG). Deze derving vormt belangrijke input voor de geschiktheidskaarten die voor deze klassen moeten worden uitgewerkt in de RuimteScanner. Wat betreft landbouw worden deze geschiktheidskaarten verder opgebouwd volgens [Diogo, Koomen & Kuhlman (2015)](https://www.sciencedirect.com/science/article/pii/S0308521X15000797) en [Diogo, Reidsma, Schaap, Andree & Koomen, 2017](https://doi.org/10.1016/j.agsy.2017.06.013). De uiteindelijke geschiktheid van deze klassen wordt hiermee uitgedrukt in termen van de Netto Contante Waarde (of Net Present Value (NPV), en in euro's). 

### De integratie van de nieuwe klassen in het allocatiemechanisme
De nieuwe ruimtegebruiksklassen worden als zogenaamde ‘sectoren’ en, daarbinnen, ‘subsectoren’ (landbouwtypen) aan RSOpen toegevoegd. De ruimtelijke allocatie van landbouw wordt hiermee geïntegreerd met die van de bestaande sectoren in het model: wonen, werken, recreatie, zonne-energie en windenergie. Deltares bepaalt, in overleg met de regio, in welke volgorde de sectoren ruimtelijk worden gealloceerd. Dit is zogenaamde 
(beleids)variant-invoer. De allocatie van de subsectoren binnen de nieuwe sector gebeurt op basis van een discrete allocatieprocedure.

## [[Scenario beschrijving]]

## [[Methode]]

## [[Resultaten|Friesland resultaten]]

## [[Conclusie/discussie]]