Terug naar [[Effectmodules en indicatoren]]

------

Deze indicator telt per cel hoeveel woningen er in een periode zijn bijgebouwd en hoeveel er op diezelfde cellen zijn verdwenen, uitgesplitst naar woningtype (WP4). Hij staat per casus en per zichtjaar onder `/Indicatoren/<casus>/Zichtjaren/<jaar>/SloopNieuwbouwWonen`, met de berekening in `Templates/Indicatoren/SloopNieuwbouwWonen.dms`.

Anders dan [[Woningwaarde nieuwbouw]], dat de cumulatieve voorraadtoename sinds het basisjaar waardeert, gaat het hier om de stroom in een periode: wat er tussen het vorige en dit zichtjaar is gebouwd en gesloopt.

## Welke cellen tellen mee

Een cel telt mee wanneer zij in dit zichtjaar een gealloceerde subsector draagt en aan het begin van de periode nog niet vastlag. In het eerste zichtjaar is die beginstand de startstaat inclusief BAG-nieuwbouw. Of een cel vastligt hangt aan de subsector: alles wat het model bouwt legt de cel vast, landbouw niet, want die sector wordt elk zichtjaar opnieuw gealloceerd. Een gewas op de vorige stand betekent dus niet dat de cel bezet was, en een woning op voormalige landbouwgrond telt gewoon als nieuwbouw.

