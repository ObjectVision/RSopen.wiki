This is an English translation of the Dutch page [[Home]], which is leading. Translated on 8 November 2026 from wiki commit 428045e.

# RuimteScanner (RSopen)

This wiki is the technical reference of the RuimteScanner. The code of the model is open source and is on GitHub in the repository [RSopen](https://github.com/ObjectVision/RSopen). The wiki describes the methods, procedures, assumptions and design choices of the model. The text in Part I is broadly based on the system description [Koomen, Rijken and Claassens (2024)](https://research.vu.nl/en/publications/ruimtescanner-20-systeembeschrijving-van-een-exploratief-ruimteli). The model is under active development, and these pages are therefore updated continuously with the latest model code and insights.

Ten pages have an English translation. The other pages are in Dutch; links to them carry "(in Dutch)". The Dutch pages are leading. The glossary at the bottom of this page gives the English terms used for the Dutch model concepts.

---

## Part I: What is the model?

- [[Introduction|EN-Introduction]]: history, purpose and positioning of the RuimteScanner
- [[Model structure overview|EN-Model-structure-overview]]: the three-layer model, hybrid allocation, synthesis
- [Flow chart of the model](https://www.geodms.nl/rsopen/stroomschema/) (in Dutch): an interactive map of all steps, from what is read to where a result is used again
- [[Scope of application|EN-Scope-of-application]]: what you can and cannot do with the model
- [[Why GeoDMS|Waarom-GeoDMS]] (in Dutch): what the GeoDMS platform brings to the model

## Part II: How does the model work?

This part describes the workings of the model in detail: from building the initial situation, through determining availability, suitability and density, to the final allocation and the results.

### Preparation

- [[Time dynamics|EN-Time-dynamics]]: base year, projection years, path dependence, sequences and iterations
- [[Initial state (base year)|Startstaat]] (in Dutch): built from the BAG, LISA and other registers; this is phase 1 of the four
  - [[BAG processing|BAG-verwerking]] (in Dutch): from the national delivery to the states per cell
    - [[VolledigeBAG]] (in Dutch): the BAG with all occurrences of buildings and addressable objects, from the stores of BAG-Tools
    - [[BAG statuses and stock|BAG-statussen-en-voorraad]] (in Dutch): which status counts when
  - [[BAG new construction in detail|BAG-nieuwbouw-in-details]] (in Dutch): including recent developments in the first projection year

### Phases two to four, before allocation

- [[Availability|EN-Availability]]: restrictions, stimuli, sieve analysis, planning capacity and evidently in use
  - [[Restrictions|Restricties]] (in Dutch)
  - [[Planning capacity|Plancapaciteit]] (in Dutch)
- [[Suitability|EN-Suitability]]: empirical component, design component and the rung concept
  - [[Hedonic house price model|Hedonisch-woningprijsmodel]] (in Dutch): the price function behind acquisition costs, revenues from new construction and dwelling value indicators
  - [[Redevelopment probability|Herontwikkelingskans]] (in Dutch): which parcels with dwellings are due for demolition and new construction in a projection year
  - [[Rungs|Tredes]] (in Dutch): the ladder: axes, ladders per sector, and which axes move with time
- [[Density|EN-Density]]: dwelling density, job density, energy density and density factors

### Allocation

- [[Allocation procedure in formulas|Allocatie-procedure-in-formules]] (in Dutch): the formal description of the allocation process
  - [[Overflow]] (in Dutch): what happens when regional claims do not fit locally
  - [[Housing elaboration|Uitwerking-wonen]] (in Dutch)
  - [[Employment elaboration|Uitwerking-werken]] (in Dutch)
  - [[Other sectors elaboration|Uitwerking-overige-sectoren]] (in Dutch): solar, wind and holiday accommodation
  - [[Water storage elaboration|Uitwerking-waterberging]] (in Dutch): the sector that designates areas to retain water
  - [[Nature elaboration|Uitwerking-natuur]] (in Dutch): new nature from maps that are imposed per variant
  - [[Agriculture elaboration|Landbouw-methode]] (in Dutch)
    - [[Drought damage and wetness damage|Droogteschade-en-natschade]] (in Dutch)
    - [[Salinisation and salt damage|Verzilting-en-zoutschade]] (in Dutch)

### Results

- [[Land-use map|Landgebruikskaart]] (in Dutch): dominance rule and aggregation into an integrated map
  - [[Land-use state register|Stand-administratie-landgebruik]] (in Dutch): per cell a type and a year of change, the basis for the vegetation-dependent indicators
  - [[Classes of the land-use map|Klassenindeling-landgebruikskaart]] (in Dutch): the classes of the map: sectors by sealing, nature by management type, agriculture by type, and the main classes of the map image
- [[Impact modules and indicators|EN-Impact-modules-and-indicators]]: the index of all indicators, from land use and agriculture to climate, water, soil and health

## Part III: Applications

- [[Scenarios and policy variants|EN-Scenarios-and-policy-variants]]: the structure of scenarios and variants in the model
- [[Application: NL2120|Toepassing-NL2120]] (in Dutch): water and soil as guiding principles, four variants, projection years up to 2120
- [[Application: Ruimtelijke Verkenningen 2023|Toepassing ‐ Ruimtelijke Verkenningen 2023]] (in Dutch)
- [[Pilot application: Ruimtelijke Verkenning Friesland 2024|Proeftoepassing ‐ Ruimtelijke Verkenning Friesland 2024]] (in Dutch)
- [[Other applications|Overige-toepassingen]] (in Dutch)

## Part IV: Other

- [[Installation tutorial|Installatie-tutorial]] (in Dutch)
- [[Software and data elements of the model|Programmatuur-en-dataelementen-van-het-model]] (in Dutch)
- [[Running a batch run|Batchrun-draaien]] (in Dutch): running a production run and a delivery with the scripts in `batch`
- [[Production profiles|Productieprofielen]] (in Dutch): which indicator domains a project line delivers and which state the preflight expects
- [[Decoupled files|Ontkoppelde-bestanden]] (in Dutch): which intermediate results are stored as files on disk, and how the fingerprint guards that they are still valid
- [[Engine test|Enginetoets]] (in Dutch): running two commits of a branch under the same profile and comparing the outcome: baseline, test profile, chain of groups of commits, report
- [[References|Referenties]] (in Dutch)

---

## Glossary

The English pages use fixed terms for the Dutch model concepts. Item names from the code (`Zeef_T`, `VariantK.dms`, `MinimumExploitatieSaldo`) stay in Dutch.

| Dutch | English | Meaning |
|---|---|---|
| zichtjaar | projection year | a year for which the model computes an allocation |
| basisjaar | base year | the starting year of the simulation, with the observed state |
| sector, subsector | sector, subsector | a land-use function allocated in sequence (housing, employment), and the types within it that compete |
| wonen, werken | housing, employment | the two urban sectors |
| claim, restclaim | claim, residual claim | the regional demand for a sector, and the part not yet allocated |
| allocatieregio | allocation region | the regional level at which a claim is allocated |
| beschikbaarheid | availability | whether a cell may be used by a sector at all |
| zeef | sieve | the set of tests that decides availability |
| evident benut | evidently in use | land already in use that is not allocated again |
| plancapaciteit (hard, zacht) | planning capacity (hard, soft) | locations with adopted or intended building plans |
| restricties, stimuli | restrictions, stimuli | maps that exclude locations, or mark them as preferred |
| geschiktheid | suitability | how attractive an available cell is for a subsector |
| trede, ladder, as | rung, ladder, axis | the design component of suitability: a ranking of location types |
| ontwikkelpakket | development package | a housing development type with density, dwelling type, greenery and water |
| exploitatiesaldo | development balance | revenues minus construction, land production, acquisition and demolition costs |
| residuele waarde | residual value | revenues minus all costs except acquisition and demolition |
| herontwikkelingskans | redevelopment probability | the probability that a cadastral parcel with dwellings is redeveloped |
| vervangingsstroom | replacement flow | dwellings demolished and rebuilt one for one on the same spot |
| dichtheid | density | dwellings, jobs or megawatts per unit of area |
| verdichting, verdikking | densification, intensification | more dwellings on a site; more jobs in an existing building |
| bouwregime, bouwwijze | building regime, construction method | whether building is allowed at a location; how a building is built to cope with flooding or subsidence |
| exogene oplegging | exogenous imposition | nature or water that a variant imposes before the allocation |
| verdringing | displacement | existing actors or objects removed by a new allocation |
| stand, startstaat | state, initial state | the stock per cell after an allocation, and in the base year |
| casus | case | a combination of a scenario and a variant |
| ontkoppeld bestand | decoupled file | an intermediate result stored on disk and read back |
| effectmodule | impact module | a calculation that turns the allocation result into indicators |
| landgebruikskaart | land-use map | the integrated map with one land-use class per cell |
| pandvoetafdruk | building footprint | the ground area covered by buildings |
| kadastraal perceel | cadastral parcel | the land parcel of the Dutch cadastre (BRK) |
| bestaand bebouwd gebied | existing built-up area | the delineated built-up area of a reference year |
