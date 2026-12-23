This is an English translation of the Dutch page [[Dichtheid]], which is leading. Translated on 8 November 2026 from the Dutch text committed together with this page, on top of wiki commit 2eddf6a. The passages on the mechanisms were brought in line with the Dutch page on 30 November 2026.

Density determines how many actors or objects per unit of area are assigned to a location. It is one of the most influential parts of the model: higher densities lead to more inner-urban development and less urban extension, and vice versa. This page describes per sector how densities are calculated, which parameters play a role and which assumptions underlie them.

## Role in the model

Density is used in phase 4 of the pre-allocation steps (see [Model structure overview](EN-Model-structure-overview)). As soon as the allocation assigns a location to a subsector, the density determines how many dwellings, jobs or megawatts are realised at that location. The density thereby also indirectly determines how many locations are needed to meet a regional claim: with a higher density, fewer locations are needed.

Densities are variant-specific and are set through `VariantK.dms` and the development packages. For employment, the number of jobs in the existing employment cells also changes in each projection year; see Jobs in existing employment cells below.

## Housing density

The housing density (dwellings per hectare) is determined per subsector (dwelling type × tenure) through development packages. A development package specifies, per dwelling type, the density at net neighbourhood level, which is then translated to cell level.

### Development packages

The development packages are defined in `VariantParameters/Ontwikkelpakketten/NettoBuurt/` and are composed per variant through the column `OP_Aanvulling` in `VariantK.dms`. That column points to a supplement block: the set of a variant is the default set followed by that variant's own rows, or only the default when the column says `geen`. A variant thus carries only the packages that belong to it, and the sieve does not have to exclude packages from other variants per cell. Each package fixes a dwelling type (single-family or multi-family, and within that terraced, semi-detached, detached or apartment) and with it a density in dwellings per hectare at net neighbourhood level.

The net neighbourhood is the only spatial scale that the packages know; there is no gross neighbourhood with a tare deduction. The net neighbourhood is the residential land: the plots with the dwellings and the public space between them, with streets, neighbourhood green and water. District parks and district water are not part of it, and the model does not allocate them as housing either. That the packages are conceived at that scale is shown by the detached and semi-detached packages: their density and plot fit the residential land of completed new-build neighbourhoods and not the district around them.

Incidentally, the density is not an input column but a derived value: FSI times ten thousand divided by the gross floor area per dwelling, and the latter in turn follows from the dwelling size and the shape factor. What else a package fixes and how the winning package per cell is chosen is described on [[Housing elaboration|Uitwerking-wonen]] (in Dutch).

### Maximum housing density

Besides the density from the development package, there are upper limits that are location-specific. The maximum housing density is built up from several components:

1. Observed density in the base year, calculated at several spatial scales (cell, neighbourhood, district, municipality, NVM region, COROP, province). Per cell, the maximum of these levels is taken.

