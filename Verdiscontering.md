Terug naar [[Effectmodules en indicatoren]]

------

Bedragen in het model staan in prijzen van het basisjaar maar vallen in de toekomst. Een uitkoopbedrag in 2040 en een schadepost in 2120 zijn zonder verdiscontering niet met elkaar en niet met het basisjaar te vergelijken. Daarom heeft elke kosten- en waarde-indicator sinds [issue #651](https://github.com/ObjectVision/RSopen/issues/651) naast het nominale bedrag een tegenhanger met de netto contante waarde in het basisjaar, herkenbaar aan het achtervoegsel `_NCW`.

De berekening staat in `Templates/Verdiscontering_T.dms` en wordt per zichtjaar geinstantieerd als `/Indicatoren/<casus>/Zichtjaren/<jaar>/Verdiscontering`. Het sjabloon staat los in `Templates` en niet onder `Indicatoren`, omdat ook de geschiktheid het aanroept voor de funderingsschade.

## De termijnstructuur

De voeten volgen de landelijke MKBA-richtlijn (Rapport Werkgroep discontovoet 2025), die geen enkele voet voorschrijft maar een termijnstructuur: een hogere voet tot de horizongrens en een lagere daarna.

| Parameter | Waarde | Betekenis |
|---|---|---|
| `Discontovoet_TotHorizonGrens` | 2,8 % | Reele voet voor kosten en baten tot en met de horizongrens |
| `Discontovoet_NaHorizonGrens` | 1,8 % | Reele voet voor de jaren daarna |
| `DiscontoHorizonGrens` | 35 jaar | Waar de richtlijn van de eerste naar de tweede voet overgaat, geteld vanaf het basisjaar |
| `VerdisconteerIndicatoren` | TRUE | Staat de verdiscontering aan. Op FALSE is elke factor 1 en is elke NCW-indicator gelijk aan zijn nominale tegenhanger, zodat het effect zichtbaar te maken is zonder twee runs te vergelijken |

Dat de voet na 35 jaar daalt is precies waarom dit voor een horizon tot 2120 uitmaakt. Bij een vlakke 2,8 procent zou een euro in 2120 nog 6,9 cent waard zijn, met de termijnstructuur 12,6 cent. Voor 2060 maakt het weinig uit: 36,0 tegen 36,7 cent.

## Drie soorten bedragen

Een bedrag hoort de factor te krijgen van het jaar waarin het optreedt, en dat is niet voor elke indicator het zichtjaar zelf. Het sjabloon levert daarom twee factoren, en de indicatoren gebruiken ze op drie manieren.

Een waardering van een toestand op een moment krijgt `Verdiscontering/Factor`, de contantewaardefactor van dit zichtjaar. Dat geldt voor de overstromingsschade bij een doorbraak in dit zichtjaar en voor de waarde van de woningvoorraad.

Een eenmalige uitgave of opbrengst bij een gebeurtenis krijgt de factor van het zichtjaar waarin die gebeurtenis viel. Uitkoop, sloop en de bouw van een woning zijn zulke posten, en ze zijn cumulatief sinds het basisjaar. De netto contante waarde wordt daarom per periode opgebouwd: alleen wat er in deze periode bijkwam krijgt de factor van dit zichtjaar, opgeteld bij de netto contante waarde van het vorige zichtjaar. Dat cohortmechanisme is het verschil met de nominale reeks, waar alles bij elkaar wordt opgeteld ongeacht wanneer het viel.

Een jaarlijkse stroom over een periode krijgt `Verdiscontering/PeriodeFactor`, de som van de contantewaardefactoren over de jaren van die periode. De emissiekosten in [[CO2 uitstoot veengebieden]] werken zo: een bedrag per jaar maal die factor is de contante waarde van de hele periode. Zonder verdiscontering is die factor gewoon het aantal jaren van de periode.

Let op de wisselwerking met de tijdstap. Met `AlleenEindjaar` op TRUE bestaat er maar een periode, en dan valt alles noodgedwongen op het eindjaar; het cohortmechanisme heeft dan geen cohorten meer om te onderscheiden. Zie [[Tijdsdynamiek]].

## Waar het terugkomt

| Indicator | Soort bedrag |
|---|---|
| [[Overstromingsschade]] | Toestand op een moment, drie watersystemen elk met een NCW-kaart |
| [[Woningwaarde nieuwbouw]] | Eenmalig bij oplevering, cumulatief per cohort |
| [[Woningwaarde agv groenveranderingen]] | Toestand op een moment: hoeveel de voorraad in dit zichtjaar meer of minder waard is, drie NCW-kaarten |
| [[Uitkoop en sloopkosten|Uitkoop-en-sloopkosten-nieuwe-natuur]] | Eenmalig bij uitkoop of sloop, cumulatief per cohort, zowel voor nieuwe natuur als voor waterberging in het veen |
| [[CO2 uitstoot veengebieden]] | Jaarlijkse stroom over de periode |
| [[Funderingsschade]] | Eenmalig op het jaar waarin de schade zichtbaar wordt; deze post zit in de geschiktheid en niet in de indicatorenlijst |

De NCW-kaarten staan naast de nominale in de exportbundel, met hun eigen bestandsnaam.

## Aandachtspunten

- De factor rekent vanaf `Model_StartYear`, het basisjaar van het model. Wie uitkomsten van twee runs met een verschillend basisjaar naast elkaar legt, vergelijkt contante waarden op verschillende peildata.
- De richtlijn kent naast de standaardvariant ook voeten voor risicovolle en voor onomkeerbare effecten. Die keuze is hier niet gemaakt: alle posten krijgen dezelfde termijnstructuur.
- Verdiscontering is geen weging tussen indicatoren. Ze maakt bedragen in de tijd vergelijkbaar, niet euro's uit verschillende effectmodules onderling optelbaar; over dubbeltelling tussen indicatoren zegt ze niets.
