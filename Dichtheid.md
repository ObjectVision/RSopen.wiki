Dichtheid bepaalt hoeveel actoren of objecten per eenheid oppervlak aan een locatie worden toegewezen. Het is een van de meest invloedrijke onderdelen van het model: hogere dichtheden leiden tot meer binnenstedelijke ontwikkeling en minder uitbreiding, en vice versa. Deze pagina beschrijft per sector hoe dichtheden worden berekend, welke parameters daarbij een rol spelen en welke aannames daaraan ten grondslag liggen.

## Rol in het model

Dichtheid wordt gebruikt in fase 4 van de pre-allocatiestappen (zie [Modelstructuur op hoofdlijnen](Modelstructuur-op-hoofdlijnen)). Zodra de allocatie een locatie toewijst aan een subsector, bepaalt de dichtheid hoeveel woningen, banen of megawatt op die locatie worden gerealiseerd. De dichtheid bepaalt daarmee indirect ook hoeveel locaties nodig zijn om een regionale claim te vervullen: bij hogere dichtheid zijn minder locaties nodig.

Dichtheden zijn variant-specifiek en worden ingesteld via `VariantK.dms` en de ontwikkelpakketten. Ze veranderen ook in de tijd: per zichtjaar worden groeifactoren toegepast.

## Woningdichtheid

De woningdichtheid (woningen per hectare) wordt per subsector (woningtype × eigendomsvorm) bepaald via ontwikkelpakketten. Een ontwikkelpakket specificeert per woningtype de dichtheid op netto-buurtniveau, die vervolgens wordt vertaald naar celniveau.

### Ontwikkelpakketten

De ontwikkelpakketten zijn gedefinieerd in `VariantParameters/Ontwikkelpakketten/` en worden geselecteerd via de parameter `OntwikkelPakketVariant` in `VariantK.dms` (standaard: `Default`). Elk pakket specificeert per woningtype (eengezins/meergezins, vrijstaand/rijtjes/appartement, etc.) de dichtheid in woningen per hectare op netto-buurtniveau. De parameter `OPScaleRef` bepaalt of netto-buurt of bruto-buurt als schaalniveau wordt gehanteerd.

De verhouding bruto/netto wordt per locatie bepaald op basis van waargenomen verhoudingen in het basisjaar.

### Maximale woningdichtheid

Naast de dichtheid uit het ontwikkelpakket gelden er bovengrenzen die locatiespecifiek zijn. De maximale woningdichtheid wordt opgebouwd uit meerdere componenten:

1. Waargenomen dichtheid in het basisjaar, berekend op meerdere schaalniveaus (cel, buurt, wijk, gemeente, NVM-regio, COROP, provincie). Per cel wordt het maximum van deze niveaus genomen.

2. Dichtheidsfactoren: vermenigvuldigingsfactoren die de waargenomen dichtheid verhogen op basis van locatiekenmerken. Per combinatie van woningtype (EG/MG) en locatiekenmerk wordt een factor ingesteld:

   - `DichtheidFactorGeneriek`: basisfactor, geldt overal en staat in de NL2120-varianten alle vier op 1,0
   - `DichtheidFactorOV`: bij nabijheid van een railhalte
   - `DichtheidFactorWater`: bij nabijheid van groot water binnen bestaand bebouwd gebied
   - `DichtheidFactorBevKern100kPlus/20kPlus/20kMin`: bij ligging rond een bevolkingskern van die grootte

   Elk van de locatiespecifieke factoren bestaat in drie smaken: eengezins, meergezins en niet-wonen. Ze worden additief gecombineerd, niet multiplicatief: de uiteindelijke factor is `1 + (OV - 1) + (Water - 1) + (Kern - 1) + (Generiek - 1)`. Van de drie kernfactoren telt er hooguit een mee; een cel valt in de grootste categorie die van toepassing is.

   De uitkomst wordt niet rechtstreeks als plafond gebruikt. De waargenomen dichtheid maal de factor wordt eerst ruimtelijk uitgesmeerd met een afstandsgewogen potentiaal over 2000 meter, zodat een enkele hoge cel geen scherpe piek in het plafond geeft, en daarna afgezet tegen de minimumdichtheid. Het maximum staat op `AllocDomain`, dus op 100 meter.

