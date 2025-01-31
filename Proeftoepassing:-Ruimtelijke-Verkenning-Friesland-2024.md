Voor [Deltares](https://www.deltares.nl/over-ons) is een afsplitsing van de hoofd branch van RSopen gemaakt voor het studiegebied Friesland waar de focus op landbouw allocatie ligt. Nog steeds zullen er stedelijke claims moeten worden vervuld, maar additioneel zal er ook landbouw worden gealloceerd.

De model code voor dit project is [hier](https://github.com/ObjectVision/RSopen/releases/tag/oplevering_RVF24) te downloaden.

### Aanleiding
Rijk en regio’s hebben te maken met verschillende maatschappelijke opgaven op het raakvlak van water, bodem en ruimtegebruik. In het landelijke gebied gaat het hier bijvoorbeeld om de kosten van waterbeheer, broeikasgasemissies van dalende veenbodems, soortenrijkdom (natuur) en landbouwproductie. Op deze onderling-afhankelijke thema’s is breed geïnformeerd en integraal afgewogen beleid nodig, met oog voor zowel onzekerheden op de lange-termijn (klimaatverandering, veranderende voorkeuren qua natuur en landbouwproductie, etc.) als ruimtelijke verschillen in het hier en nu (bijvoorbeeld bodemtype).

### Doel: naar een nieuwe RSOpen versie, inclusief landbouw en natuur
Ruimtelijke modellen kunnen helpen dit soort beleidsvorming te ondersteunen. In onderhavig project bouwt Deltares aan een dergelijk model. De basis wordt gevormd door RSOpen, de open source versie van de RuimteScanner. Dit model werd tot nu toe vooral toegepast door het Planbureau voor de Leefomgeving (PBL), met name in nationale studies, met een focus op vooral stedelijk ruimtegebruik en, meer recent, energie. In dit project wordt het model doorontwikkeld voor regionale toepassingen op het raakvlak van water, bodem en ruimtegebruik. De focus is hierbij op het landelijke gebied. Landbouw en natuur vormen hierbij twee belangrijke nieuwe ruimtegebruiksklassen.

### Focus: bodem, grondwater, opbrengstenderving en de geschiktheid van plekken voor landbouw en natuur
Bij de definitie van de landbouw- en natuurklassen wordt waar nodig/mogelijk aangesloten bij de zogenaamde [Waterwijzer Landbouw](https://waterwijzerlandbouw.wur.nl/) en [Waterwijzer Natuur](https://www.kwrwater.nl/tools-producten/waterwijzer-natuur/). Deze modellen leiden de potentiële derving van opbrengsten respectievelijk natuurdoelbereik af uit invoer ten aanzien van bodemtype en grondwaterstanden (GxG). Deze derving vormt belangrijke input voor de geschiktheidskaarten die voor deze klassen moeten worden uitgewerkt in de RuimteScanner. Wat betreft landbouw worden deze geschiktheidskaarten verder opgebouwd volgens [Diogo, Koomen & Kuhlman (2015)](https://www.sciencedirect.com/science/article/pii/S0308521X15000797) en [Diogo, Reidsma, Schaap, Andree & Koomen, 2017](https://doi.org/10.1016/j.agsy.2017.06.013). De uiteindelijke geschiktheid van deze klassen wordt hiermee uitgedrukt in termen van de Netto Contante Waarde (of Net Present Value (NPV), en in euro's). 

### De integratie van de nieuwe klassen in het allocatiemechanisme
De nieuwe ruimtegebruiksklassen worden als zogenaamde ‘sectoren’ en, daarbinnen, ‘subsectoren’ (landbouwtypen) aan RSOpen toegevoegd. De ruimtelijke allocatie van landbouw wordt hiermee geïntegreerd met die van de bestaande sectoren in het model: wonen, werken, recreatie, zonne-energie en windenergie. Deltares bepaalt, in overleg met de regio, in welke volgorde de sectoren ruimtelijk worden gealloceerd. Dit is zogenaamde 
(beleids)variant-invoer. De allocatie van de subsectoren binnen de nieuwe sector gebeurt op basis van een discrete allocatieprocedure.

## [[Scenario beschrijving]]

## [[Methode]]

## [[Resultaten|Friesland resultaten]]

## [[Conclusie/discussie]]

In deze proeftoepassing werd het RSOpen model doorontwikkeld en gebruikt om kansrijke agrarische landgebruikstarnsities in Friesland in kaart te brengen. Dit in het licht van de mogelijke toekomstige peilopzet en, dus, vernatting van veenweidegebieden in zogenaamde WBS (Water en Bodem Sturend) scenario's. De belangrijkste modelontwikkeling bestond uit:
1. de toevoeging van een aantal agrarische klassen als landgebruiksopties in de ruimtelijke allocatiemodule, zowel traditioneel (bijvoorbeeld gras en aardappelen) als nieuw/exotisch (bijvoorbeeld rijst of yukon);
2. de beschrijving, per agarische klasse, van de maximale lokale kosten en opbrengsten (onder oprtimale water- en bodemhuishoudkundige condities) en, daarmee, de maximale lokale netto contante waarde;
3. de lokale specificatie van de lokale effecten hierop, via opbrengstenderving, van verzilting;
4. idem t.a.v. peilverhoging en het effect daarvan op grondwaterstanden, via de zogenaamde WaterWijzerLandbouw methodiek;
5. de incorperatie van regionale claims (minima en maxima) ten aanzien van het totale regionale lanmdgebruik van deze klassen;
6. de toevoeging van de SOMERS-effectmodule, waarmee de cumulatieve lokale CO2-emissies uit bodemdaling kunenn worden berekend.
7. de toevoeging avn een preprocessing module waarin bepaald toekomstig groindgebruik opgelegd kan worden aan het model (waterretentiegebieden in dit geval).

De resultaten zijn hierboven beschreven en gepresenteerd aan de provincie Friesland. Dit in het kader van het zogenaamde Laag Nederland 2050 project. De focus van de presentatie was op de kaarten van kansrijk toekomstig ruimtegebruik (en dus niet op bijbehorende CO2 emissies en agrarische opbrengsten). Dit enerzijds gezien de politieke gevoeligheid van deze thema'sin o.a. deze provincie. Een andere reden is het feit dat het hier gaat om een _proef_toepassing. De modelontwikkeling is namelijk nog niet afgerond en dus nog niet gevalideerd.

De belangrijkste punten voor doorontwikkeling en verdere (proef)toepassingen van RSOpen zijn ala volgt.

Empirie:
* Update kentallen t.a.v. agrarische kosten en opbrengsten, incl plausibele transitiekosten, subsidies, recente prijzen etc. (met WUR)

Modelstructuur:
* Natuurklassen toevoegen, afgestemd met de WaterWijzer Natuur en MetaNatuurPlanner (met PBL, WUR, KWR)
* Expliciet rekening houden met verschillende typen agrariers (gedrag), bijv als onderdeel van transitiekosten (met WUR)
* gecombineerde ruimtelijke optimalisatie van zowel landgebruik als peilsttageie, per peilvak, o.b.v. zowel lokale landbouwopbrengsten als broeiklasemissies uit veenoxidatie

SOMERS effectmodule broeikasgasemissies:
* Toevoeging van methaanemissies
* Emissies differentieren naar landgebuikstype (emissies in stedelijk gebied en waterretentiegebieden bijv.)
* Specificeren van de CO2 vastlegging van landgebruikstypen
* hiermee _netto_ broeikasgasemisses berekenen

Nieuwe effectmodules/indicatoren:
*Ecosysteemdiensten (bestuiving, CO2 vastlegging, soortenrijkdom (met PBL en WUR (MNP etc.));
*Bodemdaling en de kosten daarvan op gebouwen en infrastructuur, via het Atlantis model (bodemdaling) en het werk van Deltaris/Arcadis t.a.v de beprijzing daarvan per woonmilieu en inricvhtingsvariant. 
*Stikstofemissies, per landgebruikstype

Nieuwe scenario-invoer:
* Maximale broeikasgasemissies opleggen, per provincie, en hiermee rekening houden in RuimteScanner bij de allocatie van CO2 emitterende grondgebruiksklassen
* Idem voor stikstof emissies

Proeftoepassingen/toetsen (van bovengenoemde actualisaties/uitbreidingen):
* Tweede, verdiepende/verbredende toepassing in Friesland
* Proeftoepassingen in andere provincies dan Friesland, zoals Noord Holland en Noord Brabant, met meer stedelijk gebied en ook (hoge) zandgronden (droge natuur