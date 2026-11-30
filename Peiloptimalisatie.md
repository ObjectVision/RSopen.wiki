De peiloptimalisatie is een post-allocatie analyse die per peilgebied bepaalt welke variant maatschappelijk optimaal is wanneer zowel de opbrengsten van het grondgebruik als de kosten van CO2-emissie uit veenoxidatie worden meegerekend.

De analyse staat in `cfg/main/PostAllocAnalyses/PeilOptimalisatie.dms` en rekent over de variantenlijst van `VariantK`. Geen batchscript vraagt haar op, dus zij draait alleen op aanvraag. Zij leest de kaarten die de indicatoren per casus wegschrijven; wat er nog openstaat, staat in de opmerkingen bovenin het bestand en onderaan deze pagina. De variantnamen WBS en Transformeren hieronder komen uit de Ruimtelijke Verkenningen 2023. De varianten van de huidige toepassing, en hoe die in peilbeheer verschillen, staan op [[Toepassing NL2120|Toepassing-NL2120]].

### Achtergrond

In het westelijk en noordelijk veenweidegebied van Nederland veroorzaakt ontwatering van landbouwgrond bodemdaling en CO2-emissie door veenoxidatie. Waterschappen regelen het slootwaterpeil per peilgebied. In de opzet van de Ruimtelijke Verkenningen 2023 veronderstelde elke variant een ander peilbeheer: in BAU bleef het huidige lage peil gehandhaafd ten gunste van gangbare landbouw, in WBS werd het peil gedeeltelijk opgezet en in Transformeren werd vergaand vernat ten gunste van paludicultuur en CO2-reductie.

Het peilbeheer heeft twee tegenstrijdige effecten: een lager peil leidt tot hogere agrarische opbrengsten maar ook tot meer CO2-emissie; een hoger peil leidt tot lagere opbrengsten maar minder emissie. De peiloptimalisatie bepaalt per peilgebied de variant waarbij het nettoresultaat (NPV grondgebruik minus NPV CO2-emissie) maximaal is.

### Methodiek

De analyse verloopt in vier stappen.

In stap 1 worden per variant, per boervariant en per zichtjaar de landgebruikskaarten en de bijbehorende NPV-kaarten ingelezen, zoals het gewone allocatiemodel ze per casus wegschrijft. Per cel is dus bekend welk landgebruik er is gealloceerd en wat de NPV van dat grondgebruik is. De boervariant staat niet in de bestandsnamen aan de schrijfkant, dus alle boervarianten lezen hetzelfde bestand.

In stap 2 wordt per variant en per zichtjaar de NPV van de CO2-emissie berekend. De CO2-emissie wordt bepaald op basis van SOMERS (een extern emissiemodel voor laagveen) en uitgedrukt in ton CO2 per cel. Deze emissie wordt vervolgens beprijsd. Omdat er onzekerheid bestaat over zowel de emissieniveaus als de CO2-prijs, worden twaalf combinaties doorgerekend: drie emissieniveaus (Minimum, Mediaan, Maximum) maal de vier prijsreeksen van WLO 2025 (LaagSnel, LaagVertraagd, HoogSnel, HoogVertraagd). De prijzen staan per reeks op vier ankerjaren in `ModelParameters/Landbouw/CO2_Prijs` en worden per jaar lineair geïnterpoleerd. De kostenkaarten komen uit de indicator `SOMERS_CO2_laagveen` (`Templates/Indicatoren/SOMERS_CO2_T.dms`).

In stap 3 wordt per cel het NPVTotaal berekend als:

```
NPVTotaal = NPVGrondgebruik - NPVCO2Emissie
```

Hierin zit dus de afweging: hogere agrarische opbrengsten (lager peil, hogere NPV grondgebruik) worden verminderd met hogere CO2-kosten (lager peil, hogere emissie). Per peilgebied worden deze NPV-waarden gesommeerd.

In stap 4 wordt per peilgebied de variant gekozen die de hoogste totale NPV oplevert:

```
OptimaleVariant = ArgMax over varianten van NPVTotaalPerPeilgebied
```

Dit levert per peilgebied een kaart op die aangeeft welke variant maatschappelijk optimaal is gegeven de aangenomen CO2-prijs en emissieniveaus.

### Onzekerheidsdimensies

De analyse wordt herhaald over alle combinaties van de volgende onzekerheden:

