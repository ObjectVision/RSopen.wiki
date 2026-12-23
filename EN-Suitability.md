This is an English translation of the Dutch page [[Geschiktheid]], which is leading. Translated on 8 November 2026 from the Dutch text committed together with this page, on top of wiki commit 2eddf6a. The passages on the mechanisms were brought in line with the Dutch page on 30 November 2026.

The suitability of a location determines how attractive that location is for a particular sector or subsector. Suitability is, together with availability and density, one of the three filters that determine where and how much is allocated. In the allocation procedure, available locations are sorted by suitability: the location with the highest suitability is developed first, until the regional claim has been met.

The suitability assessment consists of two components that play a different role in each sector.

## The two components

### Empirical component

The empirical component describes the "intrinsic" attractiveness of a location, based on statistical analyses of observed patterns. This component is independent of scenario and variant: the base map is the same for all variants and is calculated and stored once. For housing and employment, the allocation updates that base map in each projection year with what the model has placed in earlier projection years; see the sections Dynamic green proximity and Role in the allocation below.

The empirical component is determined in a different way for each sector:

| Sector | Method | Unit | Source file |
|--------|---------|---------|-------------|
| Housing | Development balance | Euro | Hedonic price analysis (NVM), land production costs (regression), construction costs (key figures) |
| Employment | Probability of occurrence | Probability (0-1) | Multinomial logit model per Jobs6 subsector |
| Holiday accommodation | Probability of occurrence | Probability (0-1) | Logit model |
| Solar | Half the normalised capacity factor, half the landscape perception map (inverted) | Score | Capacity factor Utrecht University, CBS/WUR perception map |
| Wind | Half the normalised capacity factor, half the landscape perception map (inverted) + placement rules | Score | Capacity factor Utrecht University, CBS/WUR perception map |

### Design component (rungs)

The design component describes the relative priority of location types on the basis of policy choices and design principles. It is variant-specific and can be adjusted per application. The design component is operationalised through the rung concept, by analogy with the Sustainable Urbanisation Ladder.

The rung concept works as follows: locations are classified in a hierarchy of rungs, in which lower rungs (higher priority) come up before higher rungs. Within each rung, the empirical suitability determines the order. The allocation first fills all available locations in the lowest rung, and only moves on to the next rung if the claims have not yet been met or the locations in the previous rung have run out.

The design component therefore takes precedence over the empirical component: a location in a low rung with low empirical suitability is developed before a location in a high rung with high empirical suitability.

## Housing suitability: the development balance

The suitability for housing is based on a development balance: the difference between the expected revenues and the expected costs of housing development at a location, per development package. What a development package is, which packages exist per variant and per subsector, and which sieve determines whether a package may land on a cell, is described on [[Housing elaboration|Uitwerking-wonen]] (in Dutch).

### Revenues

