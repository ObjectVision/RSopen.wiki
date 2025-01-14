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


2. Generate pre-processed data in `/SourceData/MakeUnlinkedData`; first run b1 and b2, then reload, generate b3, reload, generate b4 and b5, and reload.


3. Now you have all the necessary files. And the actual model can be run. 

4. double-click `/Analysis/Future/Indicators/Prep/Generate_All` to generate all model outcome files and write them to tiff files. This will generate population, built-up, and degree of urbanisation grid files for all decades.


6. The `/Analysis/Future/Indicators` container can assess a range of indicators.

# Hardware requirements
- [GeoDMS 15.10.2](https://github.com/ObjectVision/GeoDMS/releases/tag/v15.10.2) and its models run on Windows 10 or later versions.
- De RSopen model, wanneer je heel Nederland doorrekent, heeft tenminste 64GB RAM-geheugen nodig. 
- Voor de SourceData en het opslaan van (tussentijdse) resulten, een HDD of SSD met tenminste 500GB vrije ruimte is vereist.