| Dimensie | Waarden |
| --- | --- |
| Scenario | De scenario's uit `ScenarioK`, standaard alleen WLO_hoog |
| Boervariant | RationeleBoer, IntermediateBoer, ConservatieveBoer |
| Variant | De variantenlijst uit `VariantK` |
| Zichtjaar | De zichtjaren van het model |
| CO2-emissieniveau | Minimum, Mediaan, Maximum |
| CO2-prijs | LaagSnel, LaagVertraagd, HoogSnel, HoogVertraagd (WLO 2025) |

De combinatie van deze dimensies wordt vastgelegd in vier "context-units":

- GrondgebruikContext: Scenario x BoerVariant x Variant x Zichtjaar
- CO2KostenContext: Scenario x Variant x Zichtjaar x EmissieK x PrijsK
- AggregatieContext: Scenario x BoerVariant x Variant x Zichtjaar x EmissieK x PrijsK
- OptimalisatieContext: Scenario x BoerVariant x Zichtjaar x EmissieK x PrijsK

De optimalisatie vindt plaats over OptimalisatieContext: per combinatie van scenario, boervariant, zichtjaar en CO2-aannames wordt de beste variant gekozen.

### Resultaten

Het script produceert de volgende resultaten:

- Optima/Variant: per peilgebied de optimale variant (als index op VariantK)
- Optima/VariantPerGrid: dezelfde kaart op cel-niveau (via lookup van het peilgebied)
- Optima/Grondgebruik: de landgebruikskaart die hoort bij de optimale variant per peilgebied
- Optima/NPVGrondgebruik: de NPV van het grondgebruik onder de optimale variant
- Optima/NPVCO2Emissie: de NPV van de CO2-emissie onder de optimale variant
- Optima/NPVTotaal: het nettoresultaat (grondgebruik minus CO2) onder de optimale variant

### Beperkingen en openstaande punten

De huidige implementatie is een post-hoc vergelijking: de allocatie vindt plaats per variant zonder dat de CO2-kosten meewegen in de suitability van de boer. De boer ziet de CO2-prijs niet wanneer hij zijn gewas kiest. Dit betekent dat het model geen endogene reactie van boeren op CO2-beprijzing modelleert. Een mogelijke verbetering is om de CO2-kosten als kostenpost in de NPV-berekening op te nemen (in Dairy_T of Akkerbouw_T), zodat de boer reageert op CO2-beprijzing door zijn gewaskeuze aan te passen.

Openstaande technische punten (uit de TODO-lijst in de code):
- BeregeningScenarios worden nog niet meegenomen in de NPV van het grondgebruik
- Consistentie controleren tussen de vooronderstellingen over slootwaterpeil en grondwaterstand in de CO2-emissieberekening en de opbrengstdervingsberekening
- CO2-emissie lokaal afkappen op basis van dikte veenpakket of hoeveelheid CO2 in de ondergrond
- Controleren waarom de NPV van landbouw in WBS hoger uitvalt dan in BAU
- Resultaten aggregeren naar tabel voor presentatie
- Afkappen op agrarisch grondgebruik in het zichtjaar, om interferentie met stedelijke allocatie te voorkomen
- Of de boervariant in de bestandsnaam aan de schrijfkant hoort, of uit de context van de analyse moet

### Bronbestanden

| Bestand | Locatie | Beschrijving |
| --- | --- | --- |
| PeilOptimalisatie.dms | cfg/main/PostAllocAnalyses/ | Hoofdscript met alle context-definities en berekeningen |
| SOMERS CO2-emissiekaarten | SourceData/ | Extern gegenereerde emissieniveaus per variant |
| CO2-prijzen | ModelParameters/Landbouw/CO2_Prijs | vier WLO-reeksen op vier ankerjaren, in euro per ton CO2 |
| Peilgebieden | SourceData/Landbouw/Peilgebieden | Gebiedsindeling waarop de optimalisatie plaatsvindt |

### Literatuur

- Sen, Verhoeven en Weikard (2025). Sinking peatlands: Optimal control of subsidence. American Journal of Agricultural Economics 108(3), 926-953. Dynamische optimalisatie van grondwaterpeilpaden in NL veenweiden, vergelijking van myopisch vs. forward-looking beleid.
- Weng et al. (2023). Quantifying co-benefits of water quality policies. American Journal of Agricultural Economics 106(2), 547-572. Template voor de koppeling van een economisch keuzemodel van boergedrag aan een biogeochemisch model met feedbackloops.
- Freeman et al. (2022). Responsible agriculture must adapt to the wetland character of mid-latitude peatlands. Global Change Biology 28(12), 3795-3811. Overzicht van strategieen voor natte landbouw, inclusief paludicultuur en gereduceerde drainage-intensiteit.