3. Landschapsbeperkingen: in mooi en zeer mooi landschap gelden afzonderlijke maxima (`MaxDichtheidInMooiLandschap`, `MaxDichtheidInZeerMooiLandschap`).

4. Minimale dichtheden: het plafond zakt nooit onder de laagste dichtheid die de ontwikkelpakketten van dat woningtype kennen. Die ondergrens komt dus uit de pakketten zelf en niet meer uit aparte variantparameters per woningtype; die zijn verwijderd.

### MinimumDichtheidToenameWonen

De parameter `MinimumDichtheidToenameWonen` (standaard: 0.10, oftewel 10%) stelt een ondergrens aan de relatieve dichtheidstoename ten opzichte van de huidige situatie. Een cel komt alleen in aanmerking voor woningbouw als de potentiële dichtheid ten minste 10% hoger is dan de bestaande dichtheid. Dit voorkomt dat het model marginale verdichtingen doorvoert die in de praktijk onrealistisch zijn.

## Werkdichtheid

De werkdichtheid wordt uitgedrukt in m² pandfootprint per hectare en is conceptueel anders dan de woningdichtheid: ze wordt niet voorgeschreven via pakketten, maar afgeleid uit waargenomen verhoudingen tussen pandfootprint en banen.

### Pandfootprint per baan

De kernberekening is de pandfootprint per baan (`PandFootprint_baan.dms`). Per Jobs6-subsector (nijverheid, logistiek, detailhandel, overige consumentendiensten, zakelijke dienstverlening, overheid/kwartaire diensten) wordt de verhouding m² pandfootprint / aantal banen berekend. Dit kan op twee manieren:

- PerRegio (standaard): de verhouding wordt berekend op NVM-regioniveau en teruggeprojecteerd naar gridcellen. Dit geeft scherpe regionale verschillen.
- Smoothed: de verhouding wordt berekend via een potentiaalfunctie (afstandsverval over 5000m), waardoor overgangen tussen regio's geleidelijker verlopen.

De keuze wordt ingesteld via `ModelParameters/Werken/Type_m2perBaan`.

Het berekeningsjaar voor de pandfootprint-per-baan ratio is expliciet gekoppeld aan het LISA-peiljaar (`PandFootprint_per_job_calc_yr`). Dit waarborgt dat teller (pandfootprint uit BAG) en noemer (banen uit LISA) uit hetzelfde jaar komen. Zie [Tijdsdynamiek](Tijdsdynamiek) voor de achtergrond.

### Maximale werkdichtheid

Analoog aan wonen wordt de maximale werkdichtheid afgeleid uit waargenomen dichtheden in het basisjaar, vermenigvuldigd met een dichtheidsfactor. De dichtheidsfactoren voor werken (`DichtheidFactorOV_NietWonen`, `DichtheidFactorWater_NietWonen`, etc.) volgen dezelfde structuur als bij wonen.

De parameter `MinimumDichtheidToenameWerken` (standaard: 0.10) werkt identiek aan die bij wonen: een cel komt alleen in aanmerking als de potentiële dichtheid minstens 10% hoger is dan de bestaande. Dit voorkomt verdunning.

### Groeifactoren

Per zichtjaar worden de pandfootprint-per-baan verhoudingen aangepast via jaarlijkse groeifactoren. Deze zijn gedefinieerd in `VariantK.dms` per Jobs6-subsector (bijv. Nijverheid: 1% per jaar, Logistiek: 0.5% per jaar). De groeifactor wordt toegepast over de periode tussen het voorgaande zichtjaar en het huidige:

```
PandFootprint_perJob_zichtjaar = PandFootprint_perJob_vorig × (1 + groeifactor × aantal_jaren)
```

Dit mechanisme modelleert de trend dat industriële en logistieke functies in de loop der tijd meer ruimte per baan innemen. Voor kantoren geldt een apart mechanisme via de kantoorcoeëfficiënt (`m2BVO_job_Kantoor_groeifactor`), die de thuiswerkeffecten op de m² per baan verdisconteert.

### Thuiswerkverdikking bij kantoren

