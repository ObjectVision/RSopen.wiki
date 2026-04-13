> *Deze pagina is in voorbereiding. De geschiktheidsbepaling wordt op hoofdlijnen beschreven in [Modelstructuur op hoofdlijnen](Modelstructuur-op-hoofdlijnen).*

De geschiktheidsbepaling bestaat uit twee componenten:

1. **Empirische component**: beschrijft de waarde of waarschijnlijkheid van een bepaald ruimtegebruik op een locatie, op basis van statistische analyses.
   - Wonen: exploitatiesaldo op basis van hedonische prijsanalyse (woningopbrengst) en regressie van grondproductiekosten.
   - Werken: kans op voorkomen op basis van logistische regressie.
   - Verblijfsrecreatie: kans op voorkomen op basis van logistische regressie.
   - Zon: inverse van de belevingskaart landschap, per trede van de zonneladder.
   - Wind: inverse van de belevingskaart landschap, gecombineerd met plaatsingsregels.

2. **Ontwerpcomponent (tredes)**: beschrijft de relatieve voorrang van specifieke locatietypen, gebaseerd op ontwerpprincipes of (voorgenomen) beleid. Geoperationaliseerd via het ladderprincipe, vergelijkbaar met de Ladder voor Duurzame Verstedelijking.

De ontwerpcomponent heeft voorrang: binnen elke trede worden beschikbare locaties gesorteerd op de empirische geschiktheid. De tredes zijn gedefinieerd in `VariantParameters/Tredes.dms`.