De aanname daarachter komt uit de allocatie: een cel die in een periode is vastgelegd, wordt in een latere periode niet nog eens gealloceerd (#735). Zonder die aanname zou een tweede ontwikkeling op dezelfde cel als nieuwbouw en als sloop dubbel meetellen.

## De twee grootheden

| Grootheid | Definitie |
|---|---|
| `Nieuwbouw/<WP4>` | De dichtheid van het gealloceerde ontwikkelpakket maal het celoppervlak, voor de cellen die deze periode zijn ontwikkeld, toegerekend aan het woningtype van het pakket |
| `Sloop/<WP4>` | De woningen die op diezelfde cellen in de startstaat stonden, per woningtype |

De startstaat is hier de basisjaarvoorraad plus de waargenomen BAG-nieuwbouw en min de waargenomen BAG-sloop tussen het basisjaar en de recentste BAG-jaargang, met de pijplijn van vergunde bouw en sloop (`StartState_metBAGSloopNieuwbouwWonen`). De sloop in deze indicator is dus de sloop die bij herontwikkeling hoort: bestaande woningen die wijken voor een nieuw ontwikkelpakket. Of een cel met bestaande woningen daarvoor in aanmerking komt beslist de zeef, met de sloopbescherming op pandleeftijd en voor wonen de ondergrens op het exploitatiesaldo; zie [[Beschikbaarheid]]. Welke van die cellen het model kiest, beslist het exploitatiesaldo, waarin de verwervings- en sloopkosten van de bestaande panden over het kadastrale perceel zijn uitgesmeerd; zie [[Sloop en herbouw|Uitwerking-wonen#sloop-en-herbouw]] bij de uitwerking van wonen. Sloop die uit het beleid volgt, zoals het leegmaken van gebieden voor nieuwe natuur of voor waterberging in het veen, loopt niet via de allocatie en staat in [[Uitkoop en sloopkosten|Uitkoop-en-sloopkosten-nieuwe-natuur]].

Naast het aantal woningen bestaat de nieuwbouw ook in woonoppervlakte (`Nieuwbouw_opp`), langs dezelfde weg maar met de woonoppervlakte van het pakket in plaats van de dichtheid. Die variant wordt niet weggeschreven. De oppervlaktetegenhanger van de sloop staat uitgeschakeld in de configuratie.

## Met of zonder de waargenomen BAG-periode

De container `InclBAGnb` telt in het eerste zichtjaar de waargenomen BAG-nieuwbouw en BAG-sloop erbij. In latere zichtjaren gebeurt dat niet, want die gerealiseerde voorraad zou dan elk zichtjaar opnieuw meetellen. Wie de gemodelleerde ontwikkeling wil zien, leest de gewone containers; wie de totale ontwikkeling sinds het basisjaar wil zien, leest `InclBAGnb`. De landelijke totalen per woningtype (`PerNL`) staan alleen onder `InclBAGnb`.

## De vervangingsstroom

Naast de sloop bij herontwikkeling kent het model een vervangingsstroom: woningen van de bestaande voorraad die worden gesloopt en op dezelfde plek in hetzelfde type en aantal terugkomen. In de BAG van 2013 tot en met 2024 was dat bijna twee derde van de sloop op locaties met sloop en nieuwbouw, maar omdat de voorraad er niet door verandert, ziet een allocatie op netto claims haar niet (#859). Het model boekt haar daarom als stroom naast de allocatie, en niet in deze indicator.

De stroom rekent met een jaarlijkse vervangingskans per bouwperiode van het pand, de klassen van het hedonische prijsmodel (`ModelParameters/Wonen/Vervanging`). Per cel is de kans het gemiddelde over de woningen van het basisjaar (`BaseData/Suitabilities/Wonen/Vervanging/Kans`), en de beginstand van de cel dunt daarmee exponentieel uit vanaf het basisjaar. Alleen de beginstand wordt vervangen, en alleen op cellen die het model niet aanraakt: wat het model zelf bouwt wordt nooit vervangen, en de BAG-nieuwbouw in de beginstand deelt de kans van haar cel. De klasse vanaf 2002 heeft kans nul, omdat de gemeten vervanging daar vooral uit correcties in de registratie van jonge panden bestaat. De kansen zijn landelijk, want gemeten per stedelijkheidsklasse verschillen ze weinig en niet eenduidig.

De stroom komt op twee plekken terug:

- In de levering aan Hestia, `SloopNieuwbouwPerWoningtype`, staan de vervangen woningen per periode in de sloopkaart en in de nieuwbouwkaart van hetzelfde type, op de cellen die het model in die periode niet aanraakt, zodat Hestia ze met een nieuw bouwjaar ziet. Een op een, want de stand kent geen krimp bij vervanging; met minder woningen terugbouwen zou de balans tussen stand en stromen breken.
- In de verwervingskosten van woningen in het exploitatiesaldo, want een vervangen woning koopt het model terug als nieuwbouw. De verwervingskosten gaan omhoog met het aandeel van de voorraad dat voor het begin van de periode is vervangen, maal de waardeverhouding van nieuw tegen oud (`BaseData/Suitabilities/Wonen/Vervanging/Waardefactor`). In het eerste zichtjaar is die factor een. Zie [[Exploitatiesaldo wonen|Exploitatiesaldo-wonen]].

De zeef kent de vervanging niet: een cel met vervangen woningen houdt in de sloopbescherming op pandleeftijd het bouwjaar van het basisjaar. De rij `vervanging_per_jaar` in `ChecksBasisjaar` van het diagnoseharnas bewaakt wat de kansen samen op de voorraad van het basisjaar geven. De levering aan Hestia telt ook op andere punten anders dan deze indicator: zonder de waargenomen BAG-periode, met de opgelegde sloop, en zonder sloop van de woningen die blijven staan wanneer werken een cel als verdikking wint.

## Uitvoer

Vier kaarten per casus en zichtjaar in `%LocalDataProjDir%/Indicatoren/<casus>/`:

| Bestand | Inhoud |
|---|---|
| `NieuwbouwWonen_<jaar>_Won_<studiegebied>.tif` | Gemodelleerde nieuwbouw in deze periode |
| `SloopWonen_<jaar>_Won_<studiegebied>.tif` | Gesloopte bestaande woningen op die cellen |
| `NieuwbouwWonen_InclBAGnb_<jaar>_Won_<studiegebied>.tif` | Idem, in het eerste zichtjaar inclusief de waargenomen BAG-nieuwbouw |
| `SloopWonen_InclBAGnb_<jaar>_Won_<studiegebied>.tif` | Idem voor de sloop |

Deze indicator zit niet in de exportbundel van `Templates/Indicatoren_T/Export.dms`. De bestanden verschijnen dus alleen wanneer het item zelf wordt opgevraagd, bijvoorbeeld vanuit de GUI of via een gerichte run.

## Aannames en beperkingen

- De nieuwbouw komt uit de kenmerken van het gealloceerde ontwikkelpakket, niet uit het verschil in voorraad. Bij BAG-nieuwbouwcellen dragen die kenmerken de inrichting van een volledig ontwikkelde cel; zie [[BAG nieuwbouw in details|BAG-nieuwbouw-in-details]].
- De sloop kijkt naar de voorraad in de startstaat en niet naar de stand van het vorige zichtjaar. Dat klopt zolang een cel maar een keer wordt ontwikkeld, wat precies de aanname hierboven is.
- Sloop uit exogene oplegging zit hier niet in, en sloop bij herontwikkeling zit niet in de uitkoop- en sloopkosten. De twee indicatoren zijn complementair en overlappen niet.
- De vervanging van de bestaande voorraad zit hier niet in; zie de paragraaf daarover hierboven.