Voor zakelijke dienstverlening werkt de kantoorcoefficient anders dan de trendmatige groeifactoren hierboven. De verdikkingsfactor volgt uit de verhouding tussen het doel (`VariantK/m2BVO_job_Kantoor`, 17,5 m2 BVO per baan) en de coefficient in het basisjaar (`ModelParameters/Werken/m2BVO_job_Kantoor_Basisjaar`). Die noemer was tot ObjectVision/RSopen#668 de pre-coronawaarde 2020, terwijl de pandvoetafdruk per baan waarop de factor aangrijpt uit het waarnemingsjaar komt; bureaudeling van voor het basisjaar telde daardoor dubbel. De factor is een niveauverschuiving die elk zichtjaar opnieuw op de basisjaarwaarneming wordt gelegd en dus niet compoundt; de zichtjaarketen loopt via `Subsectoren0`, zonder de override.

Tot #668 bestond er daarnaast een tweede kanaal: een eenmalige ophoging van het aantal kantoorbanen in elke bestaande cel (`Thuiswerk_verdikking_ook_op_bestaandekantoren`, nu FALSE). Banen zijn echter exogeen en vormen de claim, dus die ophoging ging rechtstreeks van de restclaim af en zette de kantoorallocatie stil: geen enkele NVM-regio hield een positieve restclaim over.

Sinds #668 landt de bureaudeling in de bestaande voorraad via de schakelaar `KantoorVerdikkingInBestaand` met `KantoorDominantieDrempel` (0,90). Het reguliere potentieel is het omgevingsgemiddelde (max over de eigen cel en de regiogemiddelden, over 2000 m uitgesmeerd) en geen pandcapaciteit; dichte kantoorcellen hadden daardoor een potentieel onder hun eigen stand en konden nooit verdichten, terwijl daar 40 procent van de kantoorbanen stond. Drie ingrepen, alle op cellen waar kantoor in het basisjaar de werkstand domineert (`BaseData/Omgeving/KantoorDominantie`):

* een potentieelvloer van de eigen werkstand maal de verdikkingsfactor in de dichtheidsketen (`DichtheidZichtjaar_T`)
* trede-voorrang boven greenfield (`Tredes/Werken/Zak_dienstverlening`) plus prioriteit 4 in de subsectorkeuze
* het vervallen van de sloopleeftijd- en IBIS-vol-toetsen voor deze subsector in de zichtjaarzeef, want toewijzing is daar verdikking en geen sloop-nieuwbouw

De vloer rekent met de totale werkstand van de cel, omdat een vloer op alleen de kantoorstand pas boven een aandeel van 0,9624 door de dichtheidstoets van 10 procent komt. In een A/B-meting (wonen en werken op NVM, zichtjaar 2040) ging het aandeel nieuwe kantoorbanen op dominante kantoorcellen van 13 naar 71 procent, bij een gelijkblijvende landelijke toename.

### MinimalLandAvailability

De parameter `MinimalLandAvailability` (standaard: 0.40 ha voor stedelijke functies, 0.60 ha voor landbouw) stelt een drempel aan de minimale beschikbare ruimte in een 100m-cel. Bij een celoppervlak van 1 ha betekent 0.40 dat minimaal 40% van de cel onbebouwd moet zijn. Cellen met minder beschikbare ruimte worden restrictief verklaard.

Dit is een van de meest invloedrijke parameters in het model. Lagere waarden leiden tot meer verdichting (het model mag cellen vullen die al grotendeels bebouwd zijn); hogere waarden forceren uitbreiding naar minder bebouwde locaties. De huidige waarden zijn gebaseerd op expert judgement.

## Dichtheid zon en wind

Voor zon en wind worden dichtheden uitgedrukt in megawatt per hectare en zijn ze gebaseerd op technische kentallen, niet op waargenomen waarden.

### Zonne-energie

Het vermogen per hectare wordt ingesteld via `ModelParameters/Zon/Vermogen_ha` en kent drie klassen (laag/midden/hoog). De parameter `ZonCombinerenMetBestaandGroen` in `VariantK.dms` bepaalt of zonnevelden mogen worden gecombineerd met bestaand groen landgebruik. Bij combinatie wordt het vermogen per hectare vermenigvuldigd met `FractieVermogenHaIndienZonCombinerenMetBestaandGroen`.