The expected revenue is derived from a hedonic price analysis of NVM transaction data (2000 up to and including 2023). This analysis estimates the dwelling value per dwelling type (WP4) as a function of dwelling characteristics (floor area, rooms, maintenance, high-rise) and location characteristics: accessibility (travel time to 500k inhabitants and to public transport hubs), urban attractiveness (UAI, network-based) and the nature and water fractions in the surroundings (`fr_natuur_tot2500m`: share of nature within 2.5 km; `fr_water_500m`: share of water within 500 m, both from LGN2024). The revenues per development package are calculated with the nature and water fractions of the base year; the allocation corrects those revenues in each projection year for the nature and water that are present at the start of that projection year, see the section Dynamic green proximity below. The change relative to the base year is valued afterwards in [[Dwelling value due to changes in green|Woningwaarde-agv-groenveranderingen]] (in Dutch). The coefficients are estimated externally ([PriceIndices](https://github.com/jipclaassens/PriceIndices/wiki), spec `rs_groen`) and read in via `NVM_filedate` and `NVM_coeff_Year`. The full price function, the choice of variables and the assumptions per application are described on [[Hedonic house price model|Hedonisch-woningprijsmodel]] (in Dutch).

For each development package and each cell, the expected revenue is calculated as the hedonic price of a dwelling of that package, multiplied by the number of dwellings per hectare of the package and the area of the cell in hectares.

### Dynamic green proximity

The suitability for housing is not static. In each projection year, the nature and water fraction is determined again for the state at the start of that projection year, with the same template that the indicator uses (`Templates/Suitabilities/Groenfracties_T`). The difference with the base year gives a relative price mark-up per dwelling type, by which the revenues in the allocation are multiplied. The mark-up applies only to the revenues and not to the development balance as a whole.

The lag of one projection year is intentional: what is built in a projection year was built in the period before it, and so cannot have been priced with nature that was created in that same period. As a result there is also no endogeneity within a projection year, because the map is fixed before the first iteration starts. In the first projection year the mark-up is zero, because nothing has yet been realised that could count. A run with a single projection year therefore notices nothing of this mechanism.

### Costs

The cost side consists of eight items:

1. Construction costs: the construction sum of the real estate, as a key figure in euros per square metre of gross floor area times the gross floor area of the development package. The level comes from CBS table 83673NED; a ratio per dwelling type is applied on top of that.

2. Additional costs: fees, permit charges, interest during construction and contingencies, as a mark-up on the construction sum.

3. Profit and risk: the developer's return on the real estate investment.

4. Land production costs: making the land ready for building and habitation, the off-site infrastructure and the planning process. Estimated with three semi-logarithmic regressions on land development budgets from 2019, with plot density, travel time to 5,000 inhabitants, the size of the plan area and a soil dummy as location variables.

5. Subsidence costs: the extra costs of building on subsoil that is prone to subsidence, compared with the sandy-soil reference, per cell and per development package. Only the initial construction costs, because only those end up with the developer.

6. Cloudburst storage costs: the construction of the storage measures that belong to the package, with the same measure fractions per variant as the storage indicator; in a variant without measures the item is zero.

7. Acquisition costs: buying up the existing real estate and the land. For dwellings from the hedonic value estimate, with a discount for housing association stock and the replacement factor; for non-residential buildings from the WOZ source data; for undeveloped land from a price per land-use class.

8. Demolition costs: demolishing the existing buildings, with a basic key figure per building type plus an asbestos surcharge for buildings from before 1994.

The acquisition and demolition costs of the buildings are spread over the cadastral parcel, so that a garden costs what the house costs. Which parcels with dwellings are due to make way in a projection year is determined not by the balance but by the [[Redevelopment probability|Herontwikkelingskans]] (in Dutch).

The development balance per location per development package is:

```
Residual value      = Revenues
                    - Construction costs - Additional costs - Profit and risk
                    - Land production costs - Subsidence costs - Cloudburst storage costs

Development balance = Residual value - Acquisition costs - Demolition costs
```

Locations with a higher development balance are more attractive. Locations with a balance below `MinimumExploitatieSaldo` can be declared restrictive; that threshold is set per variant in `VariantK.dms`, and a higher value there is stricter, not more lenient.

The full description of each item, with the sources, the coefficients, the layers that make the maps and the assumptions, is on [[Housing development balance|Exploitatiesaldo-wonen]] (in Dutch).

## Employment suitability: multinomial logit model

The suitability for employment comes from a multinomial logit model that estimates the probability of construction for each of the six employment subsectors (Jobs6), with no construction as the reference category. It is estimated on 100 m cells and applied to the cells of the allocation (`AdminDomain`). What those six subsectors are and how the sector is further worked out is described on [[Employment elaboration|Uitwerking-werken]] (in Dutch). The model is estimated within the RuimteScanner itself, in `BaseData/Suitabilities/Werken/Herschatting` with the estimator `Templates/Statistiek/Mlogit_T`, on the construction of employment buildings in two periods together, from 2017 to 2022 and from 2022 to 2026. The coefficients are read from a dated CSV (`logitcoeff_mlogit_devType_<datum>.csv` in the folder Vastgoed of `%RSo_DataDir%`, with the date from `Werken_coeff_date`).

### What counts as construction

A cell counts as developed for a sector if construction adds at least 100 m2 of footprint for that sector. Construction is a new employment building with a recent construction year, a building with a recent construction year that received its first residential or business unit, or an employment building that kept its sector and grew by at least 25 m2 (`ModelParameters/Werken/Herschatting/PandGroter`). Recent means at most one year (`ModelParameters/Werken/Herschatting/BouwjaarMarge`) before the start of the period, so that an existing building that is only added to the BAG later does not count as construction. A building that only changes function does not count either. Lodging in a building within a CBS holiday accommodation area does not count as construction for retail and consumer services, because the model allocates that lodging separately as holiday accommodation.

For each period, the sample consists of all cells with construction and a 10 percent draw from the cells without construction, with a correction of the constants for that draw. Each period has its own draw, so that the cells without construction are not the same in both periods. A cell that is in both samples counts as two observations, each with the construction and the explanatory variables of its own period.

### The explanatory variables

- Distance to a cargo airport, a motorway on-ramp (2018), a seaport (2019) and the urban contour, log-transformed and bounded at a minimum of 1 km; the estimation measures the contour of 2000, the application the built-up area boundary of `BegrenzingBebouwdGebied_jaar`
- Travel time to the nearest public transport hub (map of 2026) and to 500,000 inhabitants (map of 2024), log-transformed and bounded at 1 to 120 minutes
- Hedonic land price per m2 of plot, as a logarithm
- Urban Attractivity Index (UAI) as a logarithm, after adding 0.000001 (`ModelParameters/Werken/UAIVerschuiving`), so that a cell without amenities in its surroundings gets a finite value
- Land-use shares in the cell (not available, building site, nature, housing) and the share of other built-up land within a radius of 1000 m
- Location in the seaport area, which is fixed (see Vintage of the input data), and location on another IBIS business site

There is one measure of the surroundings per spatial scale: the UAI locally, the travel time to a public transport hub above that, and the travel time to 500,000 inhabitants above that. The travel times to 100,000 and to 500,000 inhabitants are too strongly correlated to include both.

IBIS has its own term, because the construction of employment buildings is strongly concentrated on business sites. Seaport land has a term of its own next to the one for the other business sites, because the services build much less on seaport land than on business parks. The terms do not double count with the sieve: the sieve uses IBIS to exclude full sites in the seaport area and to exempt existing sites from environmental zoning, and neither makes a site more attractive.

Per location, the six probabilities are normalised with the multinomial logit formula:

```
P(sector_j) = exp(V_j) / (1 + sum(exp(V_k)))
```

### What is not in the estimation

The estimation has no provincial constants, because they would produce hard border effects between provinces. The constant is therefore the national level. Policy dummies are not included either: the RuimteScanner imposes spatial restrictions through [[Availability|EN-Availability]] (sieve and restriction maps), and the policy from the estimation period is not future policy. Grid congestion and current policy maps are too recent to explain the construction in the estimation periods; they belong in the application as a separate topic. There is no term for the period either, because the application has a single constant per employment subsector.

### Vintage of the input data

In the estimation, each variable describes the state at the start of its own period, 2017 or 2022: the UAI from the BAG of that year, with the same calculation as in the application (`CalculateUAI` takes the BAG year as an argument) and normalised on the maxima of that year, in a national estimation the national maxima; the land-use shares from the BBG of that year and the business sites from IBIS of that year. In both periods the land price comes from the map of 2017, which summarises the NVM sales from 2008 to 2017 inclusive; the application reads the map of 2023, from the sales from 2014 to 2023 inclusive. Both are estimated with the method of Stad en Land: per province, with the land price of a PC4 area as the sum of the land values divided by the sum of the plots. A cell in a PC4 area without sales gets the price of the nearest cell with its own PC4 price. Where no older state made with the same method exists, the estimation uses the map that the application also reads: the distances to airport, on-ramp and seaport. Only for the urban contour does the estimation have its own, older map. The travel time maps are also those of the application, of 2024 and 2026; an older travel time map hardly changes the prediction. The seaport area is fixed (`SourceData/Grondgebruik/IBIS/Y2022/Zeehavens`): the sites that IBIS 2022 classifies as seaport land in fourteen towns with a seaport, plus the quayside and non-quayside sites in Amsterdam, Zaanstad, Velsen and Beverwijk. Estimation and application thus read the same area, whichever edition `IBIS_Year` points to, so that a different classification in a newer IBIS does not shift the term.

The application feeds the coefficients with the current state, on the reasoning that the current state predicts the growth that follows. The land-use shares come from the BBG year `BBG_Year` (in the classification of the newer BBG editions, the solar park class counts as other built-up), the other business sites from `IBIS_Year`, and the UAI is calculated from the BAG of `BAG_RecentYear` and normalised on the national maxima of that year (`ModelParameters/Werken/UAIMaximum`), so that a regional run gets the same values as a national one. The BBG of 2017 and the newer editions follow a different CBS classification, so estimation and application do not use exactly the same classes for the land-use shares. Cells with missing data get a utility of -1e9 and thus probability 0, and an `IntegrityCheck` ensures that the land price map remains filled across the whole area.

### Role in the allocation

In the allocation, the employment suitability differs from the static map on three points:

1. Dynamic per projection year (analogous to the dynamic green proximity for housing): the shares of housing, nature and water in the cell and the neighbourhood share of other built-up land (1000 m) are updated in each projection year with what the model allocated or exogenously imposed in earlier projection years, from the state at the start of the projection year. Only additions count: the share that a cell already had in the static map is not reduced, because new use almost always lands on cells that did not contribute to any of these shares. New employment thus attracts follow-up allocations. The distance to the built-up area is updated as well, with the new construction of earlier projection years that is attached to a residential core. Building sites, the UAI and the IBIS terms stay static: new employment outside IBIS does not become IBIS, but counts through the share of other built-up land. In the first projection year the map is equal to the static map.
2. Raw utility as allocation input: within a subsector only the rank order counts, and the MNL denominator (which differs per cell) wrongly pushes down cells that are attractive to several sectors; that is why the allocation ranks on the raw utility. Cells with missing data are null and never enter the candidate set.
3. Priority in the subsector choice: when several employment subsectors have the same cell above their cut-off threshold, the subsector for which the cell is an existing dominant office or institutional cell wins first (see point 4), then the subsector with hard plans on that cell, then soft plans, then stimuli (KanOp-filtered), and only within that the highest probability. The rung scores themselves cannot be compared between subsectors, because the number of rungs differs per subsector.

Within a subsector, the map otherwise counts purely ordinally within a rung; see [[Allocation procedure in formulas|Allocatie-procedure-in-formules]] (in Dutch).

In addition, two priority rungs determine where new employment lands, both as the highest axis in their own rung table:

4. Intensification in the existing stock: on cells where business services dominate the employment state in the base year (share above `KantoorDominantieDrempel`, with a lower bound on the employment state so that a one-person business at home does not count), a lower bound on the potential applies of the cell's own employment state times the intensification factor, the rung ranks above greenfield, and the sieve drops the full-site test on IBIS, the demolition age, the energy label limit and evidently in use. In this way desk sharing lands in the buildings where the desks are; see [[Density|EN-Density]] for the density side. The same intervention exists for government and quaternary services, with the same dominance threshold, its own lower bound and its own intensification factor.
5. Local-serving functions near the neighbourhoods: for retail and consumer services and for government and quaternary services, cells within existing built-up area or within a disc of `VerzorgendWoongebiedStraal` around existing residential area rank above everything outside it; for government and quaternary services, the existing institution comes before that. Bare rural area is only overflow. The disc is anchored on the base year, so neighbourhoods from later projection years do not yet attract facilities; that is an open point.

The estimation has limitations. It rests on two short periods, of five and four years, with the peak of the logistics construction wave in the first. The classification of new logistics buildings that the model derives from the BAG misses two groups of buildings, which probably count as industry or the construction sector: buildings from 2020 smaller than 5,000 m2 and buildings of 500 to 2,500 m2 with a construction year after 2022. And within a rung the map only sets the order, so where employment lands also depends strongly on the rungs and on the jobs in existing employment cells.

## Holiday accommodation suitability: logit model

The suitability for holiday accommodation follows an approach similar to employment, but with a binary logit model (holiday accommodation or not). The explanatory variables are:

- Distance to airport, motorway on-ramp, railway station, urban contour, Natura 2000
- Travel time to 100,000 inhabitants (log-transformed)
- Hedonic land price per m2 of plot, as a logarithm
- Landscape quality (perception map)
- Land-use shares in the surroundings (1000m radius): agriculture, infrastructure, forest, other nature, housing, water, diversity
- Existing holiday accommodation: the footprint of lodging in the cell and in the window of the cell and the eight cells around it, as a logarithm, so that a new park next to an existing park is suitable

The coefficients are estimated in the model itself, on exactly the terms that the formula applies, with the logit template `Templates/Statistiek/Logit_T`. The dependent variable is the construction of holiday accommodation per 100 m cell between the BAG states of 2017 and 2022; the covariates are the same maps and transformations as in the formula, at the state of 2017. The sample takes all cells with construction and a draw from the other cells, with a correction of the constant for that draw. The re-estimation writes the coefficients in the format of the csv that the suitability reads; which csv that is, `Verblijfsrec_coeff_date` decides. Policy dummies are not in the formula, because in the RuimteScanner restrictions run through the sieve and not through the suitability. Cells with missing data get probability 0, the same nodata handling as for employment.

## Solar and wind suitability

### Solar

The suitability for solar energy is based on the solar ladder, a hierarchy of location types ordered by societal preference. The solar ladder is design-based and is defined in `VariantParameters/Tredes/Zon.dms`. Within each rung of the solar ladder, locations are sorted on the empirical suitability: half the capacity factor normalised on the maximum, half the (inverted) landscape perception map (`BaseData/Suitabilities/Zon`), so that locations with a higher yield and a lower landscape perception are used first.

The rungs of the solar ladder are in `Classifications/Zonneladder`, with the map per rung in `BaseData/Zonneladder`, and include categories such as verges, car parks, noise barriers, and agricultural land.

### Wind

The suitability for wind energy combines the capacity factor normalised on the maximum and the (inverted) landscape perception map, each for one half (`BaseData/Suitabilities/Wind`), with a set of placement rules for wind turbines. These rules determine whether a location is physically suitable for placing a turbine, taking into account the distance between turbines, the orientation and the number of rows behind each other. The placement rules are evaluated with a stamp pattern that is applied in the allocation phase.

## The rung concept in detail

The full description of the ladder is on [[Rungs|Tredes]] (in Dutch): how a ladder is built from axes, which axes there are, which ladders exist per sector and subsector, which axes move with time and what to watch out for when you change one. Below is only what you need to read a suitability map.

A ladder is a Cartesian product of axes, defined per sector, per subsector and per rung variant in `VariantParameters/Tredes/`. For housing in the BAU ladder, the axes are redevelopment (2: the parcels that the redevelopment probability released, and the rest), planning capacity with stimuli (6 classes), existing built-up area (3: inside, adjoining a residential core, further away), public transport accessibility (3) and land use (2), together 216 classes. The order of the axes is the order of priority: the first axis weighs most, so a released parcel comes before any other cell, and within that, hard plans occupy the top rungs. A location within hard planning capacity, outside built-up area and without public transport therefore still gets priority over a location outside planning capacity, inside built-up area and near public transport.

The planning capacity axis is not a cross product of plans and stimuli but a sequence of six classes in order (hard plan, soft plan, hard, medium and soft stimuli, outside these): a cell falls into the first class that applies to it.

The ladder decides on cells of 25 metres, the same cells on which the allocation chooses, and is built up per axis: each axis gives, per cell, the first class that is true, and the rung follows from the combination of those axis classes in the order of the axes.

The rung variant is controlled through the column `Tredeset` in `VariantK.dms`; a subsector that does not know the chosen name allocates without a ladder. The names of the rung sets are not the same as the names of the variants of an application: Intensiveren and Transformeren come from the Ruimtelijke Verkenningen 2023, and a later application may refer to them with a different variant name. See Part III for the applications. The building regime axis is a property of the place and is not to be confused with the construction method, a property of the development package; see [[Availability|EN-Availability]] for that distinction.

Three of the five housing axes move with time: the redevelopment axis is set in each projection year from the [[Redevelopment probability|Herontwikkelingskans]] (in Dutch), the planning capacity lapses after the projection year in `PlancapaciteitGeldigTotEnMet` (in `ModelParameters/Advanced`), and the built-up area grows in each projection year by a disc of 100 metres around what the model built in earlier projection years, insofar as that is attached to a residential core. The public transport accessibility and the building site stay at the base year. See [[Rungs|Tredes]] (in Dutch) for the reasons and the details.

## Interplay between the empirical and design components

The final suitability value used in the allocation is a combination of the rung (design component) and the empirical score. The rung determines the coarse order; the empirical score determines the fine order within each rung.

In the implementation, the empirical map per subsector is first converted into a rank number, which is added to an offset that differs per rung. Locations in lower rungs get a higher offset, so that they always end up above locations in higher rungs, regardless of the empirical score.

```
Suitability_total = Rung_offset x range + rank_number(Empirical_suitability)
```

This mechanism ensures that the design preference leads, while within the design preference the empirical basis is decisive. Within a rung, therefore, only the rank order of the empirical score counts, not its level. The competition between subsectors of the same sector for the same cell is decided on the level of the empirical score; for employment, the priority of existing dominant cell, planning capacity and stimuli comes first (see Role in the allocation under the employment section).
