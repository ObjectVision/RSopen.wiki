# Doel en toepassingsgebied

De Ruimtescanner is een ruimtelijk modelinstrument dat op nationaal en regionaal niveau de verdeling van ruimtevraag en -aanbod simuleert binnen beleidsmatige en fysieke randvoorwaarden. Het model wordt ingezet voor beleidsverkenningen en ruimtelijke analyses waarin inzicht gewenst is in:

- de ruimtelijke consequenties van woningbouw- en werklocatieprogramma’s,
- de invloed van planologische restricties en milieuzonering,
- de verdeling van uitbreidingslocaties over Nederland onder verschillende beleidsaannames.

De Ruimtescanner is niet bedoeld voor voorspellingen op perceelsniveau of voor detailplanning, maar voor strategische verkenningen op schaalniveaus van bijvoorbeeld Provincie's, COROP-regio’s, of Gemeenten.

# Generieke aannames en beperkingen

Thema | Aannames / Beperkingen
-- | --
Modeldoel | Het model simuleert nieuwbouw en uitbreidingslocaties. Transformatie van bestaande voorraad en herstructurering worden niet expliciet gemodelleerd.
Inputafhankelijkheden | De Ruimtescanner is afhankelijk van externe modellen, met name TIGRIS (voor vraag- en aanbodschattingen per regio en functie) en CBS-bestanden voor ruimtegebruik, bodem en woningvoorraad.
Restricties | Planologische en fysieke beperkingen (zoals Natura 2000, water, veiligheidszones) worden als statisch behandeld; beleid kan dus niet endogeen wijzigen. Alleen windturbinezones kunnen in scenario’s variëren.
Expert judgement | Restricties en plancapaciteit zijn deels geïnterpreteerd en gecategoriseerd op basis van expert judgement, o.a. voor ‘hard/zacht’, mengbaarheid en milieucategorie.
Grenseffecten | Buitenlandse gebieden worden niet gemodelleerd; ruimtevraag nabij landsgrenzen kan daardoor worden onderschat.
Pull-factoren (OV, voorzieningen) | Bereikbaarheid en stedelijke aantrekkelijkheid worden meegenomen via indicatoren als OAD en UAI, maar de effecten zijn empirisch afgeleid, niet endogeen. Er is onzekerheid in de gevoeligheid voor bereikbaarheid, zeker bij toekomstige OV-projecten.
Beleid en feedback | Beleidsreacties op ruimtedruk (zoals aanpassing van restricties of programmering) zijn niet dynamisch; het model neemt beleid als gegeven.
Sectorale interactie | Concurrentie tussen functies (wonen, werken, logistiek, etc.) wordt beperkt gemodelleerd; allocatie verloopt per sector, met prioriteitsregels maar zonder prijsmechanisme.
Tijdsdimensie | Het model werkt met statische of scenario-afhankelijke invoer per tijdvak (bijv. 2030, 2050), maar zonder tussentijdse dynamiek of marktfeedback.