### Windenergie

De dichtheid van windturbines wordt bepaald door het turbinetype (`TurbineType` in `VariantK.dms`) dat het vermogen per turbine en de benodigde onderlinge afstand specificeert. De ruimtelijke plaatsing volgt een stempelpatroon met instelbare parameters voor aantal rijen, tussenruimte en oriëntatie.

## Verblijfsrecreatie

De dichtheid voor verblijfsrecreatie (recreatiewoningen per hectare) wordt afgeleid uit waargenomen dichtheden per regio, analoog aan de werkdichtheid. Er worden geen ontwikkelpakketten of groeifactoren toegepast.

## Overzicht parameters

| Parameter | Sector | Eenheid | Standaard | Effect |
|-----------|--------|---------|-----------|--------|
| MinimumDichtheid_EG | Wonen | woning/ha | 20 | Ondergrens dichtheid eengezins |
| MinimumDichtheid_MG | Wonen | woning/ha | 35–40 | Ondergrens dichtheid meergezins |
| MaxDichtheidInMooiLandschap | Wonen | woning/ha | 100 | Bovengrens in mooi landschap |
| MaxDichtheidInZeerMooiLandschap | Wonen | woning/ha | 50 | Bovengrens in zeer mooi landschap |
| DichtheidFactorGeneriek | Wonen/Werken | factor | 1.00–1.20 | Generieke vermenigvuldigingsfactor |
| DichtheidFactorOV_* | Wonen/Werken | factor | 1.10–2.00 | Extra dichtheid nabij OV |
| MinimumDichtheidToenameWonen | Wonen | fractie | 0.10 | Min. relatieve verdichting |
| MinimumDichtheidToenameWerken | Werken | fractie | 0.10 | Min. relatieve verdichting |
| MinimalLandAvailability | Wonen/Werken | ha | 0.40 | Min. beschikbare ruimte per cel |
| MinimalLandAvailability_Landbouw | Landbouw | ha | 0.60 | Idem voor landbouw |
| Groeifactor (per subsector) | Werken | per jaar | 0.00–0.01 | Jaarlijkse groei m²/baan |
| Vermogen_ha | Zon | MW/ha | instelbaar | Vermogen per hectare zon |

## De inbreidingsindicator

Naast de dichtheid zelf rapporteert het model welk deel van de nieuwe woningen binnen bestaand bebouwd gebied terechtkomt. Die indicator staat onder `/Indicatoren/<casus>/Zichtjaren/<jaar>/Inbreiding` en levert twee landelijke fracties:

| Indicator | Betekenis |
|---|---|
| `FractieWoningenErbijInBestaandBebouwdGebied` | Aandeel van de woningen die erbij zijn gekomen, dat in bestaand bebouwd gebied ligt |
| `FractieWoningenErbijInBestaandGroenInBestaandBebouwdGebied` | Idem, maar op cellen die in het basisjaar groen waren binnen dat bebouwde gebied |

Beide delen bruto door bruto: de teller en de noemer tellen alleen de toename per cel (`WoningenErbij`), niet het netto verschil. Met het netto verschil kantelt de maat zodra er ergens gesloopt wordt en kan hij zelfs negatief worden. De netto verandering binnen bestaand bebouwd gebied staat er los naast als `NettoVeranderingInBestaandBebouwdGebied`; dat is een zinnig getal op zichzelf, maar geen inbreidingsaandeel.

Bestaand bebouwd gebied is hier `BegrenzingBebouwdGebied`, de eigen afleiding per peiljaar (`ModelParameters/BegrenzingBebouwdGebied_jaar`; in NL2120 het peiljaar 2022). Die begrenzing verving het VROM-raster uit 2003 en de oudere unie die elke cel met een woning of werklocatie meetelde, waardoor verspreide bebouwing als bebouwd gebied gold. Let op dat de verstedelijkingsindicator in [[Grondgebruiksverandering]] een andere afbakening gebruikt, de bevolkingskernen van 2011.

Het peiljaar raakt meer dan deze indicator alleen: via de grondproductiekosten werkt het door in de residuele waarde en daarmee in de allocatie zelf. Van peiljaar wisselen vraagt dus een volledige herberekening van alle zichtjaren.
