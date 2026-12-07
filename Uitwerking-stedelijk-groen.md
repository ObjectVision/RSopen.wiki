[[Terug|Modelstructuur-op-hoofdlijnen#uitwerking-per-sector]]

De sector stedelijk groen zit in de code van de projecttak dgwb-stad en nog niet in main.

Nieuw stedelijk groen is een gealloceerde sector die parken, stadsbos en blauwgroene parken aanlegt waar woningen te weinig groen in de buurt hebben. De opgave is het groentekort dat de normtoets van de bereikbaarheid van groen meet, en een park komt waar het per euro het meeste van dat tekort oplost. Deze pagina beschrijft de sector en de inrichting van een park, hoe de opgave ontstaat, waar een park mag komen, de geschiktheid en de prijs van een opgelost tekort, de vormtoets, wat een park in de stand, de indicatoren en de landgebruikskaart achterlaat, de parameters en de beperkingen.

De onderdelen die stedelijk groen met de andere sectoren deelt, staan elders: de zeef en de restricties op [[Beschikbaarheid]], de iteratie en het geclusterd alloceren op [[Allocatie procedure in formules|Allocatie-procedure-in-formules]], en de normtoets zelf op [[Bereikbaarheid groen|Bereikbaarheid-groen]].

---

## Sector en inrichting

Stedelijk groen is een eigen sector met een enkele subsector, `Totaal` (`Classifications/Actor/StedelijkGroenK`). De standvariabele is `Ha_StedelijkGroen`, in hectare: een cel die park wordt, is helemaal park. Het groen is geen subsector van wonen, want wonen kiest per cel een ontwikkelpakket en een dichtheid en rekent zijn claim in woningen, terwijl de opgave voor groen een oppervlak is.

Een park legt zijn cel vast, zoals elke sector behalve landbouw (`LegtCelVast`), dus geen andere sector neemt hem in een later zichtjaar over. Een park telt niet als verstedelijking (`IsStedelijk` staat op onwaar).

De sector doet mee in een werkkopie waarvan de allocatietabel `ModelParameters/SectorAllocRegio` een regel voor stedelijk groen heeft (`HasStedelijkGroenSector`), en dan alleen in een variant waarvan `StedelijkGroenClaimWijze` niet op `Geen` staat. Bij `Geen` slaat de allocatie de regel over (`StedelijkGroenClaimActief`).

### Drie inrichtingstypen

Een nieuw park heeft vaste fracties verharding, gras, struik, boom, water en bruin, zoals een ontwikkelpakket die heeft (`ModelParameters/StedelijkGroen/InrichtingK`). De fracties zijn gemeten in de bestaande parken: de parken van de BRT (functioneel gebied park), met de oppervlakken van de BGT per cel van 25 m en de bomen- en struikenkaart van de Atlas Natuurlijk Kapitaal. De jaargangen staan in de property `Source`. Een park met minstens 15 procent water is een blauwgroen park, een park met minstens 30 procent bos een stadsbos, en de rest een gewoon park. Beide grenzen liggen ongeveer bij het bovenste kwart van de parken en zijn een keuze.

| inrichtingstype | verhard | gras | struik | boom | water | bruin |
|---|---:|---:|---:|---:|---:|---:|
| park | 0,296 | 0,278 | 0,055 | 0,219 | 0,074 | 0,078 |
| stadsbos | 0,197 | 0,153 | 0,072 | 0,467 | 0,063 | 0,048 |
| blauwgroen park | 0,225 | 0,165 | 0,058 | 0,263 | 0,238 | 0,051 |

Boom is de boomkroon van bovenaf gezien; kroon boven paden of water telt niet mee. Verhard zijn paden, pleinen en parkeerplaatsen, en bruin is onbegroeide grond zoals zand.

Welk deel van het nieuwe groen van elk type is, staat per variant in `VariantK`: `FractieParkStedelijkGroen`, `FractieStadsbosStedelijkGroen` en `FractieBlauwgroenParkStedelijkGroen`, die samen 1 moeten zijn (`FractieSomStedelijkGroen`). Een cel krijgt geen eigen type; het model rekent op elke parkcel met de mix van de variant. Als voorbeeld: op dgwb-stad hebben alle varianten de mix van de bestaande parken naar hun oppervlakte, 0,391 park, 0,336 stadsbos en 0,273 blauwgroen park. Die waarden horen bij het project en niet bij de sector.

## De opgave

### Het groentekort

De opgave komt uit de normtoets van [[Bereikbaarheid groen|Bereikbaarheid-groen]], in hetzelfde sjabloon (`Templates/Indicatoren/Groennormtoets_T`), zodat de claim het tekort oplost dat de indicator meet. Een woning deelt het groen binnen de straal (`ModelParameters/Indicatoren/Groennorm/Straal`, hemelsbreed) met alle woningen die dat groen ook binnen de straal hebben. Het tekort van een cel is het aantal woningen maal wat ze per woning onder de referentie `GroenPerWoning` van 75 m2 zitten. Opgeteld over een regio is het een ondergrens voor het groen dat erbij moet: een m2 nieuw groen haalt hooguit een m2 van de som af, en minder waar het ook woningen bedient die al boven de referentie zitten.

De claim rekent het tekort op de stand aan het begin van het zichtjaar (`Zichtjaar_T/Impl/StedelijkGroenClaim`). Het groen van een cel is de ruimste van drie maten: de groenklasse van de CBS-kaart van het basisjaar behalve overig agrarisch gebruik, zolang de allocatie de cel niet heeft vastgelegd; de natuurfractie; en het openbare groen, waarin een ontwikkelpakket met zijn openbare groen telt en een eerder aangelegd park als volle groene cel. De woningen zijn alle woningen van het begin van het zichtjaar, ook die op percelen die de [[herontwikkelingskans|Herontwikkelingskans]] in dat zichtjaar leegmaakt, want daar staan na de allocatie weer woningen.

### Alleen het tekort in de grotere kernen

Alleen het tekort van woningen in een kern met minstens `MinInwonersWoonkern` inwoners wordt claim (`IsKernVoorClaim`). Een kern is een BRT-woonkern met zijn eigen aantal inwoners, zodat een dorp of voorstad die tegen een stad aan ligt als zichzelf telt. Een nieuwbouwwijk die het model buiten de woonkernen bouwt, telt als de grootste kern waar hij binnen de koppelstraal van wonen (`KoppelStraal`) aan vastzit, zodat een nieuwe wijk aan een stad als die stad telt.

De grens is er omdat de referentie van 75 m2 per woning bedoeld is voor groen in de stad. In een dorp telt de landbouwgrond eromheen niet als groen, en zonder grens komen er ringen van parken om dorpen in het open land. Het tekort van dorpen en het buitengebied blijft in de indicator staan, maar wordt geen claim.

### Regio en claimwijze

De claim geldt per regio van de indeling uit de regel van stedelijk groen in de allocatietabel (`StedelijkGroenAllocRegio_name`); zonder regel is dat Stadregio. Stedelijk groen heeft een regel en geen [[overloop|Overflow]] naar een grovere indeling, want de referentie geldt binnen de straal van een woning en een tekort in de ene regio is in een andere niet op te lossen. Wat een zichtjaar niet aanlegt, blijft in het tekort van het volgende zichtjaar staan.

De claim is een voorraaddoel in hectare: de stand van het nieuwe groen aan het begin van het zichtjaar plus het deel van het tekort dat het zichtjaar moet oplossen. De allocatie trekt de stand er weer af, dus wat zij aanlegt is dat deel van het tekort. Hoe groot het deel is, bepaalt `StedelijkGroenClaimWijze`:

| claimwijze | wat de claim vraagt |
|---|---|
| `Geen` | geen claim, dus geen nieuw groen |
| `TekortWeg` | het tekort moet in het zichtjaar `StedelijkGroenTekortWegIn` weg zijn. Tot dan lost elk zichtjaar een even groot deel per jaar op van het tekort dat aan zijn begin openstaat: het aantal jaren tussen het vorige zichtjaar en dit zichtjaar, gedeeld door het aantal jaren van het vorige zichtjaar tot `StedelijkGroenTekortWegIn`. Daarna lost elk zichtjaar zijn hele tekort op, ook het tekort dat nieuwe woningen meebrengen. |
| `TekortGelijk` | het tekort mag per regio niet groter worden dan in het basisjaar, dus alleen wat het tekort boven dat van het basisjaar uitkomt, wordt claim |

Als voorbeeld: op dgwb-stad staan BAU en BAU2 op `Geen` en de NbS-varianten op `TekortWeg`, met het tekort weg in 2050. Die keuzes horen bij het project.

## Waar een park mag komen

Drie lagen bepalen of een cel voor een park in aanmerking komt: de zeef, een paar vaste regels voor elke cel, en het onderscheid tussen vrije grond en grond met woningen of banen.

### De zeef

De restricties zijn die van wonen: waar niet gebouwd mag worden vanwege water, infrastructuur of beschermde natuur, komt ook geen park. Alleen de zeer harde en de harde restricties gelden (`Restricties_StedelijkGroen`), want de middelzware en zachte restricties van wonen gaan over hinder en risico voor bewoners en niet over de plek van een park. Zie [[Restricties]]. Stedelijk groen heeft geen stimulikaarten, geen plancapaciteit en geen [[tredes|Tredes]]: de geschiktheid alleen bepaalt waar het komt. De buffer rond nieuw vervuilend werk geldt niet voor stedelijk groen (`IsSubsectorMilieuOngevoelig`).

Evident benut heeft voor stedelijk groen een eigen lijst (`VariantParameters/EvidentBenut/StedelijkGroen.dms`). Van de grond met een functie is alleen de infrastructuur benut: spoorterrein, hoofdweg, vliegveld en metro en sneltram. Woonterrein, voorzieningen, bedrijventerrein, zonneparken, verblijfsrecreatie, bouwterrein, braakliggend en verhard terrein, kassen en landbouwgrond staan open; dat volgt een besluit van Deltares (#906). Benut is verder alles wat al groen, natuur of water is, zoals parken, sportterreinen, volkstuinen, begraafplaatsen, dagrecreatie, bos en open water, want daar levert een park geen groen bij. De kans waarmee grond in gebruik voor wonen en werken vrijkomt, geldt niet voor stedelijk groen.

De sloopbescherming van jonge panden, de woningen op een perceel met een rijksmonument en de exogene oplegging gelden ook voor stedelijk groen. Een cel met woningen in het basisjaar is in de gewone zeef dicht (`WoningenVoorStedelijkGroen`), behalve op een perceel dat de herontwikkelingskans heeft vrijgegeven. Voor cellen met woningen of banen is er een tweede zeef, zie hieronder.

### Vaste regels voor elke cel

Op een cel die door de zeef komt, gelden nog vijf regels (`IsOpenVoorPark`):

- De cel is aan het begin van het zichtjaar niet vastgelegd.
- Hij is in het landgebruik geen water, kas of hoofdinfrastructuur en spoorbaanlichaam (`IsWaterKasOfHoofdinfra`). Een park op water levert geen groen op. Een kas kost in de verwerving vaak alleen de agrarische grondprijs, want de kas zelf telt alleen mee als de BAG op het perceel een verblijfsobject heeft, en zonder deze regel wint zo'n kas het van de akker ernaast.
- Hij is op de CBS-kaart van het basisjaar nog geen groen, want een park lost daar geen tekort op.
- Hij ligt niet in de band langs grote infrastructuur (`LangsHoofdinfra`): binnen `AfstandHoofdinfra` van de hartlijn van een weg van een type uit `HoofdinfraWegtype` (autosnelweg en hoofdweg) of een spoorlijn van een type uit `HoofdinfraSpoortype` (trein, metro en sneltram) uit de BRT, behalve waar die in een tunnel ligt. Een strook langs grote infrastructuur is lawaaiig en langs het spoor vaak niet toegankelijk, terwijl de normtoets hem wel als groen telt. Regionale wegen en tram staan er niet in, omdat dat in de stad vaak de grote straten zijn waar gewone parken aan grenzen.
- Hij ligt niet in harde plancapaciteit voor wonen of werken, zolang die geldt (`HardePlannenGeldigInZeef` en `PlancapaciteitGeldigTotEnMet`). Daar ligt vast dat er woningen of bedrijven komen, en omdat stedelijk groen voor wonen en werken alloceert, zou een park die plek anders innemen.

### Vrije grond en grond met woningen of banen

Vrije grond (`IsVrijeGrond`) is een cel zonder woningen of banen waar de zeef een park toelaat, ook een perceel dat de herontwikkelingskans heeft geleegd: daar gaan de woningen hoe dan ook weg. Er hoeft niemand te wijken, maar groen moet de grond betalen en meer bieden dan wonen er kan bieden.

Een cel met woningen of banen (`IsBebouwd`) doet mee als een tweede zeef hem openlaat (`IsBeschikbaar_BijAfweging`). Die toetst de restricties, de basisjaarzeef zoals op een vrijgekomen perceel, dus zonder evident benut, de sloopbescherming, de rijksmonumenten en de oplegging. Op zo'n cel komt een park alleen als de baat van het extra groen de verwerving en sloop dekt; het uitgangspunt van Deltares is dat een park daar maatschappelijk meer moet opleveren dan de kosten van uitkopen, slopen en verplaatsen (#480).

## Geschiktheid en de prijs van een opgelost tekort

De afweging staat in `Templates/Allocatie/StedelijkGroenGeschiktheid_T`. Ze rekent per cel hoeveel tekort een park oplost, wat de cel kost, en welke prijs per m2 opgelost tekort daaruit volgt.

### Hoeveel tekort een park oplost

Elke woningcel verdeelt zijn tekort gelijk over de kandidaatcellen binnen de straal (`TekortPerKandidaat`), zoals de normtoets het groen van een cel over de woningen eromheen verdeelt. Wat een kandidaatcel zo van alle woningcellen samen krijgt, is `TekortInOmgeving`; over alle kandidaten opgeteld telt het tekort zo een keer. Een park lost hooguit het oppervlak van zijn cel op (`TekortOpgelost`), want een m2 park lost hooguit een m2 tekort op.

Dat opgeloste tekort telt met een opslag (`Opslag`). Grenst de cel aan groen, natuur of water, dan komt er `OpslagAansluitenBestaandGroen` bij, zodat een bestaand park liever aangroeit dan dat er een los park naast komt; dat volgt een voorstel van Deltares (#906). Verbindt de cel twee stukken groen of natuur die nu los liggen (`VerbindtGroen`), dan komt er bovendien `OpslagVerbindenGroen` bij, zodat een park liever een verbinding legt dan een stuk groen alleen groter maakt. Water telt bij het verbinden niet als groen: een park tussen een park en een sloot verbindt geen groen.

### Wat een cel kost

De kosten (`Kosten`) zijn de verwerving en sloop van wat er staat. Op een cel zonder woningen is dat de grond, met de grondwaarde per bodemgebruiksklasse die ook het exploitatiesaldo van wonen gebruikt (`ModelParameters/Wonen/Grondwaarde`), plus de verwerving en sloop van wat er niet om te wonen staat, zoals een bedrijfspand (`Opstal`). Op een cel met woningen komt de verwerving en sloop van de woningen erbij (`KostenWoningen`), en dan telt de grond niet apart, want die zit al in hun hedonische waarde. De aanleg van het park telt niet mee, want die kost per hectare overal hetzelfde.

Daarbovenop moet groen bieden wat wonen op de cel kan overhouden (`SaldoWonen`): het hoogste [[exploitatiesaldo|Exploitatiesaldo-wonen]] over de ontwikkelpakketten na verwerving en sloop, en nul waar dat saldo negatief is of wonen de cel niet mag gebruiken. Samen is dat `KostenMetWonen`. Het hele saldo telt, omdat wonen zijn cellen langs de ladder van plancapaciteit kiest en niet op saldo, zodat het hele saldo de bovengrens is van wat een park wonen kost. Werken biedt geen bedrag, want zijn geschiktheid is een kans en geen saldo; daar tellen alleen de verwerving en sloop.

### Drempelprijs, plafond en geschiktheid

De drempelprijs (`Drempelprijs`) is `KostenMetWonen` gedeeld door het opgeloste tekort: de prijs per m2 opgelost tekort waarbij een park de cel wint van wat er staat en van wonen. De hoogste prijs die groen wil betalen is `StedelijkGroenBaatPerM2Tekort`. Een cel is geschikt (`IsGeschikt`) als de drempelprijs daar niet boven ligt, en als het tekort dat de cel toebedeeld krijgt minstens `MinTekortAandeelVanCel` van zijn oppervlak is. Zonder die drempel komen de parken ook op cellen die nauwelijks tekort oplossen, vooral aan de stadsrand, omdat landbouwgrond daar het goedkoopst is. Op een cel met woningen of banen geldt daarnaast dat de baat in het gunstigste geval, al het tekort binnen de straal tegen de hoogste prijs en met de opslag, de kosten dekt (`BaatDektKosten`). Staat de hoogste prijs op nul, dan komt er geen park.

De geschiktheid is het opgeloste tekort per euro, dus een gedeeld door de drempelprijs, en leeg waar de cel niet geschikt is. De allocatie neemt zo eerst de cellen waar een m2 opgelost tekort het minst kost, en houdt op bij de hoogste prijs of bij de claim. Een lege geschiktheid telt in de allocatie als onbeschikbaar, zodat wat niet op de geschikte cellen past niet op de rest van de regio terechtkomt.

Als voorbeeld: op dgwb-stad staat de hoogste prijs in de NbS-varianten op 200 euro per m2 opgelost tekort en in BAU en BAU2 op nul. Boven 200 euro loopt het aantal woningen op de cellen die meedoen snel op. Die waarde hoort bij het project.

### Per iteratie opnieuw

Het tekort wordt in elke iteratie opnieuw gerekend, op de stand met de parken uit de iteraties ervoor (`StedelijkGroenAfweging` in `Iter_T`), zodat een tekort dat een park al heeft opgelost geen tweede park trekt. Een nieuw park telt daarin als volle groene cel. De eerste iteratie gebruikt de afweging van het begin van het zichtjaar (`BeginZichtjaar`). Wat niet tussen de iteraties verandert, zoals de verwerving en het saldo van wonen, wordt een keer per zichtjaar gerekend.

### De prijs als uitkomst

Elke cel die park wordt, houdt de drempelprijs uit de iteratie waarin hij park werd (`PrijsBijAanleg`). De prijs die groen in een regio betaalt (`Schaduwprijs`) is de drempelprijs van de duurste cel die park werd als de regio haar claim haalt (`MarginalePrijs`): duurder hoefde niet. Haalt de regio de claim niet, dan zou groen meer willen bieden en geldt de hoogste prijs. De prijs zegt zo wat het halen van de referentie in een regio kost.

## Allocatie en vormtoets

Stedelijk groen staat als eerste in de allocatietabel, voor wonen en werken, en alloceert met dezelfde procedure en hetzelfde aantal iteraties (`Default_NrOfIters`) als de andere sectoren. Het alloceert alleen in de eerste sequentie (`UseInLaterSequences` staat voor deze regel uit). Doordat groen eerst gaat, kan een park een plek winnen die wonen anders zou nemen, en zetten wonen en werken de woningen en banen die voor een park wijken daarna elders in de regio terug.

De vormtoets is die van [geclusterd alloceren](https://github.com/ObjectVision/RSopen/wiki/Allocatie-procedure-in-formules#geclusterd-alloceren), met vier eigen instellingen:

- Een nieuw park is minstens 50 meter breed: een cel blijft staan als minstens `MorfologischeCleaning_BuurCellen_StedelijkGroen` van zijn acht buren ook park zijn, of als hij naast zo'n cel ligt. Dat is smaller dan de beukmaat van 75 meter van de andere sectoren, want de vrije grond bij een groentekort ligt vooral in stroken en kleine stukken tussen de bebouwing. Een rechte strook van twee cellen blijft staan, een schaakbordpatroon en een schuine strook van twee cellen vallen af.
- Buiten een BRT-woonkern is een nieuw park bovendien minstens 125 meter breed: een cel blijft alleen staan als hij in een schijf met een straal van `MorfologischeCleaning_Straal_Buitenstedelijk_StedelijkGroen` ligt die helemaal park is, dezelfde toets als die voor werken buiten de kern. Zonder die eis kiest het model buiten de kern goedkope landbouwgrond die nog net binnen loopafstand van woningen met een tekort ligt, en wordt een park een smalle strook langs de stadsrand. In de kern blijft een strook van 50 meter toegestaan, omdat daar de vrije grond tussen de bebouwing ligt. Een veel strengere eis laat buiten de kern vrijwel geen park meer over, omdat de grond binnen loopafstand van het tekort daar zelden zo breed vrij ligt.
- Een nieuw park is in een BRT-woonkern minstens `Minimum_alloc_group_size_Binnenstedelijk_StedelijkGroen` groot, dezelfde maat als wonen en werken in de kern, en daarbuiten minstens `Minimum_alloc_group_size_Buitenstedelijk_StedelijkGroen`, de omvang waarop de normtoets een groengebied als groenplek telt (`MinOppervlakteGroenplek`).
- Voor de aanhechting telt alleen het nieuwe groen van stedelijk groen zelf in dit zichtjaar, net als bij waterberging, en niet wat andere sectoren dit zichtjaar aanleggen of de BAG-nieuwbouw. De breedte en de omvang zijn hier een functionele eis: een park moet zelf breed en groot genoeg zijn, en een nieuw woonblok maakt een plantsoen niet groter.

Het bestaande groen, de natuur en het water tellen mee voor de omvang als `VormtoetsTeltBestaandGroenEnWater` aanstaat (`BestaandGroenInVormtoets`, gelezen in `OmvangBasis` van `Iter_Allocatie`). Een nieuw park van 0,4 ha buiten de kern tegen een bestaand park van 0,6 ha aan haalt dan de 1 ha die daar geldt, zoals Deltares vroeg (#906). Voor de breedte telt het bestaande groen niet mee, anders haalt een losse cel langs een sloot of plantsoen de breedte-eis door wat er naast ligt. Bestaand is hier wat er aan het begin van het zichtjaar ligt: het groen van de CBS-kaart, het water in het landgebruik, en wat er in eerdere zichtjaren als natuur, water, waterberging of stedelijk groen bij kwam.

## Wat een park achterlaat

### In de stand

Een cel die park wordt, krijgt de subsector van stedelijk groen in de [[stand-administratie|Stand-administratie-landgebruik]] en een stand van een volle cel in `Ha_StedelijkGroen`. De woningen en banen op de cel gaan uit de stand, ook de verzorgende banen, maar hun claim blijft staan, zodat wonen en werken ze elders in de regio terug kunnen zetten. De allocatie van werken zet niet alle verdrongen banen elders terug.

In het basisjaar is de stand van stedelijk groen nul; de bestaande parken staan in de landgebruikskaart en niet in deze sector.

### In de indicatoren

- De normtoets van [[Bereikbaarheid groen|Bereikbaarheid-groen]] telt een nieuw park als volle groene cel (`OpenbaarGroenCel`). De toets op kroonbedekking geeft een parkcel de boomkroon van de mix van de variant (`KroonStedelijkGroenCel`, uit `BoomfractieStedelijkGroen`).
- De regiotabel van de bereikbaarheid van groen heeft twee kolommen voor stedelijk groen: het tekort in de kernen van de claim (`Groennorm_TekortKernen_ha`) en het deel daarvan dat met de regels niet op te lossen is (`Groennorm_TekortOnoplosbaar_ha`). Dat laatste is het tekort dat blijft staan als er op alle grond waar na de allocatie nog een park kan komen, ook een park komt (`TekortOnoplosbaar`). Geen claim of prijs lost dat deel op, alleen een andere regel.
- Voor de NDVI, en daarmee de [[mortaliteit|Mortaliteit-agv-groenveranderingen]], krijgt een parkcel de LGN-klasse 23, gras in primair bebouwd gebied (`LGN_code`). Een park is voor ruim een derde boom en struik, voor een vijfde gras en voor de rest pad en water, en ligt in groenheid daarmee dichter bij gras in de stad dan bij bos in de stad.
- In de [[woningwaarde|Woningwaarde-agv-groenveranderingen]] telt een nieuw park niet als natuur en zijn water niet als water: de groenwaardering volgt het landgebruikstype van de stand, en dat verandert een park niet.
- De grondbalans in het Diagnose-harnas (`Grondbalans`) kent stedelijk groen als eigen bestemming van verdwenen landbouwgrond.

Elk zichtjaar schrijft naast de stand drie kaarten: `ParkMogelijk` (waar na de allocatie nog een park kan komen, met de vormtoets erbij), `KernVoorClaim` (de kernen waarvan de claim het tekort telt) en `Prijs` (de drempelprijs van elke cel die dat zichtjaar park werd). Het volgende zichtjaar leest ze niet; de indicator van de bereikbaarheid van groen leest de eerste twee, zodat hij het tekort in dezelfde kernen en met dezelfde regels telt als de allocatie. Zie [[Ontkoppelde bestanden|Ontkoppelde-bestanden]].

### Op de landgebruikskaart

Op de [[Landgebruikskaart]] krijgt een parkcel de sector stedelijk groen als eigen klasse, net als wonen en werken in vijf verhardingsklassen. De bestaande parken staan in de restklasse stedelijk groen; wie het hele stedelijk groen van een zichtjaar wil tellen, telt beide. De voorrangsregel van de kaart laat water, de oplegging en wat moet blijven voorgaan op de allocatie. Daaronder valt bestaand wonen: een park op een cel die op de kaart van het vorige zichtjaar wonen was, blijft op de kaart wonen, terwijl de stand er een park heeft.

## Parameters

| parameter | plek | wat hij doet |
|---|---|---|
| `MinInwonersWoonkern` | `ModelParameters/StedelijkGroen` | alleen het tekort in kernen met minstens zoveel inwoners wordt claim (standaard 50.000) |
| `MinTekortAandeelVanCel` | `ModelParameters/StedelijkGroen` | een cel doet alleen mee als het toebedeelde tekort minstens dit deel van zijn oppervlak is (standaard 0,02) |
| `VormtoetsTeltBestaandGroenEnWater` | `ModelParameters/StedelijkGroen` | bestaand groen, natuur en water tellen mee voor de omvang in de vormtoets (standaard aan) |
| `OpslagAansluitenBestaandGroen` | `ModelParameters/StedelijkGroen` | opslag op baat en opgelost tekort voor een cel die aan groen, natuur of water grenst (standaard 0,5) |
| `OpslagVerbindenGroen` | `ModelParameters/StedelijkGroen` | extra opslag voor een cel die twee losse stukken groen verbindt (standaard 0,5) |
| `AfstandHoofdinfra` | `ModelParameters/StedelijkGroen` | breedte van de band langs grote infrastructuur zonder nieuw groen (standaard 50 m) |
| `HoofdinfraWegtype`, `HoofdinfraSpoortype` | `ModelParameters/StedelijkGroen` | de BRT-typen van wegen en spoor die de band bepalen |
| `BufferHoekenHoofdinfra` | `ModelParameters/StedelijkGroen` | hoe rond de band zijn uiteinden en knikken benadert |
| `InrichtingK` | `ModelParameters/StedelijkGroen` | de drie inrichtingstypen met hun fracties |
| `MorfologischeCleaning_BuurCellen_StedelijkGroen` | `ModelParameters/Advanced` | breedte-eis van de vormtoets (standaard 5 buren, 50 m) |
| `MorfologischeCleaning_Straal_Buitenstedelijk_StedelijkGroen` | `ModelParameters/Advanced` | straal van de schijf die een park buiten een woonkern helemaal moet vullen (standaard 50 m, een breedte van 125 m; 0 zet de toets uit) |
| `Minimum_alloc_group_size_Binnenstedelijk_StedelijkGroen` | `ModelParameters/Advanced` | minimale omvang van een park in een woonkern (standaard 0,4 ha) |
| `Minimum_alloc_group_size_Buitenstedelijk_StedelijkGroen` | `ModelParameters/Advanced` | minimale omvang van een park buiten een woonkern (standaard 1 ha) |
| regel StedelijkGroen | `ModelParameters/SectorAllocRegio` | of de sector meedoet, en op welke indeling claim, allocatie en prijs liggen |
| `StedelijkGroenClaimWijze` | `VariantK` | `Geen`, `TekortWeg` of `TekortGelijk` |
| `StedelijkGroenTekortWegIn` | `VariantK` | het zichtjaar waarin het tekort bij `TekortWeg` weg moet zijn |
| `StedelijkGroenBaatPerM2Tekort` | `VariantK` | de hoogste prijs per m2 opgelost tekort; bij nul komt er geen park |
| `Restricties_StedelijkGroen` | `VariantK` | welke hardheden van de restricties van wonen gelden |
| `FractieParkStedelijkGroen` en de twee rijen daarna | `VariantK` | de mix van de drie inrichtingstypen |

De referentie `GroenPerWoning`, de straal en `MinOppervlakteGroenplek` staan in `ModelParameters/Indicatoren/Groennorm` en gelden zowel voor de indicator als voor de claim; zie [[Bereikbaarheid groen|Bereikbaarheid-groen]].

## Beperkingen

- Hoeveel groen er komt, bepalen vooral de vormtoets en de hoogste prijs, en minder de claim. Rond de woningen met een tekort ligt weinig grond waar een park mag komen, en veel daarvan ligt in stukken die ook als geheel park te smal of te klein zijn. Een voorbeeld, uit een proefrun van NbSGenuanceerd voor Zuid-Holland op commit 511e798e van dgwb-stad: in 2040 was de claim 3.132 ha en kwam er 162 ha nieuw groen bij; van de 816 ha grond onder de hoogste prijs lag 623 ha in stukken die te klein of te smal waren voor een park, en geen van de acht steden haalde zijn claim.
- De geschiktheid rangschikt op de prijs per m2 opgelost tekort. Een rangorde op baat min kosten zit er niet in.
- Stedelijk groen alloceert als eerste en kan niet aanhechten aan wat wonen, werken en waterberging later in hetzelfde zichtjaar aanleggen; dat is een bewuste keuze. Waterberging telt in het volgende zichtjaar wel mee als water voor de omvang van een park, nieuw wonen en werken nooit.
- Van de inrichting leest het model alleen de boomkroon, voor de toets op kroonbedekking. De fracties verhard, gras, struik, water en bruin leest nog geen indicator. Zo houdt de verhardingsindicator op een parkcel de verharding van het basisjaar aan, en houdt een parkcel in de koolstofindicator de klasse van het landgebruikstype dat er lag.
- De uitkoop- en sloopkosten tellen de woningen en banen die voor een park wijken niet: hun maskers kennen nieuwe natuur, de bouwstenen en waterberging, en geen stedelijk groen. Zie [[Uitkoop en sloopkosten|Uitkoop-en-sloopkosten-nieuwe-natuur]].
- De prijs die groen in een regio betaalt (`Schaduwprijs`) staat in de modelboom onder `StedelijkGroenClaim/NaAllocatie` en niet in de regiotabel; de prijs per cel staat in de kaart `Prijs` naast de stand.
- De straal is hemelsbreed en niet over het netwerk, en de normtoets maakt geen onderscheid tussen openbaar en privé groen.
- Een park op een cel die op de kaart van het vorige zichtjaar wonen was, blijft op de landgebruikskaart wonen, zie hierboven.
