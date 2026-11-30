## Overzicht
De RuimteScanner is opgebouwd als een modulair GeoDMS-model waarin ruimtelijke datasets en berekeningen zijn georganiseerd in een hiërarchische containerstructuur.  De programmatuur beschrijft de logische relaties tussen domeinen (ruimtelijke eenheden), datasets (bronbestanden) en functies (afgeleide indicatoren en allocatieregels).  

Met programmatuur wordt hier bedoeld: de modelinterne programmatische structuur en logica binnen GeoDMS, niet de softwareapplicatie zelf.

Het model bestaat uit vier hoofdcomponenten:
1. Modelcontainers: classificaties, parameters, configsettings en exportsettings.
2. Datacontainers: inlezen en voorbewerken van externe data; SourceData, BaseData, VariantData.
3. Rekencontainers: het allocatieproces.
4. Outputcontainers: indicatoren, aggregatie, analyse en export.

## Containerstructuur en logica
De RuimteScanner volgt de standaard GeoDMS-opzet, bovenop de generieke setup (zie [naming conventions](https://github.com/ObjectVision/GeoDMS/wiki/Naming-conventions#typical-setup)).  
Hieronder wordt de containerstructuur en bijbehorende logica kort toegelicht.

- Modelparameters: bevat alle modelbrede instellingen die in elke variant gelden.  
- Variantparameters: bevat instellingen die variant-specifiek zijn; voor elke variant staan de waarden naast elkaar, waarbij alleen de waarde van de gekozen variant wordt gebruikt.  
- CaseClassifications: sommige classificaties zijn variant-specifiek. Vanuit deze container worden subsets van de relevante classificaties afgeleid.  
- PrivData: bevat uitsluitend data die niet openbaar beschikbaar is. In een publieke versie worden deze items waarschijnlijk rood; dat is geen probleem, want ze worden dan niet aangeroepen.  
- SourceData: inlezen van brondata. Hier worden zo min mogelijk aanpassingen aan de oorspronkelijke data gedaan.  
- BaseData: combineert en bewerkt de brondata om de gewenste modeldoelen te kunnen berekenen. Deze gegevens zijn nog niet variant-specifiek.  
- VariantData: bevat per variant de data die van de variant afhangen: de claims, de zeef, de geschiktheid (suitability), het bouwregime, de restricties en stimuli, de exogene oplegging en de sloop.  
- Allocatie: doorloopt het allocatieproces (per zichtjaar, per sequentie, per sector-alloc-regio, per iteratie en per subsector) en schrijft de resultaten weg.  
- Indicatoren: leest de ontkoppelde allocatieresultaten in en berekent een reeks indicatoren en statistieken.  
- PostAllocAnalyses: bevat aanvullende analyses op de allocatieresultaten. Deze staan los van de kern-engine van het model, om die overzichtelijk en schoon te houden.  
- CommitChecks: parameters die via ExplicitSuppliers de hele rekenketen laten doorrekenen, van de ontkoppelde basedata en variantdata tot het eerste zichtjaar en de claimrealisatie; zo blijkt snel of het model in een keer doorloopt.  
- Diagnose: het controleharnas, met de controlewaarden en hun normen in de tabellen `Checks` en `ChecksBasisjaar` en de thematische uitdraaien.  
- WritePrivData: genereert ontkoppelde priv-data (alleen beschikbaar wanneer je de privdata hebt).  
- WriteBaseData: ontkoppelt alle benodigde basedata. Dit bespaart rekentijd tijdens modellering of exploratief rekenen, en is herbruikbaar bij het doorrekenen van meerdere varianten, omdat de basedata voor elke variant gelijk is.  
- WriteVariantData: ontkoppelt alle benodigde variantdata. Dit versnelt modellering en exploratief rekenen doordat variantdata slechts één keer wordt opgebouwd.  
- WriteAllocatie: hulpcontainer voor een verkort pad naar het genereren van allocatieresultaten.  

## Allocatie-logica en iteraties
Het allocatieproces wordt op meerdere momenten gestart (per zichtjaar, per sequentie, per sector-alloc-regio, per iteratie en per subsector). De hiërarchie is als volgt:

- Zichtjaren: per zichtjaar wordt het model opnieuw uitgevoerd, vanuit de stand van het vorige zichtjaar.
- Sequenties: binnen een zichtjaar vinden meerdere sequenties plaats (`ModelParameters/Advanced/Default_NrOfSequences`), zodat wat in de ene sequentie wordt verdrongen in de volgende opnieuw kan worden gealloceerd.
- Sector-alloc-regio’s: binnen elke sequentie wordt per regel van de allocatievolgorde (`ModelParameters/SectorAllocRegioTabel`) gealloceerd, bijvoorbeeld wonen per stadregio. De container heet naar regio en sector, zoals `Stadregio_Wonen`.
- Iteraties: binnen een sector-alloc-regio draait de allocatie een vast aantal iteraties, waarin elke iteratie de restclaim van de vorige verder vervult.
- Subsectoren: binnen elke iteratie wordt per subsector gealloceerd, bij wonen per woningtype en eigendomsvorm.

Deze structuur komt één-op-één terug in de modelhiërarchie:

`/Allocatie/WLO_hoog_BAU/Zichtjaren/Y2050/Sequences/Seq_0/SectorAllocRegios/Stadregio_Wonen/Iters_Normaal/Iter_0/Subsectoren/eengezins_VrijeSector`

## CompactedDomain
De RuimteScanner maakt gebruik van een gecomprimeerd domein om geheugengebruik en rekentijd te beperken. Het grid zelf beslaat de omhullende rechthoek van het studiegebied met een marge van 5 km. `CompactedAdminDomain` en `CompactedAllocDomain` houden daarvan alleen de cellen binnen de grens van het studiegebied over (`IsCompactedDomain`), zodat de allocatie niet rekent over cellen die er nooit toe doen.

De selectie wordt gemaakt op het grovere grid van 100 meter (`AllocDomain`); een cel van 25 meter (`AdminDomain`) hoort erbij als haar cel van 100 meter erbij hoort. Zo valt er geen losse 25m-cel buiten een 100m-cel die wel meedoet.
