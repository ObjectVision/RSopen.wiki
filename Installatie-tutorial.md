Met GeoDMS, de RSopen project scripts, en de geografische brondata, kun je scenario's doorrekenen met betrekking tot voornamelijk stedelijk landgebruik in Nederland in de toekomst.


# Installatie componenten

### GeoDMS software
We raden aan de recente versie [GeoDMS 15.10.2](https://github.com/ObjectVision/GeoDMS/releases/tag/v15.10.2) te gebruiken. 

Voor meer informatie over hoe je GeoDMS moet installeren een configuratie script moet inladen, kijk eens [hier](https://github.com/ObjectVision/GeoDMS_Academy/wiki/Module-0%2C-Install-GeoDMS-GUI-and-setup-a-configuration).

### RSopen project scripts
Voor het clonen van de RSopen project scripts en andere configuratie bestanden, typ in een git command
```
git clone https://github.com/ObjectVision/RSopen.git
```
Of gebruik een Git browser zoals TortoiseGit en clone de repository gebruikmakend van dezelfde link.
Of download het project in een .zip vanaf [hier](https://github.com/ObjectVision/RSopen/archive/refs/heads/main.zip).

### Brondata
De benodigde geografische brondata kan vanaf [[hier]] worden gedownload. Let op: de data is vrij omvangrijk.

# Model configuratie
Er zijn vele 'knoppen' om aan te draaien in dit model. Model generieke instellingen zijn te vinden in `/ModelParameters`. Variant specifieke instellingen zijn de vinden in `/VariantParameters/VariantK`.


# How to run the model
1. First, choose your study area in the `ModelParameters`. If changed, reload the configuration (alt + r)


2. Genereer pre-processed data in twee fases: generiek door `/WriteBasedata/Generate_Run1` te activeren, reload, en dan variant specifieke data via '/WriteVariantData/Generate_Run1'.

![image](https://github.com/user-attachments/assets/ecb6b22b-2ec5-4a56-85c4-330863cf2eaa)


3. Nu heb je alle benodigde data om het model te kunnen draaien voor een variant. 

4. Om een zichtjaar door te rekenen activeer je `/Allocatie/Zichtjaren/Y2030/Impl/Generate`. Dit zal in de LocalData een aantal mappen genereren met hierin tif-bestanden. Na elk zichtjaar herlaad je de configuratie start je een volgende. Het model bouwt namelijk voort op de resultaten uit het vorige zichtjaar.

6. Nadat zichtjaren zijn uitgerekend kun je in `/Indicatoren` een reeks aan indicatoren vinden die je kunt uitrekenen en bekijken. 

![image](https://github.com/user-attachments/assets/94768e26-8382-42c2-a73c-2238b1b0c0b7)

# Hardware requirements
- [GeoDMS 15.10.2](https://github.com/ObjectVision/GeoDMS/releases/tag/v15.10.2) and its models run on Windows 10 or later versions.
- De RSopen model, wanneer je heel Nederland doorrekent, heeft tenminste 64GB RAM-geheugen nodig. 
- Voor de SourceData en het opslaan van (tussentijdse) resulten, een HDD of SSD met tenminste 500GB vrije ruimte is vereist.
