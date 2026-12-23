# RuimteScanner (RSopen)

Deze wiki is het technische naslagwerk van de RuimteScanner. De code van het model is open source en staat op GitHub in de repository [RSopen](https://github.com/ObjectVision/RSopen). De wiki beschrijft de methoden, procedures, aannames en ontwerpkeuzen van het model. De tekst in Deel I is op hoofdlijnen gebaseerd op de systeembeschrijving [Koomen, Rijken en Claassens (2024)](https://research.vu.nl/en/publications/ruimtescanner-20-systeembeschrijving-van-een-exploratief-ruimteli). Het model is actief in ontwikkeling, en deze pagina's worden daardoor constant geupdatet met de nieuwste modelcode en inzichten.

Een deel van de pagina's staat ook in het Engels; begin daarvoor op [[English home page|EN-Home]].

---

## Deel I — Wat is het model?

- [[Introductie]] — Geschiedenis, doel en positionering van de RuimteScanner
- [[Modelstructuur op hoofdlijnen]] — Het drielagenmodel, hybride allocatie, synthese
- [Stroomschema van het model](https://www.geodms.nl/rsopen/stroomschema/) — Een interactieve kaart van alle stappen: wat er wordt ingelezen, wat ermee gebeurt en waar het resultaat weer gebruikt wordt
- [[Toepassinggebied]] — Wat kun je wel en niet met het model?
- [[Waarom GeoDMS]] — Wat het GeoDMS-platform het model oplevert

## Deel II — Hoe werkt het model?

Dit deel beschrijft de werking van het model in detail: van de opbouw van de startsituatie, via de bepaling van beschikbaarheid, geschiktheid en dichtheid, tot de uiteindelijke allocatie en de resultaten.

### Voorbereiding

- [[Tijdsdynamiek]] — Basisjaar, zichtjaren, padafhankelijkheid, sequences en iteraties
- [Startstaat (basisjaar)](Startstaat) — Opbouw vanuit BAG, LISA en overige registraties; dit is fase 1 van de vier
  - [[BAG verwerking|BAG-verwerking]] — Van de landelijke levering naar de standen per cel
    - [[VolledigeBAG]] — De BAG met alle voorkomens van panden en verblijfsobjecten, uit de stores van BAG-Tools
    - [[BAG statussen en voorraad|BAG-statussen-en-voorraad]] — Welke status wanneer meetelt
  - [[BAG nieuwbouw in details]] — Opnemen van recente ontwikkelingen in het eerste zichtjaar

### De fasen twee tot en met vier, vóór allocatie

- [[Beschikbaarheid]] — Restricties, stimuli, zeefanalyse, plancapaciteit en evident benut
  - [[Restricties]]
  - [[Plancapaciteit]]
- [[Geschiktheid]] — Empirische component, ontwerpcomponent en het tredeconcept
  - [[Hedonisch woningprijsmodel]] — De prijsfunctie achter verwervingskosten, nieuwbouwopbrengsten en woningwaarde-indicatoren
  - [[Herontwikkelingskans]] — Welke percelen met woningen in een zichtjaar aan de beurt zijn voor sloop en nieuwbouw
  - [[Tredes]] — De ladder: assen, ladders per sector, en welke assen met de tijd meebewegen
- [[Dichtheid]] — Woningdichtheid, werkdichtheid, energiedichtheid en dichtheidsfactoren

### Allocatie

- [[Allocatie procedure in formules]] — De formele beschrijving van het allocatieproces
  - [[Overflow]] — Wat er gebeurt wanneer regionale claims niet lokaal passen
  - [[Uitwerking wonen]]
  - [[Uitwerking werken]]
  - [[Uitwerking overige sectoren]] — Zon, wind en verblijfsrecreatie
  - [[Uitwerking waterberging|Uitwerking-waterberging]] — De sector die gebieden aanwijst om water vast te houden
  - [[Uitwerking natuur|Uitwerking-natuur]] — Nieuwe natuur uit kaarten die per variant worden opgelegd
  - [[Uitwerking stedelijk groen|Uitwerking-stedelijk-groen]] — Nieuwe parken waar woningen te weinig groen in de buurt hebben, op de tak dgwb-stad
  - [[Uitwerking landbouw|Landbouw methode]]
    - [[Droogteschade en natschade|Droogteschade-en-natschade]]
    - [[Verzilting en zoutschade|Verzilting-en-zoutschade]]

### Resultaten

- [[Landgebruikskaart]] — Dominantiebepaling en aggregatie tot een geïntegreerde kaart
  - [[Stand-administratie landgebruik|Stand-administratie-landgebruik]] — Per cel een type en een jaar van verandering, de basis voor de vegetatieafhankelijke indicatoren
  - [[Klassenindeling landgebruikskaart|Klassenindeling-landgebruikskaart]] — De klassen van de kaart: sectoren naar verharding, natuur naar beheertype, landbouw naar type, en de hoofdklassen van het kaartbeeld
- [[Effectmodules en indicatoren]] — De index van alle indicatoren, van grondgebruik en landbouw tot klimaat, water, bodem en gezondheid

## Deel III — Toepassingen

- [[Scenario's en beleidsvarianten]] — De structuur van scenario's en varianten in het model
- [[Toepassing: NL2120|Toepassing-NL2120]] — Water en bodem sturend, vier varianten, zichtjaren tot 2120
- [[Toepassing: Waterbom Centraal-Holland|Toepassing-Waterbom-Centraal-Holland]] — Vijf manieren om wateroverlast bij een extreme bui over de polders van dijkring 14 te verdelen
- [[Toepassing: Ruimtelijke Verkenningen 2023|Toepassing ‐ Ruimtelijke Verkenningen 2023]]
- [[Proeftoepassing: Ruimtelijke Verkenning Friesland 2024|Proeftoepassing ‐ Ruimtelijke Verkenning Friesland 2024]]
- [[Overige toepassingen]]

## Deel IV — Overig

- [[Installatie tutorial]]
- [[Programmatuur en dataelementen van het model]]
- [[Batchrun draaien|Batchrun-draaien]] — Een productierun en een oplevering draaien met de scripts in `batch`
- [[Productieprofielen]] — Welke indicatordomeinen een projectlijn levert en welke stand de preflight verwacht
- [[Ontkoppelde bestanden|Ontkoppelde-bestanden]] — Welke tussenresultaten als bestand op schijf staan, en hoe de fingerprint bewaakt dat ze nog kloppen
- [[Enginetoets]] — Twee commits van een branch onder hetzelfde profiel doorrekenen en de uitkomst vergelijken: baseline, testprofiel, ketting van groepen commits, rapport
- [[Referenties]]

---

*De RuimteScanner wordt ontwikkeld door Object Vision B.V. in opdracht van PBL Planbureau voor de Leefomgeving, i.s.m. Deltares en de Vrije Universiteit Amsterdam. Deze documentatie wordt gedeeltelijk geautomatiseerd geupdatet door Claude. Het kan fouten bevatten.*
