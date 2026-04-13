# Welkom bij de RSopen wiki

Deze wiki is het technische naslagwerk van RSopen, de open-sourceversie van het RuimteScanner 2.0-model. Het beschrijft de methoden, procedures, aannames en ontwerpkeuzen van het model. De tekst in Deel I is op hoofdlijnen gebaseerd op [RuimteScanner 2.0: Systeembeschrijving van een exploratief ruimtelijk allocatiemodel voor actoren, objecten en grondgebruik](https://research.vu.nl/en/publications/ruimtescanner-20-systeembeschrijving-van-een-exploratief-ruimteli) door Koomen, Rijken en Claassens (2024).

---

## Deel I — Wat is het model?

- [Introductie](Introductie) — Geschiedenis, doel en positionering van RuimteScanner
- [Modelstructuur op hoofdlijnen](Modelstructuur-op-hoofdlijnen) — Het drielagenmodel, hybride allocatie, synthese
- [Toepassinggebied](Toepassinggebied) — Wat kun je wel en niet met het model?

## Deel II — Hoe werkt het model?

Dit deel beschrijft de werking van het model in detail: van de opbouw van de startsituatie, via de bepaling van beschikbaarheid, geschiktheid en dichtheid, tot de uiteindelijke allocatie en de resultaten.

### Voorbereiding

- [Tijdsdynamiek](Tijdsdynamiek) — Basisjaar, zichtjaren, padafhankelijkheid, sequences en iteraties
- [Startstaat (basisjaar)](Startstaat) — Opbouw vanuit BAG, LISA en overige registraties
  - [BAG nieuwbouw in details](BAG-nieuwbouw-in-details) — Opnemen van recente ontwikkelingen in het eerste zichtjaar

### De vier fasen vóór allocatie

- [Beschikbaarheid](Beschikbaarheid) — Restricties, stimuli, zeefanalyse, plancapaciteit en evident benut
  - [Plancapaciteit](Plancapaciteit)
- [Geschiktheid](Geschiktheid) — Empirische component, ontwerpcomponent en het tredeconcept
- [Dichtheid](Dichtheid) — Woningdichtheid, werkdichtheid, energiedichtheid en dichtheidsfactoren

### Allocatie

- [Allocatie procedure in formules](Allocatie-procedure-in-formules) — De formele beschrijving van het allocatieproces
  - [Overflow](overflow) — Wat er gebeurt wanneer regionale claims niet lokaal passen

### Sectoruitwerkingen

- [Uitwerking wonen](Uitwerking-wonen)
- [Uitwerking werken](Uitwerking-werken)
- [Uitwerking overige sectoren](Uitwerking-overige-sectoren) — Zon, wind en verblijfsrecreatie
- [[Uitwerking Landbouw]]

### Resultaten

- [Landgebruikskaart](Landgebruikskaart) — Dominantiebepaling en aggregatie tot een geïntegreerde kaart
- [Effectmodules en indicatoren](Effectmodules-en-indicatoren) — Bereikbaarheid, overstromingsschade, waterberging

## Deel III — Toepassingen

- [Scenario's en beleidsvarianten](Scenario's-en-beleidsvarianten) — De structuur van scenario's en varianten in het model
- [Toepassing: Ruimtelijke Verkenningen 2023](Toepassing-‐-Ruimtelijke-Verkenningen-2023)
- [Proeftoepassing: Ruimtelijke Verkenning Friesland 2024](Proeftoepassing-‐-Ruimtelijke-Verkenning-Friesland-2024)

## Deel IV — Overig

- [[Installatie tutorial]]
- [[Programmatuur en dataelementen van het model]]
- [[Referenties]]

---

*RSopen is ontwikkeld door Object Vision B.V. in opdracht van PBL Planbureau voor de Leefomgeving, i.s.m. Deltares en de Vrije Universiteit Amsterdam.*