2. Density factors: multiplication factors that raise the observed density on the basis of location characteristics. A factor is set per combination of dwelling type (EG/MG) and location characteristic:

   - `DichtheidFactorGeneriek`: base factor, applies everywhere. Like the location-specific factors, it exists in three versions: `_EG`, `_MG` and `_NietWonen`. In the NL2120 application it is set to 1.0, with one exception: single-family in the two NbS variants is set to 0.80. Those numbers belong to the project and not to the method.
   - `DichtheidFactorOV`: near a rail stop
   - `DichtheidFactorWater`: near large water bodies within existing built-up area
   - `DichtheidFactorBevKern100kPlus/20kPlus/20kMin`: when located in or around a population centre of that size, see [The factors for centre size](#the-factors-for-centre-size)

   Each of the location-specific factors exists in three versions: single-family, multi-family and non-residential. They are combined additively, not multiplicatively: the final factor is `1 + (OV - 1) + (Water - 1) + (Kern - 1) + (Generiek - 1)`. Of the three population-centre factors, at most one counts; a cell falls into the largest category that applies. The characteristics of the surroundings are at 25 metres; because the maximum housing density is a block quantity, the factor is averaged over the sixteen cells of the 100-metre block.

   The outcome is not used directly as a ceiling. The observed density times the factor is first spread spatially with a distance-weighted potential over 2000 metres, so that a single high cell does not produce a sharp peak in the ceiling, and is then set against the minimum density. The maximum is defined on `AllocDomain`, so at 100 metres.

3. Landscape limits: separate maxima apply in beautiful and very beautiful landscape (`MaxDichtheidInMooiLandschap`, `MaxDichtheidInZeerMooiLandschap`).

4. Minimum densities: the ceiling never drops below the lowest density that the development packages of that dwelling type have. Within the buffer around a population centre (`Bevolkingskern_Bufferstraal`, one kilometre) the lower bound is at least the density of the least dense terraced-housing package of the subsector, if it has one: the urban extension with terraced houses goes at the edge of the centre, and without that bound thinly built-up surroundings would exclude terraced housing there, so that semi-detached housing got the same land. The lower bounds come from the packages themselves and not from a separate variant parameter per dwelling type.

5. Released parcels: on a cadastral parcel that the [[Redevelopment probability|Herontwikkelingskans]] (in Dutch) has released for housing, the more generous of the surroundings maximum and `ModelParameters/Wonen/Herontwikkelingskans/MaxDichtheidFactorVrijPerceel` times the density of the parcel itself applies. The surroundings maximum is smoothed over two kilometres and in the city usually lies below the density of a built-up parcel, while a package there has to be denser than what stood there before; without that room, no package fits on such a parcel.

The maximum works as a brake and not as a target. A package whose density exceeds the maximum of its block drops out of the sieve for that cell (`Zeef_Wonen_perOP_T/Impl/Dichtheid`), and the allocation chooses on the balance among the packages that remain. For multi-family housing, the densest remaining package is nearly always also the package with the highest balance. There the brake thus sets the density of new construction almost directly, up to the densest package of the set; above that package the model cannot build, however generous the brake.

### The factors for centre size

New construction is often much denser than what already stands around it, especially multi-family housing in and around the larger centres. A brake that only allows the density of the surroundings keeps new construction there below building practice, and what the city then cannot accommodate overflows to the rest of the region (see [[Overflow]], in Dutch). The factor for centre size therefore has a value per dwelling type (`_EG` and `_MG`). The calibration on the BAG gives a much higher factor for multi-family housing in the larger centres than for single-family housing.

The factors are calibrated on actual new construction. The calibration sets the new dwellings from the BAG of a ten-year period, per block of 100 metres, against the brake that the model calculates from the housing stock at the start of that period. It does so per dwelling type and per centre class, with the factors for public transport and water as they are in the model and with the lower bound of the private sector. For each centre class it finds the factor at which 90 percent of the new dwellings of that type stay below the brake. The Descr of each of the six centre factors for housing in `VariantK.dms` gives that value, nationally and for Noord- and Zuid-Holland, so that whoever configures a variant can see whether a factor lies below or above building practice. A variant may deliberately deviate from it. For instance, a factor can stay below the calibrated value where the measurement outside the existing built-up area is uncertain and a higher factor makes the multi-family housing at the edge of the villages denser.

An example, for the calibration on new construction from 2012 to 2021 in the BAG delivery of 8 October 2026: for multi-family housing, 90 percent stayed below the brake at a factor of 4.38 in centres of 100,000 inhabitants or more and 2.43 in centres of 20,000 to 100,000; for single-family housing that factor was below 1.25 in every centre class. In the smallest centre class, multi-family housing came out at 2.75 nationally and at 1.37 in Noord- and Zuid-Holland. These numbers belong to that delivery and not to the method.

The brake is expressed in dwellings per hectare, the unit of the claim and of the packages. A brake on floor area would require different and much smaller factors, because new dwellings are smaller than the dwellings in the stock around them.

### MinimumDichtheidToename_Wonen

The parameter `MinimumDichtheidToename_Wonen` sets a lower bound on the relative density increase. The reference point is not the state at the start of the projection year but the base-year state: per 25-metre cell, the test divides the difference between the potential state and the base-year state by that base-year state, and does so again in every projection year. On a cadastral parcel with a building, that base-year state is the average over the cells of the parcel, so that a block of flats with its green is tested as a whole and not per cell. A cell only qualifies for housing construction if that relative increase exceeds the threshold. On greenfield, where the base-year state is zero, the test does not apply: there is nothing to lose there. On a parcel released by the [[redevelopment probability|Herontwikkelingskans]] (in Dutch), any increase suffices: the probability is estimated on demolition and new construction with a net gain in dwellings, and the threshold would exclude every package on a dense parcel. This prevents the model from carrying out marginal densifications that are unrealistic in practice. The threshold is set per variant in `VariantK.dms`; in BAU and, for example, in all variants of the NL2120 application it is 0.10, or ten per cent.

## Employment density

The employment density is expressed in m² of building footprint per hectare and is conceptually different from the housing density: it is not prescribed through packages, but derived from observed ratios between building footprint and jobs.

### Building footprint per job

The core calculation is the building footprint per job (`PandFootprint_baan.dms`). Per Jobs6 subsector (industry, the construction sector, logistics, retail and consumer services, business services, government and quaternary services), the ratio m² building footprint / number of jobs is calculated. The denominator only counts the jobs in 25-metre cells with an employment footprint (`IsWerkcel`): jobs at home are in a dwelling without an employment footprint and would make new employment cells too dense. This can be done in two ways:

- Smoothed (default): numerator and denominator are spread per cell with a potential function with distance decay over 5000 m, so that transitions between regions are gradual. Both are given a lower bound (`PandFootprint_Ondergrens`, `Job_Ondergrens`) to keep outliers out of the division.
- PerRegio: the ratio is calculated at NVM region level and projected back to grid cells. This gives sharp transitions at the region borders.

The choice is set through `ModelParameters/Werken/Type_m2perBaan`, which is set to `Smoothed`.

For business services, the building footprint per job is then divided by a factor for the proximity of a rail stop (`BaseData/PandFootprint_baan.dms`, `Smoothed/OVFactor`):

```
Factor = 1 + OVOpslag_BanenPerM2_Zak × public transport proximity
```

The public transport proximity is the smoothed travel-time measure to a rail stop (`BaseData/Omgeving/OV_Reistijd/TotRailHalte/Smoothed`), averaged per 100-metre cell: 1 where the proximity is highest in the study area and 0 far from any rail stop. An office near a station thus gets more jobs per m² of footprint; far from a rail stop the footprint per job stays what the surroundings give. `ModelParameters/Werken/OVOpslag_BanenPerM2_Zak` is set to 0.55. It is estimated on LISA 2022 in the BAG buildings of 2022, per 100-metre block with more than 100 m² of office footprint: the slope of office jobs per m² of office footprint on the public transport proximity, divided by what the footprint per job gives without this factor, weighted by the footprint. At 0 the factor does nothing.

The factor needs no normalisation on the base-year jobs, because the jobs in existing employment cells do not read the footprint per job. It acts on new employment cells and on the conversion of BAG new construction into jobs, so that the allocation and the new construction get the same jobs per m².

The calculation year for the building-footprint-per-job ratio is explicitly linked to the LISA reference year (`PandFootprint_per_job_calc_yr`). This ensures that the numerator (building footprint from BAG) and the denominator (jobs from LISA) come from the same year. See [Time dynamics](EN-Time-dynamics) for the background.

### Maximum employment density

As for housing, the maximum employment density is derived from observed densities in the base year, multiplied by a density factor: the building footprint per hectare per subsector at the same spatial scales as for housing, the maximum of these times the factor, spread over 2000 metres. For employment there is no package density that stays below it: that building footprint per hectare times the jobs per m² of building footprint is the density with which the allocation fills a cell. The hectares over which that footprint per hectare is measured (`NoemerBasisjaar` in `Templates/Densities.dms`) depend on the land use class of the subsector. For industry, the construction sector, logistics and business services, which belong to business parks, they are the cells on a business-type IBIS site (seaport site, business park, platform-bound activity and agribusiness complexes, `IsBedrijfsmatig` in `Classifications/Grondgebruik/IBIS`) from the IBIS edition of `LISA_StartYear`, so that the land comes from the same year as the footprint and the jobs. For retail and consumer services and for government and quaternary services, it is the CBS class of the base year, at 100 metres the dominant class from the land use statistics.

The density factor also depends on that class. On business parks a fixed factor applies (`ModelParameters/Werken/DichtheidFactor_Bedrijfsterreinen`) instead of the generic factor and the mark-ups for public transport, water and population centre size. It is set to 1.00, so that a new cell is built at the highest average density of the business-type sites in the regions around the cell. A calibration on the sites added between IBIS 2016 and IBIS 2023 (`Diagnose/Werken/IjkingDichtheid` and `batch/IjkDichtheidWerken.py`) gives a lower factor, but more than half of the land there has no footprint yet: it is not yet built on or is in use without a building. Where construction does take place, practice builds more densely than the model. For retail and consumer services and for government and quaternary services, the factors (`DichtheidFactorOV_NietWonen`, `DichtheidFactorWater_NietWonen`, etc.) follow the same structure as for housing; of the three population-centre factors, the highest counts for employment.

The parameter `MinimumDichtheidToename_Werken` works in the same way, and here too the reference point is the base-year state and not the state at the start of the projection year. There is one difference with housing: for employment, the denominator is all employment in the cell that lies within reach of the subsector, and not that of the subsector itself. That is deliberate, because the subsector that wins a cell demolishes all others that are there; the test thus works as a balance test that prevents loss. Here too: if there is nothing there, the test does not apply. The threshold is 0.10 in BAU and, for example, in the NL2120 application.

### Jobs in existing employment cells

The building footprint per job of a new employment cell stays at the base-year value in every projection year; `Templates/Densities/DichtheidZichtjaar_T` passes it on from one projection year to the next. What changes over time is the number of jobs in the existing employment cells. Before employment is allocated in a projection year, the jobs of a subsector in a cell with an employment footprint are multiplied by

```
Factor = (1 - Verlies + Opvang × Groei) ^ years
```

where `Groei` is the annual growth of the claim of the subsector in the employment region, excluding jobs at home, and `years` is the number of years since the previous projection year, in the first projection year since the base year (`Templates/Allocatie/Zichtjaar_T`, `StateVoorAllocatie/Werkdichtheid`). With zero growth, existing employment cells lose the share `Verlies` per year to new or renewed buildings; of the growth they absorb the share `Opvang`, and the rest goes to new employment cells. Both are set in `ModelParameters/Werken/Groeifactor` and are the same for all six subsectors: `Verlies` at 0.0040 per year in the base year and `Opvang` at 0.68. `VariantK.dms` takes them over per variant (`VerliesWerkdichtheid_<subsector>` and `OpvangWerkdichtheid`). With these values an existing employment cell stays the same in the base year when the claim grows by 0.59 per cent per year.

`Verlies` falls linearly from its base-year value to zero in `ModelParameters/Werken/Groeifactor/JaarVerliesNul` (default 2040) and stays zero after that; that year applies to all variants. Per projection year the rule uses the average over the years since the previous projection year, `Verlies` times `DeelVerlies` in `DichtheidZichtjaar_T/Werkdichtheid`:

```
DeelVerlies = ((T - min(t_prev, T))² - (T - min(t, T))²) / (2 × T × years)
```

with `T` the years from the base year to `JaarVerliesNul` and `t_prev` and `t` the years since the base year in the previous and in this projection year. That average approximates the product of the annual factors. That the loss levels off in this way is a choice and not an estimate.

What the rule adds is bounded per employment region by the shortfall just before the adjustment, so that the state does not exceed the claim; what it removes stays unbounded and returns to the allocation through the residual claim. A cell without an employment footprint, such as a dwelling with jobs at home, stays the same. The estimation of both values, the jobs at home and the departure of jobs when the claim falls are described on [[Uitwerking werken|Uitwerking-werken]] (in Dutch).

### Working-from-home intensification for offices

For business services, the density of new cells also shifts with the office coefficient. The intensification factor follows from the ratio between the target (`VariantK/Kantoorcoefficient`, in m² gross floor area per job) and the coefficient in the base year (`ModelParameters/Werken/m2BVO_job_Kantoor_Basisjaar`, 18.0 m² per job: the pre-corona value of 20 times 0.90, the ratio between the usable floor area per job in office buildings in 2023 and in 2019). The denominator is the base-year value and not an older value from before desk sharing, because the building footprint per job on which the factor acts comes from the observation year: the desk sharing from before the base year is already included in it and would otherwise be counted twice. The factor is a level shift that is placed on the base-year observation again in each projection year and therefore does not compound; the projection-year chain runs through `Subsectoren0`, without the override.

Jobs are exogenous and form the claim. An increase in the number of office jobs in the existing cells would therefore come straight off the residual claim and bring the office allocation to a halt. Instead, desk sharing lands as capacity in the existing stock, on the cells where offices dominate the employment state in the base year (`BaseData/StartState/KantoorDominantie`: an office share of at least `KantoorDominantieDrempel` and an employment state of at least `VerdikkingsMinimumStand_Kantoor`, so that a one-person business at home does not produce a dominant cell). The regular potential is an average over the surroundings (the maximum over the cell itself and the regional averages, spread over 2000 m) and not a building capacity; a dense office cell therefore has a potential below its own state and could never densify. Four interventions on the dominant cells:

* a lower bound on the potential of the cell's own employment state times the intensification factor, per 25-metre cell in the potential state (`Templates/PotentieleStates/PerSectorxSubsector_T/Ondergrens`); a cell quantity, because if it were spread over the hectare, the employment state of the dominant cells would be distributed over the empty neighbouring cells and the building cell itself would not pass the balance test per cell
* rung priority above greenfield (`Tredes/Werken/Zak_dienstverlening`) plus priority 4 in the subsector choice, so that the subsector keeps its own cells
* dropping the demolition-age and IBIS-full tests for this subsector in the projection-year sieve and the evidently-in-use test and the energy label limit in the base-year sieve, because assignment there is intensification and not demolition and new construction
* leaving the dwellings and the residential footprint in place when the subsector wins such a dominant cell (`Allocatie_T/Impl/VerdringTenzijVerdikking_Expr`), for the same reason: the building stays and is only used more intensively. If an employment subsector wins a cell where it did not dominate in the base year, the dwellings disappear, as with any sector that takes over a cell

The lower bound uses the total employment state of the cell and not just the office state, because a lower bound on the office state alone only passes the density test of `MinimumDichtheidToename_Werken` at an office share well above the dominance threshold (with the default values about 0.96 against 0.90); the lower bound would then do nothing on most dominant cells.

The same construction applies to government and quaternary services (`BaseData/StartState/OverheidDominantie`), with its own lower bound on the cell state (`VerdikkingsMinimumStand_Overheid`) and a fixed intensification factor (`ModelParameters/Werken/VerdikkingsFactor_Overheid`), because there is no coefficient for that subsector from which the factor could be derived.

### Minimum available land for agriculture

The parameter `MinimaalBeschikbaarLand_Landbouw` in `VariantK.dms` sets a threshold on the available space around a cell: if the available share of a disc of 50 metres around the 25-metre cell is smaller than the threshold, the cell is declared restrictive for agriculture (`Zeef_T/GeeftOnvoldoendeRuimte_Landbouw`). The parameter is defined as hectares per 100-metre cell, so as a share of a hectare, and is applied as a share of the disc. The test exists only for agriculture, and the parameter is only read when agriculture is included as a sector; otherwise it is zero.

For the urban functions there is no space test; for employment, the full test on IBIS (`HeeftGeenRuimteOpBedrijventerrein`) fulfils that role in the seaport area. In BAU and, for example, in the NL2120 application, `MinimaalBeschikbaarLand_Landbouw` is set to 0.60 ha, based on expert judgement.

### Water storage density

The storage capacity of a cell is the storable water layer (`BaseData/Suitabilities/Waterberging/Diepte`, capped at `Maximum_Waterschijf`) times the cell area of 625 m2. The potential state reads that layer per 25-metre cell and not as a hectare average: an average would give an admitted cell not its own volume but that of its neighbours, including the cells below `Minimum_Waterschijf` that the sieve removes per cell, and then the storage accounting per cluster does not add up on the map. `DichtheidZichtjaar_T` also provides the density per hectare as an informative item; the allocation does not read it.

## Solar and wind density

For solar and wind, densities are expressed in megawatts per hectare and are based on technical key figures, not on observed values.

### Solar energy

The capacity of a new solar field is the peak capacity per m2 of panel times the area of the cell and the coverage ratio: the share of the ground covered by panels. The potential state computes this per 25-metre cell and not per hectare (`Templates/PotentieleStates/PerSectorxSubsector_T`), so that a car park or a lake of a few cells gets its own coverage.

The peak capacity per m2 of panel is the efficiency of the panel times the irradiance of 1000 W/m2 at which peak capacity is measured (`ModelParameters/Zon/Instraling_STC`). The efficiency depends on the year in which the panel is installed and comes from the utility-scale PV datasheet of the Danish Energy Agency (`ModelParameters/Zon/Rendementcurve`):

| Year of installation | Efficiency | Peak capacity per m2 of panel |
|---|---|---|
| 2025 | 0.24 | 240 W |
| 2030 | 0.25 | 250 W |
| 2035 | 0.27 | 270 W |
| 2040 | 0.29 | 290 W |
| 2050 | 0.32 | 320 W |

`ModelParameters/Zon/PerJaar` interpolates linearly between these years; a panel from before 2025 has the efficiency of 2025 and a panel from after 2050 that of 2050. A new solar field gets the panels of the target year in which the allocation assigns it to solar.

The coverage ratio depends on the type of ground and is set in `ModelParameters/Zon/Bedekkingsgraad`. `BaseData/Zonneladder/Bedekkingsgraad` assigns one to every cell; where a cell falls under several types, the first in the table applies. Car parks, road verges and lakes come from the maps of the solar ladder, because the BBG does not distinguish them or only coarsely; main roads, water and agricultural land come from the BBG.

| Type of ground | Source | Coverage ratio |
|---|---|---|
| Car park | solar ladder | 0.70 |
| Road | road verges from the solar ladder, main roads from the BBG | 0.60 |
| Water | lakes from the solar ladder, water from the BBG | 0.25 |
| Agricultural land | agricultural classes of the BBG | 0.40 |
| Other ground | the rest | 0.40 |

The coverage ratios come from Utrecht University. Other ground takes the value of agricultural land, because there is no separate key figure for it. As an example: a field on agricultural land allocated in 2040 has 1.16 MW per hectare of ground.

An existing solar park from the BRT uses a capacity per hectare in the base year, `ModelParameters/Zon/Vermogen_ha`. It follows from the key figures of RVO (2016), 0.6, 0.8 or 1.2 MW per hectare, and `Vermogen_ref` selects one; by default the upper bound.

Panels last for `ModelParameters/Zon/Levensduur`, 25 years according to Utrecht University; the Danish Energy Agency datasheet gives a technical lifetime of 40 years. A field then gets the panels of the year of replacement, and again after every further lifetime. The panel area stays the same, so the capacity grows with the ratio of the efficiency of the new panel to that of the old one (`ModelParameters/Zon/Vervanging`). A replacement counts in the first target year on or after the year of replacement.

A field that the allocation assigns to solar is built in that target year. A park from the BRT gets its construction year from five editions of the BRT (`SourceData/Energie/Zon`): the earliest year of the aerial photograph on which the park was drawn, over the parks from those editions that cover at least half of the smaller of the two (`ModelParameters/Zon/MinAandeelOverlapBouwjaar`). That construction year is an upper bound: 2019 means 2019 or earlier. A park without a counterpart in any edition gets the year of the edition the model reads.

When the allocation assigns the cell of an existing park to solar again, the capacity in place, including the replacements up to that target year, is the lower bound of the potential, so that the park does not fall back to the capacity of a new solar field. Such a park keeps its construction year from the BRT.

The parameter `ZonCombinerenMetBestaandGroen` in `VariantK.dms` determines whether solar fields may be combined with existing green land use. When they are combined, the capacity per hectare of panel on those cells is multiplied by `FractieVermogenHaIndienZonCombinerenMetBestaandGroen`.

### Wind energy

The density of wind turbines follows from the turbine type, which the variant chooses per projection year (`Turbinetype_<year>` in `VariantK.dms`). The type sets the capacity per turbine and, through its rotor diameter, the spacing between turbines. The spatial placement follows a stamp pattern with adjustable parameters for the number of rows and the space between them; see [[Other sectors elaboration|Uitwerking-overige-sectoren]] (in Dutch).

## Holiday accommodation

The density for holiday accommodation (holiday homes per hectare) is, per region, the marginal density from the observed trends: objects added per year divided by hectares added per year. That is the density at which new land is built on according to the observations; the average density of the whole stock, including campsites and spaciously laid-out parks, lies below it. Where the hectare trend is close to zero, the region falls back on that average density. No development packages or growth factors are applied.

## Parameter overview

The column Default shows the values in the NL2120 application as an example; they belong to the project and not to the method. Only the values for the jobs in existing employment cells, the density factor on business parks and the public transport mark-up for office jobs come from `ModelParameters/Werken` on main, and those for solar from `ModelParameters/Zon` on main.

| Parameter | Sector | Unit | Default | Effect |
|-----------|--------|---------|-----------|--------|
| MaxDichtheidInMooiLandschap | Housing | dwelling/ha | 100 | Upper limit in beautiful landscape |
| MaxDichtheidInZeerMooiLandschap | Housing | dwelling/ha | 50 | Upper limit in very beautiful landscape |
| DichtheidFactorGeneriek_EG/_MG/_NietWonen | Housing/Employment | factor | 0.80 to 1.00 | Generic multiplication factor |
| DichtheidFactorOV_* | Housing/Employment | factor | 1.10 to 2.00 | Extra density near public transport |
| DichtheidFactorBevKern*_EG | Housing | factor | 1.10 to 1.70 | Extra single-family density in and around a centre, by centre size |
| DichtheidFactorBevKern*_MG | Housing | factor | 1.10 to 3.00 | Extra multi-family density in and around a centre, by centre size |
| MinimumDichtheidToename_Wonen | Housing | fraction | 0.10 | Min. relative densification, per 25-metre cell |
| MinimumDichtheidToename_Werken | Employment | fraction | 0.10 | Min. relative densification, per 25-metre cell |
| MinimaalBeschikbaarLand_Landbouw | Agriculture | ha | 0.60 | Min. available share of a disc of 50 metres around the cell |
| VerliesWerkdichtheid_* (per subsector) | Employment | per year | 0.0040 | Loss of jobs in existing employment cells at zero growth of the claim |
| OpvangWerkdichtheid | Employment | fraction | 0.68 | Share of the growth of the claim that existing employment cells absorb |
| Groeifactor/JaarVerliesNul | Employment | year | 2040 | Year in which the loss in existing employment cells reaches zero linearly |
| DichtheidFactor_Bedrijfsterreinen | Employment | factor | 1.00 | Density factor of the four subsectors on business parks, without mark-ups |
| OVOpslag_BanenPerM2_Zak | Employment | factor | 0.55 | Extra office jobs per m² of building footprint near a rail stop |
| Rendementcurve | Solar | fraction | 0.24 to 0.32 | Efficiency of a panel by year of installation, from 2025 to 2050 |
| Instraling_STC | Solar | W/m² | 1000 | Irradiance at which the peak capacity of a panel is measured |
| Bedekkingsgraad/* | Solar | fraction | 0.25 to 0.70 | Share of the ground a new solar field covers with panels, per type of ground |
| Levensduur | Solar | year | 25 | After this many years a solar field gets new panels |
| Vermogen_ha | Solar | MW/ha | 1.20 | Capacity per hectare of an existing solar park from the BRT in the base year |


## The output indicator Dichtheid_Wonen

Besides the densities that steer the allocation, the model reports a density indicator per projection year, `Dichtheid/Wonen` under `/Indicatoren/<casus>/Zichtjaren/<jaar>`, written out as the raster `Dichtheid_Wonen` and as a regional table. This measure needs a reading guide, because it measures something different from what its name suggests.

The numerator is the entire housing stock of the cell, so including the dwellings that were already there in the base year, divided by the number of hectares of the cell. The mask around it is restrictive: `AllocatieHeeftPlaatsgevonden` tests whether the field `SubSector_rel` in the state points to the housing sector, and that field is only filled where construction took place after the base year, by the allocation or as BAG new construction in the start state. The other cells drop out. The national figure is then an unweighted average over the remaining cells, so a cell with two dwellings weighs as much as a cell with two hundred.

The figure is therefore neither the density of the new construction, because the existing stock is in the numerator, nor the national housing density, because the cells without allocation do not count. Read it as: how dense, on average, are the cells where the model has placed something in this projection year or earlier. For the density of the new construction itself, the development packages are the source; for a national picture there is `Dichtheid/Voorraad`, in every projection year and in the base year, with the same calculation rule on all cells with dwellings or jobs instead of on the allocated cells. For employment, `Dichtheid/Werken/Banen_ha` and `PandFootprint_ha` follow exactly the same construction, with the same caveat.


## The infill indicator

Besides the density itself, the model reports which part of the new dwellings ends up within existing built-up area. That indicator is under `/Indicatoren/<casus>/Zichtjaren/<jaar>/Inbreiding` and provides two national fractions:

| Indicator | Meaning |
|---|---|
| `FractieWoningenErbijInBestaandBebouwdGebied` | Share of the dwellings added that lies in existing built-up area |
| `FractieWoningenErbijInBestaandGroenInBestaandBebouwdGebied` | Same, but on cells within that built-up area that were green in the base year |

Both divide gross by gross: the numerator and the denominator count only the increase per cell (`WoningenErbij`), not the net difference. With the net difference, the measure tips over as soon as demolition takes place somewhere, and it can even become negative. The net change within existing built-up area is reported separately as `NettoVeranderingInBestaandBebouwdGebied`; that is a meaningful number in itself, but not an infill share.

Existing built-up area here is `BegrenzingBebouwdGebied`, the model's own derivation per reference year (`ModelParameters/BegrenzingBebouwdGebied_jaar`; in NL2120 the reference year 2022). It is a boundary and not the union of all cells with a dwelling or work location, because then scattered buildings would count as built-up area. The urbanisation indicator in [[Land-use change|Grondgebruiksverandering]] (in Dutch) reads the same boundary.

The reference year affects more than this indicator alone: through the land production costs it feeds into the residual value and thus into the allocation itself. Switching reference year therefore requires a full recalculation of all projection years.
