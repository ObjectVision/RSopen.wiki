## Doel en toepassingsgebied
De Ruimtescanner is een ruimtelijk modelinstrument dat op nationaal en regionaal niveau de verdeling van ruimtevraag en -aanbod simuleert binnen beleidsmatige en fysieke randvoorwaarden.  
Het model wordt ingezet voor beleidsverkenningen en ruimtelijke analyses waarin inzicht gewenst is in:
- de ruimtelijke consequenties van woningbouw- en werklocatieprogramma’s,  
- de invloed van planologische restricties en milieuzonering,  
- de verdeling van uitbreidingslocaties over Nederland onder verschillende beleidsaannames.  

De Ruimtescanner is niet bedoeld voor voorspellingen op perceelsniveau of detailplanning, maar voor strategische verkenningen op schaalniveaus zoals Provincie's, COROP-regio’s, en gemeenten.

---

## Generieke aannames en beperkingen

| Thema | Aannames / Beperkingen |
|--------|------------------------|
| Modeldoel | Het model simuleert nieuwbouw en uitbreidingslocaties. Transformatie en herstructurering van bestaande voorraad worden niet expliciet gemodelleerd. |
| Inputafhankelijkheden | De Ruimtescanner is afhankelijk van externe modellen, met name [[TIGRIS]] (vraag- en aanbodschattingen per regio en functie) en CBS-bestanden voor ruimtegebruik, en Kadaster voor gebouwen (woningvoorraad). |
| Restricties | Planologische en fysieke beperkingen (Natura 2000, water, veiligheidszones) worden als statisch behandeld; beleid kan dus niet endogeen wijzigen. |
| Expert judgement | Restricties en plancapaciteit zijn deels geïnterpreteerd op basis van expert judgement, o.a. voor hard/zacht-classificatie, mengbaarheid en milieucategorie. |
| Grenseffecten | Buitenlandse gebieden worden niet gemodelleerd; ruimtevraag nabij landsgrenzen kan daardoor worden onderschat. |
| Pull-factoren (OV, voorzieningen) | Bereikbaarheid en stedelijke aantrekkelijkheid worden meegenomen via indicatoren als de UAI, maar de effecten zijn empirisch afgeleid en niet endogeen. Onzekerheid bestaat over de gevoeligheid voor bereikbaarheid, met name bij toekomstige OV-projecten. |
| Beleid en feedback | Beleidsreacties op ruimtedruk (zoals aanpassing van restricties of programmering) zijn niet dynamisch; het model neemt beleid als gegeven. |
| Sectorale interactie | Concurrentie tussen functies (wonen, werken, verblijfsrecreatie, etc.) wordt beperkt gemodelleerd; allocatie verloopt per sector, met prioriteitsregels maar zonder prijsmechanisme. |
| Tijdsdimensie | Het model werkt met statische of scenario-afhankelijke invoer per tijdvak (bijv. 2030, 2040, 2050), zonder tussentijdse dynamiek of marktfeedback. Maar wel met een padafhankelijkheid in de allocatie, i.e. in één keer naar 2050 rekenen geeft andere resultaten dan met tussenstappen per decade rekenen. |

---

## Modelgedrag ten opzichte van waarnemingen en systeemkennis
De Ruimtescanner reproduceert patronen die in lijn zijn met algemene kennis over ruimtelijke ontwikkeling in Nederland:
- Concentratie van woningbouw nabij bestaande stedelijke kernen en infrastructuur.  
- Beperking van groei in gebieden met strikte restricties (Natura 2000, water, veiligheidszones).  
- Clustering van bedrijvigheid langs snelwegen en bestaande terreinen.  

De modeluitkomsten sluiten goed aan bij waargenomen trends in recente plan- en bouwstatistieken op regionaal niveau, maar kunnen lokaal afwijken door:
- niet-gemodelleerde lokale beleidskeuzes,  
- beperkte precisie van invoerbestanden (plancapaciteit, restricties),  
- en de afwezigheid van marktmechanismen.

---

## Belangrijkste onzekerheden
1. Beleidsontwikkeling – toekomstige versoepeling of aanscherping van restricties (bijv. stikstof- of natuurbeleid) kan grote invloed hebben, maar is exogeen verondersteld.  
2. Ruimtelijke data – planbestanden en beleidsgrenzen zijn samengesteld uit verschillende bronnen en bevatten interpretatie-onzekerheid.  
3. Elasticiteiten – gevoeligheden van locatiekeuze voor bereikbaarheid en restricties zijn gebaseerd op empirische aannames, niet op calibratie aan marktgedrag.  
4. Externe modellen – onzekerheden in TIGRIS-uitkomsten werken direct door in de Ruimtescanner.  
5. Temporaliteit – gebrek aan dynamische terugkoppeling tussen vraag, aanbod en beleid vergroot onzekerheid over langere tijdshorizonten.

---

## Gebruikssuggesties en beperkingen
De Ruimtescanner is geschikt voor:
- Beleidsverkenningen (bijv. WLO, NOVEX, en klimaatscenario’s);  
- Ruimtelijke impactanalyses op regionaal of nationaal niveau;  
- Vergelijking van beleidsvarianten in termen van ruimtebeslag en verdeling.  

Niet geschikt voor:
- Voorspellingen op perceels- of projectniveau;  
- Waardering van individuele planlocaties;  
- Berekening van grond- of vastgoedprijzen.



